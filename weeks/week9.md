# Week 9 - CMSIS-DSP FFT Pipeline ve Frekans Analizi Lab

## 1. Kisa Ozet

Bu deneyde STM32G4 uzerinde ADC ile toplanan zaman domeni verisi, CMSIS-DSP kutuphanesi kullanilarak frekans domenine donusturulecektir. Ana hedef yalnizca FFT fonksiyonunu calistirmak degildir. Hedef, veri toplama, buffer ownership, pencereleme, FFT hesaplama, dominant frekans bulma ve cikti gosterme adimlarini gercek zamanli bir pipeline olarak tasarlamak ve zamaninda bittigini kanitlamaktir.

Bu hafta uc temel soruya cevap aranir:

1. Ham ADC ornekleri icindeki baskin frekans nasil bulunur?
2. FFT hesaplamasi bir sonraki veri blogu dolmadan bitebiliyor mu?
3. Ornekleme kurallari bozulursa sistem yanlis frekansi fark edebiliyor mu?

Week 9, Week4-6'daki ADC/DMA/TRGO altyapisini, Week5'teki ping-pong buffer disiplinini ve Week8'deki DWT cycle olcumu aliskanligini CMSIS-DSP tabanli sinyal isleme hattina tasir.

Ana muhendislik sorusu sudur:

> Veri toplamak yeterli mi, yoksa veriden zamaninda ve guvenilir bilgi cikardigimizi da kanitlamali miyiz?

---

## 2. On Kosullar ve Onceki Hafta Baglantisi

Bu deney ileri seviye bir deneydir. ADC, DMA, Timer TRGO, buffer ownership, CMSIS-DSP, floating-point veri donusumu ve timing budget ayni deney icinde kullanilacaktir.

Baslamadan once ogrencinin sunlari biliyor olmasi gerekir:

- Week4'ten ADC + DMA veri yolunun `ADC->DR -> DMA -> RAM buffer` seklinde aktigini.
- Week5'ten half-transfer / transfer-complete olaylariyla ping-pong isleme mantigini.
- Week6'dan Timer TRGO ile deterministik ornekleme ve sample/block-level timing budget ayrimini.
- Week7'den fault durumlarini sayac, state ve logic analyzer kanitiyla gorunur yapmayi.
- Week8'den DWT Cycle Counter, GPIO marker, WCET ve hiz/dogruluk birlikte dogrulama disiplinini.
- STM32CubeIDE icinde CubeMX peripheral enable, build settings, Live Expressions, Memory View ve Register View kullanmayi.

Bu hafta ADC ve DMA kurulumu bastan uzun uzun anlatilmayacaktir. Odak, bu veri akisinin uzerine DSP pipeline kurmaktir.

---

## 3. Teorik Arka Plan

### 3.1. Zaman Domeni ve Frekans Domeni

ADC buffer'indaki ham veri zaman domenindedir:

```text
x ekseni: ornek numarasi veya zaman
y ekseni: ADC sayisal degeri
```

Bu veri bize sinyalin zaman icindeki genligini gosterir. Fakat titreşim, motor arizasi, rulman problemi, ses tonu veya guc elektroniği harmonigi gibi problemlerde asil bilgi cogu zaman frekans domenindedir.

FFT, zaman domenindeki N adet ornegi frekans bilesenlerine ayirir:

```text
time samples x[n] -> FFT -> frequency bins X[k]
```

Her bin belirli bir frekans araligini temsil eder. Bin genligi, o frekansta sinyal enerjisi olup olmadigini gosterir.

### 3.2. FFT Boyutu ve Frekans Cozunurlugu

FFT boyutu `N`, ornekleme frekansi `Fs` ise frekans cozunurlugu:

```text
delta_f = Fs / N
```

Ornek:

```text
Fs = 8000 Hz
N  = 1024
delta_f = 8000 / 1024 = 7.8125 Hz
```

Bu durumda FFT sonucu yaklasik 7.8125 Hz araliklarla frekans bilgisi verir. Dominant frekans hesabi:

```text
dominant_frequency = dominant_bin_index * Fs / N
```

RFFT kullanildiginda pozitif frekans tarafinda anlamli bin sayisi yaklasik `N / 2` olur. DC bin `0 Hz`, son anlamli sinir ise Nyquist frekansi olan `Fs / 2` civaridir.

### 3.3. Nyquist ve Aliasing

Dijital sistemde ornekleme frekansi, olcmek istediginiz en yuksek frekansin en az iki kati olmalidir:

```text
Fs > 2 * Fmax
```

Nyquist siniri:

```text
Fnyquist = Fs / 2
```

Eger giris sinyali Nyquist sinirinin ustundeyse, FFT'de olmayan daha dusuk bir frekans gibi gorunebilir. Buna aliasing denir.

Ornek:

```text
Fs = 8000 Hz
Fnyquist = 4000 Hz
Giris = 5000 Hz
Gorunen alias yaklasik = 3000 Hz
```

Bu hata yazilim bug'i gibi gorunebilir ama aslinda ornekleme teorisi ihlalidir. Profesyonel sistemlerde ADC onunde analog anti-aliasing filtre kullanilir.

> Kritik donanim notu: NUCLEO-G491RE uzerindeki genel analog giris pinlerinde deney amacli guclu bir anti-aliasing filtresi oldugu varsayilmamalidir. Sinyal jeneretoru dogrudan ADC pinine baglandiginda Nyquist ustu bilesenler, harmonikler veya gurultu tabani FFT sonucunu etkileyebilir. Bu deneyde aliasing davranisi egitim amacli gozlemlenir; uretim sisteminde analog alçak geciren filtre tasarimi ayri bir gerekliliktir.

### 3.4. Pencereleme Neden Gerekli?

FFT, eldeki veri blogunun periyodik olarak tekrar ettigini varsayar. Eger buffer baslangici ve sonu ayni fazda degilse, sinyal keskin bir kopukluk varmis gibi gorunur. Bu durum frekans enerjisinin komsu binlere yayilmasina neden olur. Buna spectral leakage denir.

Hann veya Hanning penceresi, buffer kenarlarindaki ani gecisi yumusatarak leakage etkisini azaltir:

```text
windowed[n] = input[n] * hann[n]
```

Bu deneyde pencereleme acik ve kapali durumlari karsilastirilmelidir.

### 3.5. CMSIS-DSP Neden Kullanilir?

CMSIS-DSP, ARM Cortex-M islemciler icin optimize edilmis sinyal isleme kutuphanesidir. FFT, FIR, IIR, matrix, statistics ve vector islemleri icin hazir fonksiyonlar sunar.

Bu deneyde kullanilacak temel fonksiyonlar:

```c
#include "arm_math.h"

arm_rfft_fast_init_f32(&fftInstance, FFT_SIZE);
arm_rfft_fast_f32(&fftInstance, fftInput, fftOutput, 0);
arm_cmplx_mag_f32(fftOutput, fftMagnitude, FFT_SIZE / 2);
```

Bu fonksiyonlari kullanmak, elle FFT yazmaktan daha dogru ve daha profesyonel bir yaklasimdir. Deneyin amaci algoritmayi bastan yazmak degil, dogru kutuphaneyi gercek zamanli sisteme guvenli sekilde entegre etmektir.

---

## 4. Gercek Hayat Onemi

FFT pipeline gomulu sistemlerde su alanlarda dogrudan kullanilir:

- **Kestirimci bakim:** Motor ve rulman titreşimlerindeki frekans degisimleri ariza baslamadan once tespit edilir.
- **Guc elektroniği:** Harmonikler, anahtarlama gurultusu ve sebekeye verilen bozulmalar izlenir.
- **Ses ve akustik analiz:** Ton, gurultu ve filtre performansi olculur.
- **Medikal cihazlar:** EKG, EMG veya solunum sinyallerinde belirli frekans bilesenleri takip edilir.
- **Motor kontrol:** Mekanik rezonans veya balanssizlik frekans domeninde daha net gorunur.

Bu deneyin gercek dersi sudur:

> DSP hesaplamasi yalnizca matematik degildir; veri akisinin, zaman butcesinin ve sinyal gecerliliginin birlikte tasarlanmasidir.

---

## 5. Sistem Mimarisi

Hedef mimari:

```text
                         STM32G491RE

        +------------------------------------------------+
        | Timer TRGO                                     |
        |  fixed sample rate                             |
        +---------------------+--------------------------+
                              |
                              v
        +---------------------+--------------------------+
        | ADC + DMA Circular Buffer                      |
        | adcDmaBuffer[2 * FFT_SIZE]                     |
        | HT -> first block ready                        |
        | TC -> second block ready                       |
        +---------------------+--------------------------+
                              |
                              v
        +---------------------+--------------------------+
        | Main Loop / DSP Task                           |
        | copy selected half                             |
        | remove DC                                      |
        | apply Hann window                              |
        | CMSIS-DSP RFFT                                 |
        | magnitude                                      |
        | dominant bin search                            |
        +---------------------+--------------------------+
                              |
                              v
        +---------------------+--------------------------+
        | Output / Verification                          |
        | LCD dominant frequency                         |
        | UART optional telemetry                        |
        | DWT cycles + GPIO markers                      |
        +------------------------------------------------+
```

Karar noktasi CPU'dur. Veri toplama isi ADC + DMA tarafinda ilerler. CPU yalnizca hazir blogu isler. DMA aktif olarak bir buffer yarisina yazarken CPU ayni yariya dokunmaz.

---

## 6. Veri Akis Diyagrami

### 6.1. Ham Veri Akisi

```text
Signal generator / analog source
-> ADC input pin
-> ADC conversion triggered by TIM TRGO
-> ADC data register
-> DMA circular transfer
-> adcDmaBuffer[]
-> HT/TC callback flag
```

### 6.2. FFT Isleme Akisi

```text
ready half-buffer
-> copy to fftInput[]
-> convert ADC counts to centered float
-> remove DC offset
-> apply Hann window
-> arm_rfft_fast_f32()
-> arm_cmplx_mag_f32()
-> ignore DC bin if needed
-> find max magnitude bin
-> frequency = bin * Fs / FFT_SIZE
```

### 6.3. Real-Time Pipeline Akisi

```text
DMA fills Half A
CPU idle or previous output display

HT event:
DMA continues filling Half B
CPU processes Half A with FFT

TC event:
DMA wraps/fills Half A
CPU processes Half B with FFT
```

Kritik sozlesme:

```text
fft_processing_time < half_buffer_fill_time
```

Bu sozlesme bozulursa CPU eski blogu islerken DMA ayni alana tekrar yazabilir veya yeni blok hazir olaylari kacirilebilir.

---

## 7. Zamanlama Analizi

### 7.1. Temel Metrikler

Bu deneyde su metrikler raporlanacaktir:

- **Sample rate:** ADC ornekleme frekansi.
- **FFT size:** FFT'ye giren ornek sayisi.
- **Frequency resolution:** `Fs / N`.
- **Half-buffer fill time:** CPU'nun bir blogu islemek icin sahip oldugu sure.
- **FFT WCET:** Pencereleme + RFFT + magnitude + dominant bin arama icin en kotu cycle suresi.
- **Deadline margin:** `half_fill_time - fft_processing_time`.
- **Dominant frequency error:** Beklenen frekans ile olculen frekans arasindaki fark.
- **Overrun/missed block count:** DSP pipeline'in yetisemedigi durumlar.

### 7.2. Ornek Zaman Butcesi

Baslangic icin onerilen ayarlar:

```text
sample_rate = 8000 Hz
FFT_SIZE    = 1024
DMA buffer  = 2048 sample
half block  = 1024 sample
```

Bu durumda:

```text
half_fill_time = FFT_SIZE / sample_rate
               = 1024 / 8000
               = 0.128 s
               = 128 ms
```

FFT pipeline'in 128 ms'den kisa surede bitmesi gerekir. Egitim hedefi olarak cok daha genis marj beklenir:

```text
target_fft_time < 10 ms
advanced_target < 3 ms
```

Kesin deger kart, compiler optimizasyonu, FPU ayarlari ve CMSIS-DSP entegrasyonuna bagli oldugu icin mutlaka DWT ile olculmelidir.

### 7.3. Cycle -> Mikro-saniye Donusumu

170 MHz sistem icin:

```text
time_us = cycles / 170
```

Ornek:

```text
340000 cycle / 170 = 2000 us = 2 ms
```

### 7.4. Bu Islem Zamaninda Bitmezse Ne Olur?

- DMA yeni veri yazarken CPU eski veriyi islemeye devam eder.
- Dominant frekans gecikmeli veya eski bloktan hesaplanir.
- LCD/UART cikisi sistem gercegini takip edemez.
- Watchdog veya safety gorevleri gec calisabilir.
- `fftOverrunCount` veya `missedBlockCount` artmalidir.
- Ardisik ihlallerde sistem `DSP_DEGRADED` veya `SAFE_STATE_CANDIDATE` durumuna gecmelidir.

---

## 8. Donanim, Register ve Bellek Davranisi

### 8.1. ADC + DMA Bellek Akisi

DMA bellek yolu:

```text
ADC1->DR
  |
  | DMA peripheral read
  v
adcDmaBuffer[] in RAM
```

Kritik noktalar:

- DMA buffer global/static olmalidir.
- Stack uzerinde ADC DMA buffer veya buyuk FFT dizisi tanimlanmaz.
- DMA aktifken CPU yalnizca hazir olarak bildirilen yarinin kopyasini alir.
- CPU, DMA'nin aktif yazdigi yariyi islemez.
- `adcDmaBuffer` tipi ADC resolution ve DMA width ile uyumlu olmalidir.

### 8.2. FFT Buffer'lari

Onerilen buffer tanimlari:

```c
#define FFT_SIZE            1024U
#define ADC_DMA_LENGTH      (FFT_SIZE * 2U)
#define SAMPLE_RATE_HZ      8000.0f

static uint16_t adcDmaBuffer[ADC_DMA_LENGTH] __attribute__((aligned(4)));
static float32_t fftInput[FFT_SIZE] __attribute__((aligned(4)));
static float32_t fftWindow[FFT_SIZE] __attribute__((aligned(4)));
static float32_t fftOutput[FFT_SIZE] __attribute__((aligned(4)));
static float32_t fftMagnitude[FFT_SIZE / 2U] __attribute__((aligned(4)));

static arm_rfft_fast_instance_f32 fftInstance;
```

Bu iliski bilincli olarak sabittir:

```text
ADC_DMA_LENGTH = 2 * FFT_SIZE
```

Half-transfer olayi ilk `FFT_SIZE` ornek doldugunda, transfer-complete olayi ikinci `FFT_SIZE` ornek doldugunda gelmelidir. `FFT_SIZE` 512, 1024 veya 2048 gibi bir degere degistirilirse:

- `ADC_DMA_LENGTH` tanimi,
- CubeMX DMA "Number of Data" / transfer length ayari,
- half-buffer deadline hesabi,
- RAM kullanim tablosu,
- Python referans FFT boyutu

ayni anda guncellenmelidir. Aksi halde HT/TC kesmeleri yanlis blogu isaret eder ve FFT gercek veri blogu yerine eksik veya karisik veri uzerinde calisabilir.

Yaklasik RAM kullanimi:

```text
adcDmaBuffer: 2048 * 2 byte  = 4096 byte
fftInput:     1024 * 4 byte  = 4096 byte
fftWindow:    1024 * 4 byte  = 4096 byte
fftOutput:    1024 * 4 byte  = 4096 byte
fftMagnitude: 512  * 4 byte  = 2048 byte
Toplam yaklasik              = 18 KB
```

Bu boyut NUCLEO-G491RE icin makul olabilir, fakat proje icindeki diger buffer'lar ve stack de dikkate alinmalidir.

### 8.3. Floating-Point ve FPU Ayarlari

CMSIS-DSP `f32` fonksiyonlari FPU kullanir. Build ayarlarinda Cortex-M4F ve hard-float secimi kontrol edilmelidir.

Kontrol listesi:

```text
MCU: Cortex-M4
FPU: FPv4-SP-D16
Float ABI: hard
Compiler define: ARM_MATH_CM4
Include: CMSIS/DSP/Include veya Cube paketindeki arm_math.h yolu
Library/source: CMSIS-DSP kaynaklari veya prebuilt library projeye ekli
```

FPU veya CMSIS-DSP yanlis baglanirsa build hatasi, link hatasi veya cok yavas yazilim emulasyonu gorulebilir.

Kritik runtime kontrolu:

```c
static uint8_t FPU_IsEnabled(void)
{
    return ((SCB->CPACR & (0xFU << 20)) == (0xFU << 20)) ? 1U : 0U;
}
```

`FPU_IsEnabled()` 0 donuyorsa `arm_rfft_fast_f32()` gibi `f32` fonksiyonlari beklenenden cok yavas calisabilir veya sistem FPU instruction calistirdiginda fault davranisi gosterebilir. CubeMX genellikle startup/system dosyalarinda FPU enable kodunu uretir; yine de bu deneyde Live Expressions veya breakpoint ile `SCB->CPACR` kontrol edilmelidir.

---

## 9. NVIC ve Interrupt Akisi

DMA callback akisi:

```text
DMA Half Transfer / Transfer Complete
-> DMA IRQ pending
-> NVIC
-> HAL_DMA_IRQHandler()
-> HAL_ADC_ConvHalfCpltCallback() veya HAL_ADC_ConvCpltCallback()
-> flag set + short marker
-> ISR exit
-> main loop DSP task
```

Kural:

- ISR icinde FFT yapilmaz.
- ISR icinde LCD yazdirma veya UART print yapilmaz.
- ISR sadece flag, sayac ve kisa GPIO marker gunceller.
- FFT ana dongu veya scheduler gorevi icinde calisir.

Onerilen flag'ler:

```c
static volatile uint8_t adcHalfReady;
static volatile uint8_t adcFullReady;
static volatile uint8_t fftBusy;
static volatile uint32_t adcHalfCount;
static volatile uint32_t adcFullCount;
static volatile uint32_t missedBlockCount;
```

---

## 10. Deneyin Amaci

Deney sonunda ogrenci sunlari aciklayabilmelidir:

- ADC ham verisinin neden dogrudan frekans bilgisi vermedigini.
- FFT boyutu ve sample rate'in frekans cozunurlugunu nasil belirledigini.
- CMSIS-DSP `arm_rfft_fast_f32` fonksiyonunun temel kullanimini.
- Pencereleme yapilmazsa spectral leakage olusabilecegini.
- Nyquist siniri asilinca aliasing gorulecegini.
- FFT hesaplama WCET degerinin half-buffer deadline ile karsilastirilmasi gerektigini.
- DMA buffer ownership bozulursa DSP sonucunun guvenilmez hale gelecegini.

---

## 11. Basari Kriterleri

Deney basarili sayilmak icin su kanitlar uretilmelidir:

1. **Ham veri kaniti:** ADC DMA buffer Memory View'de veya UART/Python export ile anlamli sinyal verisi gosterilmelidir.
2. **PC referans kaniti:** En az bir sinyal icin PC/Python FFT sonucu ile STM32 dominant frekans sonucu ayni mertebede olmalidir.
3. **CMSIS-DSP kaniti:** `arm_rfft_fast_f32` ve magnitude hesaplamasi STM32 uzerinde calismalidir.
4. **Timing kaniti:** FFT pipeline DWT ile olculmeli, `maxFftCycles` raporlanmalidir.
5. **Deadline kaniti:** `maxFftTime < halfFillTime` oldugu tabloyla gosterilmelidir.
6. **GPIO marker kaniti:** PB13 FFT start ve PB14 FFT done marker'lari logic analyzer'da gorulmelidir.
7. **Dominant frekans kaniti:** LCD veya UART cikisinda beklenen frekans tolerans icinde gosterilmelidir.
8. **Aliasing kaniti:** Nyquist ustu sinyal verildiginde beklenen alias davranisi gozlemlenmeli ve raporlanmalidir.
9. **Windowing kaniti:** Pencereleme acik/kapali durumda leakage farki en az tablo veya ekran goruntusuyle aciklanmalidir.
10. **Overrun kaniti:** Yapay DSP gecikmesiyle `fftOverrunCount` veya `missedBlockCount` artmalidir.

---

## 12. Gerekli Donanimlar

1. **STM32 Gelistirme Karti:** NUCLEO-G491RE veya ADC + DMA + FPU destekli uyumlu STM32G4 karti.
2. **Analog Sinyal Kaynagi:** 3.3V sinirlari icinde sinyal jeneretoru. Yoksa potansiyometre ve test icin yazilimla uretilmis sentetik sinyal kullanilabilir.
3. **Logic Analyzer veya Osiloskop:** FFT start/done, DMA HT/TC ve heartbeat marker'larini olcmek icin.
4. **LCD veya Ekran Modulu:** Lesson plan hedefi icin dominant frekansi gostermek uzere. LCD yoksa gecici olarak UART telemetri kabul edilebilir, ancak raporda LCD eksigi belirtilmelidir.
5. **USB Kablosu:** Programlama, debug ve ST-LINK VCP icin.
6. **Baglanti Kablolari:** Analog giris, GND ortakligi ve analyzer baglantilari icin.

Giris sinyali 0-3.3V ADC araliginda kalmalidir. Sinyal jeneretoru kullaniliyorsa DC offset ayari yapilmalidir. Ornek:

```text
Sine wave: 1.0 Vpp
Offset:    1.65 V
Frequency: 500 Hz
```

---

## 13. Gerekli Yazilimlar

1. **STM32CubeIDE / CubeMX:** ADC, DMA, Timer, GPIO, LCD/UART ve build ayarlari icin.
2. **CMSIS-DSP:** STM32Cube paketindeki CMSIS-DSP kaynaklari veya prebuilt library.
3. **Logic Analyzer Yazilimi:** Marker pulse ve timing olcumleri icin.
4. **Seri Terminal:** Opsiyonel telemetri icin.
5. **Python veya Excel:** Yukleme 1'de PC referans FFT dogrulamasi icin.

Python referans icin kullanilabilecek kutuphaneler:

```text
numpy
matplotlib
```

---

## 14. Deney Akisi ve Build/Yukleme Sayisi

Bu laboratuvar resmi olarak 4 ayri build ve 4 ayri karta yukleme ile yapilacaktir.

| Yukleme | Firmware Adi | Ana Amac | Olcum Ciktisi |
| :---: | :--- | :--- | :--- |
| 1 | Raw Capture + PC FFT | ADC verisini topla, PC tarafinda FFT ile referans olustur | Ham veri, Python FFT, beklenen dominant frekans |
| 2 | CMSIS-DSP FFT | STM32 icinde RFFT ve magnitude hesapla | `dominantBin`, `dominantFrequencyHz`, `fftErrorHz` |
| 3 | Real-Time Pipeline | DMA HT/TC ile bir blok toplanirken oncekini isle | `maxFftCycles`, PB13/PB14 marker, deadline margin |
| 4 | Fault Injection | Aliasing, leakage ve DSP overrun davranisini kanitla | `aliasingSuspected`, `fftOverrunCount`, windowing karsilastirmasi |

Her yuklemenin sonucu ayri raporlanmalidir. Hata duzeltme icin ek build yapilabilir, fakat resmi olcumler bu dort asama uzerinden verilir.

---

## 15. CubeMX Konfigurasyonu

### 15.1. Clock

- SYSCLK: 170 MHz hedeflenir.
- FPU ve compiler ayarlari CMSIS-DSP `f32` performansi icin kontrol edilir.

### 15.2. ADC

- ADC channel: Kart uzerindeki uygun analog pin, ornegin PA0 / ADC1_IN1.
- Resolution: 12-bit.
- Data alignment: Right.
- External trigger: Timer TRGO.
- Continuous conversion: Disabled.
- DMA continuous requests: Enabled.

### 15.3. Timer

Timer sample rate'i belirler. Ornek hedef:

```text
sample_rate = 8000 Hz
```

Timer update event TRGO olarak secilir.

NUCLEO-G491RE / 170 MHz sistem icin ornek TIM2 hesabi:

```text
Timer clock = 170 MHz varsayimi
PSC = 170 - 1
ARR = 125 - 1

F_update = 170 MHz / (170 * 125)
         = 8000 Hz
```

CubeMX karsiligi:

```text
TIM2 Prescaler      = 169
TIM2 Counter Period = 124
TIM2 TRGO/Master    = Update Event
```

Register seviyesinde mantik:

```c
TIM2->PSC = 169U;
TIM2->ARR = 124U;
/* Master mode selection: TRGO = Update Event.
 * CubeMX/HAL tarafinda bu ayar "Master Output Trigger = Update Event" olarak yapilir.
 */
```

Farkli timer veya APB prescaler kullaniliyorsa timer clock yeniden hesaplanmalidir. `SAMPLE_RATE_HZ` sabiti, logic analyzer ile dogrulanan gercek timer update frekansiyla ayni olmalidir.

### 15.4. DMA

- Direction: Peripheral to memory.
- Mode: Circular.
- Peripheral increment: Disabled.
- Memory increment: Enabled.
- Peripheral data width: Half-word.
- Memory data width: Half-word.
- Half-transfer interrupt: Enabled.
- Transfer-complete interrupt: Enabled.

### 15.5. GPIO Marker Pinleri

| Sinyal | Pin | Anlam |
| :--- | :---: | :--- |
| FFT_START | PB13 | FFT pipeline baslangici |
| FFT_DONE | PB14 | FFT pipeline bitisi |
| HEARTBEAT | PA5 | Sistem yanit verebilirligi |
| DMA_HT | PB10 | Half-transfer callback marker |
| DMA_TC | PB11 | Transfer-complete callback marker |
| FAULT | PB12 | DSP overrun veya aliasing/signal invalid marker |

Pinler kart uzerindeki mevcut alternatif fonksiyonlar ve onceki proje kullanimlarina gore uyarlanabilir. SPI/I2C/UART pinleriyle cakisma varsa baska bos GPIO secilmelidir.

NUCLEO-G491RE pratik notu: PA5 kart uzerindeki LD2 LED icin kullanisli bir heartbeat pinidir; fakat Week7'deki SPI1 senaryosuyla birlestirme yapilirsa PA5 ayni zamanda SPI1_SCK olarak kullanilabilir. Bu durumda heartbeat icin PA5 yerine bosta olan PB13/PB14 disinda ayri bir GPIO secin ve marker pinlerini tabloya yeniden yazin.

---

## 16. CMSIS-DSP Entegrasyonu

### 16.1. Include ve Define Kontrolu

Kodda:

```c
#include "arm_math.h"
```

Build ayarlarinda:

```text
ARM_MATH_CM4
```

tanimi bulunmalidir. Kullanilan CubeIDE/CubeG4 surumune gore CMSIS-DSP kaynaklari projeye farkli sekillerde eklenebilir.

Kontrol edilecekler:

- `arm_math.h` bulunuyor mu?
- `arm_rfft_fast_f32` link ediliyor mu?
- `arm_cmplx_mag_f32` link ediliyor mu?
- FPU hard-float ayarlari dogru mu?

### 16.2. Sik Link Hatalari

| Belirti | Muhtemel Sebep | Duzeltme |
| :--- | :--- | :--- |
| `undefined reference to arm_rfft_fast_f32` | CMSIS-DSP source/library link edilmedi | DSP kaynaklarini veya kutuphaneyi projeye ekle |
| `arm_math.h not found` | Include path eksik | CMSIS/DSP/Include path ekle |
| Cok yavas FFT | FPU/float ABI yanlis | FPv4-SP-D16 ve hard-float ayarlarini kontrol et |
| Build cok buyudu | Gereksiz tum DSP kaynaklari eklendi | Sadece gerekli CMSIS-DSP modullerini ekle veya prebuilt library kullan |

### 16.3. FPU ve CMSIS-DSP Self-Check

DSP fonksiyonlarini test etmeden once sistemin floating-point ve DWT altyapisi dogrulanmalidir. Bu kontrol yapilmadan alinan timing sonucu guvenilir kabul edilmez.

Minimum self-check:

```c
static volatile uint8_t fpuReady;
static volatile uint8_t dwtReady;
static volatile uint8_t cmsisDspReady;

static void Runtime_Self_Check(void)
{
    arm_status status;

    fpuReady = FPU_IsEnabled();

    DWT_Init();
    dwtReady = DWT_IsEnabled();

    status = arm_rfft_fast_init_f32(&fftInstance, FFT_SIZE);
    cmsisDspReady = (status == ARM_MATH_SUCCESS) ? 1U : 0U;

    if ((fpuReady == 0U) || (dwtReady == 0U) || (cmsisDspReady == 0U))
    {
        signalInvalid = 1U;
        FAULT_ON();
    }
}
```

Bu fonksiyon `main()` icinde ADC DMA baslatilmadan once cagrilmalidir. `cmsisDspReady == 0` ise FFT pipeline baslatilmaz; aksi halde hatali init sonrasi anlamsiz frekans ve timing degerleri rapora girebilir.

---

## 17. Kod Iskeleti

### 17.1. Ortak Tanimlar

`USER CODE BEGIN Includes`:

```c
#include "arm_math.h"
#include <math.h>
#include <stdint.h>
```

`USER CODE BEGIN PV`:

```c
#define FFT_SIZE              1024U
#define ADC_DMA_LENGTH        (FFT_SIZE * 2U)
#define SAMPLE_RATE_HZ        8000.0f
#define ADC_MID_SCALE         2048.0f
#define ADC_FULL_SCALE        4096.0f
#define DOMINANT_MIN_BIN      1U
#define FFT_OVERRUN_LIMIT     3U

static uint16_t adcDmaBuffer[ADC_DMA_LENGTH] __attribute__((aligned(4)));

static float32_t fftInput[FFT_SIZE] __attribute__((aligned(4)));
static float32_t fftWindow[FFT_SIZE] __attribute__((aligned(4)));
static float32_t fftOutput[FFT_SIZE] __attribute__((aligned(4)));
static float32_t fftMagnitude[FFT_SIZE / 2U] __attribute__((aligned(4)));

static arm_rfft_fast_instance_f32 fftInstance;

static volatile uint8_t adcHalfReady;
static volatile uint8_t adcFullReady;
static volatile uint8_t fftBusy;

static volatile uint32_t adcHalfCount;
static volatile uint32_t adcFullCount;
static volatile uint32_t missedBlockCount;
static volatile uint32_t fftOverrunCount;

static volatile uint32_t lastFftCycles;
static volatile uint32_t maxFftCycles;

static volatile uint32_t dominantBin;
static volatile float32_t dominantFrequencyHz;
static volatile float32_t dominantMagnitude;
static volatile uint8_t aliasingSuspected;
static volatile uint8_t signalInvalid;
```

### 17.2. GPIO Marker Makrolari

```c
#define FFT_START_HIGH()  HAL_GPIO_WritePin(GPIOB, GPIO_PIN_13, GPIO_PIN_SET)
#define FFT_START_LOW()   HAL_GPIO_WritePin(GPIOB, GPIO_PIN_13, GPIO_PIN_RESET)
#define FFT_DONE_PULSE()  do { \
                              HAL_GPIO_WritePin(GPIOB, GPIO_PIN_14, GPIO_PIN_SET); \
                              HAL_GPIO_WritePin(GPIOB, GPIO_PIN_14, GPIO_PIN_RESET); \
                          } while (0)
#define FAULT_ON()        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_SET)
```

Marker pinleri proje pinout'una gore uyarlanmalidir.

### 17.3. DWT Init

```c
static void DWT_Init(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
    DWT->CYCCNT = 0U;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
}

static uint8_t DWT_IsEnabled(void)
{
    return ((DWT->CTRL & DWT_CTRL_CYCCNTENA_Msk) != 0U) ? 1U : 0U;
}
```

STM32CubeIDE SFRs/Register View penceresinde DWT her zaman listelenmeyebilir. Bu durumda Live Expressions'a manuel adres ekleyin:

```text
*((uint32_t *)0xE0001000)   // DWT->CTRL, CYCCNTENA biti burada kontrol edilir
*((uint32_t *)0xE0001004)   // DWT->CYCCNT, cycle counter degeri
```

`0xE0001000` icinde `CYCCNTENA` biti set degilse `0xE0001004` artmaz ve tum timing tablolari gecersiz olur.

### 17.4. Hann Window Hazirlama

```c
static void Prepare_Hann_Window(void)
{
    for (uint32_t n = 0; n < FFT_SIZE; n++)
    {
        fftWindow[n] = 0.5f * (1.0f - arm_cos_f32((2.0f * PI * (float32_t)n) /
                                                  ((float32_t)FFT_SIZE - 1.0f)));
    }
}
```

Eger `PI` tanimli degilse:

```c
#define PI 3.14159265358979323846f
```

### 17.5. ADC Blok Hazirlama

```c
static void Prepare_Fft_Input_From_Adc(const uint16_t *src)
{
    float32_t mean = 0.0f;

    for (uint32_t i = 0; i < FFT_SIZE; i++)
    {
        mean += (float32_t)src[i];
    }

    mean = mean / (float32_t)FFT_SIZE;

    for (uint32_t i = 0; i < FFT_SIZE; i++)
    {
        float32_t centered = ((float32_t)src[i] - mean) / ADC_MID_SCALE;
        fftInput[i] = centered * fftWindow[i];
    }
}
```

DC offset kaldirilmazsa 0. bin cok buyuk olabilir ve dominant frekans aramasini yaniltabilir.

Opsiyonel CMSIS-DSP alternatifi: ADC verisi once `float32_t` bir ara buffer'a cevriliyorsa mean hesabi icin `arm_mean_f32()` kullanilabilir. Bu deneyde verilen manuel mean dongusu bilincli olarak ADC `uint16_t` kaynaktan dogrudan calisir ve ek ara buffer gerektirmez; hata degil, sade baslangic yoludur.

### 17.6. Dominant Bin Arama

```c
static void Find_Dominant_Frequency(void)
{
    float32_t maxValue = 0.0f;
    uint32_t maxIndex = DOMINANT_MIN_BIN;

    for (uint32_t i = DOMINANT_MIN_BIN; i < (FFT_SIZE / 2U); i++)
    {
        if (fftMagnitude[i] > maxValue)
        {
            maxValue = fftMagnitude[i];
            maxIndex = i;
        }
    }

    dominantBin = maxIndex;
    dominantMagnitude = maxValue;
    dominantFrequencyHz = ((float32_t)maxIndex * SAMPLE_RATE_HZ) / (float32_t)FFT_SIZE;
}
```

DC bin genellikle atlanir. Cok dusuk frekanslar ozel olarak incelenecekse `DOMINANT_MIN_BIN` ayri raporlanmalidir.

### 17.7. FFT Pipeline Fonksiyonu

```c
static void Process_Fft_Block(const uint16_t *src)
{
    uint32_t start;

    if (fftBusy != 0U)
    {
        fftOverrunCount++;
        return;
    }

    fftBusy = 1U;

    FFT_START_HIGH();
    start = DWT->CYCCNT;

    Prepare_Fft_Input_From_Adc(src);
    arm_rfft_fast_f32(&fftInstance, fftInput, fftOutput, 0);
    arm_cmplx_mag_f32(fftOutput, fftMagnitude, FFT_SIZE / 2U);
    Find_Dominant_Frequency();

    lastFftCycles = (uint32_t)(DWT->CYCCNT - start);

    if (lastFftCycles > maxFftCycles)
    {
        maxFftCycles = lastFftCycles;
    }

    FFT_START_LOW();
    FFT_DONE_PULSE();

    fftBusy = 0U;
}
```

Not: CMSIS-DSP RFFT output layout fonksiyon surumune gore ayrintili yorum gerektirebilir. Bu deneyde baslangic icin `arm_cmplx_mag_f32` ile pozitif frekans magnitude dizisi hedeflenir; kullanilan CMSIS-DSP surumunde output layout dokumani kontrol edilmelidir.

### 17.8. DMA Callback'leri

```c
void HAL_ADC_ConvHalfCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance != ADC1)
    {
        return;
    }

    adcHalfCount++;
    HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_10);

    if (adcHalfReady != 0U)
    {
        missedBlockCount++;
    }

    adcHalfReady = 1U;
}

void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance != ADC1)
    {
        return;
    }

    adcFullCount++;
    HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_11);

    if (adcFullReady != 0U)
    {
        missedBlockCount++;
    }

    adcFullReady = 1U;
}
```

### 17.9. Atomik Flag Alma

```c
static uint8_t Take_Flag(volatile uint8_t *flag)
{
    uint32_t primask = __get_PRIMASK();
    uint8_t value;

    __disable_irq();
    value = *flag;
    *flag = 0U;
    __set_PRIMASK(primask);

    return value;
}
```

### 17.10. Main Loop

```c
while (1)
{
    if (Take_Flag(&adcHalfReady) != 0U)
    {
        Process_Fft_Block(&adcDmaBuffer[0]);
    }

    if (Take_Flag(&adcFullReady) != 0U)
    {
        Process_Fft_Block(&adcDmaBuffer[FFT_SIZE]);
    }

    if ((fftOverrunCount >= FFT_OVERRUN_LIMIT) || (missedBlockCount > 0U))
    {
        signalInvalid = 1U;
        FAULT_ON();
    }

    /* LCD veya UART cikisi burada dusuk hizli periyodik gorev olarak yapilir. */
}
```

LCD veya UART cikisi her FFT blogunda bloklayici sekilde yapilmamalidir. Gosterim islemi DSP pipeline'in deadline'ini bozmamalidir.

### 17.11. ADC Kalibrasyon ve Baslatma Sirasi

ADC + DMA + Timer hattinda baslatma sirasi deterministik olmalidir. Onerilen sira:

```text
1. Runtime self-check: FPU, DWT, CMSIS-DSP init
2. DMA buffer temizleme
3. ADC kalibrasyonu
4. ADC DMA start
5. Timer start
```

Ornek kod:

```c
static void Start_Adc_Dma_Pipeline(void)
{
    memset(adcDmaBuffer, 0, sizeof(adcDmaBuffer));

    Runtime_Self_Check();

    if (signalInvalid != 0U)
    {
        return;
    }

    if (HAL_ADCEx_Calibration_Start(&hadc1, ADC_CALIB_OFFSET, ADC_SINGLE_ENDED) != HAL_OK)
    {
        signalInvalid = 1U;
        FAULT_ON();
        return;
    }

    if (HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adcDmaBuffer, ADC_DMA_LENGTH) != HAL_OK)
    {
        signalInvalid = 1U;
        FAULT_ON();
        return;
    }

    if (HAL_TIM_Base_Start(&htim2) != HAL_OK)
    {
        signalInvalid = 1U;
        FAULT_ON();
        return;
    }
}
```

Kalibrasyon ADC DMA baslatilmadan once yapilmalidir. Timer en son baslatilir; boylece TRGO gelmeye basladiginda ADC ve DMA veri kabul etmeye hazirdir.

Not: ADC kalibrasyonu frekans bulma deneyinin ana hedefi degildir, fakat offset ve kararli ham veri icin iyi pratiktir. Kart, Cube/HAL surumu veya ADC konfigürasyonuna gore kalibrasyon parametreleri farkli olabilir; generated HAL dokumanindaki imza kontrol edilmelidir.

### 17.12. ADC/DMA Error Callback

DSP pipeline yalnizca FFT suresiyle bozulmaz; ADC veya DMA hata verdiginde de uretilen frekans gecersiz sayilmalidir.

```c
static volatile uint32_t adcErrorCount;
static volatile uint32_t adcOverrunCount;

void HAL_ADC_ErrorCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance != ADC1)
    {
        return;
    }

    adcErrorCount++;
    signalInvalid = 1U;

    if ((HAL_ADC_GetError(hadc) & HAL_ADC_ERROR_OVR) != 0U)
    {
        adcOverrunCount++;
    }

    FAULT_ON();
}
```

Bu callback icinde FFT, UART print veya LCD guncelleme yapilmaz. Hata sayaclari ve `signalInvalid` ana dongude yorumlanir.

### 17.13. Watchdog Siniri

Week9'da watchdog tam uygulama hedefi degildir. Bu hafta DSP pipeline'in zamaninda bitip bitmedigi, hata sayaclari ve `signalInvalid` ile gorunur hale getirilir. Watchdog besleme, reset nedeni loglama ve safe-state recovery mimarisi Week10'un ana konusudur.

Bu nedenle Week9 tesliminde beklenen watchdog degil, su kanittir:

```text
missedBlockCount == 0
fftOverrunCount == 0
adcErrorCount == 0
signalInvalid == 0
```

Fault injection sirasinda bu sayaçlar artarsa sistemin frekans sonucunu gecersiz isaretledigi gosterilmelidir.

---

## 18. Adim Adim Uygulama

### 18.1. Yukleme 1 - Raw Capture + PC FFT

Amaç, STM32 tarafindaki ADC verisinin dogru oldugunu once dis referansla gormektir.

Adimlar:

1. Timer TRGO + ADC DMA circular hattini kurun.
2. `adcDmaBuffer[]` doldugunda bir blogu UART ile PC'ye veya debugger uzerinden export edin.
3. Python/Excel tarafinda ayni veri ile FFT alin.
4. Giriş sinyali frekansi ile PC FFT dominant frekansini karsilastirin.
5. `Fs`, `N`, `delta_f` degerlerini rapora yazin.

UART uzerinden veri export ediliyorsa NUCLEO-G491RE uzerinde ST-LINK VCP hattinin kart lehim kopruleriyle bagli oldugu varsayimi kontrol edilmelidir. USART2 PA2/PA3 uzerinden terminale veri gelmiyorsa SB17/SB18 ve SB22/SB23 fabrika konfigürasyonu, kart kullanici kilavuzu ve sema uzerinden dogrulanmalidir.

Python referans mantigi:

```python
import numpy as np

fs = 8000.0
x = np.array(samples, dtype=np.float32)
x = x - np.mean(x)
w = np.hanning(len(x))
X = np.fft.rfft(x * w)
mag = np.abs(X)
bin_index = np.argmax(mag[1:]) + 1
freq = bin_index * fs / len(x)
print(bin_index, freq)
```

Beklenen:

- 500 Hz giriste dominant frekans yaklasik 500 Hz civarinda olmalidir.
- Hata en azindan `delta_f` mertebesinde yorumlanmalidir.

### 18.2. Yukleme 2 - CMSIS-DSP FFT

Amaç, FFT'yi STM32 uzerinde calistirmaktir.

Adimlar:

1. CMSIS-DSP include/library ayarlarini yapin.
2. `arm_rfft_fast_init_f32(&fftInstance, FFT_SIZE)` cagrisi basarili mi kontrol edin.
3. Once ADC yerine sentetik bir test sinyaliyle FFT deneyin.
4. Daha sonra ADC blogunu `fftInput[]` dizisine cevirin.
5. `dominantBin` ve `dominantFrequencyHz` degerlerini Live Expressions'ta izleyin.
6. LCD veya UART ile dominant frekansi gosterin.

Sentetik test sinyali, analog donanim sorunlarini DSP kurulumundan ayirmak icin kullanilir:

```c
static void Prepare_Synthetic_Sine(float32_t frequencyHz)
{
    for (uint32_t n = 0; n < FFT_SIZE; n++)
    {
        float32_t t = (float32_t)n / SAMPLE_RATE_HZ;
        fftInput[n] = arm_sin_f32(2.0f * PI * frequencyHz * t) * fftWindow[n];
    }
}
```

Bu testte beklenen dominant bin:

```text
expected_bin = frequencyHz * FFT_SIZE / SAMPLE_RATE_HZ
```

### 18.3. Yukleme 3 - Real-Time DMA Pipeline

Amaç, bir yandan ADC veri toplarken diger yandan onceki blogun FFT'sini hesaplamaktir.

Adimlar:

1. `Start_Adc_Dma_Pipeline()` ile self-check, ADC kalibrasyonu, ADC DMA start ve Timer start sirasini uygulayin.
2. DMA HT/TC callback'leri sadece flag set etsin.
3. Ana dongude `Process_Fft_Block()` cagrilsin.
4. PB13/PB14 marker pinleriyle FFT suresi olculsun.
5. DWT ile `lastFftCycles` ve `maxFftCycles` hesaplanin.
6. `halfFillTime` ile FFT WCET karsilastirilsin.
7. Heartbeat veya scheduler marker ile sistemin FFT sirasinda tamamen kilitlenmedigi gosterilsin.

Beklenen:

```text
maxFftCycles / 170 < half_fill_time_us
missedBlockCount == 0
fftOverrunCount == 0
adcErrorCount == 0
```

### 18.4. Yukleme 4 - Fault Injection

Amaç, DSP hattinin sinir davranisini gormektir.

Fault testleri:

1. **Aliasing:** Nyquist ustu sinyal verin.
2. **Windowing off:** Hann penceresini devre disi birakin ve leakage farkini gozlemleyin.
3. **DSP overrun:** `Process_Fft_Block()` icine kontrollu gecikme ekleyin.
4. **DC offset:** DC kaldirma adimini gecici olarak kapatin ve dominant bin aramasinin nasil bozuldugunu gozlemleyin.

Overrun fault injection ornegi:

```c
static void Inject_Fft_Delay(uint32_t delayCycles)
{
    uint32_t start = DWT->CYCCNT;

    while (((uint32_t)(DWT->CYCCNT - start)) < delayCycles)
    {
        __NOP();
    }
}
```

Bu gecikme yalnizca fault firmware'inde veya kontrollu test flag'i ile aktif edilmelidir.

---

## 19. Debug Bolumu

### 19.1. Breakpoint

Breakpoint noktalar:

- `arm_rfft_fast_init_f32()` sonrasi.
- `HAL_ADC_ConvHalfCpltCallback()`.
- `HAL_ADC_ConvCpltCallback()`.
- `Process_Fft_Block()`.
- `Find_Dominant_Frequency()`.
- `FAULT_ON()` veya signal invalid karar noktasi.

### 19.2. Register View

Izlenecek alanlar:

```text
ADC status/error registers
DMA channel CNDTR
DMA interrupt flags
TIM counter/update event
GPIO ODR for marker pins
DWT->CYCCNT
```

### 19.3. Memory View

Izlenecek buffer'lar:

- `adcDmaBuffer`
- `fftInput`
- `fftWindow`
- `fftOutput`
- `fftMagnitude`

Beklenen:

- `adcDmaBuffer` DMA ile degisir.
- `fftInput` DC offseti kaldirilmis ve pencere uygulanmis degerleri icerir.
- `fftMagnitude` dizisinde dominant frekans yakininda belirgin tepe gorulur.

### 19.4. Live Expressions

```text
*((uint32_t *)0xE0001000)
*((uint32_t *)0xE0001004)
SCB->CPACR
adcHalfReady
adcFullReady
adcHalfCount
adcFullCount
adcErrorCount
adcOverrunCount
fftBusy
lastFftCycles
maxFftCycles
dominantBin
dominantFrequencyHz
dominantMagnitude
missedBlockCount
fftOverrunCount
aliasingSuspected
signalInvalid
```

Yorum:

- `0xE0001000` icinde cycle counter enable biti set olmalidir.
- `0xE0001004` debug calisirken artmalidir.
- `SCB->CPACR` FPU erisim bitlerinin aktif oldugunu gostermelidir.
- `adcHalfCount` ve `adcFullCount` duzenli artmalidir.
- `adcErrorCount` ve `adcOverrunCount` normal calismada 0 kalmalidir.
- `dominantFrequencyHz` giris frekansi degistiginde takip etmelidir.
- Normal calismada `missedBlockCount` ve `fftOverrunCount` 0 kalmalidir.
- `maxFftCycles / 170` degeri mikro-saniye cinsinden FFT WCET'tir.

### 19.5. Call Stack

DMA callback breakpoint'inde beklenen akis:

```text
DMA IRQ Handler
-> HAL_DMA_IRQHandler
-> ADC DMA callback path
-> HAL_ADC_ConvHalfCpltCallback / HAL_ADC_ConvCpltCallback
```

FFT fonksiyonu callback icinden degil, main loop veya scheduler gorevinden cagrilmalidir.

---

## 20. Performans ve Kaynak Kullanimi

### 20.1. FFT Timing Tablosu

Rapor formulleri:

```text
fft_time_us = maxFftCycles / 170
half_fill_time_us = (FFT_SIZE / SAMPLE_RATE_HZ) * 1000000
deadline_margin_us = half_fill_time_us - fft_time_us
```

Ornek:

```text
FFT_SIZE = 1024
Fs = 8000 Hz
half_fill_time = 128000 us
maxFftCycles = 340000
fft_time = 2000 us
deadline_margin = 126000 us
```

### 20.2. Frekans Hata Hesabi

```text
frequency_error_hz = measured_frequency - expected_frequency
abs_error_hz = abs(frequency_error_hz)
```

Bin cozunurlugu siniri:

```text
delta_f = Fs / FFT_SIZE
```

Eger beklenen frekans tam bin merkezine denk gelmiyorsa, dominant bin sonucu `delta_f` mertebesinde fark gosterebilir. Bu hata her zaman bug degildir.

### 20.3. CPU Load Yaklasimi

Bir FFT blogu her `FFT_SIZE / Fs` saniyede bir islenir:

```text
fft_event_rate = Fs / FFT_SIZE
cpu_load_approx = fft_time_s * fft_event_rate * 100
```

Ornek:

```text
fft_time = 2 ms
fft_event_rate = 8000 / 1024 = 7.8125 Hz
cpu_load = 0.002 * 7.8125 * 100 = 1.56 %
```

Ortalama CPU yukunun dusuk olmasi tek basina yeterli degildir. Tek bir FFT blogunun deadline'i asmasi real-time pipeline'i bozabilir.

### 20.4. RAM Kullanimi

Raporlanacak:

| Buffer | Eleman | Tip | Boyut |
| :--- | ---: | :--- | ---: |
| `adcDmaBuffer` | 2048 | `uint16_t` | 4096 byte |
| `fftInput` | 1024 | `float32_t` | 4096 byte |
| `fftWindow` | 1024 | `float32_t` | 4096 byte |
| `fftOutput` | 1024 | `float32_t` | 4096 byte |
| `fftMagnitude` | 512 | `float32_t` | 2048 byte |

Build output veya `.map` dosyasinda RAM kullanimina bakilmalidir.

### 20.5. DMA Length ve FFT Size Tutarlilik Kontrolu

Rapor, FFT boyutu ile DMA transfer uzunlugunun uyumunu acikca gostermelidir:

```text
FFT_SIZE            = raporlanan deger
ADC_DMA_LENGTH      = 2 * FFT_SIZE
CubeMX DMA length   = ADC_DMA_LENGTH ile ayni
HT event sample     = FFT_SIZE ornek sonrasi
TC event sample     = 2 * FFT_SIZE ornek sonrasi
```

Debug sirasinda DMA `CNDTR` degeri circular mode'da azalip yeniden yuklenmelidir. HT/TC callback sayaclari beklenen blok periyodunda artmiyorsa FFT hesaplamasindan once DMA length ayari dogrulanmalidir.

---

## 21. Beklenen Ciktilar

Normal calismada:

- `adcHalfCount` ve `adcFullCount` duzenli artar.
- PB10/PB11 DMA marker'lari periyodik gorulur.
- PB13 FFT start marker'i her hazir blokta aktif olur.
- PB14 FFT done marker'i PB13'ten kisa sure sonra gorulur.
- `dominantFrequencyHz` giris frekansina yakin deger verir.
- `maxFftCycles` bir sure sonra stabil en kotu degere oturur.
- `missedBlockCount == 0`.
- `fftOverrunCount == 0`.

500 Hz sinyal ve 8000 Hz sample rate, 1024 FFT icin:

```text
delta_f = 7.8125 Hz
expected_bin = 500 / 7.8125 = 64
dominantBin yaklasik = 64
dominantFrequencyHz yaklasik = 500 Hz
```

---

## 22. Fault Senaryolari

### 22.1. Fault 1 - Aliasing

Senaryo:

```text
Fs = 8000 Hz
Nyquist = 4000 Hz
Input = 5000 Hz
```

Beklenen:

- FFT 5000 Hz'i dogrudan gosteremez.
- Yaklasik 3000 Hz civarinda alias gorulebilir.
- `aliasingSuspected` manuel veya kural tabanli isaretlenebilir.
- Rapor, bunun yazilim hatasi degil ornekleme siniri oldugunu aciklamalidir.

Not: Gercek sistemde ADC oncesi analog anti-aliasing filtre gerekir. Yazilim aliasing'i sonradan kesin olarak duzeltemez.

### 22.2. Fault 2 - Windowing Kapali

Senaryo:

- Giriş frekansini FFT bin merkezine tam denk gelmeyecek bir deger secin.
- Hann window kapali ve acik sonuc magnitude dagilimini karsilastirin.

Beklenen:

- Window kapaliyken enerji komsu binlere daha cok yayilir.
- Window acikken dominant tepe daha yorumlanabilir hale gelir.

### 22.3. Fault 3 - FFT Deadline Ihlali

Senaryo:

- FFT pipeline icine kontrollu gecikme ekleyin.
- Gecikmeyi half-fill time'a yaklastirin veya astirin.

Beklenen:

- PB13/PB14 arasi pulse genisligi buyur.
- `lastFftCycles` ve `maxFftCycles` artar.
- `missedBlockCount` veya `fftOverrunCount` artar.
- Sistem `signalInvalid = 1` durumuna gecebilir.

### 22.4. Fault 4 - DC Offset Kaldirmama

Senaryo:

- `mean` cikarimini gecici olarak kapatin.

Beklenen:

- DC bin cok buyur.
- Dominant frekans aramasi DC bin'i dahil ederse 0 Hz secebilir.
- DC bin'in neden atlandigi ve mean removal'in neden gerekli oldugu gorulur.

### 22.5. Fault 5 - Yanlis Sample Rate Varsayimi

Senaryo:

- Timer gercekte 8 kHz calisirken kodda `SAMPLE_RATE_HZ` degerini 10 kHz varsayin.

Beklenen:

- Dominant bin dogru olabilir, fakat Hz hesabi yanlis cikar.
- Bu, clock/timer dogrulamasinin DSP sonucuna dogrudan etkisini gosterir.

---

## 23. Muhtemel Hatalar, Teshis ve Duzeltme

| Hata | Belirti | Muhtemel Sebep | Teshis | Duzeltme |
| :--- | :--- | :--- | :--- | :--- |
| CMSIS-DSP link hatasi | Build `undefined reference` verir | DSP kaynaklari eklenmedi | Build console | CMSIS-DSP source/library ekle |
| `arm_math.h` bulunamiyor | Include hatasi | Include path eksik | Project properties | CMSIS/DSP/Include path ekle |
| FFT sonucu hep 0 | Input buffer dolmuyor veya ADC yok | DMA/ADC baslamadi | Memory View, DMA CNDTR | ADC DMA ve Timer start sirasini kontrol et |
| DWT cycle hep 0 | Timing degeri degismiyor | CYCCNTENA set degil veya DWT gorunmuyor | Live Expressions `0xE0001000`, `0xE0001004` | `DWT_Init()` cagir, enable bitini dogrula |
| FPU kaynakli fault veya cok yavas FFT | `f32` DSP fonksiyonlari sorunlu | FPU/CPACR veya float ABI yanlis | `SCB->CPACR`, build flags | hard-float ve FPU enable kontrolu |
| ADC DMA baslar baslamaz hata | ADC hazir degil veya kalibrasyon/trigger sirasi yanlis | Timer ADC'den once basladi, kalibrasyon eksik | `adcErrorCount`, ADC error flags | ADC kalibrasyon -> ADC DMA start -> Timer start sirasini uygula |
| ADC overrun | `adcOverrunCount` artiyor | DMA yetisemiyor veya ADC akisinda hata | `HAL_ADC_GetError`, DMA CNDTR | DMA ayarlarini, sample rate'i ve callback surelerini kontrol et |
| Dominant 0 Hz | DC offset kaldirilmadi veya DC bin dahil | Mean removal yok | `fftMagnitude[0]` cok buyuk | DC bin'i atla, mean cikar |
| Frekans yanlis olcekli | Sample rate sabiti yanlis | Timer gercek Fs farkli | Logic analyzer timer marker | `SAMPLE_RATE_HZ` ve timer ayarini esitle |
| Tepe yayiliyor | Spectral leakage | Pencereleme yok veya frekans bin merkezinde degil | Magnitude tablo | Hann window uygula |
| Aliasing | Beklenmeyen dusuk frekans | Giriş Nyquist ustu | Fs ve giris frekansi | Anti-aliasing filtre veya daha yuksek Fs |
| HT/TC beklenen yerde gelmiyor | FFT blogu karisik veya eksik | CubeMX DMA length, `ADC_DMA_LENGTH` ile uyumsuz | DMA CNDTR, HT/TC sayaclari | `ADC_DMA_LENGTH = 2 * FFT_SIZE` ve CubeMX transfer length ayarini esitle |
| UART telemetri yok | Terminal bos | USART2 VCP kopruleri veya pin secimi | Kart semasi, SB17/SB18/SB22/SB23 | ST-LINK VCP koprulerini ve alternate function ayarini kontrol et |
| `missedBlockCount` artiyor | CPU yetisemiyor | FFT uzun veya LCD/UART blokluyor | PB13/PB14 pulse | Ciktiyi azalt, FFT_SIZE/Fs ayarla |
| HardFault | Buyuk buffer stack'te | Lokal buyuk dizi | Call Stack, map | Buffer'lari static/global yap |
| Cok yavas FFT | FPU ayarlari yanlis | soft-float veya optimizasyon kapali | Build flags | hard-float, optimize build |
| LCD guncelleme sistemi bozuyor | FFT deadline bozulur | Bloklayici LCD yazma | Marker ve cycle | LCD'yi yavas periyodik gorev yap |

---

## 24. Duzeltme Yontemleri

1. **Once sentetik sinyal ile DSP'yi dogrula:** Analog donanim ve DSP sorunlarini ayir.
2. **Sample rate'i fiziksel olarak olc:** Timer marker veya MCO/logic analyzer ile gercek Fs'i dogrula.
3. **DC bin'i kontrol et:** Dominant frekans aramasinda 0. bin'i bilerek atla veya ayri raporla.
4. **Windowing'i standart hale getir:** Hann window katsayilarini init'te bir kez hesapla.
5. **FFT'yi ISR icinde calistirma:** Callback sadece flag set etsin.
6. **Ciktiyi pipeline'dan ayir:** LCD/UART yavas ise DSP deadline'ini bozmasin.
7. **DWT self-check yap:** Cycle sayaci artmiyorsa timing raporu gecersizdir.
8. **Buffer boyutlarini map dosyasiyla kontrol et:** Stack ve RAM tasmasini erken yakala.

---

## 25. Dogrulama ve Kanitlama

| Iddia | Kanit Araci |
| :--- | :--- |
| ADC veri topluyor | Memory View `adcDmaBuffer`, DMA HT/TC sayaclari |
| Sample rate dogru | Timer marker logic analyzer olcumu |
| CMSIS-DSP FFT calisiyor | `dominantBin`, `dominantFrequencyHz`, sentetik sinyal testi |
| PC referansla uyum var | Python FFT sonucu ile STM32 sonucu karsilastirma |
| FFT real-time yetisiyor | `maxFftCycles / 170 < halfFillTime_us` |
| GPIO timing kaniti var | PB13/PB14 FFT start/done pulse |
| Windowing etkisi goruldu | Magnitude tablo veya ekran goruntusu |
| Aliasing anlasildi | Nyquist ustu test sonucu |
| Overrun gorunur | `fftOverrunCount` veya `missedBlockCount` artisi |
| Cikti guvenilir | `signalInvalid == 0` normal calismada |

---

## 26. Olcum Tablolari

### 26.1. FFT Parametre Tablosu

| Parametre | Deger |
| :--- | ---: |
| SYSCLK | |
| Sample rate `Fs` | |
| FFT size `N` | |
| `delta_f = Fs/N` | |
| Nyquist `Fs/2` | |
| DMA buffer length | |
| Half-fill time | |

### 26.2. Frekans Dogrulama Tablosu

| Giriş Frekansi | Beklenen Bin | Olculen Bin | Olculen Hz | Hata Hz | Durum |
| :--- | ---: | ---: | ---: | ---: | :---: |
| 100 Hz | | | | | |
| 500 Hz | | | | | |
| 1000 Hz | | | | | |
| 3000 Hz | | | | | |

### 26.3. Timing Tablosu

| Test | `maxFftCycles` | FFT Sure us | Half-fill us | Margin us | Durum |
| :--- | ---: | ---: | ---: | ---: | :---: |
| Sentetik FFT | | | | | |
| ADC FFT normal | | | | | |
| LCD aktif | | | | | |
| Fault delay | | | | | |

### 26.4. Windowing Karsilastirma

| Test Frekansi | Window | Dominant Bin | Komşu Bin Yayilimi | Yorum |
| :--- | :--- | ---: | :--- | :--- |
| | Kapali | | | |
| | Hann | | | |

### 26.5. Aliasing Tablosu

| Fs | Nyquist | Giriş | Beklenen Alias | Olculen | Yorum |
| :--- | ---: | ---: | ---: | ---: | :--- |
| 8000 Hz | 4000 Hz | 5000 Hz | 3000 Hz civari | | |
| 8000 Hz | 4000 Hz | 4500 Hz | 3500 Hz civari | | |

### 26.6. Hata Sayaçları

| Sayaç | Normal | Fault Injection | Yorum |
| :--- | ---: | ---: | :--- |
| `missedBlockCount` | 0 | | |
| `fftOverrunCount` | 0 | | |
| `aliasingSuspected` | 0 | | |
| `signalInvalid` | 0 | | |
| `adcHalfCount` | Artar | Artar | |
| `adcFullCount` | Artar | Artar | |

---

## 27. Teslim Edilecekler

1. ADC ham veri blogu ve PC/Python FFT referans sonucu.
2. STM32 CMSIS-DSP FFT sonucunda `dominantBin` ve `dominantFrequencyHz` ekran goruntusu.
3. LCD veya UART cikisinda baskin frekans gosterimi.
4. Logic analyzer ekran goruntusu: PB13 FFT start, PB14 FFT done, DMA HT/TC ve heartbeat.
5. DWT timing tablosu: `lastFftCycles`, `maxFftCycles`, FFT sure us, deadline margin.
6. Live Expressions ekran goruntusu: `0xE0001000`, `0xE0001004`, `SCB->CPACR`, `fpuReady`, `dwtReady`, `cmsisDspReady`.
7. DMA/FFT tutarlilik kaniti: `FFT_SIZE`, `ADC_DMA_LENGTH`, CubeMX DMA length ve HT/TC periyodu.
8. Baslatma sirasi kaniti: ADC kalibrasyon, ADC DMA start ve Timer start sirasinin kodda dogru oldugunu gosteren bolum.
9. ADC/DMA hata kaniti: normal calismada `adcErrorCount == 0`, `adcOverrunCount == 0`.
10. Frekans dogrulama tablosu: en az 3 farkli giris frekansi.
11. Windowing acik/kapali karsilastirmasi.
12. Aliasing fault injection sonucu ve analog anti-aliasing filtresi olmadiginda yorum sinirlari.
13. FFT deadline ihlali veya yapay gecikme testinde hata sayaçlari.
14. UART telemetri kullanildiysa USART2/ST-LINK VCP pin ve SB kopru kontrol notu.
15. Kisa cevaplar bolumundeki sorularin cevaplari.
16. Git commit mesaji:

```text
Week 9: Build real-time CMSIS-DSP FFT pipeline with aliasing validation
```

---

## 28. Lesson Plan Kapsama Kontrolu

- [x] **Learning objective karsilandi:** Ham ADC verisinin CMSIS-DSP ile frekans bilgisine donusturulmesi hedeflendi.
- [x] **LCD output kapsandi:** Dominant frekansin LCD veya gecici olarak UART ile gosterilmesi tanimlandi.
- [x] **Ham veri adimi kapsandi:** ADC'den 1024 ornek toplayip PC/Python FFT referansi alma eklendi.
- [x] **CMSIS-DSP kapsandi:** `arm_rfft_fast_f32`, init ve magnitude akisi verildi.
- [x] **Pipeline kapsandi:** DMA HT/TC ile bir blok toplanirken onceki blogun FFT'sini hesaplama tanimlandi.
- [x] **Logic analyzer beklentisi kapsandi:** PB13 FFT start, PB14 FFT done ve heartbeat marker'lari verildi.
- [x] **Minimum verification kapsandi:** FFT suresinin veri blogu dolma suresinden kisa olmasi ana kabul kriteri yapildi.
- [x] **Fault injection kapsandi:** Nyquist ustu sinyal, windowing kapali, FFT deadline ihlali ve DC offset hatalari eklendi.
- [x] **Kendini sina sorulari kapsandi:** FFT size, Hanning window, deadline ve aliasing sorulari eklendi.
- [x] **Donanim tuzaklari kapsandi:** DWT manuel adresleme, FPU/CPACR kontrolu, DMA length/FFT size tutarliligi, PA5 pin cakismasi ve USART2 VCP kopruleri eklendi.
- [x] **ADC baslatma ve hata yolu kapsandi:** Timer TRGO ornek hesabi, ADC kalibrasyon/start sirasi ve ADC error callback eklendi.

---

## 29. Ogrenilen Muhendislik Prensibi

Bu deneyin ana dersi sudur:

> DSP pipeline, matematik fonksiyonunu cagirmak degil; verinin zamaninda, dogru olcekte, dogru pencerede ve dogru zaman butcesiyle bilgiye donustugunu kanitlamaktir.

FFT sonucu etkileyen her sey yazilim fonksiyonu icinde degildir. Sample rate yanlissa Hz hesabi yanlis olur. Nyquist ihlal edilirse yazilim olmayan bir frekansi gercek sanabilir. Pencereleme yoksa enerji komsu binlere yayilir. CPU FFT'ye yetisemezse sonuc eski veri uzerinden uretilir.

Profesyonel sistemde bu riskler gizlenmez; sayac, marker, timing tablosu ve fault injection ile gorunur hale getirilir.

---

## 30. Teknik Terimler Sozlugu

| Terim | Tanim |
| :--- | :--- |
| FFT | Fast Fourier Transform; zaman domeni verisini frekans domenine donusturen algoritma |
| RFFT | Real FFT; girisi reel sayi olan FFT icin optimize edilmis yontem |
| Bin | FFT sonucunda belirli frekans araligini temsil eden indeks |
| Sample rate | Saniyedeki ornek sayisi |
| Nyquist | Ornekleme frekansinin yarisi; guvenli temsil edilebilir en yuksek frekans siniri |
| Aliasing | Nyquist ustu frekansin yanlis dusuk frekans gibi gorunmesi |
| Spectral leakage | Sinyal enerjisinin komsu frekans binlerine yayilmasi |
| Hann window | Leakage azaltmak icin kullanilan pencere fonksiyonu |
| Magnitude spectrum | FFT kompleks sonucunun genlik degerleri |
| Dominant frequency | Magnitude spektrumundaki en buyuk DC disi frekans bileseni |
| CMSIS-DSP | ARM Cortex-M icin optimize DSP kutuphanesi |
| WCET | Worst Case Execution Time, en kotu durum calisma suresi |
| Deadline margin | Bir islemin deadline'a gore kalan zaman payi |

---

## 31. Kendini Sina

1. FFT boyutu `N` arttikca frekans cozunurlugu nasil degisir?
2. `delta_f = Fs / N` formulu ne anlama gelir?
3. Nyquist siniri neden `Fs / 2` olarak tanimlanir?
4. 8 kHz orneklemede 5 kHz sinyal neden 5 kHz olarak gorulmez?
5. Hann window kullanmazsaniz hangi durumda spectral leakage artar?
6. DC offset kaldirilmazsa dominant frekans aramasi nasil yanilabilir?
7. FFT hesaplamasi half-buffer dolma suresinden uzun surerse ne olur?
8. Ortalama CPU yuku dusuk olsa bile neden WCET hala onemlidir?
9. CMSIS-DSP kullanmak elle FFT yazmaya gore neden daha profesyonel bir tercihtir?
10. LCD'ye frekans yazdirmak neden DSP pipeline icinde bloklayici yapilmamalidir?

---

## 32. Kalite Kontrol Listesi

Teslim oncesi kontrol:

- [ ] CMSIS-DSP include ve link ayarlari tamamlandi.
- [ ] `ARM_MATH_CM4` tanimi yapildi.
- [ ] FPU hard-float ayarlari kontrol edildi.
- [ ] `SCB->CPACR` ile FPU erisim bitleri dogrulandi.
- [ ] `arm_rfft_fast_init_f32()` basarili calisti.
- [ ] `DWT->CTRL` / `0xE0001000` icinde CYCCNTENA biti aktif goruldu.
- [ ] `DWT->CYCCNT` / `0xE0001004` Live Expressions'ta artiyor.
- [ ] ADC DMA circular mode aktif.
- [ ] ADC kalibrasyonu ADC DMA start oncesinde yapildi veya neden atlandigi raporda aciklandi.
- [ ] Baslatma sirasi `Runtime_Self_Check -> ADC calibration -> HAL_ADC_Start_DMA -> HAL_TIM_Base_Start` olarak uygulandi.
- [ ] CubeMX DMA transfer length degeri `ADC_DMA_LENGTH = 2 * FFT_SIZE` ile uyumlu.
- [ ] Timer TRGO ile sample rate fiziksel olarak dogrulandi.
- [ ] Timer PSC/ARR ve TRGO Update Event ayarlari raporda verildi.
- [ ] DMA HT/TC callback'leri sadece flag ve kisa marker guncelliyor.
- [ ] `HAL_ADC_ErrorCallback()` hata sayaclarini guncelliyor.
- [ ] `adcErrorCount == 0` ve `adcOverrunCount == 0` normal calismada.
- [ ] FFT ISR icinde calismiyor.
- [ ] `adcDmaBuffer` ve FFT buffer'lari global/static.
- [ ] Hann window init'te bir kez hazirlandi.
- [ ] DC offset kaldirma uygulandi.
- [ ] DC bin dominant aramadan haric tutuldu veya gerekcesi yazildi.
- [ ] `dominantFrequencyHz` en az 3 test frekansinda dogrulandi.
- [ ] `maxFftCycles` DWT ile olculdu.
- [ ] PB13/PB14 marker pulse genisligi DWT sonucu ile ayni mertebede.
- [ ] `maxFftCycles / 170 < halfFillTime_us` sarti saglandi.
- [ ] `missedBlockCount == 0` normal calismada.
- [ ] `fftOverrunCount == 0` normal calismada.
- [ ] Aliasing fault injection yapildi.
- [ ] Anti-aliasing filtresi olmadiginda aliasing/gurultu yorumunun sinirlari raporda belirtildi.
- [ ] Windowing acik/kapali karsilastirildi.
- [ ] UART telemetri kullanildiysa USART2/ST-LINK VCP pin ve SB kopruleri kontrol edildi.
- [ ] Watchdog'un Week10 konusu oldugu, Week9'da sadece `signalInvalid` ve hata sayaclariyla gorunurluk saglandigi belirtildi.
- [ ] Lesson plan kapsama kontrolu tamamlandi.

---

## 33. Resmi Dokumantasyon Referanslari

Bu deneydeki mimari kararlar asagidaki resmi kaynaklarla iliskilidir:

1. **ARM CMSIS-DSP Documentation:** RFFT, magnitude ve floating-point DSP fonksiyonlari.
2. **STM32G4 Reference Manual (RM0440):** ADC, Timer TRGO, DMA/DMAMUX ve GPIO davranislari.
3. **STM32G4 HAL Driver Documentation (UM2570):** ADC DMA callback akisi ve HAL baslatma fonksiyonlari.
4. **ARM Cortex-M4 Programming Manual (PM0214):** DWT Cycle Counter, FPU ve exception davranisi.
5. **NUCLEO-G491RE Board User Manual:** Pin mapping, ST-LINK/VCP ve kart baglantilari.

---

## 34. Gelistirme Onerileri

1. **Sample Rate Sweep Yapin**
   4 kHz, 8 kHz ve 16 kHz sample rate ile ayni giris frekansini olcun. `delta_f`, Nyquist ve CPU load nasil degisiyor tabloya yazin.

2. **FFT Size Sweep Ekleyin**
   256, 512, 1024 ve 2048 FFT boyutlarini karsilastirin. Cozunurluk iyilesirken RAM ve CPU maliyetinin nasil arttigini gosterin.

3. **Peak Interpolation Ekleyin**
   Dominant bin etrafindaki komsu binleri kullanarak frekans tahminini iyilestirin.

4. **LCD Guncellemeyi Scheduler Gorevi Yapin**
   LCD'yi her FFT blogunda degil, ornegin 250 ms'de bir guncelleyin. Boylece DSP deadline'i cikti yavasligindan etkilenmez.

5. **FIR + FFT Zinciri Kurun**
   Week8 FMAC veya yazilim FIR filtresiyle sinyali once filtreleyip sonra FFT'ye sokun.

6. **Endustriyel Alarm Esigi Ekleyin**
   Belirli bir frekans bandindaki magnitude esigi asarsa `VIBRATION_WARNING` veya `BEARING_ALERT` durumuna gecen basit bir state machine ekleyin.

7. **Non-Blocking UART Telemetry Ekleyin**
   Week2 UART DMA/IDLE yaklasimina uygun olarak dominant frekans, magnitude ve hata sayaçlarini PC'ye periyodik gonderin.

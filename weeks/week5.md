# Week 5 - Ping-Pong Buffers ve Overrun Handling Lab

## 1. Kisa Ozet

Bu deneyde ADC verisi TIM6 tarafindan sabit periyotla uretilir, DMA tarafindan RAM buffer'ina tasinir ve CPU bu veriyi buffer yarisina gore isler. Ana hedef, veri toplama ile veri isleme ayni anda yururken veri kaybini onlemek ve overrun durumunu olculebilir hale getirmektir.

Bu hafta "kod calisti" yeterli degildir. `processing_time < half_fill_time` sarti logic analyzer, debugger ve sayaçlarla kanitlanmalidir.

## 2. On Kosullar ve Onceki Hafta Baglantisi

Bu deney orta seviye bir deneydir. Week 4'te ogrenilen ADC + DMA + timer trigger altyapisi tekrar ders gibi anlatilmayacak, dogrudan kullanilacaktir.

Baslamadan once ogrencinin sunlari biliyor olmasi gerekir:

- Week 4'teki ADC veri yolu: `Analog input -> ADC->DR -> DMA -> adc_buffer[]`.
- TIM6 TRGO ile ADC'nin yazilim yerine donanim periyoduyla tetiklenmesi.
- DMA circular mode, half-transfer ve transfer-complete callback kavramlari.
- STM32CubeIDE Debug perspective, Memory View, Register View ve Live Expressions kullanimi.
- Logic analyzer ile GPIO darbe suresi ve periyot olcumu.

Bu hafta yeni odak sudur:

- DMA'nin RAM'e yazdigi alan ile CPU'nun isledigi alan ayrilacak.
- CPU yetisemezse overrun sayaci ve safe-state davranisi uretilecek.
- Buffer stratejisinin zamanlama butcesiyle dogrudan iliskisi kanitlanacak.

## 3. Teorik Arka Plan

Surekli veri akisi olan sistemlerde iki is ayni anda olur:

- Veri uretilir ve RAM'e yazilir.
- Daha once uretilmis veri CPU tarafindan islenir.

Tek buffer kullanilirsa CPU eski veriyi islerken DMA ayni bolgeye yeni veri yazabilir. Bu durumda veri fiziksel olarak kaybolmasa bile mantiksal olarak guvenilirligini kaybeder. Bu hata sinifina bu deneyde DMA buffer overwrite veya uygulama seviyesinde overrun diyecegiz.

Ping-pong buffer, iki tamponun sira ile kullanilmasidir:

```text
Zaman 1: DMA ping'e yazar    CPU pong'u isler
Zaman 2: DMA pong'a yazar    CPU ping'i isler
```

STM32 uygulamalarinda daha yaygin ve tasinabilir yontem, tek buyuk DMA buffer'ini iki yari olarak kullanmaktir:

```text
dma_buffer[0 ............ N/2-1]   -> Half A
dma_buffer[N/2 .......... N-1]     -> Half B
```

DMA ilk yariyi doldurunca Half-Transfer (HT) olayi olusur. DMA ikinci yariyi doldurunca Transfer-Complete (TC) olayi olusur. CPU callback icinde agir is yapmaz; sadece hangi yarinin hazir oldugunu isaretler. Gercek isleme ana dongude yapilir.

## 4. Gercek Hayat Onemi

Bu mimari yuksek kaliteli ses, motor kontrol, medikal veri toplama, endustriyel otomasyon ve savunma telemetrisi gibi alanlarda kullanilir.

- Ses sisteminde overrun, citirti veya kopma olarak duyulur.
- Motor kontrolunde eski veriyle karar vermek tork salinimi veya guvenlik riski olusturur.
- Medikal cihazda ornek kacirmak yanlis alarm veya alarm kacirma riski dogurur.
- Telemetride veri kaybi, olay sonrasi analizde eksik kayit anlamina gelir.

Jitter, orneklerin esit araliklarla islenmemesine yol acar. Overrun, verinin islenmeden uzerine yazilmasidir. Fault'un tehlikeli yani, sistemin disaridan hala calisiyor gibi gorunmesine ragmen verinin artik guvenilir olmamasidir.

## 5. Sistem Mimarisi

Bu deneyin hedef mimarisi NUCLEO-G491RE ve ADC1 icin yazilmistir. Baska STM32 kartinda pin ve kanal adlari uyarlanabilir.

```text
Analog Source
    |
    v
ADC1_IN1 / PA0
    |
    v
ADC1 Data Register (ADC->DR)
    |
    v
DMA1 via DMAMUX, Circular Mode
    |
    v
dma_buffer[BUFFER_SIZE] in RAM
    |
    +--> HT interrupt -> half_ready flag
    |
    +--> TC interrupt -> full_ready flag
    |
    v
Main Loop Processing
    |
    +--> overrun_count / safe_state
    |
    +--> GPIO timing pins / UART summary
```

Karar noktasi CPU'dur. Veri tasima isi DMA'dadir. CPU'nun gorevi, hazir yariyi zamaninda islemek ve yetisemedigi durumda hatayi gorunur hale getirmektir.

## 6. Veri Akis Diyagrami

```text
TIM6 Update Event
-> ADC External Trigger
-> ADC Conversion
-> ADC->DR
-> DMA Read Peripheral
-> DMA Write RAM
-> HT / TC Event
-> NVIC
-> Callback sets flag
-> Main Loop processes selected half
-> Measurement pins and counters updated
```

Veri ADC tarafinda uretilir, DMA tarafindan tasinir, RAM buffer'inda tutulur, ana dongude islenir ve hata/olcum ciktilari GPIO ile tuketilir.

## 7. Zamanlama Analizi

Temel zamanlama sozlesmesi:

```text
sample_rate       = 10 kHz
sample_period     = 100 us
BUFFER_SIZE       = 1000 sample
half_size         = 500 sample
half_fill_time    = 500 * 100 us = 50 ms
deadline          = 50 ms
```

`process_half()` fonksiyonunun worst case execution time (WCET) degeri 50 ms'den kisa olmalidir:

```text
processing_time < half_fill_time
```

Kavramlar:

- Periyot: Bir ornegin uretilmesi icin gecen sure. 10 kHz icin 100 us.
- Frekans: Bir saniyedeki olay sayisi. 10 kHz, saniyede 10000 ornek demektir.
- Interrupt latency: HT veya TC olayi ile callback'in calismaya baslamasi arasindaki gecikme.
- Task suresi: `process_half()` icin olculen calisma suresi.
- WCET: `process_half()` fonksiyonunun en kotu durumda aldigi en uzun sure.
- Deadline: Bir yarinin bir sonraki ayni yari dolmadan once islenmesi gereken son zaman.
- Jitter: HT/TC periyotlarinin ideal degerden sapmasi.
- Throughput: Saniyede islenen ornek sayisi.

Bu islem zamaninda tamamlanamazsa:

- Yeni HT/TC olayi gelirken onceki yari hala isleniyor olur.
- `overrun_count` artar.
- Sistem `SAFE_STATE` politikasina gore eski veriyi atar, yeni veriyi bekler veya veri islemeyi durdurur.
- Veri artik "guncel ve guvenilir" kabul edilemez.

## 8. Donanim, Register ve Bellek Davranisi

Kritik donanim iliskisi:

```text
ADC->DR
  |
  | DMA peripheral read
  v
dma_buffer[] in RAM
```

Etkilenen alanlar:

- `ADC->DR`: Her ADC donusum sonucu bu data register'a gelir.
- ADC status/error flag'leri: Overrun gibi ADC tarafli hatalar burada gorulebilir.
- DMA channel `CNDTR`: Kalan transfer sayisini gosterir; circular mode'da tekrar yuklenir.
- DMA interrupt flag'leri: Half-transfer, transfer-complete ve transfer-error olaylarini uretir.
- DMAMUX: ADC isteginin hangi DMA kanalina baglandigini belirler.

Bellek davranisi:

- `dma_buffer[]` global/static alanda tutulmalidir; stack icinde tanimlanmamalidir.
- Stack, callback cagrilari ve lokal degiskenler icin kullanilir.
- Heap bu deneyde kullanilmaz; dinamik bellek veri akisi deneyinde gereksiz risk olusturur.
- Global `volatile` flag'ler ISR ile main loop arasinda paylasilir.
- DMA buffer, DMA tarafindan CPU'dan bagimsiz guncellenir.

Risk:

CPU, DMA'nin aktif olarak yazdigi yariyi okursa veri tutarliligi bozulur. Bu nedenle CPU yalnizca HT veya TC ile hazir oldugu bildirilen yariyi islemelidir.

## 9. NVIC ve Interrupt Akisi

```text
DMA HT/TC Event
-> DMA Interrupt Pending Bit
-> NVIC
-> Priority Check
-> ISR Entry
-> HAL DMA IRQ Handler
-> HAL ADC Callback
-> Flag Set
-> ISR Exit
-> Main Loop
-> process_half()
```

Bu deneyde priority yuksek ama ISR kisa olmalidir. Preemption, daha yuksek oncelikli kesmenin DMA kesmesini bolmesidir. Nested interrupt, bir ISR calisirken daha yuksek oncelikli baska ISR'nin iceri girmesidir. Interrupt flooding, olay frekansi CPU'nun yetisemeyecegi kadar artarsa olusur.

Kural:

- ISR icinde `HAL_Delay()`, UART print, filtreleme veya uzun dongu yoktur.
- ISR sadece flag, sayaç ve kisa GPIO pulse isi yapar.
- Agir is `while (1)` icinde yapilir.

## 10. Deneyin Amaci

Deney sonunda ogrenci sunlari aciklayabilmelidir:

- Tek buffer'in neden overrun'a acik oldugunu.
- Ping-pong buffer'in veri uretimi ve veri islemeyi nasil ayirdigini.
- HT/TC tabanli tek buffer yaklasiminin neden pratik ve deterministik oldugunu.
- `processing_time < half_fill_time` sartinin nasil olculdugunu.
- Overrun olunca sistemin hangi backpressure politikasini uyguladigini.

## 11. Basari Kriterleri

Deney basarili sayilmak icin su kanitlar uretilmelidir:

- `dma_buffer[]` Memory View'de CPU kopyalama yapmadan degismelidir.
- `half_ready`, `full_ready`, `ht_count`, `tc_count` Live Expressions'ta duzenli degismelidir.
- Logic analyzer'da PB6 HT, PB7 TC ve PA2 process penceresi gorulmelidir.
- PA2 process darbesinin suresi normal durumda HT/TC araligindan kisa olmalidir.
- Yapay gecikme eklendiginde `overrun_count` artmalidir.
- `HAL_ADC_ErrorCallback()` icinde `HAL_ADC_ERROR_OVR` yakalanirsa `adc_error_count` artmali ve gerekirse `safe_state = 1` olmalidir.
- Stress test sonrasi sistemin eski veriyi isleme, yeni veriyi bekleme veya safe-state'e gecme politikasindan biri acikca uygulanmalidir.

## 12. Gerekli Donanimlar

- STM32 NUCLEO-G491RE veya ADC + DMA destekli uyumlu STM32 karti.
- PA0 analog girisine baglanacak potansiyometre, sinyal kaynagi veya sabit analog gerilim.
- Logic analyzer veya osiloskop.
- ST-LINK debugger.
- USB kablo.
- Istege bagli UART terminali.

Debug pinleri:

| Sinyal | Pin | Anlam |
| --- | --- | --- |
| HT_PIN | PB6 | Half-transfer olayi |
| TC_PIN | PB7 | Transfer-complete olayi |
| PROC_PIN | PA2 | Ana dongude veri isleme suresi |
| OVR_PIN | PA5 veya uygun baska pin | Overrun veya safe-state gostergesi |

Not: PA2 kartinizda USART2_TX olarak kullaniliyorsa `PROC_PIN` icin baska bos GPIO secin. Pin secimi yaparken `.ai/hardware_map.md` icindeki ayrilmis pinleri kontrol edin.

## 13. Gerekli Yazilimlar

- STM32CubeIDE.
- STM32CubeMX veya CubeIDE icindeki `.ioc` configurator.
- Logic analyzer yazilimi.
- UART terminali, istege bagli.

## 14. Deney Akisi ve Build/Yukleme Sayisi

Bu deney dort build/yukleme ile yapilacaktir:

| Yukleme | Amac | CubeMX degisir mi? | Beklenen gozlem |
| --- | --- | --- | --- |
| 1 | Single buffer riskini gormek | Ilk kurulum | Isleme uzarsa veri guvenilirligi bozulur |
| 2 | Yazilimsal ping-pong mantigini kurmak | Gerekmez | Dolu ve aktif buffer ayrilir |
| 3 | Circular DMA + HT/TC final mimari | Gerekebilir | Half A/B ana dongude sirayla islenir |
| 4 | Fault injection ve backpressure | Gerekmez | Overrun sayaci ve safe-state davranisi gorulur |

CubeMX yeniden generate edildiginde USER CODE disindaki kod kaybolabilir. Bu nedenle tum uygulama mantigi korunan bloklara yazilmalidir.

## 15. CubeMX Konfigurasyonu

ADC1:

- Channel: `ADC1_IN1 / PA0`.
- Resolution: 12-bit.
- Data alignment: Right.
- External trigger: `TIM6 TRGO`.
- Continuous conversion: Timer trigger kullaniliyorsa disable veya karta uygun trigger moduyla uyumlu ayarlanir.
- DMA continuous requests: Enable.

TIM6:

- Mode: Time base.
- TRGO: Update Event.
- Hedef trigger frekansi: 10 kHz.

DMA:

- Request: ADC1.
- Direction: Peripheral to Memory.
- Mode: Circular.
- Peripheral increment: Disable.
- Memory increment: Enable.
- Peripheral data width: Half Word.
- Memory data width: Half Word.
- Priority: High veya Very High.
- Half-transfer interrupt: Enable.
- Transfer-complete interrupt: Enable.
- Transfer-error interrupt: Enable.

NVIC:

- DMA IRQ enable.
- ADC IRQ enable, hata callback'i icin gerekliyse.
- Oncelik: DMA, UART log gibi dusuk oncelikli islerden yuksek olmali.

GPIO:

- PB6, PB7 ve secilen process/overrun pinleri output push-pull yapilir.
- Logic analyzer icin high speed secilebilir.

CubeMX sadece clock, pin, peripheral, DMA ve NVIC hazirlar. Uygulama mantigi CubeIDE tarafinda yazilir.

## 16. CubeIDE Kod Yerlesimi

`Core/Src/main.c` icinde:

- `/* USER CODE BEGIN PV */`: buffer, flag, sayaç, enum ve prototipler.
- `/* USER CODE BEGIN 2 */`: `HAL_ADC_Start_DMA()` ve `HAL_TIM_Base_Start()`.
- `/* USER CODE BEGIN 3 */`: main loop flag kontrolu ve `process_half()` cagrilari.
- `/* USER CODE BEGIN 4 */`: HT/TC callback, error callback ve yardimci fonksiyonlar.

## 17. Adim Adim Uygulama

### 17.1. Ortak Tanimlar

`USER CODE BEGIN PV`:

```c
#define BUFFER_SIZE     1000U
#define HALF_SIZE       (BUFFER_SIZE / 2U)
#define OVR_LIMIT       3U

typedef enum
{
    SYSTEM_RUN = 0,
    SYSTEM_SAFE_STATE = 1
} system_state_t;

static uint16_t dma_buffer[BUFFER_SIZE];

static volatile uint8_t half_ready = 0;
static volatile uint8_t full_ready = 0;
static volatile uint8_t processing_busy = 0;

static volatile uint32_t ht_count = 0;
static volatile uint32_t tc_count = 0;
static volatile uint32_t overrun_count = 0;
static volatile uint32_t adc_error_count = 0;

static volatile system_state_t system_state = SYSTEM_RUN;

static uint8_t take_flag(volatile uint8_t *flag);
static void process_half_light(uint16_t *data, uint32_t length);
static void process_half(uint16_t *data, uint32_t length);
static void process_half_slow(uint16_t *data, uint32_t length);
static void enter_safe_state(void);
```

Neden `uint16_t`?

12-bit ADC sonucu 16-bit alana sigar. DMA data width `Half Word` ile buffer tipi uyumlu olur. `uint32_t` kullanmak gereksiz RAM tuketir ve DMA data width hatalarini maskeleyebilir.

Kural: `BUFFER_SIZE` cift sayi secilmelidir. Boylece `HALF_SIZE = BUFFER_SIZE / 2U` iki esit buffer yarisi uretir ve HT/TC yorumlari karismaz.

### 17.2. DMA Baslatma

`USER CODE BEGIN 2`:

```c
HAL_TIM_Base_Start(&htim6);

if (HAL_ADC_Start_DMA(&hadc1, (uint32_t *)dma_buffer, BUFFER_SIZE) != HAL_OK)
{
    enter_safe_state();
}
```

HAL -> register yolu:

```text
HAL_ADC_Start_DMA()
-> HAL ADC driver
-> DMA handle configuration
-> DMA channel enable
-> ADC DMA request enable bit
-> ADC external trigger waits for TIM6 TRGO
-> ADC->DR values move to RAM
```

`HAL_ADC_Start_DMA()` soyut bir fonksiyon gibi gorunur, fakat sonunda ADC'nin DMA request mekanizmasini ve DMA kanalinin bellek hedefini etkinlestirir.

### 17.3. Yukleme 1 - Single Buffer Riskini Goster

Bu asamada amac iyi mimari kurmak degil, tek buffer'in neden riskli oldugunu gormektir.

Bu asamada ISR icinde yalnizca hafif ve kisa bir is yapilir. 17.6'daki agir fault-injection gecikmesi bu asamada kullanilmaz; aksi halde sistem kontrollu kotu ornek yerine kilitlenmis gibi davranabilir.

```c
static void process_half_light(uint16_t *data, uint32_t length)
{
    volatile uint16_t first_sample = data[0];
    (void)first_sample;
    (void)length;
}

void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance != ADC1)
    {
        return;
    }

    process_half_light(&dma_buffer[0], BUFFER_SIZE);
}
```

Beklenen problem:

- Callback icinde uygulama isi yapildigi icin mimari yanlistir; bu asamada is bilerek hafif tutulur.
- ADC/DMA olaylari gelmeye devam ederken CPU ISR icinde kalabilir.
- Logic analyzer'da interrupt araliklari bozulur.
- Bu asamada amac sistemi kilitlemek degil, ISR icinde is yapma aliskanliginin neden riskli oldugunu gormektir.

Bu asama final mimari degildir. Sadece hatayi gorunur yapmak icindir.

### 17.4. Yukleme 2 - Yazilimsal Ping-Pong Mantigi

Bu asamada iki ayri buffer ile "DMA yazarken CPU baska buffer'i islesin" fikri kurulur.

```c
#define PING_PONG_SIZE 500U

static uint16_t ping[PING_PONG_SIZE];
static uint16_t pong[PING_PONG_SIZE];
static volatile uint8_t ping_ready = 0;
static volatile uint8_t pong_ready = 0;
```

Bu yontem kavramsal olarak ogreticidir, fakat her STM32 ailesinde donanimsal double-buffer mode ayni sekilde varsayilmamalidir. STM32G4 tarafinda DMAMUX ve DMA ozellikleri CubeMX uzerinden dogrulanmalidir.

Bu dersin final yontemi, daha tasinabilir oldugu icin tek circular buffer + HT/TC yaklasimidir.

### 17.5. Yukleme 3 - Circular DMA + HT/TC Final Mimari

`USER CODE BEGIN 4`:

```c
static uint8_t take_flag(volatile uint8_t *flag)
{
    uint32_t primask = __get_PRIMASK();
    uint8_t value;

    __disable_irq();
    value = *flag;
    *flag = 0;
    __set_PRIMASK(primask);

    return value;
}

void HAL_ADC_ConvHalfCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance != ADC1)
    {
        return;
    }

    ht_count++;
    HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_6);

    if (half_ready || processing_busy)
    {
        overrun_count++;
    }

    half_ready = 1;
}

void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance != ADC1)
    {
        return;
    }

    tc_count++;
    HAL_GPIO_TogglePin(GPIOB, GPIO_PIN_7);

    if (full_ready || processing_busy)
    {
        overrun_count++;
    }

    full_ready = 1;
}
```

`USER CODE BEGIN 3`:

```c
while (1)
{
    if (system_state == SYSTEM_SAFE_STATE)
    {
        continue;
    }

    if (take_flag(&half_ready))
    {
        processing_busy = 1;
        HAL_GPIO_WritePin(PROC_GPIO_Port, PROC_Pin, GPIO_PIN_SET);
        process_half(&dma_buffer[0], HALF_SIZE);
        HAL_GPIO_WritePin(PROC_GPIO_Port, PROC_Pin, GPIO_PIN_RESET);
        processing_busy = 0;
    }

    if (take_flag(&full_ready))
    {
        processing_busy = 1;
        HAL_GPIO_WritePin(PROC_GPIO_Port, PROC_Pin, GPIO_PIN_SET);
        process_half(&dma_buffer[HALF_SIZE], HALF_SIZE);
        HAL_GPIO_WritePin(PROC_GPIO_Port, PROC_Pin, GPIO_PIN_RESET);
        processing_busy = 0;
    }

    if (overrun_count >= OVR_LIMIT)
    {
        enter_safe_state();
    }
}
```

Kritik davranis:

- Callback sadece flag set eder.
- Ana dongu hazir yariyi isler.
- Ana dongu flag'i `take_flag()` ile kisa critical section icinde atomik olarak alir ve temizler.
- `PROC_PIN` darbesi process suresini fiziksel olarak gosterir.
- `overrun_count`, onceki flag temizlenmeden veya CPU hala isleme yaparken yeni yari hazir olursa artar.

### 17.6. Yukleme 4 - Fault Injection ve Backpressure

Overrun'i bilerek olusturmak icin gecikme ISR icine degil, ana dongude cagrilan ayri bir fault-injection fonksiyonuna eklenmelidir. ISR icine `HAL_Delay()` veya uzun `__NOP()` dongusu koymak sistemi gereksiz kilitleyebilir.

Normal isleme fonksiyonu hafif tutulur:

```c
static void process_half(uint16_t *data, uint32_t length)
{
    uint32_t sum = 0;

    for (uint32_t i = 0; i < length; i++)
    {
        sum += data[i];
    }

    (void)sum;
}
```

Fault injection sirasinda agir gecikme ayri fonksiyonla eklenir:

```c
static void process_half_slow(uint16_t *data, uint32_t length)
{
    process_half(data, length);

    for (volatile uint32_t delay = 0; delay < 2000000U; delay++)
    {
        __NOP();
    }
}
```

Stress test yuklemesinde main loop icindeki `process_half(...)` cagrilari gecici olarak `process_half_slow(...)` ile degistirilir:

```c
process_half_slow(&dma_buffer[0], HALF_SIZE);
process_half_slow(&dma_buffer[HALF_SIZE], HALF_SIZE);
```

Backpressure politikasi bu deneyde su sekilde uygulanir:

- 1 veya 2 overrun: sayaç artar, sistem veri islemeye devam eder.
- `OVR_LIMIT` asilirsa: `SYSTEM_SAFE_STATE` aktif olur.
- Safe-state'te yeni veri islenmez, hata pini aktif kalir.

```c
static void enter_safe_state(void)
{
    system_state = SYSTEM_SAFE_STATE;
    HAL_GPIO_WritePin(OVR_GPIO_Port, OVR_Pin, GPIO_PIN_SET);
}
```

ADC hata callback'i:

```c
void HAL_ADC_ErrorCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance != ADC1)
    {
        return;
    }

    adc_error_count++;

    if ((HAL_ADC_GetError(hadc) & HAL_ADC_ERROR_OVR) != 0U)
    {
        overrun_count++;
        enter_safe_state();
    }
}
```

Not: ADC overrun ile DMA buffer overwrite ayni sey degildir. ADC overrun, ADC sonucunun `ADC->DR` tarafinda zamaninda alinmamasidir. DMA buffer overwrite ise uygulama henuz eski yariyi islememisken DMA'nin yeni turda ayni RAM bolgesini doldurmasidir. Bu deney ikisini ayirt etmeyi hedefler.

## 18. Kod Aciklamalari

`volatile` flag'ler:

- ISR ve main loop ayni degiskeni paylastigi icin compiler'in bu degiskenleri sabit varsaymamasi gerekir.
- `volatile`, gorunurluk saglar; atomik islem veya tam senkronizasyon garantisi vermez.
- Bu nedenle main loop, `half_ready` ve `full_ready` bayraklarini dogrudan `if (flag) { flag = 0; }` seklinde almamalidir.
- `take_flag()` fonksiyonu interrupt'lari cok kisa sure kapatarak flag okuma ve temizleme islemini bolunemez hale getirir.
- `__get_PRIMASK()` ve `__set_PRIMASK()` kullanimi, fonksiyon cagrilmadan once interrupt'lar zaten kapaliysa bu durumu korur.

`half_ready` ve `full_ready`:

- DMA'nin hangi yarinin hazir oldugunu ana donguye bildirir.
- Bu flag temizlenmezse ayni veri blogu birden fazla kez islenebilir.
- Flag temizleme islemi atomik yapilmazsa, tam okuma ve temizleme arasinda gelen yeni interrupt kaybolabilir.

`overrun_count`:

- Yeni HT/TC olayi geldiginde onceki flag hala temizlenmemisse artar.
- CPU `process_half()` icindeyken yeni HT/TC olayi gelirse de artar; bu durum processing time'in half-fill deadline'a yaklastigini veya astigini gosterir.
- Bu, CPU'nun veri akisi hizina yetisemediginin kanitidir.

GPIO olcum pinleri:

- PB6/PB7 interrupt olay zamanini gosterir.
- PROC_PIN process suresini gosterir.
- OVR_PIN fault veya safe-state durumunu gosterir.

## 19. Debug Bolumu

Debug su sirayla yapilmalidir.

### 19.1. Breakpoint

Breakpoint noktalarini koy:

- `HAL_ADC_ConvHalfCpltCallback`
- `HAL_ADC_ConvCpltCallback`
- `HAL_ADC_ErrorCallback`
- `enter_safe_state`

Beklenen:

- HT ve TC callback'leri sirayla gelir.
- Stress testte `enter_safe_state()` yakalanabilir.

### 19.2. Register View

Kontrol edilecek alanlar:

- ADC status ve error register'lari.
- DMA interrupt flag'leri.
- DMA `CNDTR` kalan transfer sayisi.
- TIM6 counter ve update event davranisi.

Beklenen:

- `CNDTR`, buffer uzunlugundan sifira dogru azalir ve circular mode'da tekrar yuklenir.
- ADC hata flag'i normal kosulda set olmaz.

### 19.3. Memory View

`dma_buffer[]` adresini Memory View'de izle.

Beklenen:

- Ilk yari ve ikinci yari sirayla degisir.
- CPU tarafinda manuel kopyalama olmadan RAM icerigi guncellenir.

### 19.4. Live Expressions veya Watch Window

Izlenecek degiskenler:

- `half_ready`
- `full_ready`
- `ht_count`
- `tc_count`
- `overrun_count`
- `adc_error_count`
- `system_state`

Normal durumda `overrun_count` sifir kalmalidir.

### 19.5. Call Stack

Callback breakpoint'inde call stack incelenir.

Beklenen akış:

```text
DMA IRQ Handler
-> HAL_DMA_IRQHandler
-> ADC DMA callback path
-> HAL_ADC_ConvHalfCpltCallback / HAL_ADC_ConvCpltCallback
```

### 19.6. Fault Analysis

Fault durumunda su sorular cevaplanir:

- Fault ADC tarafinda mi, DMA buffer yetisememe tarafinda mi?
- `overrun_count` hangi olaydan sonra artti?
- `PROC_PIN` darbesi HT/TC araligini asti mi?
- Sistem sessizce devam mi etti, yoksa safe-state'e mi gecti?

## 20. Performans ve Kaynak Kullanimi

Raporlanacak metrikler:

Bu ornekte `dma_buffer[1000]` tipi `uint16_t` oldugu icin DMA buffer RAM kullanimi:

```text
1000 * sizeof(uint16_t) = 1000 * 2 byte = 2000 byte ~= 2 KB
```

Buffer buyutulurse `half_fill_time` artar ve CPU'ya daha genis isleme penceresi kalir. Bunun bedeli RAM tuketiminin dogrusal artmasidir.

Buffer cok kucuk secilirse, ornegin `BUFFER_SIZE = 20` ise `HALF_SIZE = 10` olur. 10 kHz orneklemede half-fill suresi yalnizca 1 ms olur. Bu durumda HT/TC interrupt'lari cok daha sik gelir, interrupt entry/exit overhead'i artar ve ana uygulamaya kalan zaman azalir.

| Metrik | Nasil olculur | Beklenen |
| --- | --- | --- |
| RAM kullanimi | Build output / map dosyasi | `dma_buffer` boyutuyla uyumlu |
| Flash kullanimi | Build output | Onceki haftaya gore makul artis |
| ISR frekansi | Logic analyzer PB6/PB7 | HT ve TC sabit periyotlu |
| WCET | PROC_PIN darbe genisligi | `half_fill_time` altinda |
| Interrupt latency | HT/TC olay darbesi ve process baslangici | Kucuk ve kararlı |
| Overrun sayisi | Live Expressions | Normalde 0 |
| DMA kazanci | CPU'nun veri kopyalamamasi | Memory View ile kanitli |

## 21. Beklenen Ciktilar

Normal durumda:

```text
PB6 HT_PIN   : _|^|_____|^|_____|^|_____
PB7 TC_PIN   : ___|^|_____|^|_____|^|___
PROC_PIN     : ____|^^^^|___|^^^^|_______
OVR_PIN      : __________________________
```

Stress testte:

```text
PB6 HT_PIN   : _|^|_____|^|_____|^|_____
PB7 TC_PIN   : ___|^|_____|^|_____|^|___
PROC_PIN     : ____|^^^^^^^^^^^^^^^^|____
OVR_PIN      : _____________|^^^^^^^^^^^^
```

Normal kosulda process penceresi HT/TC araligini asmaz. Fault injection sirasinda process penceresi uzar, overrun sayaci artar ve safe-state gorunur olur.

## 22. Fault Senaryolari

| Fault | Nasil tetiklenir | Beklenen davranis |
| --- | --- | --- |
| Processing overrun | Main loop'ta gecici olarak `process_half_slow()` cagir | `overrun_count` artar |
| ADC overrun | Ornekleme hizini asiri artir veya ADC/DMA akisini boz | `HAL_ADC_ErrorCallback` calisir |
| Yanlis DMA width | Memory data width ile buffer tipi uyumsuz sec | Memory View anlamsiz veri gosterir |
| Callback icinde agir is | Single buffer asamasinda process'i callback'e koy | ISR suresi uzar, jitter artar |
| Yanlis pin secimi | USART/SWD pini debug GPIO yapilir | Debug veya UART bozulur |

## 23. Muhtemel Hatalar

| Hata | Belirti | Muhtemel sebep | Teshis | Duzeltme |
| --- | --- | --- | --- | --- |
| HT/TC callback gelmiyor | `ht_count` ve `tc_count` 0 | DMA interrupt kapali | NVIC ve DMA settings kontrolu | HT/TC interrupt enable |
| Buffer degismiyor | Memory View sabit | ADC trigger yok veya DMA baslamadi | TIM6, ADC, DMA register kontrolu | `HAL_TIM_Base_Start` ve `HAL_ADC_Start_DMA` sirasi |
| Veriler anlamsiz | ADC degerleri tutarsiz | Data width uyumsuz | CubeMX DMA width ve buffer tipi | `uint16_t` + Half Word |
| Half A/B siniri karisiyor | Ilk yari ve ikinci yari esit gorunmuyor | `BUFFER_SIZE` tek sayi secildi | `BUFFER_SIZE % 2` kontrolu | `BUFFER_SIZE` degerini cift sayi yap |
| Overrun surekli artiyor | `overrun_count` hizla artar | Isleme fonksiyonu cok uzun veya fault delay acik kaldi | PROC_PIN olcumu | Buffer buyut, islemeyi azalt, `process_half_slow()` yerine normal `process_half()` kullan |
| Sistem kilitleniyor | Callback'ten cikmiyor | ISR icinde delay veya print | Call Stack | Agir isi main loop'a tasi |
| UART bozuldu | Terminal veri almiyor | PA2 process pini olarak kullanildi | Pinout kontrolu | PROC_PIN icin baska GPIO sec |

## 24. Teshis Yontemleri

1. `ht_count` ve `tc_count` artiyor mu?
2. `dma_buffer[]` Memory View'de degisiyor mu?
3. `CNDTR` circular mode'da azaliyor ve yenileniyor mu?
4. Logic analyzer'da HT/TC periyodu sabit mi?
5. PROC_PIN darbesi half-fill deadline icinde kaliyor mu?
6. `overrun_count` artiyorsa hangi yari flag'i temizlenmeden tekrar set ediliyor?
7. ADC error callback calisiyorsa hata `HAL_ADC_ERROR_OVR` mi?

## 25. Duzeltme Yontemleri

- `process_half()` icindeki isi azalt.
- Buffer boyutunu buyuterek `half_fill_time` degerini artir.
- Ornekleme frekansini dusur.
- Callback icindeki tum agir islemleri main loop'a tasi.
- UART log gerekiyorsa Week 2'deki non-blocking UART yaklasimini kullan.
- Overrun politikasini netlestir: eski veriyi at, en yeni veriyi bekle veya safe-state'e gec.
- DMA priority ve NVIC priority ayarlarini diger kesmelerle uyumlu hale getir.

## 26. Dogrulama ve Kanitlama

Asagidaki iddialar kanitlanmadan deney tamamlanmis sayilmaz:

- DMA veri tasiyor: Memory View'de `dma_buffer[]` degisimi.
- HT/TC olaylari gercek: PB6/PB7 logic analyzer goruntusu.
- Isleme deadline icinde: PROC_PIN darbe suresi < HT/TC araligi.
- Overrun gorunur: Stress testte `overrun_count` artisi.
- Fault yonetiliyor: `system_state = SYSTEM_SAFE_STATE` ve OVR_PIN aktif.
- ADC hata yolu var: `HAL_ADC_ErrorCallback` kodu ve `adc_error_count` izleme.

## 27. Teslim Edilecekler

- `main.c` icinde circular DMA + HT/TC + overrun handling kodu.
- Memory View ekran goruntusu: `dma_buffer[]` degisirken.
- Live Expressions ekran goruntusu: `ht_count`, `tc_count`, `overrun_count`, `system_state`.
- Logic analyzer goruntusu: PB6, PB7, PROC_PIN ve varsa OVR_PIN.
- Kisa olcum tablosu: `sample_rate`, `half_fill_time`, `processing_time`, `overrun_count`.
- Fault injection kaniti: gecikme eklendiginde safe-state veya hata politikasinin calistigi goruntu.
- Kisa cevaplar:
  - Half-transfer interrupt'i olmasaydi ne yapardin?
  - `processing_time > half_fill_time` olursa ne olur?
  - Overrun durumunda eski veriyi mi yeni veriyi mi korursun? Neden?
  - `BUFFER_SIZE` neden 20 veya 40 gibi cok kucuk secilmedi? Kucuk buffer'in HT/TC interrupt frekansi, interrupt entry/exit overhead'i ve CPU'ya kalan isleme zamani uzerindeki etkisini acikla.
- Git commit mesaji: `Week-5: Double buffer with overrun handling`.

## 28. Lesson Plan Kapsama Kontrolu

Lesson plan kapsam kontrolu:

- [x] Learning objective karsilandi: ping-pong/double buffer ile veri toplama ve isleme ayrildi.
- [x] Execution checklist maddeleri kapsandi: HT/TC, timing bounds, stress test ve backpressure policy eklendi.
- [x] Kod evrimi adimlari kapsandi: single buffer, ping-pong, HT/TC final mimari verildi.
- [x] Logic analyzer beklentileri kapsandi: PB6, PB7, process ve overrun pinleri tanimlandi.
- [x] Fault injection beklentisi kapsandi: bilincli gecikme, overrun sayaci ve safe-state eklendi.
- [x] Deney sonu sorulari kapsandi: teslim edilecek kisa cevaplara eklendi.

Not: UART non-blocking tekrar anlatilmadi; Week 2 kazanimi olarak sadece log gerekiyorsa referans verildi. ADC + DMA temel kurulumu da Week 4'te islendigi icin burada odak buffer guvenligi ve overrun yonetimidir.

## 29. Ogrenilen Muhendislik Prensibi

Bu deneyin muhendislik dersi sudur:

Veri toplamak yeterli degildir; verinin zamaninda, tutarli ve kanitlanabilir sekilde islenmesi gerekir. Gömülü sistemde buffer stratejisi yalnizca yazilim tercihi degil, zamanlama ve guvenlik sozlesmesidir. CPU yetisemiyorsa sistem bunu saklamamali, olcmeli ve tanimli bir hata politikasina gecmelidir.

## 30. Teknik Terimler Sozlugu

- ADC (Analog-to-Digital Converter): Analog gerilimi sayisal degere ceviren birim.
- DMA (Direct Memory Access): CPU kopyalama yapmadan peripheral ve RAM arasinda veri tasiyan donanim.
- DMAMUX: STM32G4'te peripheral DMA isteklerini DMA kanallarina yonlendiren birim.
- Ping-Pong Buffer: Iki buffer'in sira ile yazma ve isleme icin kullanilmasi.
- Half-Transfer (HT): DMA buffer'in ilk yarisinin doldugunu bildiren olay.
- Transfer-Complete (TC): DMA buffer'in tamamlandigini bildiren olay.
- Overrun: Yeni veri gelirken eski verinin zamaninda islenmemesi veya alinmamasi.
- ADC Overrun: ADC sonucunun data register tarafinda zamaninda alinmamasi.
- DMA Buffer Overwrite: DMA'nin yeni turda CPU'nun henuz islemedigi RAM bolgesinin uzerine yazmasi.
- WCET (Worst Case Execution Time): Bir fonksiyonun en kotu durumda aldigi en uzun sure.
- Deadline: Bir isin tamamlanmasi gereken son zaman.
- Jitter: Periyodik olaylarin ideal zamanindan sapmasi.
- Backpressure: Veri akisi hizlandiginda sistemi korumak icin veri atma, bekleme veya safe-state politikasi uygulama.
- Safe-State: Hata durumunda sistemin guvenli kabul edilen kisitli moda gecmesi.

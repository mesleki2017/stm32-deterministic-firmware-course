# Week 11 - Capstone Integration: Endustriyel Titresim Izleme ve Ariza Alarm Modulu

## 1. Kisa Ozet

Bu hafta artik tek tek peripheral calistirma haftasi degildir. Hedef, onceki 10 haftada kurulan parcalari tek bir olculebilir urun davranisina baglamaktir.

Capstone urunu:

```text
Endustriyel Titresim Izleme ve Ariza Alarm Modulu
```

Sistem ADC veya IMU uzerinden titresim verisi toplar, DMA ve timer tetigiyle deterministik ornekleme yapar, CMSIS-DSP ile dominant frekansi bulur, hata kosullarini siniflandirir, UART uzerinden CRC'li telemetri yollar ve kritik durumda safe-state'e gecer.

Bu hafta uc temel soruya cevap aranir:

1. Sistem normal calismada veri kaybetmeden ve deadline kacirmadan titresim frekansini bulabiliyor mu?
2. Haberlesme, sensor veya DSP hatasi olustugunda sistem tanimli davranis gosteriyor mu?
3. Tum performans ve guvenlik iddialari logic analyzer, DWT, counter ve fault injection ile kanitlanabiliyor mu?

Ana muhendislik sorusu sudur:

> Bu proje bir demo mu, yoksa gereksinimleri, sinirlari, hata davranisi ve olcum kanitlari olan kucuk bir gomulu urun mu?

---

## 2. Final Product Definition

### 2.1. Urun Adi

```text
Vibration Health Monitor
```

### 2.2. Urun Amaci

Bir motor, fan, pompa veya rulman sisteminden gelen titresim bilgisini izlemek; baskin frekansi cikarmak; belirli hata kosullarinda alarm uretmek; sistem sagligini CRC'li telemetriyle raporlamak.

### 2.3. Minimum Donanim Profili

```text
MCU: STM32G491RE veya uyumlu STM32G4
Analog input: ADC titresim sinyali veya sinyal jeneretoru
Opsiyonel sensor: I2C/SPI IMU
Output: UART telemetry, LCD veya terminal
Verification: Logic analyzer veya osiloskop
```

### 2.4. Temel Girdi

Baslangic senaryosu:

```text
Input signal: 500 Hz sine wave
Amplitude: 1.0 Vpp
Offset: 1.65 V
ADC range: 0 - 3.3 V
Sample rate: 8000 Hz
FFT size: 1024
```

### 2.5. Temel Cikti

Sistem asagidaki bilgileri uretmelidir:

```text
dominant_frequency_hz
dominant_magnitude
system_mode
fault_class
fault_id
health_bitmap
crc32
```

Alarm cikisi:

```text
ALARM GPIO = belirlenen frekans veya magnitude esigi asildiginda HIGH
SAFE_STATE GPIO = persistent/catastrophic fault durumunda HIGH
```

---

## 3. On Kosullar ve Onceki Hafta Baglantisi

Bu capstone, onceki haftalarin dogrudan entegrasyonudur.

| Hafta | Capstone'daki Rol |
| :--- | :--- |
| Week1 | Clock tree, MCO dogrulama, stack/MPU farkindaligi |
| Week2 | UART DMA/IDLE ve non-blocking haberlesme |
| Week3 | Cooperative scheduler ve task health flag'leri |
| Week4 | ADC temel okuma ve analog veri anlayisi |
| Week5 | DMA ping-pong buffer ownership |
| Week6 | Timer TRGO ile deterministik ornekleme |
| Week7 | I2C/SPI sensor, bus recovery, hata sayaclari |
| Week8 | DWT, CORDIC/FMAC, hiz/dogruluk karsilastirmasi |
| Week9 | CMSIS-DSP FFT pipeline ve overrun mantigi |
| Week10 | Watchdog, fault taxonomy, safe-state ve reset cause |

Bu hafta yeni bilgi miktari az, entegrasyon disiplini fazladir. Her modulu tekrar yazmak yerine, var olan derslerdeki kanitlari tek sistem sozlesmesine baglamak hedeflenir.

---

## 4. Sistem Gereksinimleri

### 4.1. Fonksiyonel Gereksinimler

1. Sistem ADC verisini timer TRGO ile sabit ornekleme hizinda toplamalidir.
2. ADC verisi DMA circular buffer ile CPU bloklanmadan RAM'e alinmalidir.
3. DMA half-transfer ve transfer-complete olaylari ping-pong isleme icin kullanilmalidir.
4. FFT hesaplamasi ISR icinde degil, scheduler gorevi icinde yapilmalidir.
5. Dominant frekans hesaplanip UART veya LCD uzerinden raporlanmalidir.
6. UART telemetri paketinde CRC32 bulunmalidir.
7. Sistem fault durumlarini transient, persistent ve catastrophic olarak siniflandirmalidir.
8. Persistent veya catastrophic fault durumunda safe-state aktif edilmelidir.
9. Watchdog sadece kritik task health flag'leri saglikliysa beslenmelidir.
10. Reset sonrasi reset nedeni okunup raporlanmalidir.

### 4.2. Performans Gereksinimleri

| Parametre | Hedef |
| :--- | ---: |
| SYSCLK | 170 MHz |
| Sample rate | 8000 Hz |
| FFT size | 1024 |
| Frequency resolution | 7.8125 Hz |
| Ready block interval | 128 ms |
| ADC trigger jitter | < 1 us |
| FFT WCET | < 3 ms hedef, mutlaka ready block interval'dan kisa |
| Total CPU utilization | < 30% hedef |
| UART packet loss | 0 |
| CRC error normal calisma | 0 |
| Safe-state entry latency | Fault injection marker -> SAFE_STATE marker < 10 ms |
| I2C bus recovery | < 100 ms |
| Watchdog lockup detection | Konfigure edilen timeout ile uyumlu |

### 4.3. Safety Gereksinimleri

```text
Tek CRC hatasi reset sebebi degildir.
Ardisik sensor timeout persistent fault sebebidir.
DSP deadline ihlali sayacla gorunur hale getirilmelidir.
Stack canary/HardFault catastrophic fault kabul edilir.
Safe-state aktifken tehlikeli cikislar kapatilmalidir.
Watchdog ISR icinde beslenmemelidir.
```

---

## 5. Sistem Mimarisi

```text
                          STM32G491RE

        +------------------------------------------------+
        | Clock / Runtime Self Check                     |
        | MCO, DWT, FPU, reset cause, stack canary       |
        +----------------------+-------------------------+
                               |
                               v
        +----------------------+-------------------------+
        | Cooperative Scheduler                          |
        | 1 ms tick / time-triggered tasks               |
        +------+-----------+-----------+-----------+-----+
               |           |           |           |
               v           v           v           v
        +------+--+  +-----+----+  +---+-----+  +--+------+
        | ADC/DMA |  | DSP FFT  |  | COMM    |  | SAFETY  |
        | TRGO    |  | CMSIS    |  | UART    |  | Fault   |
        +----+----+  +-----+----+  +----+----+  +----+----+
             |             |            |            |
             v             v            v            v
        +----+-------------+------------+------------+----+
        | Shared System State                              |
        | dominant freq, health bitmap, fault counters     |
        +----------------------+---------------------------+
                               |
                               v
        +----------------------+---------------------------+
        | Watchdog + Safe-State Manager                    |
        | refresh only if all critical health flags OK     |
        +--------------------------------------------------+
```

---

## 6. Veri Akisi

### 6.1. Normal Veri Akisi

```text
Timer TRGO
-> ADC conversion
-> DMA writes adcDmaBuffer
-> HT/TC callback sets ready flag
-> DSP task copies ready half
-> DC removal + Hann window
-> CMSIS-DSP RFFT
-> magnitude spectrum
-> dominant frequency
-> telemetry packet + CRC32
-> UART DMA TX
```

### 6.2. Fault Veri Akisi

```text
Fault source
-> counter increments
-> fault manager classifies
-> transient: discard/retry
-> persistent: safe-state
-> catastrophic: safe-state + watchdog reset or controlled reset
```

### 6.3. Buffer Ownership Kurali

```text
DMA hangi buffer yarisina yaziyorsa CPU o yariya dokunmaz.
CPU sadece HT/TC ile hazir oldugu bildirilen yariyi isler.
ISR icinde uzun islem yoktur.
```

Bu kural ihlal edilirse FFT sonucu matematiksel olarak dogru gorunebilir ama veri tutarsiz oldugu icin sistem gecersizdir.

---

## 7. Gorev Modeli

Onerilen scheduler gorevleri:

| Gorev | Periyot | Sorumluluk |
| :--- | ---: | :--- |
| `Task_Heartbeat` | 10 ms | Sistem yasiyor marker'i |
| `Task_DspPipeline` | Event driven / 1 ms poll | Hazir ADC blogunu isle |
| `Task_Telemetry` | 100 ms | CRC'li UART paketi gonder |
| `Task_Display` | 250 ms | LCD veya terminal guncelle |
| `Task_Sensor` | 10-50 ms | Opsiyonel I2C/SPI sensor oku |
| `Task_FaultManager` | 1-10 ms | Fault taxonomy ve safe-state |
| `Task_Watchdog` | 20 ms hedef | Health OK ise watchdog refresh |

Kural:

```text
Her task kendi WCET degerini raporlamalidir.
Her kritik task health flag uretmelidir.
Watchdog refresh karari bu flag'lere baglidir.
```

### 7.1. Timing Budget ve Schedulability

Bu capstone'da "FFT deadline altinda" demek tek basina yeterli degildir. DSP gorevi disinda telemetry, display, fault manager, sensor ve watchdog gorevleri de ayni cooperative scheduler icinde calisir.

Temel zaman hesabi:

```text
Fs = 8000 Hz
FFT_SIZE = 1024
ADC_DMA_LENGTH = 2048 sample

HT event: ilk 1024 ornek hazir
TC event: ikinci 1024 ornek hazir

ready_block_interval = FFT_SIZE / Fs
                     = 1024 / 8000
                     = 128 ms
```

HT ve TC olaylari sistem genelinde sirayla 128 ms aralikla "islenebilir blok" uretir. Ayni marker pin icin HT pulse'lari kendi aralarinda 256 ms, TC pulse'lari kendi aralarinda 256 ms aralikla gorulur.

Ornek task set:

| Task | Period | Ornek WCET | Deadline | Utilization |
| :--- | ---: | ---: | ---: | ---: |
| `Task_DspPipeline` | 128 ms | 3.0 ms | 128 ms | 2.34% |
| `Task_Telemetry` | 100 ms | 0.5 ms | 100 ms | 0.50% |
| `Task_Display` | 250 ms | 1.0 ms | 250 ms | 0.40% |
| `Task_FaultManager` | 10 ms | 0.2 ms | 10 ms | 2.00% |
| `Task_Sensor` | 50 ms | 0.5 ms | 50 ms | 1.00% |
| `Task_Watchdog` | 20 ms | 0.1 ms | 20 ms | 0.50% |

Bu ornek degerlerle:

```text
Total utilization = 6.74%
```

Bu tablo teslimde olculen gercek WCET degerleriyle yeniden doldurulmalidir. Egitim hedefi:

```text
total_utilization < 30%
no missed deadline
no missed ADC block
watchdog refresh jitter acceptable
```

Cooperative scheduler'da ortalama CPU yukunun dusuk olmasi tek basina yeterli degildir. Tek bir task uzun surerse arkasindaki gorevleri geciktirir. Bu nedenle her task icin `lastCycles`, `maxCycles` ve deadline sonucu raporlanmalidir.

### 7.2. CPU Utilization Olcum Metodu

`total_utilization` sadece teorik tablodan gelmemelidir. Cooperative scheduler icinde `__WFI()` kullaniliyorsa basit idle counter yaniltici olabilir. Bu nedenle bir CPU active marker pini kullanilmalidir.

Onerilen marker:

```text
CPU_ACTIVE = PA1 veya bosta kalan herhangi bir GPIO
Scheduler task calistirirken HIGH
Idle / __WFI oncesi LOW
```

Logic analyzer duty-cycle olcumu:

```text
cpu_utilization_percent = CPU_ACTIVE duty cycle
```

Bu olcum, task WCET tablosuyla ayni mertebede olmalidir. Arada buyuk fark varsa blocking UART, LCD yazma, busy-wait veya beklenmeyen ISR yuku arastirilmalidir.

### 7.3. Safe-State Latency Tanimi

Bu dokumanda safe-state latency su zincir olarak olculur:

```text
FAULT_INJECT marker active
-> fault source detected
-> Task_FaultManager runs
-> Enter_Safe_State()
-> SAFE_STATE marker active
```

Hedef:

```text
FAULT_INJECT rising edge -> SAFE_STATE rising edge < 10 ms
```

Eger `Task_FaultManager` 10 ms periyotla calisiyorsa, en kotu durumda hata bir sonraki fault manager turunda yakalanir. Bu nedenle latency hedefi belirlenirken fault manager periyodu, scheduler jitter'i ve `Enter_Safe_State()` WCET'i birlikte dusunulmelidir.

---

## 8. Telemetri Paketi

### 8.1. Binary Paket Onerisi

```c
typedef struct
{
    uint16_t sync;
    uint16_t version;
    uint32_t sequence;
    uint32_t uptimeMs;
    float dominantFrequencyHz;
    float dominantMagnitude;
    uint32_t healthBitmap;
    uint16_t systemMode;
    uint16_t faultClass;
    uint16_t faultId;
    uint16_t reserved;
    uint32_t fftMaxCycles;
    uint32_t missedBlockCount;
    uint32_t crcErrorCount;
    uint32_t crc32;
} telemetry_packet_t;
```

Derleyici padding davranisi hedef platformda kontrol edilmelidir. Teslimde `sizeof(telemetry_packet_t)` raporlanir ve paketin 4 byte hizali oldugu dogrulanir. Donanimsal CRC kullanilacaksa byte stream dogrudan `HAL_CRC_Calculate()` fonksiyonuna verilmez; veri 32-bit word dizisine tanimli endian sirasi ile paketlenir.

Paket kurallari:

```text
sync = 0xA55A
version = 1
sequence her pakette artar
crc32, crc alani haric tum paket uzerinden hesaplanir
sizeof(packet) 4 byte'in kati olmalidir veya padding politikasi aciklanmalidir
UART TX bloklayici olmamalidir
```

CRC notlari:

```text
Kucuk telemetry paketinde CRC32 CPU yuku genellikle kritik degildir.
Yine de CRC_MARKER pulse genisligi olculmelidir.
Hardware CRC kullaniliyorsa endian, padding ve word alignment raporda belirtilmelidir.
CRC tum paket uzerinden, crc32 alani haric hesaplanmalidir.
```

### 8.2. Health Bitmap Onerisi

```text
bit0  clockOk
bit1  dwtOk
bit2  fpuOk
bit3  adcOk
bit4  dmaOk
bit5  dspOk
bit6  commOk
bit7  sensorOk
bit8  safetyOk
bit9  watchdogWindowOk
bit10 stackOk
bit11 resetCauseRead
```

---

## 9. Fault Taxonomy

| Fault | Sinif | Ornek Tetik | Beklenen Davranis |
| :--- | :--- | :--- | :--- |
| Tek UART CRC hatasi | Transient | Bozuk paket | Paket at, sayac artir |
| Ardisik CRC hatasi | Persistent aday | 5+ bozuk paket | Comm degraded veya safe-state |
| ADC overrun | Persistent | DMA yetisemiyor | Signal invalid, safe-state adayi |
| FFT deadline ihlali | Persistent | Yapay delay | `fftOverrunCount` artar |
| UART TX buffer full | Persistent aday | PC okumuyor veya TX kuyrugu dolu | Paket atma sayaci, degraded comm |
| I2C timeout | Persistent | Sensor kablosu kopuk | Recovery dene, olmazsa safe-state |
| I2C bus lock | Persistent | SDA low | 9-pulse bus clear |
| Combined CRC storm + DSP delay | Persistent/Catastrophic aday | Coklu fault injection | Watchdog health block veya safe-state |
| Stack canary ihlali | Catastrophic | Stack overflow | Safe-state + reset politikasi |
| HardFault | Catastrophic | Invalid access | Fault log + reset |
| Watchdog timeout | Catastrophic | Main loop lockup | Reset cause raporla |

---

## 10. Logic Analyzer Setup

| Sinyal | Pin | Anlam | Beklenen |
| :--- | :---: | :--- | :--- |
| MCO | PA8 | SYSCLK/170 dogrulama | 1 MHz |
| HEARTBEAT | PA5 | Main loop yasiyor | 10 ms pulse/toggle |
| CPU_ACTIVE | PA1 | Scheduler aktif/idle duty-cycle | Task calisirken HIGH |
| ADC_HT | PB10 | DMA half-transfer | Her 256 ms'de bir HT pulse, ayara gore |
| ADC_TC | PB11 | DMA transfer-complete | Her 256 ms'de bir TC pulse, ayara gore |
| FFT_START | PB13 | FFT baslangic | Hazir blokta pulse |
| FFT_DONE | PB14 | FFT bitis | START'tan sonra |
| WDG_REFRESH | PB15 | Watchdog refresh denemesi | 20 ms civari |
| SAFE_STATE | PA6 | Safe-state aktif | Fault aninda HIGH |
| CRC_MARKER | PA7 | CRC hesaplama suresi | Kisa pulse |
| ALARM | PB0 | Titresim alarm cikisi | Esik asildiginda HIGH |

Pinler kart pinout'una gore degistirilebilir. Rapor, kullanilan gercek pinleri gostermelidir.

PA5 notu: NUCLEO kartlarinda PA5 genellikle kullanici LED'i icin uygundur, fakat SPI1_SCK / Arduino D13 ile de cakisabilir. SPI sensor veya IMU kullaniliyorsa HEARTBEAT marker bosta kalan bir GPIO'ya tasinmalidir. Final raporda "debug marker pin map" ile "aktif peripheral pin map" birlikte kontrol edilmelidir.

---

## 11. CubeMX Konfigurasyonu

### 11.1. Clock

```text
SYSCLK = 170 MHz
MCO = SYSCLK / 170 = 1 MHz
```

### 11.2. Runtime Self Check, DWT ve FPU

Timing tablolari DWT Cycle Counter'a dayanir. CubeIDE SFRs ekraninda DWT her zaman gorunmeyebilir; bu, DWT'nin yok oldugu anlamina gelmez. Gerekirse manuel adresler Live Expressions'a eklenmelidir:

```text
DWT_CTRL  = 0xE0001000
DWT_CYCCNT = 0xE0001004
```

DWT baslatma iskeleti:

```c
static void DWT_CycleCounter_Init(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;

#if defined(DWT_LAR)
    DWT->LAR = 0xC5ACCE55U;
#endif

    DWT->CYCCNT = 0U;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
}
```

Eger CMSIS header dosyasinda `DWT->LAR` tanimli degilse bu satir kullanilmaz. Kritik dogrulama:

```text
DWT->CYCCNT calisma sirasinda artiyor mu?
```

Artmiyorsa WCET tablolari gecersizdir.

CMSIS-DSP `f32` fonksiyonlari icin FPU ve hard-float ayarlari kontrol edilmelidir:

```text
MCU: Cortex-M4F
FPU: FPv4-SP-D16
Float ABI: hard
Define: ARM_MATH_CM4
SCB->CPACR FPU access bits enabled
```

Runtime kontrol ornegi:

```c
static uint8_t FPU_IsEnabled(void)
{
    return ((SCB->CPACR & (0xFU << 20)) == (0xFU << 20)) ? 1U : 0U;
}
```

`FPU_IsEnabled()` 0 donerse FFT performans raporu gecersiz kabul edilir; float instruction calistiginda HardFault riski vardir.

### 11.3. ADC + DMA

```text
ADC resolution: 12-bit
External trigger: TIM TRGO
ADC channels: 1 channel baseline
ADC clock: CubeMX ayarina gore raporlanir
ADC sampling time: CubeMX ayarina gore raporlanir
DMA mode: Circular
DMA length: 2 * FFT_SIZE
Buffer type: static/global uint16_t
```

ADC conversion time teslimde hesaplanmalidir:

```text
adc_conversion_time = (sampling_cycles + conversion_cycles) / adc_clock_hz
sample_period = 1 / Fs = 125 us
```

STM32G4 12-bit ADC icin conversion cycle sayisi referans manual ve CubeMX ayarina gore kontrol edilmelidir. Ornek rapor formu:

| Parametre | Deger |
| :--- | ---: |
| ADC clock | |
| Sampling cycles | |
| Conversion cycles | |
| Toplam ADC cycles | |
| Conversion time us | |
| Sample period us | 125 |
| Kanal sayisi | 1 |

Conversion time, sample period icinde rahat kalmalidir. Birden fazla kanal eklenirse toplam scan suresi yeniden hesaplanmalidir.

### 11.4. Timer

Ornek:

```text
Timer clock = 170 MHz
PSC = 170 - 1
ARR = 125 - 1
Update rate = 8000 Hz
TRGO = Update Event
```

### 11.5. RAM Budget

Baslangic buffer butcesi:

| Buffer | Eleman | Tip | Yaklasik Boyut |
| :--- | ---: | :--- | ---: |
| `adcDmaBuffer` | 2048 | `uint16_t` | 4096 byte |
| `fftInput` | 1024 | `float32_t` | 4096 byte |
| `fftWindow` | 1024 | `float32_t` | 4096 byte |
| `fftOutput` | 1024 | `float32_t` | 4096 byte |
| `fftMagnitude` | 512 | `float32_t` | 2048 byte |
| `telemetry_packet_t` | 1 | struct | yaklasik 52-64 byte |
| System state/counters | 1 | struct | yaklasik 100 byte |

Toplam ana buffer kullanimi yaklasik 18-20 KB seviyesindedir. Stack, HAL handle'lari, UART ring buffer ve opsiyonel sensor buffer'lari ayrica hesaba katilmalidir. `.map` dosyasi final rapora eklenmelidir.

### 11.6. UART

```text
USART2 veya uygun UART
Baud: 115200 veya daha yuksek
RX: DMA + IDLE opsiyonel komut alimi
TX: DMA veya non-blocking ring buffer
```

NUCLEO-G491RE uzerinde USART2, ST-LINK Virtual COM Port icin sik kullanilan yoldur. UART terminali veri gostermiyorsa:

```text
USART pinleri CubeMX alternate function ile uyumlu mu?
ST-LINK VCP dogru COM port olarak gorunuyor mu?
Kartin solder bridge ayarlari secilen UART/VCP yolunu destekliyor mu?
SB17, SB18, SB22, SB23 gibi VCP kopruleri kart user manual'a gore kontrol edildi mi?
```

Bu kopru isimleri kart revizyonuna gore degisebilir; final raporda kullanilan kart revizyonu ve VCP yolu belirtilmelidir.

UART TX kuyrugu dolarsa sistem bloklanmamalidir. Beklenen davranis:

```text
txDropCount veya txQueueFullCount artar
telemetry task deadline'i bozulmaz
fault manager comm degraded karari verebilir
```

### 11.7. CRC

CRC peripheral kullanilacaksa byte/word alignment, endian ve padding raporda aciklanmalidir. Baslangicta yazilim CRC32 kabul edilebilir, fakat CRC marker suresi olculmelidir.

CRC karar tablosu:

| Yontem | Avantaj | Risk | Teslimde Kanit |
| :--- | :--- | :--- | :--- |
| Software CRC32 byte-stream | PC ile ayni sonucu almak kolay | CPU yuku biraz daha fazla | PC referans CRC ile ayni |
| Hardware CRC word-stream | Hizli | endian/padding/word length farki | Paket dump + word packing aciklamasi |

### 11.8. Watchdog

```text
IWDG veya WWDG
Refresh: sadece scheduler/fault manager health OK ise
ISR icinde refresh yok
Debug freeze ayari raporda belirtilir
```

Watchdog stratejisi raporda acik yazilmalidir:

```text
IWDG kullanildiysa: timeout ve refresh periyodu.
WWDG kullanildiysa: early refresh ve late refresh test sonucu.
Debug modunda freeze acik mi kapali mi?
Reset sonrasi recovery: reset cause okunur, fault log raporlanir, normal boot veya safe boot karari verilir.
```

---

## 12. Kod Iskeleti

### 12.1. Sistem Modlari

```c
typedef enum
{
    SYSTEM_MODE_BOOT = 0,
    SYSTEM_MODE_RUN,
    SYSTEM_MODE_DEGRADED,
    SYSTEM_MODE_SAFE_STATE
} system_mode_t;
```

### 12.2. Fault Siniflari

```c
typedef enum
{
    FAULT_CLASS_NONE = 0,
    FAULT_CLASS_TRANSIENT,
    FAULT_CLASS_PERSISTENT,
    FAULT_CLASS_CATASTROPHIC
} fault_class_t;
```

### 12.3. Runtime State

```c
typedef struct
{
    volatile system_mode_t mode;
    volatile fault_class_t faultClass;
    volatile uint16_t faultId;
    volatile uint32_t healthBitmap;
    volatile uint32_t missedBlockCount;
    volatile uint32_t fftOverrunCount;
    volatile uint32_t crcErrorCount;
    volatile uint32_t sensorTimeoutCount;
    volatile uint32_t watchdogRefreshCount;
    volatile uint32_t watchdogBlockedCount;
    volatile float dominantFrequencyHz;
    volatile float dominantMagnitude;
} system_state_t;
```

Concurrency notu:

```text
volatile, degiskenin optimize edilmesini engeller; atomiclik garantisi vermez.
ISR ve main/scheduler tarafindan ortak guncellenen counter'larda read-modify-write islemleri korunmalidir.
```

Ornek:

```c
static void Increment_MissedBlockCount(void)
{
    __disable_irq();
    systemState.missedBlockCount++;
    __enable_irq();
}
```

Alternatif olarak derleyici ve toolchain destekliyorsa atomic built-in kullanilabilir. Kritik bolge cok kisa tutulmalidir; uzun islem veya HAL cagrisi interrupt kapaliyken yapilmaz.

### 12.4. Main Loop Akisi

```c
int main(void)
{
    HAL_Init();
    SystemClock_Config();

    Runtime_Self_Check();
    Reset_Cause_Read();
    DWT_CycleCounter_Init();

    MX_GPIO_Init();
    MX_DMA_Init();
    MX_ADC1_Init();
    MX_TIM2_Init();
    MX_USART2_UART_Init();
    MX_CRC_Init();
    MX_IWDG_Init();

    App_Init();
    App_Start_Acquisition();

    while (1)
    {
        Scheduler_Run();
    }
}
```

---

## 13. Deney Akisi ve Build/Yukleme Sayisi

Bu capstone resmi olarak 6 asamada yapilacaktir.

| Yukleme | Firmware Adi | Ana Amac | Kanit |
| :---: | :--- | :--- | :--- |
| 1 | Product Skeleton | Scheduler, state, telemetry iskeleti | Heartbeat + boot packet |
| 2 | Acquisition Pipeline | ADC TRGO DMA ping-pong | HT/TC marker, sample rate |
| 3 | DSP Product Output | FFT dominant frequency | 500 Hz sonucu, FFT WCET |
| 4 | Telemetry + CRC | CRC'li paket gonderimi | CRC marker, packet counter |
| 5 | Fault Recovery | I2C/CRC/DSP fault taxonomy | fault counters, safe-state |
| 6 | Final Acceptance | Tum test senaryolari | final assessment table |

Her asama karta yuklenip olculmelidir. Tek seferde tum sistemi yazmak yerine entegrasyon riskleri kademeli kapatilmalidir.

---

## 14. Final Test Scenarios

### 14.1. Test 1 - Normal Calisma

Giris:

```text
500 Hz sine wave
Fs = 8000 Hz
FFT_SIZE = 1024
```

Beklenen:

```text
dominantFrequencyHz = 500 Hz +/- 10 Hz
missedBlockCount = 0
fftOverrunCount = 0
crcErrorCount = 0
systemMode = RUN
SAFE_STATE = LOW
```

### 14.2. Test 2 - Frekans Sweep

Giris:

```text
100 Hz, 500 Hz, 1000 Hz, 3000 Hz
```

Beklenen:

Her frekans icin dominant bin ve Hz degeri tolerans icinde raporlanir.

### 14.3. Test 3 - DSP Deadline Ihlali

Senaryo:

```text
FFT task icine kontrollu gecikme ekle
```

Beklenen:

```text
fftOverrunCount veya missedBlockCount artar
Fault class persistent adayi olur
Safe-state politikasi raporda aciklanir
```

### 14.4. Test 4 - UART CRC Hatasi

Senaryo:

```text
PC tarafindan CRC'si bozuk komut veya paket gonder
```

Beklenen:

```text
crcErrorCount artar
Tek hata reset uretmez
Transient fault olarak raporlanir
```

### 14.5. Test 5 - I2C Bus Lock

Senaryo:

```text
SDA hattini kisa sure GND'ye cek
```

Beklenen:

```text
Bus error tespit edilir
9-pulse recovery denenir
100 ms icinde sensor geri gelirse sistem RUN/DEGRADED devam eder
Recovery basarisizsa SAFE_STATE aktif olur
```

### 14.6. Test 6 - Watchdog Lockup

Senaryo:

```c
if (faultButtonPressed != 0U)
{
    while (1)
    {
    }
}
```

Beklenen:

```text
WDG_REFRESH pulse durur
Watchdog reset atar
Boot sonrasi reset cause IWDG/WWDG olarak raporlanir
```

### 14.7. Test 7 - Stack Overflow / Catastrophic Fault

Senaryo:

```text
Kontrollu stack canary ihlali veya test HardFault
```

Beklenen:

```text
Catastrophic fault olarak siniflandirilir
SAFE_STATE aktif olur
Reset/log politikasi uygulanir
```

### 14.8. Test 8 - ADC/DMA Error veya Overrun

Senaryo:

```text
ADC/DMA hata callback'i test modunda tetiklenir
veya sample rate/CPU load yapay olarak zorlanir
```

Beklenen:

```text
adcErrorCount veya dmaErrorCount artar
signal invalid olarak isaretlenir
Fault class persistent adayi olur
Normal veri gecersizken alarm/telemetry bunu bildirir
```

### 14.9. Test 9 - UART TX Buffer Full

Senaryo:

```text
UART TX kuyrugu kasten kucultulur veya PC tarafinda okuma durdurulur
```

Beklenen:

```text
Sistem blocking UART transmit icinde takilmaz
txQueueFullCount veya txDropCount artar
Telemetry task deadline'i bozulmaz
Comm degraded durumu raporlanir
```

### 14.10. Test 10 - Combined Fault

Senaryo:

```text
Ardisik CRC hatasi uretilirken DSP task icine kontrollu gecikme eklenir
```

Beklenen:

```text
crcErrorCount ve fftOverrunCount birlikte artar
Fault manager tekil hatalari ayri sayar
Health bitmap watchdog refresh kararini etkiler
Gerekirse watchdog refresh bloklanir veya safe-state aktif olur
```

---

## 15. Kabul Kriterleri

Capstone basarili sayilmak icin asagidaki kanitlar uretilmelidir:

1. MCO uzerinden clock dogrulamasi yapildi.
2. ADC sample rate fiziksel olarak dogrulandi.
3. DMA HT/TC marker'lari beklenen periyotta goruldu.
4. FFT sonucu 500 Hz sinyalde tolerans icinde.
5. FFT WCET DWT ile olculdu ve deadline altinda.
6. UART telemetri paketleri sequence ve CRC ile dogrulandi.
7. Normal calismada paket kaybi ve CRC hatasi 0.
8. Watchdog sadece health OK iken besleniyor.
9. Watchdog lockup testinde reset cause dogru raporlandi.
10. Tek CRC hatasi transient olarak ele alindi.
11. DSP overrun veya sensor timeout persistent fault olarak gorundu.
12. Safe-state marker fault aninda aktif oldu.
13. I2C bus recovery testi yapildi veya donanim yoksa simule edildi.
14. Stack/catastrophic fault politikasi raporda aciklandi.
15. Final assessment table dolduruldu.
16. Task schedulability tablosu gercek WCET degerleriyle dolduruldu.
17. ADC clock, sampling time ve conversion time raporlandi.
18. RAM budget ve `.map` dosyasi kontrol edildi.
19. UART TX buffer full testi blocking davranis olmadigini gosterdi.
20. Combined fault testinde fault manager davranisi raporlandi.
21. DWT CYCCNT'in arttigi manuel adres veya Live Expressions ile dogrulandi.
22. FPU hard-float ve `FPU_IsEnabled()` kontrolu raporlandi.
23. CPU_ACTIVE duty-cycle ile CPU utilization olculdu.
24. UART VCP/solder bridge yolu raporlandi.
25. Hardware CRC kullanildiysa word alignment ve endian politikasi raporlandi.
26. Safe-state latency `FAULT_INJECT -> SAFE_STATE` olarak olculdu.

---

## 16. Final Assessment Table

| Parametre | Hedef | Olculen | Durum |
| :--- | ---: | ---: | :---: |
| SYSCLK | 170 MHz | | |
| MCO output | 1 MHz | | |
| Sample rate | 8000 Hz | | |
| ADC jitter | < 1 us | | |
| FFT size | 1024 | | |
| Frequency resolution | 7.8125 Hz | | |
| 500 Hz error | < 10 Hz | | |
| FFT WCET | < 3 ms hedef | | |
| Deadline margin | > 0 | | |
| Total CPU utilization | < 30% | | |
| CPU_ACTIVE duty-cycle | < 30% | | |
| ADC conversion time | < sample period | | |
| Main buffer RAM | raporlanir | | |
| UART packet loss | 0 | | |
| UART TX full behavior | non-blocking | | |
| CRC error normal | 0 | | |
| Safe-state latency | fault inject -> PA6 < 10 ms | | |
| I2C recovery | < 100 ms | | |
| Watchdog reset cause | dogru | | |

---

## 17. Raporlanacak Degiskenler

Live Expressions icin onerilen liste:

```text
systemState.mode
systemState.faultClass
systemState.faultId
systemState.healthBitmap
systemState.dominantFrequencyHz
systemState.dominantMagnitude
systemState.missedBlockCount
systemState.fftOverrunCount
systemState.crcErrorCount
systemState.sensorTimeoutCount
systemState.watchdogRefreshCount
systemState.watchdogBlockedCount
adcErrorCount
dmaErrorCount
txQueueFullCount
txDropCount
lastResetCause
lastFftCycles
maxFftCycles
adcHalfCount
adcFullCount
uartTxSequence
```

---

## 18. Teslim Edilecekler

1. Final sistem blok diyagrami.
2. CubeMX pin/peripheral konfigurasyon ekran goruntuleri.
3. Logic analyzer goruntusu: MCO, ADC HT/TC, FFT start/done, watchdog, safe-state.
4. DWT timing tablosu ve `DWT->CYCCNT` artiyor kaniti.
5. Task schedulability tablosu: period, WCET, deadline, utilization.
6. CPU_ACTIVE duty-cycle logic analyzer olcumu.
7. FPU hard-float ve `FPU_IsEnabled()` kontrol notu.
8. ADC timing raporu: ADC clock, sampling cycles, conversion cycles, conversion time.
9. RAM budget ve `.map` dosyasi kontrol notu.
10. Frekans dogrulama tablosu.
11. UART telemetri paket formati, ornek paket ve VCP/solder bridge kontrol notu.
12. CRC dogrulama sonucu ve endian/alignment politikasi.
13. Fault taxonomy tablosu.
14. Fault injection test sonuclari.
15. Reset cause raporu.
16. Safe-state latency olcumu: `FAULT_INJECT -> SAFE_STATE`.
17. Final assessment table.
18. Kisa cevaplar.
19. Git commit mesaji:

```text
Week 11: Integrate vibration monitoring capstone with safety validation
```

---

## 19. Muhtemel Hatalar, Teshis ve Duzeltme

| Hata | Belirti | Muhtemel Sebep | Teshis | Duzeltme |
| :--- | :--- | :--- | :--- | :--- |
| Sistem baslar baslamaz reset | Watchdog erken | Timeout kisa veya init uzun | Reset cause | Watchdog init/refresh sirasini duzelt |
| FFT sonucu yanlis | Hz kaymis | Sample rate sabiti yanlis | Timer marker | `SAMPLE_RATE_HZ` ve timer ayarini esitle |
| Dominant 0 Hz | DC bin seciliyor | Offset kaldirilmadi | `fftMagnitude[0]` | DC removal uygula |
| DMA verisi bozuk | FFT karisik | Buffer ownership ihlali | HT/TC sayaclari | CPU sadece hazir yariyi islesin |
| CRC hep hatali | Endian/padding farki | CRC alan hesabi yanlis | Paket dump | CRC alani haric hesapla, format sabitle |
| UART sistemi yavaslatiyor | FFT deadline bozuluyor | Blocking transmit | GPIO marker | DMA TX veya ring buffer kullan |
| Safe-state gec geliyor | PA6 gec aktif | Fault manager periyodu uzun | DWT/marker | Fault manager periyodunu azalt |
| Watchdog lockup yakalamiyor | Reset yok | ISR icinde refresh | PB15 lockup sirasinda devam | Refresh'i scheduler sonuna tasi |
| I2C recovery calismiyor | BUSY takili | Pin open-drain/GPIO gecisi hatali | SCL/SDA analyzer | 9 pulse ve peripheral re-init sirasi |
| Sayac bazen hatali | Deger atliyor veya bozuluyor | ISR/main ortak `counter++` korunmuyor | Breakpoint, watch expression | Critical section veya atomic kullan |
| DWT timing hep 0 | WCET olcumleri bos | CYCCNT aktif degil veya DWT kilitli | `0xE0001004` artiyor mu | DWT init, gerekirse LAR unlock |
| FFT HardFault | `arm_rfft_fast_f32` sirasinda fault | FPU/CPACR veya float ABI yanlis | `SCB->CPACR`, build flags | hard-float ve FPU enable kontrolu |
| UART terminal bos | Paket yok | VCP yolu veya SB kopruleri uyumsuz | COM port, board manual | UART pin/SB ayarlarini kontrol et |
| CPU utilization belirsiz | Idle counter anlamsiz | `__WFI()` idle sayacini bozar | CPU_ACTIVE duty-cycle | PA1 marker ile olc |

---

## 20. Kendini Sina

1. Capstone'da neden tek bir urun hikayesi secmek, sadece checklist yapmaktan daha iyidir?
2. FFT sonucu dogru olsa bile neden sample rate fiziksel olarak dogrulanmalidir?
3. DMA buffer ownership ihlali nasil gizli ve zor yakalanan hata uretir?
4. Watchdog neden her task icinde degil, merkezi bir servis icinde beslenmelidir?
5. Tek CRC hatasinda reset atmak neden kotu bir availability kararidir?
6. Persistent sensor hatasi ile catastrophic stack hatasi arasindaki mimari fark nedir?
7. UART telemetri neden bloklayici olmamalidir?
8. Safe-state ile reset ayni sey midir?
9. Final assessment table neden "demo calisti" ifadesinden daha gucludur?
10. Bu sistemi gercek bir endustriyel urune cevirmek icin hangi ek sertifikasyon kanitlari gerekir?

---

## 21. Kalite Kontrol Listesi

- [ ] Clock ve MCO dogrulandi.
- [ ] DWT cycle counter calisiyor.
- [ ] DWT gerekirse manuel `0xE0001004` adresiyle dogrulandi.
- [ ] FPU/CMSIS-DSP ayarlari dogru.
- [ ] `FPU_IsEnabled()` veya `SCB->CPACR` kontrol edildi.
- [ ] ADC DMA circular mode aktif.
- [ ] Timer TRGO sample rate olculdu.
- [ ] HT/TC callback'leri sadece flag/marker guncelliyor.
- [ ] FFT ISR icinde calismiyor.
- [ ] FFT WCET deadline altinda.
- [ ] Task schedulability tablosu gercek olcumlerle dolduruldu.
- [ ] Total CPU utilization hesaplandi.
- [ ] CPU_ACTIVE marker duty-cycle ile CPU utilization olculdu.
- [ ] Dominant frequency en az 3 frekansta dogrulandi.
- [ ] UART telemetry non-blocking.
- [ ] USART/VCP pinleri ve gerekiyorsa solder bridge yolu kontrol edildi.
- [ ] UART TX buffer full testi yapildi.
- [ ] CRC32 paket uzerinde dogrulandi.
- [ ] CRC endian/alignment politikasi raporlandi.
- [ ] CRC marker pulse genisligi olculdu.
- [ ] Fault taxonomy kodda uygulanmis.
- [ ] Combined fault testi yapildi.
- [ ] Safe-state marker calisiyor.
- [ ] Safe-state latency `FAULT_INJECT -> SAFE_STATE` olarak olculdu.
- [ ] Watchdog ISR icinde beslenmiyor.
- [ ] WWDG kullanildiysa early/late refresh davranisi raporlandi.
- [ ] Debug freeze watchdog davranisi raporlandi.
- [ ] Watchdog reset cause raporlaniyor.
- [ ] I2C/SPI sensor fault veya simulasyonu test edildi.
- [ ] ADC clock/sampling/conversion time raporlandi.
- [ ] RAM budget ve `.map` dosyasi kontrol edildi.
- [ ] Final assessment table dolduruldu.

---

## 22. Ogrenilen Muhendislik Prensibi

Bu haftanin ana dersi sudur:

> Entegrasyon, calisan parcalari ayni projeye koymak degildir; bu parcalarin zamanlama, veri sahipligi, hata davranisi ve kanit uretme sozlesmelerini tek bir urun davranisinda birlestirmektir.

Profesyonel gomulu sistemde final demo, "ekranda 500 Hz yazdi" seviyesinde bitmez. Clock dogru mu, veri kaybi var mi, FFT zamaninda bitiyor mu, CRC paketleri bozuluyor mu, sensor kopunca sistem ne yapiyor, watchdog gercekten ana dongu sagligini mi izliyor; hepsi olculur ve raporlanir.

---

## 23. Gelistirme Onerileri

1. **Band-based Alarm Ekleyin**
   Dominant frekans yerine belirli frekans bandindaki enerjiye gore alarm uretin.

2. **Peak Interpolation Ekleyin**
   FFT bin cozunurlugunun altinda daha iyi frekans tahmini yapin.

3. **PC Dashboard Yazilimi Ekleyin**
   UART telemetriyi Python ile okuyup grafiklestirin.

4. **Persistent Fault Log Ekleyin**
   RTC backup register veya no-init RAM ile reset oncesi fault id saklayin.

5. **Power Mode Entegrasyonu Yapin**
   Ornekleme aralarinda STOP mode kullanip ortalama akimi olcun.

6. **FreeRTOS Karsilastirmasi Yapin**
   Ayni sistemi FreeRTOS task'lariyla kurup scheduler jitter ve watchdog stratejisini karsilastirin.

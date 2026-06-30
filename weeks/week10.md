# Week 10 - System Architecture, Watchdog ve Fault Recovery Lab

## 1. Kisa Ozet

Bu deneyde STM32G4 uzerinde sistemin hata aninda nasil davranacagi tasarlanacaktir. Ana hedef yalnizca watchdog'u acmak degildir. Hedef, hatalari siniflandiran, safe-state'e gecen, watchdog'u dogru yerde besleyen, reset sonrasi reset nedenini raporlayan ve hatali sistem davranisini olculebilir hale getiren bir fault recovery mimarisi kurmaktir.

Bu hafta uc temel soruya cevap aranir:

1. Sistem donarsa watchdog bunu kac milisaniyede yakalar?
2. Sistem cok hizli veya yanlis donguye girerse WWDG bunu yakalayabilir mi?
3. Her hata reset mi ister, yoksa transient / persistent / catastrophic ayrimi yapilmali midir?

Week10, Week7'deki bus recovery, Week8'deki donanim hizlandirici dogrulugu ve Week9'daki DSP pipeline hata sayaclarini tek bir hata yonetimi mimarisine baglar.

Ana muhendislik sorusu sudur:

> Sistem hatayi fark ettiginde kontrolsuzce reset mi atar, yoksa once guvenli duruma gecip nedenini kanitlayabilir mi?

---

## 2. On Kosullar ve Onceki Hafta Baglantisi

Bu deney ileri seviye bir sistem mimarisi deneyidir. Watchdog, reset flag'leri, safe-state, CRC, fault taxonomy, DWT/GPIO timing ve hata enjeksiyonu ayni deney icinde kullanilacaktir.

Baslamadan once ogrencinin sunlari biliyor olmasi gerekir:

- Week3'ten cooperative scheduler ve gorevlerin kisa kalmasi gerektigini.
- Week5'ten overrun sayaci ve safe-state davranisinin neden gerekli oldugunu.
- Week6'dan timing budget ve fault-state mantigini.
- Week7'den bus recovery ve ardisik hata sayaclariyla safe-state'e gecmeyi.
- Week9'dan DSP pipeline icin `signalInvalid`, `fftOverrunCount`, `adcErrorCount` gibi hata gorunurlugunu.
- STM32CubeIDE Debug perspective icinde Register View, Live Expressions, Call Stack ve reset sonrasi debug davranisini.

Bu hafta yeni odak sudur:

- Watchdog asla "her yerde beslenen" bir LED blink yardimcisi degildir.
- Watchdog, sistemin tum kritik gorevleri basariyla tamamladigi kanitlandiktan sonra beslenir.
- Reset sonrasi sistem neden reset attigini kaydetmeli ve raporlamalidir.

---

## 3. Teorik Arka Plan

### 3.1. Watchdog Nedir?

Watchdog, yazilimin belirli bir sure icinde "hala saglikliyim" demesini bekleyen donanimsal denetleyicidir. Yazilim bu sure icinde watchdog'u yenilemezse watchdog sistemi resetler.

Basit mantik:

```text
main loop saglikli calisir -> watchdog refresh edilir
main loop donar            -> refresh gelmez -> reset
```

Fakat profesyonel sistemde watchdog besleme karari sadece "kod bir yere geldi" demek degildir. Dogru karar:

```text
Tum kritik gorevler deadline icinde calisti mi?
ADC/DMA hata sayaci temiz mi?
DSP pipeline gecikti mi?
I2C/SPI recovery limiti asilmis mi?
Stack/FPU/DWT self-check saglikli mi?
```

Bu sorularin cevabi olumluysa watchdog beslenir.

### 3.2. IWDG ve WWDG Farki

STM32 tarafinda iki temel watchdog yaklasimi vardir:

| Watchdog | Clock Kaynagi | Ana Amac | Davranis |
| :--- | :--- | :--- | :--- |
| IWDG | LSI, bagimsiz clock | Sistem dondu mu? | Sure dolarsa reset |
| WWDG | APB clock | Sistem dogru hizda mi? | Cok erken veya cok gec refresh reset |

IWDG, ana clock bozulsa bile LSI ile calisabildigi icin son savunma hattidir. WWDG ise yazilimin sadece "yasiyor" olmasini degil, beklenen zaman penceresinde ilerlemesini denetler.

### 3.3. Window Watchdog Neden Onemli?

Basit watchdog su hatayi kacirabilir:

```text
while (1)
{
    HAL_IWDG_Refresh(&hiwdg);
}
```

Bu kod sonsuz dongudededir ama watchdog surekli beslendigi icin reset atmaz. WWDG burada fark yaratir. WWDG, sayaç belirli pencereye dusmeden once refresh edilirse "cok hizli refresh" olarak reset atabilir.

WWDG iki durumda reset uretebilir:

```text
1. Refresh cok erken yapildi.
2. Refresh cok gec yapildi veya hic yapilmadi.
```

### 3.4. Fault Taxonomy

Bu hafta hata tek bir kelime degildir. Hata siniflandirilir:

| Sinif | Anlam | Ornek | Davranis |
| :--- | :--- | :--- | :--- |
| Transient | Tekil/gecici hata | Tek UART CRC hatasi | Sayac artir, retry |
| Persistent | Ardisik veya kalici hata | Sensor kopuk, I2C recovery basarisiz | Safe-state |
| Catastrophic | Sistem guvenilir degil | Stack overflow, HardFault, watchdog timeout | Reset veya latched safe-state |

Bu ayrim gereksiz resetleri engeller. Her CRC hatasinda reset atan sistem kullanilabilir degildir; fakat stack bozulmasini retry ile gecistiren sistem guvenli degildir.

### 3.5. Safe-State Nedir?

Safe-state, sistemin normal islevini surduremedigi halde tehlikeli cikis uretmedigi durumdur.

Bu laboratuvarda gercek motor veya valf yoksa safe-state su anlama gelir:

```text
Timer / ADC DMA / PWM gibi aktif akislar durdurulur.
Hata pini aktif edilir.
Watchdog refresh durdurulabilir veya kontrollu reset beklenir.
Fault nedeni kalici degiskene veya backup alana kaydedilir.
Normal uygulama ciktilari gecersiz isaretlenir.
```

Gercek sistemde safe-state uygulamaya baglidir:

- Motor stop.
- PWM disable.
- Role ac.
- Valf kapat.
- Alarm aktif.
- Haberlesmede "degraded mode" bildir.

---

## 4. Gercek Hayat Onemi

Watchdog ve fault recovery, gomulu sistemin "son savunma hatti"dir.

- **Tibbi cihazlar:** Infuzyon pompasi kilitlenirse valfleri guvenli moda alip alarm vermelidir.
- **Otomotiv ECU:** Sensor verisi guvenilir degilse kontrol algoritmasi eski veriyle motoru surmemelidir.
- **Endustriyel otomasyon:** I2C sensor kilitlenince tum cihazi resetlemek yerine once yerel recovery denenmelidir.
- **Enerji sistemleri:** BMS veya inverter hatayi siniflandirip cikislari guvenli moda almalidir.
- **Uzay sistemleri:** Her transient hatada reset atmak gorev kaybi yaratabilir; fakat catastrophic hata reset gerektirir.

Bu deneyin gercek dersi sudur:

> Guvenilir sistem, hatasiz sistem degildir; hatayi tanimli sekilde yoneten sistemdir.

---

## 5. Sistem Mimarisi

Hedef mimari:

```text
                         STM32G491RE

        +------------------------------------------------+
        | Main Loop / Cooperative Scheduler              |
        |                                                |
        |  Task health flags                             |
        |  - adcTaskOk                                   |
        |  - dspTaskOk                                   |
        |  - commTaskOk                                  |
        |  - safetyTaskOk                                |
        +----------------------+-------------------------+
                               |
                               v
        +----------------------+-------------------------+
        | Fault Manager                                  |
        | transient / persistent / catastrophic          |
        | counters + thresholds                          |
        | safe-state decision                            |
        +----------------------+-------------------------+
                               |
                 +-------------+-------------+
                 |                           |
                 v                           v
        +------------------+        +--------------------+
        | Watchdog Service |        | Safe State Handler  |
        | IWDG / WWDG      |        | outputs disabled    |
        | refresh window   |        | fault latched       |
        +------------------+        +--------------------+
                 |
                 v
        +------------------+
        | Reset Cause Log  |
        | RCC_CSR flags    |
        | optional backup  |
        +------------------+
```

Watchdog service, fault manager'dan bagimsiz rastgele calismaz. Besleme karari fault manager sonucuna baglidir.

---

## 6. Veri ve Hata Akis Diyagrami

### 6.1. Normal Calisma Akisi

```text
Scheduler tick
-> ADC/DSP/COMM/SAFETY tasks run
-> each task reports health
-> Fault_Manager_Update()
-> all critical health OK
-> WWDG refresh window valid mi?
-> Watchdog_Service_Refresh()
```

### 6.2. Transient Hata Akisi

```text
UART CRC error
-> crcTransientCount++
-> packet discarded
-> no reset
-> watchdog refresh allowed if other critical tasks OK
```

### 6.3. Persistent Hata Akisi

```text
sensor timeout repeated 3 times
-> persistent fault
-> Enter_Safe_State()
-> outputs disabled
-> watchdog refresh policy selected
```

### 6.4. Catastrophic Hata Akisi

```text
HardFault / stack canary violation / watchdog timeout
-> fault cause latched
-> reset or stay in safe-state
-> on boot: reset cause read
-> telemetry/log reports cause
```

---

## 7. Zamanlama Analizi

### 7.1. Temel Metrikler

Bu deneyde su metrikler raporlanacaktir:

- **IWDG timeout:** Refresh gelmezse reset icin gecen sure.
- **WWDG refresh period:** Normal refresh araligi.
- **WWDG early refresh test:** Cok erken refresh reset uretiyor mu?
- **Fault detection latency:** Hata olusumu ile fault manager karari arasindaki sure.
- **Safe-state entry latency:** Hata karari ile safe-state marker aktif olana kadar sure.
- **Reset-to-log time:** Reset sonrasi reset nedeninin raporlanmasina kadar sure.
- **CRC check time:** Paket dogrulama suresi.
- **Watchdog service WCET:** Watchdog besleme karar fonksiyonunun suresi.

### 7.2. Ornek WWDG Zaman Penceresi

Lesson plan hedefi:

```text
WWDG refresh marker = her 20 ms civari
```

Bu deneyde egitim hedefi olarak:

```text
normal refresh period       = 20 ms
too-early refresh test      = 1 ms gibi cok erken deneme
too-late / lockup test      = while(1) ile refresh kesme
safe-state entry target     = < 10 ms
watchdog reset target       = olculen WWDG/IWDG ayarina gore raporlanir
```

Gercek WWDG timeout hesabi APB clock, prescaler, counter ve window degerlerine baglidir. CubeMX ayar ekranindaki hesap ile logic analyzer / reset testi sonucu karsilastirilmalidir.

Basit kontrol kurali:

```text
normal refresh period, WWDG izinli refresh penceresinin icinde kalmalidir.
1 ms gibi erken refresh denemesi pencere disinda kalip reset uretmelidir.
while(1) lockup testi refresh'i kesip timeout resetini uretmelidir.
```

WWDG icin CubeMX "Calculated timeout" alanini mutlaka kontrol edin. Formul aile ve HAL ayarina gore dokumandan dogrulanmalidir, fakat STM32G4 icin temel iliski sudur:

```text
WWDG timeout ~= (4096 x 2^WDGTB x counter adimi) / PCLK1
```

Bu nedenle sadece "20 ms'de bir refresh cagiriyorum" demek yeterli degildir. PCLK1, prescaler, counter ve window degerleri birlikte secilmezse sistem normal calismada bile erken/gec refresh nedeniyle reset dongusune girebilir.

### 7.3. Neden Watchdog ISR Icinde Beslenmez?

Eger watchdog bir timer interrupt icinde beslenirse main loop kilitlense bile interrupt calismaya devam edebilir:

```text
main loop stuck
timer ISR still runs
watchdog refreshed
system never resets
```

Bu nedenle watchdog besleme ana dongu veya scheduler sonunda, tum kritik gorevlerin tamamlandigi kanitlandiktan sonra yapilir.

---

## 8. Donanim, Register ve Bellek Davranisi

### 8.1. Reset Cause Register

STM32 tarafinda reset nedeni RCC reset flag'leriyle okunur. Aileye ve HAL surumune gore isimler degisebilir, fakat temel fikir sudur:

```text
RCC_CSR flags
-> IWDG reset?
-> WWDG reset?
-> PIN reset?
-> BOR/POR reset?
-> Software reset?
```

Boot basinda reset nedeni okunmali, bir degiskene kaydedilmeli, sonra flag'ler temizlenmelidir.

Ornek mimari:

```c
typedef enum
{
    RESET_CAUSE_UNKNOWN = 0,
    RESET_CAUSE_POWER_ON,
    RESET_CAUSE_PIN,
    RESET_CAUSE_SOFTWARE,
    RESET_CAUSE_IWDG,
    RESET_CAUSE_WWDG,
    RESET_CAUSE_BROWNOUT
} reset_cause_t;

static volatile reset_cause_t lastResetCause;
```

### 8.2. Reset Flag Okuma Iskeleti

HAL makrolari CubeG4 surumune gore farkli olabilir. Ogrenci kendi generated header dosyasindaki makro adlarini kontrol etmelidir.

```c
static reset_cause_t Detect_Reset_Cause(void)
{
    reset_cause_t cause = RESET_CAUSE_UNKNOWN;

    if (__HAL_RCC_GET_FLAG(RCC_FLAG_IWDGRST) != RESET)
    {
        cause = RESET_CAUSE_IWDG;
    }
    else if (__HAL_RCC_GET_FLAG(RCC_FLAG_WWDGRST) != RESET)
    {
        cause = RESET_CAUSE_WWDG;
    }
    else if (__HAL_RCC_GET_FLAG(RCC_FLAG_SFTRST) != RESET)
    {
        cause = RESET_CAUSE_SOFTWARE;
    }
    else if (__HAL_RCC_GET_FLAG(RCC_FLAG_PINRST) != RESET)
    {
        cause = RESET_CAUSE_PIN;
    }
    else if (__HAL_RCC_GET_FLAG(RCC_FLAG_BORRST) != RESET)
    {
        cause = RESET_CAUSE_BROWNOUT;
    }

    __HAL_RCC_CLEAR_RESET_FLAGS();

    return cause;
}
```

Reset nedeni temizlenmeden once kaydedilmelidir. Aksi halde boot sonrasi neden bilgisi kaybolur.

### 8.3. Fault Log Bellek Davranisi

Basit egitim surumunde fault nedeni volatile/global degiskenlerde tutulur. Reset sonrasi korunmasi isteniyorsa:

- RTC backup register kullanilabilir.
- No-init RAM bolgesi kullanilabilir.
- Flash'a yazma egitimde onerilmez; asiri yazma ve bloklama riski vardir.

Bu haftada minimum teslim kriteri RCC reset flag'lerini okumaktir. Kalici fault log ileri gelistirme olarak verilir.

### 8.4. DWT Cycle Counter Hazirligi

Safe-state latency ve CRC check time gibi kisa sureler `DWT->CYCCNT` ile olculecekse DWT sayaci once etkinlestirilmelidir. Debugger Register View icinde DWT her zaman gorunmeyebilir; bu durumda Live Expressions veya adres/register uzerinden kontrol yapilabilir.

Ornek baslatma iskeleti:

```c
static void DWT_CycleCounter_Init(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;

    DWT->CYCCNT = 0U;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
}
```

Bazi Cortex-M implementasyonlarinda DWT kilidini acmak gerekebilir. STM32G4/CMSIS header dosyaniz `DWT->LAR` alanini tanimliyor ve `CYCCNT` artmiyorsa, enable oncesi su satir denenebilir:

```c
DWT->LAR = 0xC5ACCE55;
```

Eger derleyici `DWT->LAR` alanini tanimlamiyorsa bu satir kullanilmamalidir; cihaz header dosyasina gore manuel adresle kontrol ancak ileri debug notu olarak ele alinmalidir. Kritik kontrol: `DWT->CYCCNT` calisma sirasinda artmiyorsa latency olcumleri gecersizdir.

---

## 9. NVIC ve Interrupt Akisi

### 9.1. Watchdog ve Interrupt Kurali

Kural:

- Watchdog ISR icinde beslenmez.
- Fault ISR icinde uzun recovery yapilmaz.
- ISR sadece flag ve kisa marker gunceller.
- Fault manager ana dongu/scheduler tarafinda karar verir.

### 9.2. WWDG Early Wakeup Interrupt

WWDG Early Wakeup Interrupt kullanilabilir, fakat bu deneyin temel rotasinda zorunlu degildir. Kullanilirsa:

```text
WWDG EWI
-> kisa fault snapshot
-> no printf
-> no long recovery
-> exit
```

EWI, reset oncesi son anda veri kaydetmek icin kullanilabilir. Fakat egitim rotasinda once polling/scheduler tabanli refresh dogrulanir.

---

## 10. Deneyin Amaci

Deney sonunda ogrenci sunlari aciklayabilmelidir:

- IWDG ve WWDG arasindaki farki.
- Watchdog'un neden ISR icinde beslenmemesi gerektigini.
- WWDG'nin cok erken ve cok gec refresh durumlarini nasil yakaladigini.
- Reset sonrasi reset nedeninin nasil okunacagini.
- Transient, persistent ve catastrophic hata ayrimini.
- Safe-state'in uygulamaya gore nasil tanimlanacagini.
- Her hatada reset atmanin neden profesyonel bir hata yonetimi olmadigini.

---

## 11. Basari Kriterleri

Deney basarili sayilmak icin su kanitlar uretilmelidir:

1. IWDG veya WWDG reset attiginda reset nedeni boot sonrasi dogru raporlanmalidir.
2. WWDG normal calismada pencere icinde beslenmelidir.
3. WWDG cok erken refresh denemesinde reset veya hata davranisi gostermelidir.
4. Ana dongu `while(1)` ile kilitlendiginde watchdog reset suresi olculmelidir.
5. Safe-state marker hata aninda aktif olmalidir.
6. Watchdog refresh marker PB15 uzerinde periyodik gorulmelidir.
7. Watchdog ISR icinde beslenmemelidir.
8. UART CRC hatasi transient olarak sayilmali, tek hatada reset atilmamalidir.
9. Ardisik sensor/DSP hatasi persistent olarak safe-state'e tasinmalidir.
10. Catastrophic hata reset veya latched safe-state politikasina baglanmalidir.

---

## 12. Gerekli Donanimlar

1. STM32 NUCLEO-G491RE veya IWDG/WWDG destekli uyumlu STM32G4 karti.
2. Logic analyzer veya osiloskop.
3. USB kablosu ve ST-LINK debug baglantisi.
4. Opsiyonel UART terminali.
5. Opsiyonel buton veya jumper fault injection icin.

Logic analyzer pinleri:

| Sinyal | Pin | Anlam |
| :--- | :---: | :--- |
| WWDG_REFRESH | PB15 | Watchdog refresh denemesi |
| SAFE_STATE | PA6 | Safe-state aktif |
| CRC_MARKER | PA7 | CRC kontrol suresi |
| HEARTBEAT | PA5 | Main loop yasiyor |
| FAULT_INJECT | PC13 | Kullanici butonu / fault tetik |

Pinler proje pinout'una gore uyarlanabilir. PA5 baska peripheral ile cakisiyorsa baska heartbeat pini secilmelidir.

---

## 13. Gerekli Yazilimlar

1. STM32CubeIDE / CubeMX.
2. Logic analyzer yazilimi.
3. Seri terminal.
4. Opsiyonel Python test araci: UART paket/CRC hata enjeksiyonu icin.

---

## 14. Deney Akisi ve Build/Yukleme Sayisi

Bu laboratuvar resmi olarak 5 ayri build ve karta yukleme ile yapilacaktir.

| Yukleme | Firmware Adi | Ana Amac | Olcum Ciktisi |
| :---: | :--- | :--- | :--- |
| 1 | Reset Cause Baseline | Reset flag okuma ve raporlama | `lastResetCause` |
| 2 | IWDG Timeout | Donma durumunda reset | Timeout suresi |
| 3 | WWDG Window | Erken/gec refresh testi | PB15 marker + reset cause |
| 4 | Fault Taxonomy | Transient/persistent/catastrophic ayrimi | fault counters + safe-state |
| 5 | Integrated Safety Loop | Tum kritik gorevler OK ise watchdog refresh | stability + fault injection |

---

## 15. CubeMX Konfigurasyonu

### 15.1. IWDG

IWDG etkinlestirilirse:

- Clock source: LSI.
- Prescaler ve reload hedef timeout'a gore secilir.
- Debug freeze davranisi kontrol edilir. Debug sirasinda watchdog durmuyorsa breakpoint reset uretebilir.

### 15.2. WWDG

WWDG etkinlestirilirse:

- Counter degeri.
- Window degeri.
- Prescaler.
- EWI opsiyonel.

Hedef:

```text
Normal refresh period yaklasik 20 ms
Erken refresh testinde reset veya fault
Gec refresh testinde reset
```

### 15.3. CRC

UART veya telemetry paketleri icin CRC peripheral etkinlestirilebilir. Baslangic icin yazilim CRC de kabul edilebilir; ancak lesson plan HW CRC check time marker istedigi icin CRC marker PA7 ile olculmelidir.

### 15.4. GPIO

- PB15 output: watchdog refresh marker.
- PA6 output: safe-state marker.
- PA7 output: CRC check marker.
- PA5 output: heartbeat.
- PC13 EXTI: fault injection.

---

## 16. Kod Iskeleti

### 16.1. Fault Tipleri

```c
typedef enum
{
    FAULT_CLASS_NONE = 0,
    FAULT_CLASS_TRANSIENT,
    FAULT_CLASS_PERSISTENT,
    FAULT_CLASS_CATASTROPHIC
} fault_class_t;

typedef enum
{
    SYSTEM_MODE_RUN = 0,
    SYSTEM_MODE_DEGRADED,
    SYSTEM_MODE_SAFE_STATE
} system_mode_t;

typedef enum
{
    FAULT_ID_NONE = 0,
    FAULT_ID_UART_CRC,
    FAULT_ID_SENSOR_TIMEOUT,
    FAULT_ID_DSP_OVERRUN,
    FAULT_ID_ADC_ERROR,
    FAULT_ID_STACK_CANARY,
    FAULT_ID_HARDFAULT,
    FAULT_ID_WATCHDOG_TEST
} fault_id_t;
```

### 16.2. Global Durumlar

```c
static volatile system_mode_t systemMode;
static volatile fault_class_t currentFaultClass;
static volatile fault_id_t lastFaultId;

static volatile uint32_t uartCrcErrorCount;
static volatile uint32_t sensorTimeoutCount;
static volatile uint32_t dspOverrunCount;
static volatile uint32_t adcErrorCount;
static volatile uint32_t catastrophicFaultCount;

static volatile uint32_t watchdogRefreshCount;
static volatile uint32_t watchdogRefreshBlockedCount;
static volatile uint32_t safeStateEntered;
static volatile uint32_t lastSafeStateCycles;
```

### 16.3. Health Flags

```c
typedef struct
{
    uint8_t schedulerOk;
    uint8_t adcOk;
    uint8_t dspOk;
    uint8_t commOk;
    uint8_t safetyOk;
} system_health_t;

static volatile system_health_t health;
```

Watchdog refresh icin tum kritik flag'ler OK olmalidir.

Health flag'ler kalici "bir kere OK oldu" bayragi gibi kullanilmamalidir. Her scheduler turunun basinda kritik flag'ler temizlenir, ilgili gorev zamaninda ve gecerli sonuc urettiyse kendi flag'ini set eder. Watchdog service sadece o turun sonunda olusan toplu saglik bilgisini dikkate alir.

Ornek akis:

```c
static void Health_BeginCycle(void)
{
    health.schedulerOk = 0U;
    health.adcOk = 0U;
    health.dspOk = 0U;
    health.commOk = 0U;
    health.safetyOk = 0U;
}

static void Scheduler_Run(void)
{
    Health_BeginCycle();

    health.schedulerOk = 1U;

    if (Adc_Task_Run() == 0U)    { health.adcOk = 1U; }
    if (Dsp_Task_Run() == 0U)    { health.dspOk = 1U; }
    if (Comm_Task_Run() == 0U)   { health.commOk = 1U; }
    if (Safety_Task_Run() == 0U) { health.safetyOk = 1U; }

    Fault_Manager_Update();
    Watchdog_Service_Run();
}
```

Alternatif olarak bu yapi tek bir `uint32_t healthBitmap` ile de tutulabilir. Onemli olan, watchdog refresh kararinin "bu turdaki" gorev basarilarina dayanmasidir.

---

## 17. Reset Cause Okuma

`main()` basinda ilk is reset nedenini okumak olmalidir:

```c
int main(void)
{
    HAL_Init();
    SystemClock_Config();

    lastResetCause = Detect_Reset_Cause();

    MX_GPIO_Init();
    MX_USART2_UART_Init();
    MX_CRC_Init();
    MX_IWDG_Init();
    MX_WWDG_Init();

    Report_Reset_Cause(lastResetCause);

    while (1)
    {
        Scheduler_Run();
    }
}
```

Eger watchdog init CubeMX tarafindan `MX_IWDG_Init()` icinde otomatik baslatiliyorsa, reset cause raporu ve sistem init suresi watchdog timeout'a gore tasarlanmalidir.

---

## 18. Watchdog Service

### 18.1. Refresh Karari

```c
static uint8_t System_Health_Is_Ok(void)
{
    uint8_t ok = 1U;

    if (health.schedulerOk == 0U) { ok = 0U; }
    if (health.adcOk == 0U)       { ok = 0U; }
    if (health.dspOk == 0U)       { ok = 0U; }
    if (health.commOk == 0U)      { ok = 0U; }
    if (health.safetyOk == 0U)    { ok = 0U; }
    if (systemMode == SYSTEM_MODE_SAFE_STATE) { ok = 0U; }

    return ok;
}
```

### 18.2. IWDG Refresh

```c
static void Watchdog_Service_Run(void)
{
    if (System_Health_Is_Ok() != 0U)
    {
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_15, GPIO_PIN_SET);
        HAL_IWDG_Refresh(&hiwdg);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_15, GPIO_PIN_RESET);
        watchdogRefreshCount++;
    }
    else
    {
        watchdogRefreshBlockedCount++;
    }
}
```

### 18.3. WWDG Refresh

WWDG refresh icin pencere kontrolu HAL/LL ve konfigürasyona gore degisir. Temel rota:

```c
static void WWDG_Service_Run(void)
{
    if (System_Health_Is_Ok() != 0U)
    {
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_15, GPIO_PIN_SET);
        HAL_WWDG_Refresh(&hwwdg);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_15, GPIO_PIN_RESET);
        watchdogRefreshCount++;
    }
    else
    {
        watchdogRefreshBlockedCount++;
    }
}
```

Kritik not: WWDG cok erken refresh edilirse reset uretir. Bu nedenle servis fonksiyonu scheduler icinde sabit ve olculmus periyotta cagrilmalidir.

---

## 19. Fault Manager

### 19.1. Hata Siniflandirma

```c
#define UART_CRC_TRANSIENT_LIMIT       5U
#define SENSOR_TIMEOUT_LIMIT           3U
#define DSP_OVERRUN_LIMIT              2U
#define ADC_ERROR_LIMIT                1U

static fault_class_t Classify_Fault(void)
{
    fault_class_t result = FAULT_CLASS_NONE;

    if (catastrophicFaultCount > 0U)
    {
        result = FAULT_CLASS_CATASTROPHIC;
    }
    else if ((sensorTimeoutCount >= SENSOR_TIMEOUT_LIMIT) ||
             (dspOverrunCount >= DSP_OVERRUN_LIMIT) ||
             (adcErrorCount >= ADC_ERROR_LIMIT))
    {
        result = FAULT_CLASS_PERSISTENT;
    }
    else if (uartCrcErrorCount > 0U)
    {
        result = FAULT_CLASS_TRANSIENT;
    }

    return result;
}
```

### 19.2. Fault Manager Update

```c
static void Fault_Manager_Update(void)
{
    currentFaultClass = Classify_Fault();

    switch (currentFaultClass)
    {
        case FAULT_CLASS_NONE:
            systemMode = SYSTEM_MODE_RUN;
            break;

        case FAULT_CLASS_TRANSIENT:
            systemMode = SYSTEM_MODE_RUN;
            break;

        case FAULT_CLASS_PERSISTENT:
            Enter_Safe_State(FAULT_ID_SENSOR_TIMEOUT);
            break;

        case FAULT_CLASS_CATASTROPHIC:
        default:
            Enter_Safe_State(lastFaultId);
            break;
    }
}
```

Gercek uygulamada persistent fault id, hangi sayacin limit astigina gore secilmelidir. Bu iskelet akisi gostermek icindir.

---

## 20. Safe-State Handler

```c
static void Enter_Safe_State(fault_id_t reason)
{
    uint32_t start = DWT->CYCCNT;

    lastFaultId = reason;
    systemMode = SYSTEM_MODE_SAFE_STATE;
    safeStateEntered = 1U;

    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_6, GPIO_PIN_SET);

    /* Uygulamaya gore aktif cikislar burada durdurulur. */
    /* HAL_TIM_PWM_Stop(...); */
    /* HAL_ADC_Stop_DMA(...); */

    lastSafeStateCycles = (uint32_t)(DWT->CYCCNT - start);
}
```

Safe-state icinde watchdog refresh politikasina karar verilmelidir:

| Politika | Davranis | Ne zaman |
| :--- | :--- | :--- |
| Refresh durdur | Watchdog reset atsın | Catastrophic veya recovery imkansiz |
| Refresh devam | Safe-state'te kal | Uygulama reset istemiyorsa |
| Yazilim reset | Kontrollu restart | Log alindiktan sonra |

Bu deneyde catastrophic testte refresh durdurularak watchdog resetinin olculmesi beklenir.

---

## 21. CRC ve Data Integrity

Week10 lesson plan, UART CRC hatalarini transient olarak ele almayi ister.

### 21.1. CRC Marker

```c
static uint32_t Check_Packet_Crc(const uint8_t *data, uint32_t length)
{
    uint32_t crc;

    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_7, GPIO_PIN_SET);

    /* HAL_CRC_Calculate kullanilacaksa word alignment ve length birimi kontrol edilmelidir. */
    crc = Software_Crc32(data, length);

    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_7, GPIO_PIN_RESET);

    return crc;
}
```

CRC peripheral kullanilacaksa `HAL_CRC_Calculate()` fonksiyonunun length parametresinin byte degil 32-bit word sayisi olarak kullanildigi kontrol edilmelidir. Veri hizali degilse once word buffer'a paketlenmeli veya yazilim CRC ile karsilastirmali dogrulama yapilmalidir.

Basit donanimsal CRC iskeleti:

```c
static uint32_t Check_Packet_Crc_Hw(const uint32_t *words, uint32_t wordCount)
{
    uint32_t crc;

    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_7, GPIO_PIN_SET);
    crc = HAL_CRC_Calculate(&hcrc, (uint32_t *)words, wordCount);
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_7, GPIO_PIN_RESET);

    return crc;
}
```

UART paketleri byte dizisi olarak geliyorsa padding, endian sirasi ve son eksik word davranisi raporda belirtilmelidir. Aksi halde yazilim CRC ve donanim CRC ayni pakette farkli sonuc uretebilir.

CRC hatasi:

```c
static void On_Uart_Crc_Error(void)
{
    uartCrcErrorCount++;
    lastFaultId = FAULT_ID_UART_CRC;
    currentFaultClass = FAULT_CLASS_TRANSIENT;
}
```

Tek CRC hatasi reset sebebi degildir. Paket atilir, sayac artar, sistem izlenir.

---

## 22. Adim Adim Uygulama

### 22.1. Yukleme 1 - Reset Cause Baseline

1. `Detect_Reset_Cause()` fonksiyonunu ekleyin.
2. Reset flag'lerini boot basinda okuyun.
3. UART veya Live Expressions ile `lastResetCause` degerini gosterin.
4. Pin reset, software reset ve power-on reset ayrimini deneyin.

### 22.2. Yukleme 2 - IWDG Timeout

1. IWDG'yi CubeMX ile etkinlestirin.
2. Normal main loop'ta watchdog'u sadece health OK ise besleyin.
3. PC13 butonuna basildiginda `while(1);` fault injection yapin.
4. Reset suresini logic analyzer heartbeat veya UART log ile olcun.
5. Boot sonrasi `RESET_CAUSE_IWDG` goruldugunu kanitlayin.

### 22.3. Yukleme 3 - WWDG Window

1. WWDG'yi pencere mantigiyla etkinlestirin.
2. Normalde PB15 marker ile 20 ms civari refresh yapin.
3. Cok erken refresh fault firmware'i yukleyin veya test modunu aktif edin.
4. Cok gec refresh icin main loop'u kilitleyin.
5. Boot sonrasi `RESET_CAUSE_WWDG` goruldugunu kanitlayin.

### 22.4. Yukleme 4 - Fault Taxonomy

1. UART CRC hatasini transient sayin.
2. Sensor timeout veya DSP overrun sayacini persistent limite getirin.
3. Safe-state marker PA6'nin aktif oldugunu gosterin.
4. Catastrophic fault icin stack canary veya yapay hard fault flag'i kullanin.
5. Hangi hatanin reset, hangisinin safe-state, hangisinin retry oldugunu tabloya yazin.

### 22.5. Yukleme 5 - Integrated Safety Loop

1. Scheduler gorevleri health flag uretsin.
2. Fault manager her dongude calissin.
3. Watchdog sadece tum kritik flag'ler OK ise beslensin.
4. Fault injection senaryolarini sirayla deneyin.
5. Reset cause ve safe-state latency tablolarini doldurun.

---

## 23. Debug Bolumu

### 23.1. Breakpoint

Breakpoint noktalar:

- `Detect_Reset_Cause()`
- `Watchdog_Service_Run()`
- `WWDG_Service_Run()`
- `Fault_Manager_Update()`
- `Enter_Safe_State()`
- `HAL_GPIO_EXTI_Callback()`
- `HardFault_Handler()` test icin

### 23.2. Register View

Izlenecek alanlar:

```text
RCC->CSR reset flags
IWDG registers
WWDG registers
GPIO ODR for PB15/PA6/PA7
DWT->CYCCNT
NVIC pending/active interrupt states
```

### 23.3. Live Expressions

```text
lastResetCause
systemMode
currentFaultClass
lastFaultId
uartCrcErrorCount
sensorTimeoutCount
dspOverrunCount
adcErrorCount
catastrophicFaultCount
watchdogRefreshCount
watchdogRefreshBlockedCount
safeStateEntered
lastSafeStateCycles
health.schedulerOk
health.adcOk
health.dspOk
health.commOk
health.safetyOk
```

### 23.4. Call Stack

Watchdog resetten sonra call stack korunmaz. Bu nedenle reset nedeni register flag'leriyle bulunur. HardFault testinde ise reset atmadan once breakpoint ile call stack incelenebilir.

---

## 24. Performans ve Kaynak Kullanimi

### 24.1. Safe-State Latency

```text
safe_state_time_us = lastSafeStateCycles / 170
```

### 24.2. Watchdog Refresh Periyodu

PB15 marker'lari arasi sure logic analyzer ile olculur:

```text
refresh_period_ms = PB15 rising edge to next PB15 rising edge
```

### 24.3. CRC Check Time

PA7 pulse genisligi:

```text
crc_time_us = PA7 pulse width
```

### 24.4. Reset Timeout

Fault injection buton marker'i ile boot sonrasi ilk heartbeat arasindaki sure:

```text
watchdog_reset_time = reset_event_time - fault_injection_time
```

Bu sure IWDG/WWDG ayarlariyla uyumlu olmalidir.

---

## 25. Beklenen Ciktilar

Normal calismada:

- PB15 her 20 ms civari pulse uretir.
- PA6 safe-state marker 0 kalir.
- `watchdogRefreshCount` artar.
- `watchdogRefreshBlockedCount` 0 kalir.
- `currentFaultClass == FAULT_CLASS_NONE`.

Transient CRC hatasinda:

- `uartCrcErrorCount` artar.
- Reset olmaz.
- Safe-state'e gecilmez.

Persistent hatada:

- `systemMode == SYSTEM_MODE_SAFE_STATE`.
- PA6 aktif olur.
- Watchdog refresh politikasi raporda aciklanir.

Catastrophic veya lockup testinde:

- Watchdog reset atar.
- Boot sonrasi reset nedeni IWDG veya WWDG olarak raporlanir.

---

## 26. Fault Senaryolari

### 26.1. Fault 1 - Main Loop Lockup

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

- PB15 refresh pulse durur.
- Watchdog timeout sonrasi reset olur.
- Boot sonrasi reset nedeni IWDG/WWDG olarak okunur.

### 26.2. Fault 2 - WWDG Early Refresh

Senaryo:

- WWDG refresh fonksiyonunu bilerek cok sik cagir.

Beklenen:

- WWDG erken refresh nedeniyle reset uretir.
- Reset nedeni WWDG olarak raporlanir.

### 26.3. Fault 3 - UART CRC Hatalari

Senaryo:

- UART paket CRC alanini bilerek boz.

Beklenen:

- `uartCrcErrorCount` artar.
- Tek hata reset atmaz.
- Ardisik hata limiti asilirsa degraded veya safe-state karari raporlanir.

### 26.4. Fault 4 - DSP Overrun

Senaryo:

- Week9 FFT pipeline icinde yapay gecikme ekle.

Beklenen:

- `dspOverrunCount` artar.
- Limit asilinca persistent fault ve safe-state.

### 26.5. Fault 5 - Catastrophic Fault

Senaryo:

- Stack canary ihlali veya kontrollu HardFault.

Beklenen:

- Catastrophic sinif.
- Safe-state veya watchdog reset.
- Reset/log politikasi aciklanir.

---

## 27. Muhtemel Hatalar, Teshis ve Duzeltme

| Hata | Belirti | Muhtemel Sebep | Teshis | Duzeltme |
| :--- | :--- | :--- | :--- | :--- |
| Watchdog surekli resetliyor | Boot tamamlanmadan reset | Timeout cok kisa veya init uzun | Reset cause, PB15 yok | Timeout'u artir, init sirasini kisalt |
| Watchdog hic resetlemiyor | Lockup testinde reset yok | Watchdog ISR/timer icinde besleniyor | PB15 lockup sirasinda devam ediyor | Refresh'i scheduler sonuna tasi |
| WWDG erken reset | Normal calismada reset | Refresh pencerenin disinda | PB15 periyodu, WWDG counter | Scheduler periyodunu ve WWDG window'u ayarla |
| Reset nedeni bilinmiyor | `UNKNOWN` | Flag gec okunuyor veya temizlenmis | RCC_CSR breakpoint | Boot basinda oku, sonra temizle |
| Safe-state gec kalıyor | PA6 gec aktif | Fault manager seyrek calisiyor | DWT/logic analyzer | Fault manager periyodunu artir |
| CRC hatasinda reset | Tek paket hatasi sistemi resetliyor | Transient/persistent ayrimi yok | fault counters | CRC hatasini transient yap |
| Debug sirasinda reset | Breakpointte watchdog calisiyor | Debug freeze ayari yok | CubeMX debug settings | Debug freeze etkinlestir veya watchdog'u test modunda ayarla |

---

## 28. Duzeltme Yontemleri

1. Watchdog refresh'i tek bir servis fonksiyonunda topla.
2. Watchdog'u ISR icinde besleme.
3. Reset cause bilgisini boot basinda oku.
4. Fault taxonomy olmadan safe-state karari verme.
5. Transient hata icin retry/sayac kullan.
6. Persistent hata icin safe-state kullan.
7. Catastrophic hata icin reset veya latched safe-state politikasi tanimla.
8. Logic analyzer ile PB15/PA6/PA7 marker'larini kanitla.

---

## 29. Dogrulama ve Kanitlama

| Iddia | Kanit Araci |
| :--- | :--- |
| Watchdog pencere icinde besleniyor | PB15 marker |
| Watchdog lockup yakaliyor | `while(1)` testi + reset cause |
| WWDG erken refresh yakaliyor | early refresh testi |
| Reset nedeni okunuyor | `lastResetCause` Live Expressions |
| Safe-state calisiyor | PA6 marker + `safeStateEntered` |
| CRC transient | `uartCrcErrorCount`, reset yok |
| Persistent fault safe-state | sensor/DSP hata limiti |
| Watchdog ISR icinde beslenmiyor | kod inceleme + lockup testi |

---

## 30. Olcum Tablolari

### 30.1. Watchdog Timing

| Test | Hedef | Olculen | Reset Cause | Durum |
| :--- | ---: | ---: | :--- | :---: |
| IWDG lockup | | | | |
| WWDG late refresh | | | | |
| WWDG early refresh | | | | |

### 30.2. Safe-State Latency

| Fault | Fault Class | PA6 Latency us | Watchdog Policy | Sonuc |
| :--- | :--- | ---: | :--- | :--- |
| UART CRC | Transient | | Refresh devam | |
| Sensor timeout | Persistent | | Uygulamaya gore | |
| DSP overrun | Persistent | | Uygulamaya gore | |
| HardFault | Catastrophic | | Reset | |

### 30.3. Reset Cause

| Senaryo | Beklenen | Olculen `lastResetCause` | Durum |
| :--- | :--- | :--- | :---: |
| Power cycle | POWER_ON/BOR | | |
| NRST butonu | PIN | | |
| Software reset | SOFTWARE | | |
| IWDG timeout | IWDG | | |
| WWDG timeout | WWDG | | |

### 30.4. CRC ve Fault Sayaclari

| Test | CRC Error | Sensor Timeout | DSP Overrun | Fault Class | Reset? |
| :--- | ---: | ---: | ---: | :--- | :---: |
| Normal | 0 | 0 | 0 | None | No |
| Tek CRC | 1 | 0 | 0 | Transient | No |
| Sensor kopuk | | | | Persistent | No/Safe |
| Lockup | | | | Catastrophic | Yes |

---

## 31. Teslim Edilecekler

1. Reset cause okuma kodu ve Live Expressions ekran goruntusu.
2. IWDG lockup test sonucu: reset suresi ve reset cause.
3. WWDG normal refresh marker goruntusu: PB15 periyodu.
4. WWDG early refresh veya late refresh test sonucu.
5. Safe-state marker goruntusu: PA6 latency.
6. CRC check marker goruntusu: PA7 pulse width.
7. Fault taxonomy tablosu: transient/persistent/catastrophic.
8. Watchdog'un ISR icinde beslenmedigini gosteren kod notu.
9. Fault injection testleri ve sayaç ekran goruntuleri.
10. Kisa cevaplar.
11. Git commit mesaji:

```text
Week 10: Implement watchdog-supervised fault recovery and safe-state handling
```

---

## 32. Lesson Plan Kapsama Kontrolu

- [x] **Learning objective karsilandi:** Sistem kilitlense bile watchdog ve safe-state mimarisiyle toparlanma hedeflendi.
- [x] **IWDG kapsandi:** Lockup durumunda reset ve reset cause kaniti eklendi.
- [x] **WWDG kapsandi:** Erken/gec refresh penceresi ve PB15 marker eklendi.
- [x] **Fault taxonomy kapsandi:** Transient, persistent, catastrophic ayrimi kod iskeletiyle verildi.
- [x] **Safe State kapsandi:** PA6 marker ve aktif cikislarin durdurulmasi tanimlandi.
- [x] **CRC transient kapsandi:** UART CRC hatasi reset degil transient sayac olarak ele alindi.
- [x] **Power budget baglantisi kapsandi:** Watchdog/safety gorevlerinin run/sleep tasarimina etkisi not edildi.
- [x] **Logic analyzer kapsandi:** PB15, PA6, PA7 marker'lari verildi.
- [x] **Minimum verification kapsandi:** Reset sonrasi reset nedeni raporlama teslim kriteri yapildi.
- [x] **Fault injection kapsandi:** `while(1)`, early refresh, CRC error, DSP overrun ve catastrophic fault senaryolari eklendi.

---

## 33. Ogrenilen Muhendislik Prensibi

Bu deneyin ana dersi sudur:

> Watchdog, kotu tasarlanmis yazilimi gizleyen bir reset dugmesi degildir; sistem sagligini kanitlayan son denetim halkasidir.

Profesyonel sistem watchdog'u her yerde beslemez. Once sistem gorevlerinin dogru zamanda calistigini, hata sayaclarinin limit asmadigini ve cikislarin guvenli oldugunu kontrol eder. Sonra watchdog'u besler. Hata varsa once siniflandirir, sonra retry, safe-state veya reset politikasini uygular.

---

## 34. Teknik Terimler Sozlugu

| Terim | Tanim |
| :--- | :--- |
| IWDG | Independent Watchdog, LSI ile calisan bagimsiz watchdog |
| WWDG | Window Watchdog, erken/gec refresh durumlarini denetleyen watchdog |
| Refresh | Watchdog sayacini yeniden yukleme islemi |
| Window | WWDG refresh icin izin verilen zaman araligi |
| Reset cause | Resetin neden olustugunu gosteren donanim flag bilgisi |
| Safe-state | Hata durumunda cikislarin guvenli moda alinmasi |
| Transient fault | Gecici hata |
| Persistent fault | Ardisik/kalici hata |
| Catastrophic fault | Sistem guvenilirligini bozan kritik hata |
| CRC | Veri butunlugunu kontrol etmek icin kullanilan hata algilama kodu |
| EWI | WWDG Early Wakeup Interrupt |

---

## 35. Kendini Sina

1. Watchdog neden ISR icinde beslenmemelidir?
2. IWDG ve WWDG arasindaki en kritik fark nedir?
3. WWDG hangi iki durumda reset uretir?
4. Tek UART CRC hatasinda neden reset atmak dogru degildir?
5. Persistent sensor hatasi neden safe-state'e gitmelidir?
6. Reset cause flag'leri neden boot basinda okunmalidir?
7. Safe-state ile reset ayni sey midir?
8. Watchdog refresh marker'i logic analyzer'da neyi kanitlar?
9. Debug breakpoint kullanirken watchdog neden sorun cikarabilir?
10. Catastrophic fault ile transient fault arasindaki mimari fark nedir?

---

## 36. Kalite Kontrol Listesi

- [ ] Reset cause boot basinda okunuyor.
- [ ] Reset flag'leri okunduktan sonra temizleniyor.
- [ ] Watchdog ISR icinde beslenmiyor.
- [ ] Watchdog sadece health OK ise besleniyor.
- [ ] PB15 refresh marker gorunuyor.
- [ ] IWDG lockup testi yapildi.
- [ ] WWDG early refresh testi yapildi.
- [ ] WWDG late/lockup testi yapildi.
- [ ] PA6 safe-state marker calisiyor.
- [ ] PA7 CRC marker calisiyor.
- [ ] UART CRC hatasi transient sayiliyor.
- [ ] Persistent fault safe-state'e gidiyor.
- [ ] Catastrophic fault reset veya latched safe-state politikasina baglandi.
- [ ] `lastResetCause` Live Expressions'ta goruluyor.
- [ ] Fault taxonomy tablosu dolduruldu.
- [ ] Lesson plan kapsama kontrolu tamamlandi.

---

## 37. Resmi Dokumantasyon Referanslari

1. **STM32G4 Reference Manual (RM0440):** IWDG, WWDG, RCC reset flags, CRC peripheral ve GPIO davranislari.
2. **STM32G4 HAL Driver Documentation (UM2570):** IWDG/WWDG HAL init/refresh fonksiyonlari ve CRC HAL kullanimi.
3. **ARM Cortex-M4 Programming Manual (PM0214):** Exception, HardFault, NVIC ve debug davranisi.
4. **NUCLEO-G491RE Board User Manual:** Pin mapping, user button, LD2 ve ST-LINK debug baglantilari.

---

## 38. Gelistirme Onerileri

1. **Backup Register Fault Log Ekleyin**
   Reset oncesi fault id bilgisini RTC backup register'a yazip boot sonrasi okuyun.

2. **Debug Freeze Davranisini Karsilastirin**
   Debug sirasinda watchdog freeze acik/kapali iken breakpoint davranisini test edin.

3. **Health Bitmap Telemetri Ekleyin**
   Her gorevin health flag'lerini tek bir 32-bit bitmap olarak UART'a gonderin.

4. **CRC Hardware Kullanimi Ekleyin**
   Yazilim CRC yerine CRC peripheral ile paket dogrulama yapin ve PA7 pulse genisligini karsilastirin.

5. **Power Mode Entegrasyonu**
   RUN/STOP duty cycle ile watchdog refresh ve wake-up stratejisini birlikte tasarlayin.

6. **Week11 Final Projesine Baglayin**
   ADC FFT pipeline, I2C recovery, WWDG ve CRC telemetry tek sistemde birlestirilsin.

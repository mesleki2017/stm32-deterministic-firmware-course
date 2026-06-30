# Week 7 - High-Speed Interfaces ve I2C Bus Recovery Lab

## 1. Kisa Ozet

Bu deneyde STM32 NUCLEO-G491RE uzerinde iki farkli haberlesme problemi incelenecektir:

1. SPI uzerinden yuksek hizli veri transferinin DMA ile CPU'yu bloklamadan yapilmasi.
2. I2C hattinin kilitlenmesi durumunda sistemin sonsuz beklemeye girmeden hatayi algilamasi, SCL hattina manuel 9 clock darbesi uretmesi, bus'i temizlemesi ve I2C peripheral'ini yeniden baslatmasi.

Bu hafta sadece sensorden veri okumak hedef degildir. Hedef, haberlesme hattinin bozuldugu durumda sistemin nasil davrandigini olcmek ve kanitlamaktir.

Ana muhendislik sorusu sudur:

> Dis dunyaya bagli bir bus kilitlenirse firmware donar mi, yoksa hatayi siniflandirip kontrollu sekilde toparlanir mi?

Week 7, onceki haftalarda kurulan non-blocking, DMA, timing budget ve fault-state disiplinini haberlesme periferiklerine tasir.

---

## 2. On Kosullar ve Onceki Hafta Baglantisi

Bu deney ileri seviye bir deneydir. SPI, I2C, DMA, NVIC, register view ve logic analyzer ayni deney icinde kullanilacaktir.

Baslamadan once ogrencinin sunlari biliyor olmasi gerekir:

- Week 2'den non-blocking haberlesme mantigi ve bloklayan HAL cagrisinin sistem davranisina etkisi.
- Week 3'ten ana dongu / scheduler icinde kisa ve olculebilir gorev tasarimi.
- Week 4 ve Week 5'ten DMA'nin CPU yerine veri tasimasi, half/full callback mantigi ve overrun sayaclari.
- Week 6'dan DWT Cycle Counter, GPIO marker ve timing budget ile davranis kanitlama.
- STM32CubeIDE Debug perspective icinde Register View, Live Expressions, Memory View ve Call Stack kullanimi.
- Logic analyzer ile SPI SCK, I2C SCL/SDA ve GPIO marker sinyallerini birlikte izleme.

Bu hafta onceki konular tekrar ders gibi anlatilmayacaktir. DMA, GPIO marker, DWT ve fault-state kavramlari dogrudan haberlesme dayanikliligi icin kullanilacaktir.

---

## 3. Teorik Arka Plan

### 3.1. SPI ve I2C Ayni Problem Degildir

SPI ve I2C dis dunyadaki sensorlerle haberlesmek icin kullanilir; ancak hata davranislari cok farklidir.

SPI genellikle master tarafindan uretilen clock ve ayri chip select hattiyla calisir. Master clock uretmezse bus sessizdir. Bir slave cevap vermezse MISO hatti anlamsiz veri veya sabit seviye uretebilir; fakat bus cogu zaman fiziksel olarak kilitlenmez. Chip select pini yukari cekilerek transfer sonlandirilabilir.

I2C ise open-drain hatlar ve pull-up direncleriyle calisir. SDA veya SCL hattini herhangi bir cihaz low seviyede tutabilir. Eger bir slave cihaz veri gonderirken yarim kalir ve SDA low seviyede kalirsa master yeni START uretmek istese bile bus busy gorunebilir. Bu durumda yazilim yalnizca tekrar deneme yaparsa sonsuz HAL_BUSY veya HAL_TIMEOUT dongusune girebilir.

Bu nedenle Week 7'nin ana ayrimi sudur:

```text
SPI problemi: Transfer hatasi veya gecersiz veri.
I2C problemi: Paylasimli bus fiziksel olarak busy/locked durumda kalabilir.
```

### 3.2. I2C Bus Neden Kilitlenir?

I2C hattinin kilitlenmesine neden olabilecek durumlar:

- Slave cihaz veri biti gonderirken sistem resetlenir ve SDA low kalir.
- Kablo temassizligi veya gurultu bir clock kenarini kacirir.
- Master transferi yarida keser, slave ACK/NACK fazinda bekler.
- Pull-up direncleri cok zayif veya hat kapasitansi cok yuksektir.
- Yanlis voltaj seviyesi veya kisa devre SDA/SCL hattini low seviyeye zorlar.

I2C bus recovery algoritmasi bu durumda slave'in ic state machine'ini bitirmeyi hedefler. SCL hattina manuel clock darbeleri verilerek slave'in kalan bitleri tamamlamasi saglanir. 9 clock kullanilmasinin nedeni, 8 veri biti ve 1 ACK/NACK fazinin tamamlanmasidir.

### 3.3. STM32G4 I2C Register Notu

Lesson plan icinde `SR2 BUSY` ifadesi gecmektedir. Bu ifade eski STM32 ailelerinde kullanilan register adlandirmasidir. STM32G4 ailesinde I2C durum bayraklari `I2C_ISR` register'i icindedir.

Bu deneyde kontrol edilecek temel flag ve durum bitleri:

| Hata / istisna biti | Anlam |
| :--- | :--- |
| `I2C_ISR.BERR` | Bus error |
| `I2C_ISR.ARLO` | Arbitration lost |
| `I2C_ISR.NACKF` | Slave NACK verdi |

| Durum / akis biti | Anlam |
| :--- | :--- |
| `I2C_ISR.BUSY` | Bus mesgul. Normal transfer sirasinda da 1 olabilir; timeout veya SDA low ile birlikte yorumlanir |
| `I2C_ISR.STOPF` | STOP algilandi |
| `I2C_ISR.TC` | Transfer complete. Programlanan byte sayisi bitti; tek basina hata degildir |
| `I2C_ISR.TCR` | Transfer complete reload. Reload gereken normal transfer akis bitidir; tek basina hata degildir |
| `I2C_ICR` | Hata ve olay flag'lerini temizlemek icin kullanilir |

Bu ayrim onemlidir. Yanlis register adi ile debug yapmak, ogrencinin dogru flag'i bulamamasina neden olur. Ayni sekilde `TC` veya `TCR` bitlerini hata flag'i sanmak da yanlis teshise yol acar; recovery karari bu bitlere tek basina bakilarak verilmemelidir.

---

## 4. Gercek Hayat Onemi

I2C ve SPI hatalari laboratuvarda kucuk bir sensor okumasi gibi gorunebilir; endustride ise sistemin guvenilirligini dogrudan belirler.

- **CubeSat ve uzay sistemleri:** Radyasyon etkisiyle sensorler ve bus state machine'leri beklenmedik durumda kalabilir. Tum uyduyu resetlemek yerine yalnizca kilitlenen bus'i kurtarmak gerekir.
- **Otomotiv ECU:** I2C uzerinden okunan sicaklik veya akim sensoru kilitlenirse kontrol algoritmasi eski veriye guvenmemelidir.
- **Endustriyel otomasyon:** Uzun kablolar, motor suruculeri ve kontaktorler I2C/SPI hatlarina gurultu bindirebilir. Sistem donarsa uretim hatti durur.
- **Medikal cihazlar:** Sensor bus hatasi sessiz kalirsa hasta izleme veya dozajlama yanlis veriye dayanabilir.
- **Enerji sistemleri:** BMS ve guc elektroniği kartlarinda haberlesme hatasi safe-state'e tasinmazsa yanlis koruma kararlari alinabilir.

Bu deneyin gercek dersi sudur:

> Haberlesme protokolu bilmek yetmez. Protokol bozuldugunda sistemin ne yapacagini tasarlamak gerekir.

---

## 5. Sistem Mimarisi

Bu deney NUCLEO-G491RE temel alinarak yazilmistir. Farkli STM32 kartlarinda pinler ve alternate function secimleri uyarlanmalidir.

```text
                         STM32G491RE

        +-----------------------------------------+
        | CPU / Main Loop / Fault Manager         |
        |                                         |
        |  +------------------+                   |
        |  | SPI Task         |                   |
        |  | starts DMA RX/TX |                   |
        |  +--------+---------+                   |
        |           |                             |
        |           v                             |
        |  SPI1 Peripheral -> DMA -> spiRxBuffer  |
        |           |                             |
        |           +--> DMA IRQ -> callback flag |
        |                                         |
        |  +------------------+                   |
        |  | I2C Task         |                   |
        |  | read sensor      |                   |
        |  +--------+---------+                   |
        |           |                             |
        |           v                             |
        |  I2C1 Peripheral <-> SCL/SDA lines      |
        |           |                             |
        |           +--> Error/Timeout Detection  |
        |                    |                    |
        |                    v                    |
        |             Bus Recovery FSM            |
        |                    |                    |
        |                    v                    |
        |        GPIO manual SCL 9 pulses         |
        +-----------------------------------------+
```

Karar noktasi CPU ve fault manager'dir. Veri tasima isi SPI tarafinda DMA'ya devredilir. I2C tarafinda kritik is, hata oldugunda bloklayan tekrar denemeye dusmeden bus recovery durum makinesine gecmektir.

---

## 6. Veri Akis Diyagrami

### 6.1. SPI DMA Veri Akisi

```text
Main Loop
-> SPI transfer request
-> CS LOW
-> HAL_SPI_TransmitReceive_DMA()
-> SPI SCK clock generation
-> MOSI command bytes
-> MISO response bytes
-> DMA writes spiRxBuffer[]
-> DMA Transfer Complete IRQ
-> HAL_SPI_TxRxCpltCallback()
-> spiTransferDone flag
-> CS HIGH
-> application validates data
```

Veri sensor veya test donanimindan MISO hattinda uretilir, SPI peripheral tarafindan yakalanir, DMA tarafindan RAM'deki `spiRxBuffer[]` alanina yazilir ve CPU sadece transfer tamamlandiginda veriyi yorumlar.

### 6.2. I2C Normal Veri Akisi

```text
Main Loop / I2C Task
-> HAL_I2C_Mem_Read()
-> START condition
-> address + R/W bit
-> ACK/NACK phase
-> register address
-> repeated START
-> read data bytes
-> STOP condition
-> i2cRxBuffer[] updated
-> data validity check
```

### 6.3. I2C Fault ve Recovery Veri Akisi

```text
I2C transaction fails or timeout
-> HAL status checked
-> I2C_ISR flags read
-> fault classified
-> I2C peripheral disabled
-> SCL/SDA configured GPIO open-drain
-> SCL manually toggled 9 times
-> STOP condition generated manually
-> pins restored to alternate function
-> I2C peripheral re-initialized
-> sensor read retried
-> recovery result measured and logged
```

Bu akista veri kadar onemli olan sey, hata bilgisinin kaybolmadan fault manager'a tasinmasidir.

---

## 7. Zamanlama Analizi

### 7.1. Temel Metrikler

Bu deneyde asagidaki metrikler raporlanacaktir:

- **SPI throughput:** Saniyede aktarilan byte sayisi.
- **SPI DMA latency:** DMA transfer baslangici ile tamamlanma callback'i arasindaki sure.
- **CPU availability:** SPI DMA transferi sirasinda heartbeat veya scheduler gorevinin devam edip etmedigi.
- **I2C transaction timeout:** Normal transferin basarisiz sayilacagi maksimum bekleme suresi.
- **Bus recovery duration:** Hata algilama baslangici ile yeniden basarili I2C okuma arasindaki toplam sure.
- **Interrupt latency:** DMA veya I2C event/error olayindan callback/handler calismasina kadar gecen sure.
- **WCET:** `I2C_Bus_Recover()` fonksiyonunun en kotu durumda aldigi sure.
- **Deadline:** Bus fault sonrasi sistemin toparlanmasi gereken maksimum sure.
- **Jitter:** Recovery pulse periyotlarinin hedef periyottan sapmasi.

### 7.2. SPI DMA Zaman Butcesi

Ornek hedef:

```text
SPI clock             = 8 MHz
Transfer length       = 16 byte command + response
Bit count             = 16 * 8 = 128 bit
Ideal bus time        = 128 / 8 MHz = 16 us
HAL + DMA overhead    = olculecek
Target completion     = < 100 us
```

SPI DMA transferi sirasinda CPU baska is yapabilmelidir. Eger `HAL_SPI_TransmitReceive()` polling olarak kullanilirsa CPU transfer bitene kadar fonksiyon icinde bekler. DMA surumunde CPU sadece transferi baslatir ve tamamlanma callback'i gelene kadar ana donguye donebilir.

Bu islem zamaninda tamamlanamazsa:

- Sensor verisi gec gelir.
- Scheduler gorevleri gecikebilir.
- Bir sonraki sensor okuma periyodu kacirilabilir.
- Eski veriyle karar verme riski olusur.

### 7.3. I2C Timeout ve Recovery Deadline

Ornek hedefler:

| Metrik | Hedef |
| :--- | :---: |
| I2C clock | 100 kHz veya 400 kHz |
| Normal 1 byte register read | < 2 ms |
| HAL transaction timeout | 5 ms veya 10 ms |
| Bus recovery pulse sayisi | 9 SCL pulse |
| Manual SCL pulse frekansi | 50 kHz - 100 kHz arasi egitim hedefi |
| Full recovery deadline | < 100 ms |

Recovery deadline sunu ifade eder:

```text
fault_detect_time + peripheral_deinit_time + 9_pulse_time + stop_time + reinit_time + retry_read_time < 100 ms
```

Eger bu sure asilirsa sistem su davranislardan birini secmelidir:

- Sensor verisini gecersiz isaretlemek.
- Uygulamayi `SENSOR_DEGRADED` moduna almak.
- Ardisik recovery basarisiz olursa `SAFE_STATE` durumuna gecmek.

### 7.4. Recovery Pulse Zamanlamasi

Manuel bus clear sirasinda SCL hatti GPIO olarak surulur. Open-drain cikis kullanilmalidir. Her clock icin SCL low ve high sureleri olculebilir olmalidir.

Ornek:

```text
SCL low time       = 5 us
SCL high time      = 5 us
1 pulse period     = 10 us
9 pulse duration   = 90 us
```

Bu sureler egitim icin yeterlidir. Kritik olan 9 darbenin logic analyzer'da net gorulmesi ve recovery sonrasinda `I2C_ISR.BUSY` flag'inin 0'a donmesidir.

---

## 8. Donanim, Register ve Bellek Davranisi

### 8.1. SPI Tarafi

SPI transferinde donanim yolu:

```text
spiTxBuffer[] in RAM
    |
    | DMA memory read
    v
SPI1->TXDR
    |
    | Shift register
    v
MOSI / SCK pins

MISO pin
    |
    v
SPI shift register
    |
    v
SPI1->RXDR
    |
    | DMA peripheral read
    v
spiRxBuffer[] in RAM
```

Kritik noktalar:

- `spiTxBuffer[]` ve `spiRxBuffer[]` global veya static alanda tutulmalidir.
- Stack uzerinde DMA buffer kullanilmaz.
- DMA aktifken CPU ayni buffer'a sahip degildir. Bu surede CPU `spiRxBuffer[]` okumamali, `spiTxBuffer[]` degistirmemelidir.
- Transfer tamamlanmadan CS pini yukari cekilmemelidir.
- SPI overrun veya mode fault flag'leri kontrol edilmelidir.

### 8.1.1. SPI DMA Buffer Ownership ve Data Consistency

DMA transferi basladiginda buffer ownership gecici olarak DMA tarafina gecer. Bu kural sadece yazma icin degil, okuma icin de gecerlidir.

```text
Transfer baslamadan once:
CPU owns spiTxBuffer[]  -> komut hazirlanir
CPU owns spiRxBuffer[]  -> eski veri gecersiz sayilir

Transfer sirasinda:
DMA owns spiTxBuffer[]  -> CPU degistirmez
DMA owns spiRxBuffer[]  -> CPU okumaz

Transfer tamamlaninca:
CPU owns spiRxBuffer[]  -> veri dogrulanir ve yorumlanir
```

Eger main loop, DMA henuz `spiRxBuffer[]` alanini doldururken buffer'i okursa veri yarisi eski yarisi yeni olabilir. Bu durum C seviyesinde klasik bir race condition gibi gorunmese bile sistem seviyesinde data consistency hatasidir. Sensor cevabi gecersiz yorumlanabilir.

Bu deneyde temel koruma `spiTransferInProgress` ve DMA tamamlanma callback'i ile saglanir:

```c
if (spiTransferInProgress == 0U)
{
    /* spiRxBuffer[] artik CPU tarafindan okunabilir. */
    Validate_And_Use_Spi_Data(spiRxBuffer);
}
```

Daha yuksek hizli veya surekli SPI stream uygulamalarinda tek buffer yerine double-buffer veya ping-pong buffer kullanilabilir. Bu durumda DMA bir buffer'i doldururken CPU bir onceki tamamlanmis buffer'i isler.

### 8.1.2. SPI DMA Data Width ve Bellek Hizalamasi

Bu deneyde SPI data size 8-bit secildigi icin SPI komut ve cevap buffer'lari `uint8_t` dizisi olarak tanimlanir. Sensor register protokolleri genellikle byte tabanlidir; bu nedenle `uint32_t` buffer kullanmak bu seviyede gereksiz paketleme, endian ve indeksleme karmasasi uretir.

Kural:

```text
SPI data size 8-bit  -> DMA peripheral width byte, memory width byte, buffer tipi uint8_t[]
SPI data size 16-bit -> DMA peripheral width half-word, memory width half-word, buffer tipi uint16_t[]
```

Yuksek hizli DMA kullaniminda buffer adreslerinin hizali olmasi iyi pratiktir. STM32G4'te F7/H7 serilerindeki gibi data cache tutarliligi problemi ana konu degildir; fakat 4-byte alignment, DMA erisimleri ve ileride 16/32-bit genislikli transferlere gecis icin daha temiz bir bellek yerlesimi saglar.

GCC / STM32CubeIDE icin ornek:

```c
static uint8_t spiTxBuffer[SPI_FRAME_LEN] __attribute__((aligned(4)));
static uint8_t spiRxBuffer[SPI_FRAME_LEN] __attribute__((aligned(4)));
```

Eger DMA memory width 16-bit veya 32-bit yapilirsa yalnizca `aligned(4)` eklemek yeterli degildir; buffer tipi, transfer length hesabi ve SPI data size ayari birlikte degistirilmelidir.

### 8.2. I2C Tarafi

I2C normal transferinde donanim yolu:

```text
CPU configures I2C_CR2
-> I2C peripheral generates START
-> SCL/SDA open-drain pins driven/released
-> address and data phase
-> I2C_ISR flags updated
-> STOP generated
```

Hata sirasinda izlenecek temel register/bit'ler:

| Register / Alan | Debug Amaci |
| :--- | :--- |
| `I2C1->ISR` | BUSY, BERR, ARLO, NACKF, STOPF gibi flag'leri gormek |
| `I2C1->CR1.PE` | Peripheral enable/disable durumunu kontrol etmek |
| `I2C1->CR2` | Adres, byte sayisi, START/STOP kontrol alanlari |
| `I2C1->ICR` | Hata flag'lerini temizlemek |
| GPIO `IDR` | SDA/SCL pinlerinin gercek seviyesini okumak |
| GPIO `MODER/OTYPER/PUPDR` | Pinlerin AF veya GPIO open-drain durumunu dogrulamak |

### 8.3. Bellek Davranisi

Bu deneyde kullanilacak temel global/static degiskenler:

```c
#define SPI_FRAME_LEN              16U
#define I2C_SENSOR_ADDR_7BIT       0x68U
#define I2C_REG_WHO_AM_I           0x75U
#define I2C_TIMEOUT_MS             5U
#define I2C_RECOVERY_LIMIT         3U

static uint8_t spiTxBuffer[SPI_FRAME_LEN] __attribute__((aligned(4)));
static uint8_t spiRxBuffer[SPI_FRAME_LEN] __attribute__((aligned(4)));
static uint8_t i2cRxByte;

volatile uint32_t spiDmaDoneCount;
volatile uint32_t spiDmaErrorCount;
volatile uint32_t i2cReadOkCount;
volatile uint32_t i2cTimeoutCount;
volatile uint32_t i2cBusyFaultCount;
volatile uint32_t i2cRecoveryCount;
volatile uint32_t i2cRecoveryFailCount;
volatile uint32_t maxSpiDmaCycles;
volatile uint32_t maxI2cRecoveryCycles;
volatile uint8_t spiTransferInProgress;
volatile uint8_t safeStateEntered;
```

`volatile` kullanimi ISR veya callback tarafindan degistirilen ve main loop tarafindan okunan degiskenler icin gereklidir. DMA buffer'lari icin `volatile` her zaman gerekli degildir; asil kural DMA aktifken buffer ownership kuralina uymaktir.

---

## 9. NVIC ve Interrupt Akisi

### 9.1. SPI DMA Interrupt Akisi

```text
SPI DMA transfer complete
-> DMA interrupt pending bit
-> NVIC priority check
-> DMA IRQ Handler
-> HAL_DMA_IRQHandler()
-> HAL_SPI_TxRxCpltCallback()
-> spiTransferDone flag / counter update
-> ISR exit
-> Main Loop consumes spiRxBuffer[]
```

Kural:

- Callback icinde uzun islem yapilmaz.
- UART print yapilmaz.
- Sadece flag, sayac ve kisa GPIO marker uretilir.
- CS pini callback sonunda veya main loop tarafinda kontrollu sekilde yukari alinabilir. Hangi yontem secildiyse dokumanda ve raporda belirtilmelidir.

### 9.2. I2C Event/Error Akisi

Polling HAL cagrisinda bile donanim flag'leri I2C peripheral icinde guncellenir. Interrupt veya DMA surumu kullaniliyorsa akis su hale gelir:

```text
I2C event/error
-> I2C pending flag
-> NVIC priority check
-> I2C_EV_IRQHandler or I2C_ER_IRQHandler
-> HAL_I2C_EV_IRQHandler / HAL_I2C_ER_IRQHandler
-> HAL_I2C_ErrorCallback()
-> fault manager flag update
-> Main Loop recovery decision
```

Week 7'de I2C recovery kararinin main loop/fault manager tarafinda verilmesi tercih edilir. Error callback icinde bus recovery yapmak risklidir; cunku recovery sirasinda pin mode degistirme, bekleme ve re-init gibi nispeten uzun islemler yapilir.

### 9.3. Priority ve Preemption

Onerilen NVIC yaklasimi:

| Interrupt | Priority | Not |
| :--- | :---: | :--- |
| DMA for SPI RX/TX | 1 veya 2 | Kisa callback, transfer tamamlandi flag'i |
| I2C event/error | 1 veya 2 | Hata gorunurlugu icin aktif olabilir |
| EXTI fault injection | 0 veya 1 | Test amacli daha yuksek oncelik verilebilir |
| SysTick | Varsayilan | HAL timeout icin gerekli |

Interrupt flooding riski:

- I2C hattinda surekli hata flag'i temizlenmezse ISR tekrar tekrar tetiklenebilir.
- DMA callback icinde yeni transfer baslatilirsa kontrolsuz transfer zinciri olusabilir.
- Recovery icinde interrupt'larin hangi bolumde aktif oldugu bilinmelidir.

---

## 10. Deneyin Amaci

Bu deney sonunda ogrenci sunlari aciklayabilmelidir:

- SPI transferinde CPU'nun veri tasiyici degil, transfer yoneticisi oldugunu.
- SPI DMA transferinin polling transferden farkini GPIO marker ve DWT olcumuyle gostermeyi.
- I2C hattinin neden fiziksel olarak busy/locked kalabilecegini.
- STM32G4 uzerinde I2C hata flag'lerinin `I2C_ISR` register'inda nasil izlenecegini.
- SDA low kaldiginda neden sadece tekrar denemenin yeterli olmadigini.
- 9 SCL pulse bus clear algoritmasinin neyi duzeltmeye calistigini.
- Peripheral re-init ile tum sistemi resetlemek arasindaki farki.
- Recovery basarisiz olursa sistemin safe-state davranisina neden gecmesi gerektigini.

---

## 11. Basari Kriterleri

Deney basarili sayilmak icin asagidaki kanitlar uretilmelidir:

1. **SPI DMA Kaniti:** Logic analyzer'da SPI SCK sinyali gorulmeli, DMA transfer tamamlanma marker'i uretilmeli ve `spiDmaDoneCount` artmalidir.
2. **CPU Bloklanmama Kaniti:** SPI DMA transferi sirasinda heartbeat veya scheduler marker'i durmamalidir; ek olarak `spiLoopCounterDelta > 0` olmalidir.
3. **SPI Timing Kaniti:** `maxSpiDmaCycles` DWT ile olculmeli ve mikro-saniyeye cevrilmelidir.
4. **I2C Normal Okuma Kaniti:** Sensor veya test cihazindan register okuma basarili olmali, `i2cReadOkCount` artmalidir.
5. **I2C Fault Algilama Kaniti:** SDA low veya kablo/fault injection senaryosunda `HAL_TIMEOUT`, `HAL_BUSY` veya `HAL_ERROR` gorulmeli; `I2C_ISR` register'i raporlanmalidir.
6. **BUSY Flag Kaniti:** Kilitlenme aninda `I2C_ISR.BUSY` veya ilgili hata flag'leri debugger/register view ile gosterilmelidir.
7. **Manual Clocking Kaniti:** Recovery sirasinda SCL hattinda 9 adet manuel clock pulse logic analyzer'da gorulmelidir.
8. **Re-init Kaniti:** Recovery sonrasi I2C peripheral yeniden baslatilmali ve tekrar basarili okuma yapilmalidir.
9. **Recovery Deadline Kaniti:** Fault algilama ile tekrar basarili okuma arasindaki sure `< 100 ms` hedefiyle karsilastirilmalidir.
10. **Safe-State Kaniti:** Ardisik recovery basarisiz olursa `safeStateEntered == 1` olmali ve hata marker'i aktif kalmalidir.

---

## 12. Gerekli Donanimlar

1. **STM32 Geliştirme Kartı:** NUCLEO-G491RE.
2. **SPI Sensor veya Test Donanimi:** IMU, flash bellek, loopback test veya SPI cikis verebilen uygun modul. IMU kullaniliyorsa `WHO_AM_I` register'i tercih edilir.
3. **I2C Sensor:** MPU6050, BME280, EEPROM veya I2C adresi ve register yapisi bilinen herhangi bir modul.
4. **Pull-up Direncleri:** I2C SDA/SCL icin 2.2k - 4.7k arasi harici pull-up onerilir. Modul uzerinde varsa tekrar hesaplanmalidir.
5. **Logic Analyzer:** En az 4 kanal. SPI + I2C + recovery marker icin 8 kanal daha rahattir. I2C ve recovery pulse icin 20 MHz ogrenci analyzer'i yeterlidir; SPI decode icin analyzer ornekleme hizi SPI SCK frekansina gore secilmelidir.
6. **Jumper Kablolar:** GND ortak olacak sekilde sensor ve analyzer baglantilari.
7. **USB Kablosu:** Programlama, debug ve guc icin.
8. **Fault Injection Kablosu:** SDA hattini kisa sure GND'ye cekmek icin kontrollu jumper.
9. **Kontrollu Fault Injection Baglantisi (onerilen):** NUCLEO uzerindeki B1/PC13 butonu fault tetikleyici olarak kullanilir. SDA hattini low seviyeye cekmek icin ayrica bir GPIO pini open-drain output yapilir ve bu pin SDA hattina 330R - 1k seri direnc uzerinden baglanir.

> Guvenlik notu: SDA/SCL hattini VCC'ye kisa devre etmeyin. Fault injection icin low seviyeye cekme, seri direncli test kablosu veya butonlu duzenek kullanin. SDA'ya baglanan fault GPIO asla push-pull HIGH surmemelidir; open-drain olarak yalnizca LOW ceker veya hatti serbest birakir. Uzun sureli kisa devre sensor modulune zarar verebilir.

---

## 13. Gerekli Yazilimlar

1. **STM32CubeIDE:** Kod, debug, build, Live Expressions, Register View.
2. **STM32CubeMX:** Pin, clock, SPI, I2C, DMA ve NVIC konfigurasyonu.
3. **PulseView/Sigrok veya Esdeger Logic Analyzer Yazilimi:** SCL/SDA/SCK ve marker olcumu.
4. **Seri Terminal:** Opsiyonel durum loglari icin. UART loglari bloklamayan yontemle yapilmalidir.

---

## 14. Deney Akisi ve Build/Yukleme Sayisi

Bu laboratuvar resmi olarak 3 ayri build ve 3 ayri karta yukleme ile yapilacaktir.

| Yukleme | Firmware Adi | Ana Amac | Olcum Ciktisi |
| :---: | :--- | :--- | :--- |
| 1 | I2C Polling + Timeout | Normal I2C okuma ve hata aninda timeout/BUSY davranisini gormek | `I2C_ISR`, `i2cTimeoutCount`, SCL/SDA capture |
| 2 | SPI DMA Transfer | SPI veri transferini DMA ile yapmak ve CPU bloklanmadigini gostermek | SPI SCK, CS, DMA callback marker, DWT cycles |
| 3 | I2C Bus Recovery | SDA lock senaryosunda 9 SCL pulse, STOP ve re-init ile toparlanmak | Recovery pulses, `i2cRecoveryCount`, recovery time |

Ek build/yuklemeler hata duzeltme veya olcum tekrari icin yapilabilir; raporda resmi uc yuklemenin sonuclari ayri verilmelidir.

### 14.1. Yukleme 1 - I2C Polling + Timeout

Amaç: Normal I2C okumanin nasil calistigini ve fault durumunda HAL'in hangi status degerini dondurdugunu gormek.

Olcum ciktilari:

- Basarili sensor register okuma.
- Fault aninda `HAL_TIMEOUT`, `HAL_BUSY` veya `HAL_ERROR`.
- Hata anindaki `I2C_ISR` snapshot.
- Logic analyzer'da normal START/STOP ve fault sonrasi bozuk/busy bus davranisi.

### 14.2. Yukleme 2 - SPI DMA Transfer

Amaç: SPI transferini CPU polling yerine DMA ile yapmak ve transfer sirasinda CPU'nun baska is yapabildigini kanitlamak.

Olcum ciktilari:

- SPI SCK, CS, MOSI ve MISO sinyalleri.
- DMA callback marker pulse.
- Heartbeat'in transfer sirasinda durmadigi.
- `lastSpiDmaCycles` ve `maxSpiDmaCycles`.

### 14.3. Yukleme 3 - I2C Bus Recovery

Amaç: I2C bus kilitlenmesini algilamak, manuel 9 SCL pulse uretmek, STOP condition olusturmak, I2C'yi yeniden baslatmak ve sensor okumaya devam etmek.

Olcum ciktilari:

- SDA low fault injection.
- SCL hattinda 9 manuel pulse.
- Recovery oncesi/sonrasi `I2C_ISR`.
- Recovery sonrasi tekrar basarili register okuma.
- Recovery toplam suresi.

---

## 15. CubeMX Konfigurasyonu

### 15.1. Clock Ayarlari

- SYSCLK: 170 MHz hedeflenir.
- APB clock'lari SPI ve I2C timing hesaplarini destekleyecek sekilde ayarlanir.
- Week 1'deki clock dogrulama yontemi tekrar edilmez; ancak sistem clock varsayimi raporda belirtilir.

### 15.2. SPI Ayarlari

Onerilen SPI1 ayarlari:

| Ayar | Deger | Not |
| :--- | :--- | :--- |
| Mode | Full-Duplex Master | Sensor okuma icin |
| Data Size | 8-bit | Cogu sensor register protokolu icin |
| First Bit | MSB First | Sensor datasheet'e gore dogrulanir |
| CPOL/CPHA | Sensor datasheet'e gore | Yanlis secilirse veri kayar |
| NSS | Software | CS pini GPIO ile kontrol edilir |
| Baud Rate Prescaler | Baslangic icin 8 MHz civari | Sensor limitine gore dusurulebilir |
| DMA | TX ve RX enabled | TransmitReceive DMA icin iki yon gerekir |
| NVIC | DMA interrupt enabled | Completion callback icin |

CS pini GPIO output olarak ayrilmalidir. Ornek pinler projeye gore uyarlanabilir.

SPI olcum uyarisi:

Logic analyzer ornekleme hizi, SPI SCK frekansindan pratikte en az 4 kat, tercihen 8-10 kat yuksek olmalidir. Teorik Nyquist siniri 2 kat olsa da protokol decode, kenar zamanlamasi ve duty-cycle bozulmalarini gormek icin bu yeterli degildir.

| Logic Analyzer Sample Rate | Onerilen SPI SCK Baslangici | Not |
| :---: | :---: | :--- |
| 20 MHz | 1-2 MHz | Ogrenci analyzer'lari icin guvenli baslangic |
| 24 MHz | 1-3 MHz | Decode daha rahat olur |
| 100 MHz | 10 MHz civari | Daha yuksek hizlar olculebilir |
| 200 MHz | 20 MHz civari | Hizli SPI dogrulamalari icin daha uygun |

Bu deneyde once SPI protokolunu dusuk SCK hizinda dogrulayin. Logic analyzer decode temizse prescaler kademeli olarak dusurulup hiz artirilabilir. Analyzer yetersizse gorulen bozuk MOSI/MISO decode'u firmware hatasi degil olcum siniri olabilir.

### 15.3. I2C Ayarlari

Onerilen I2C1 ayarlari:

| Ayar | Deger | Not |
| :--- | :--- | :--- |
| Mode | I2C Master | Sensor okumak icin |
| Speed | 100 kHz baslangic, 400 kHz opsiyonel | Recovery once 100 kHz daha rahat debug edilir |
| Addressing | 7-bit | Cogu sensor icin |
| Own Address | Kullanilmiyor | Master-only deney |
| Analog Filter | Enabled | Gurultu toleransi icin baslangicta acik |
| Digital Filter | 0 veya dusuk deger | Gerekiyorsa test edilir |
| NVIC | Event/Error opsiyonel | Polling + register debug yeterli olabilir |

I2C pinleri alternate function open-drain olmalidir. Harici pull-up yoksa hatlar beklenen sekilde high seviyeye cikmayabilir.

### 15.4. GPIO Marker Pinleri

Onerilen marker pinleri:

| Pin | Gorev |
| :--- | :--- |
| `HEARTBEAT_GPIO` | Heartbeat / status marker. SPI1_SCK PA5 kullaniliyorsa PA5 secilmemelidir |
| PB10 | Recovery pulse marker veya manuel SCL izleme referansi |
| PB11 | SPI DMA callback marker |
| PB12 | I2C fault detected marker |
| PB13 | Safe-state marker |
| PC13 | B1 user button, kontrollu fault injection tetikleyicisi |
| PB0 veya bosta uygun GPIO | SDA fault injection open-drain output |

Pinler kart uzerindeki mevcut fonksiyonlarla cakismayacak sekilde uyarlanabilir.

> Pin cakismasi uyarisi: NUCLEO-G491RE uzerindeki LD2 kullanici LED'i PA5 hattina baglidir. SPI1 kullanilirken SCK icin PA5 secilirse PA5 artik heartbeat LED/marker olarak kullanilamaz; LED SPI clock darbeleriyle hizli titresebilir veya surekli yaniyor gibi gorunebilir. Bu durumda heartbeat icin bosta bir GPIO secin ve dokumanda `HEARTBEAT_GPIO` olarak raporlayin. Alternatif olarak SPI SCK baska uygun alternate-function pine tasinabilir.

### 15.5. Kontrollu Fault Injection Pinleri

Manuel jumper testi hizli baslangic icin kullanilabilir; ancak olcum tekrarlanabilirligi icin B1/PC13 butonu ile tetiklenen kontrollu fault injection onerilir.

Baglanti:

```text
PC13 / B1 button
    |
    v
Firmware trigger
    |
    v
FAULT_GPIO open-drain output -- 330R/1k seri direnc -- I2C SDA
```

PC13 dogrudan SDA hattina baglanmaz. PC13 yalnizca kullanici butonu olarak input kalir. SDA hattini low seviyeye ceken pin ayri bir open-drain GPIO olmalidir. Fault aktif degilken bu pin `GPIO_PIN_SET` durumunda birakilir; open-drain cikista bu, hatti surmek degil hatti serbest birakmak anlamina gelir.

---

## 16. CubeIDE USER CODE Yerlesimi

Kodlar CubeMX'in korudugu alanlara yerlestirilmelidir.

### 16.1. `/* USER CODE BEGIN Includes */`

```c
#include <string.h>
#include <stdbool.h>
```

### 16.2. `/* USER CODE BEGIN PD */`

```c
#define SPI_FRAME_LEN                  16U
#define I2C_SENSOR_ADDR_7BIT           0x68U
#define I2C_SENSOR_ADDR_HAL            (I2C_SENSOR_ADDR_7BIT << 1)
#define I2C_REG_WHO_AM_I               0x75U
#define I2C_TIMEOUT_MS                 5U
#define I2C_RECOVERY_LIMIT             3U
#define I2C_RECOVERY_DEADLINE_US       100000U
#define CPU_MHZ                        170U
```

### 16.3. `/* USER CODE BEGIN PV */`

Global buffer, flag ve sayaclar burada olmalidir.

```c
static uint8_t spiTxBuffer[SPI_FRAME_LEN] __attribute__((aligned(4)));
static uint8_t spiRxBuffer[SPI_FRAME_LEN] __attribute__((aligned(4)));
static uint8_t i2cRxByte;

volatile uint32_t spiDmaDoneCount;
volatile uint32_t spiDmaErrorCount;
volatile uint32_t i2cReadOkCount;
volatile uint32_t i2cTimeoutCount;
volatile uint32_t i2cBusyFaultCount;
volatile uint32_t i2cRecoveryCount;
volatile uint32_t i2cRecoveryFailCount;
volatile uint32_t lastSpiDmaCycles;
volatile uint32_t maxSpiDmaCycles;
volatile uint32_t lastI2cRecoveryCycles;
volatile uint32_t maxI2cRecoveryCycles;
volatile uint32_t controlledFaultInjectionCount;
volatile uint32_t mainLoopCounter;
volatile uint32_t spiLoopCounterStart;
volatile uint32_t spiLoopCounterEnd;
volatile uint32_t spiLoopCounterDelta;
volatile uint8_t spiTransferInProgress;
volatile uint8_t i2cRecoveryRequested;
volatile uint8_t safeStateEntered;
volatile uint8_t controlledFaultRequested;

static uint32_t spiStartCycle;
```

### 16.4. `/* USER CODE BEGIN 2 */`

DWT ve ilk durumlar burada baslatilir.

```c
DWT_Init();
HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_SET);
Prepare_Spi_Frame();
```

### 16.5. `/* USER CODE BEGIN 3 */`

Ana dongude bloklamayan gorevler calisir.

```c
while (1)
{
    mainLoopCounter++;
    Heartbeat_Task();
    Spi_Task();
    I2c_Task();
    Fault_Injection_Task();
    Fault_Manager_Update();
}
```

### 16.6. `/* USER CODE BEGIN 4 */`

Callback ve yardimci fonksiyonlar burada yer alir.

---

## 17. Kod Parcalari ve Aciklamalar

### 17.1. DWT Cycle Counter Baslatma

```c
static void DWT_Init(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
    DWT->CYCCNT = 0U;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
}

static uint32_t Cycles_To_Us(uint32_t cycles)
{
    return cycles / CPU_MHZ;
}
```

DWT, CPU cycle sayar. 170 MHz sistem clock varsayiminda mikro-saniye yaklasik olarak `cycle / 170` ile bulunur.

STM32CubeIDE'de bazi SVD/SFR tanimlarinda DWT birimi Register View / SFRs listesinde gorunmeyebilir. Bu durumda DWT calismiyor sanilmamalidir. `DWT_Init()` calistiktan sonra Live Expressions penceresine `CYCCNT` adresi dogrudan eklenebilir:

```c
*((uint32_t *)0xE0001004)
```

Bu adres Cortex-M DWT Cycle Count Register (`DWT->CYCCNT`) adresidir. Deger debug sirasinda artiyorsa DWT cycle counter aktiftir. Deger hep 0 kaliyorsa `DWT_Init()` calismamis, trace enable edilmemis veya debug oturumu cycle counter'i durdurmus olabilir.

### 17.2. SPI DMA Transfer Baslatma

```c
static void Prepare_Spi_Frame(void)
{
    memset(spiTxBuffer, 0, sizeof(spiTxBuffer));
    memset(spiRxBuffer, 0, sizeof(spiRxBuffer));

    /* Ornek: WHO_AM_I okuma komutu. Sensor datasheet'e gore bit 7 read biti olabilir. */
    spiTxBuffer[0] = 0x80U | 0x75U;
}

static void Spi_Start_Dma_Transfer(void)
{
    if (spiTransferInProgress == 0U)
    {
        spiTransferInProgress = 1U;
        spiLoopCounterStart = mainLoopCounter;
        spiStartCycle = DWT->CYCCNT;

        HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_RESET);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_11, GPIO_PIN_SET);

        if (HAL_SPI_TransmitReceive_DMA(&hspi1, spiTxBuffer, spiRxBuffer, SPI_FRAME_LEN) != HAL_OK)
        {
            HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_SET);
            HAL_GPIO_WritePin(GPIOB, GPIO_PIN_11, GPIO_PIN_RESET);
            spiTransferInProgress = 0U;
            spiDmaErrorCount++;
        }
    }
}
```

Bu fonksiyon transferi baslatir ve hemen geri doner. CPU transfer bitene kadar SPI byte'larini tek tek beklemez.

### 17.3. SPI DMA Callback

```c
void HAL_SPI_TxRxCpltCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance == SPI1)
    {
        uint32_t elapsed = (uint32_t)(DWT->CYCCNT - spiStartCycle);
        lastSpiDmaCycles = elapsed;
        spiLoopCounterEnd = mainLoopCounter;
        spiLoopCounterDelta = spiLoopCounterEnd - spiLoopCounterStart;

        if (elapsed > maxSpiDmaCycles)
        {
            maxSpiDmaCycles = elapsed;
        }

        HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_SET);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_11, GPIO_PIN_RESET);

        spiTransferInProgress = 0U;
        spiDmaDoneCount++;
    }
}

void HAL_SPI_ErrorCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance == SPI1)
    {
        HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_SET);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_11, GPIO_PIN_RESET);
        spiTransferInProgress = 0U;
        spiDmaErrorCount++;
    }
}
```

Callback kisa tutulur. Veri yorumlama callback icinde yapilmaz; main loop tarafinda yapilir.

### 17.4. I2C Normal Okuma

```c
static HAL_StatusTypeDef I2c_Read_WhoAmI(void)
{
    HAL_StatusTypeDef status;

    status = HAL_I2C_Mem_Read(&hi2c1,
                              I2C_SENSOR_ADDR_HAL,
                              I2C_REG_WHO_AM_I,
                              I2C_MEMADD_SIZE_8BIT,
                              &i2cRxByte,
                              1U,
                              I2C_TIMEOUT_MS);

    if (status == HAL_OK)
    {
        i2cReadOkCount++;
    }
    else
    {
        i2cTimeoutCount++;
        I2c_Capture_Fault(status);
    }

    return status;
}
```

Bu asamada polling HAL kullanimi bilincli olarak secilir. Amac, I2C timeout ve BUSY davranisini net gormektir. Daha ileri surumde I2C interrupt veya DMA ile ayni recovery state machine korunabilir.

### 17.5. I2C Fault Yakalama

```c
typedef enum
{
    I2C_FAULT_NONE = 0,
    I2C_FAULT_TIMEOUT,
    I2C_FAULT_BUSY,
    I2C_FAULT_BUS_ERROR,
    I2C_FAULT_NACK,
    I2C_FAULT_UNKNOWN
} I2cFault_t;

volatile I2cFault_t lastI2cFault;
volatile uint32_t lastI2cIsrSnapshot;
volatile HAL_StatusTypeDef lastI2cHalStatus;

static void I2c_Capture_Fault(HAL_StatusTypeDef status)
{
    uint32_t isr = I2C1->ISR;

    lastI2cHalStatus = status;
    lastI2cIsrSnapshot = isr;

    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_SET);

    if ((isr & I2C_ISR_BUSY) != 0U)
    {
        lastI2cFault = I2C_FAULT_BUSY;
        i2cBusyFaultCount++;
        i2cRecoveryRequested = 1U;
    }
    else if ((isr & I2C_ISR_BERR) != 0U)
    {
        lastI2cFault = I2C_FAULT_BUS_ERROR;
        i2cRecoveryRequested = 1U;
    }
    else if ((isr & I2C_ISR_NACKF) != 0U)
    {
        lastI2cFault = I2C_FAULT_NACK;
    }
    else if (status == HAL_TIMEOUT)
    {
        lastI2cFault = I2C_FAULT_TIMEOUT;
        i2cRecoveryRequested = 1U;
    }
    else
    {
        lastI2cFault = I2C_FAULT_UNKNOWN;
        i2cRecoveryRequested = 1U;
    }
}
```

`lastI2cIsrSnapshot`, hatanin olustugu andaki register durumunu saklar. Debugger'da sonradan bakmak icin deger kaybolmaz.

### 17.6. I2C Bus Recovery Durum Makinesi

```c
typedef enum
{
    BUS_STATE_OK = 0,
    BUS_STATE_FAULT_DETECTED,
    BUS_STATE_RECOVERY_RUNNING,
    BUS_STATE_RECOVERED,
    BUS_STATE_RECOVERY_FAILED,
    BUS_STATE_SAFE_STATE
} BusState_t;

volatile BusState_t busState;
volatile uint32_t consecutiveRecoveryFailCount;
```

Durum akisi:

```text
BUS_STATE_OK
    |
    | I2C timeout/BUSY/BERR
    v
BUS_STATE_FAULT_DETECTED
    |
    | recovery requested
    v
BUS_STATE_RECOVERY_RUNNING
    |
    | success                    | fail
    v                            v
BUS_STATE_RECOVERED        BUS_STATE_RECOVERY_FAILED
    |                            |
    | next read OK               | fail count >= limit
    v                            v
BUS_STATE_OK              BUS_STATE_SAFE_STATE
```

### 17.7. Manuel 9 Clock Bus Clear

Asagidaki kod iskeleti pin isimleri projeye gore uyarlanarak kullanilmalidir. Kritik sira zorunludur: SCL/SDA pinleri GPIO open-drain olarak surulmeden once I2C peripheral disable edilmelidir (`CR1.PE = 0`). I2C peripheral aktifken (`PE = 1`) SCL/SDA pinlerinin kontrolu I2C donanimindadir; bu durumda GPIO seviyelerini manuel ve deterministik sekilde surdugunuzu varsayamazsiniz.

Dogru recovery sirasi:

```text
1. __HAL_I2C_DISABLE(&hi2c1)  // CR1.PE = 0
2. SCL/SDA pinlerini GPIO open-drain yap
3. SCL uzerinde 9 manuel clock pulse uret
4. Manual STOP condition uret
5. SCL/SDA pinlerini tekrar I2C alternate-function open-drain yap
6. __HAL_I2C_ENABLE(&hi2c1)   // CR1.PE = 1
```

```c
static void I2C1_Force_Gpio_OpenDrain(void)
{
    GPIO_InitTypeDef GPIO_InitStruct = {0};

    __HAL_RCC_GPIOB_CLK_ENABLE();

    GPIO_InitStruct.Pin = I2C_SCL_Pin | I2C_SDA_Pin;
    GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_OD;
    GPIO_InitStruct.Pull = GPIO_PULLUP;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_HIGH;
    HAL_GPIO_Init(I2C_GPIO_Port, &GPIO_InitStruct);

    HAL_GPIO_WritePin(I2C_GPIO_Port, I2C_SCL_Pin | I2C_SDA_Pin, GPIO_PIN_SET);
}

static void I2C1_Restore_Alternate_Function(void)
{
    GPIO_InitTypeDef GPIO_InitStruct = {0};

    GPIO_InitStruct.Pin = I2C_SCL_Pin | I2C_SDA_Pin;
    GPIO_InitStruct.Mode = GPIO_MODE_AF_OD;
    GPIO_InitStruct.Pull = GPIO_PULLUP;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_HIGH;
    GPIO_InitStruct.Alternate = GPIO_AF4_I2C1;
    HAL_GPIO_Init(I2C_GPIO_Port, &GPIO_InitStruct);
}

static void Delay_Us_Simple(uint32_t us)
{
    uint32_t start = DWT->CYCCNT;
    uint32_t ticks = us * CPU_MHZ;

    while (((uint32_t)(DWT->CYCCNT - start)) < ticks)
    {
        __NOP();
    }
}

static void I2C_Manual_Clock_9_Pulses(void)
{
    for (uint32_t i = 0; i < 9U; i++)
    {
        HAL_GPIO_WritePin(I2C_GPIO_Port, I2C_SCL_Pin, GPIO_PIN_RESET);
        Delay_Us_Simple(5U);

        HAL_GPIO_WritePin(I2C_GPIO_Port, I2C_SCL_Pin, GPIO_PIN_SET);
        Delay_Us_Simple(5U);
    }
}

static void I2C_Manual_Stop_Condition(void)
{
    /* STOP condition: SCL HIGH iken SDA'nin LOW -> HIGH gecisidir.
       Once SCL LOW yapilir; boylece SDA LOW'a cekilirken START benzeri gecis uretilmez. */
    HAL_GPIO_WritePin(I2C_GPIO_Port, I2C_SCL_Pin, GPIO_PIN_RESET);
    Delay_Us_Simple(5U);

    HAL_GPIO_WritePin(I2C_GPIO_Port, I2C_SDA_Pin, GPIO_PIN_RESET);
    Delay_Us_Simple(5U);

    HAL_GPIO_WritePin(I2C_GPIO_Port, I2C_SCL_Pin, GPIO_PIN_SET);
    Delay_Us_Simple(5U);

    HAL_GPIO_WritePin(I2C_GPIO_Port, I2C_SDA_Pin, GPIO_PIN_SET);
    Delay_Us_Simple(5U);
}
```

Open-drain cikista `GPIO_PIN_SET`, hatti aktif olarak high surmek degil, transistörü kapatip pull-up ile high seviyeye cikmasina izin vermektir. Bu I2C icin dogru davranistir.

I2C STOP condition, SCL hatti HIGH seviyedeyken SDA hattinin LOW seviyeden HIGH seviyeye birakilmasiyla algilanir. Recovery sonunda manuel STOP uretmenin amaci, slave cihaz yarim kalmis bir byte veya ACK fazinda bekliyorsa bus'i yeniden idle durumuna tasimaktir.

### 17.7.1. B1/PC13 ile Kontrollu SDA Fault Injection

Elle jumper ile SDA hattini GND'ye cekmek hizli bir testtir; fakat sure ve temas kalitesi tekrarlanabilir degildir. Daha iyi deney duzeni, kart uzerindeki B1/PC13 butonunu yalnizca tetik olarak kullanmak ve SDA hattini ayri bir open-drain GPIO ile belirli sure low seviyeye cekmektir.

Baglanti kurali:

```text
FAULT_GPIO open-drain output -- 330R/1k seri direnc -- SDA
```

`FAULT_GPIO` push-pull output yapilmamalidir. Fault aktif degilken pin `GPIO_PIN_SET` yazilarak serbest birakilir.

```c
static void I2C_Fault_Gpio_Release(void)
{
    HAL_GPIO_WritePin(FAULT_GPIO_Port, FAULT_Pin, GPIO_PIN_SET);
}

static void I2C_Inject_Controlled_Sda_Low(uint32_t holdMs)
{
    controlledFaultInjectionCount++;

    /* Open-drain cikista RESET, SDA hattini low seviyeye ceker. */
    HAL_GPIO_WritePin(FAULT_GPIO_Port, FAULT_Pin, GPIO_PIN_RESET);
    /* Bu gecikme recovery SCL clock gecikmesi degildir; yalnizca fault uretmek icin SDA'yi low tutma suresidir. */
    HAL_Delay(holdMs);

    /* SET, hatti serbest birakir; pull-up SDA'yi tekrar high seviyeye tasir. */
    HAL_GPIO_WritePin(FAULT_GPIO_Port, FAULT_Pin, GPIO_PIN_SET);
}

void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == GPIO_PIN_13) /* PC13: NUCLEO-G491RE B1 user button */
    {
        controlledFaultRequested = 1U;
    }
}
```

Ana dongude fault injection istegi kisa ve kontrollu sekilde islenmelidir:

```c
static void Fault_Injection_Task(void)
{
    if (controlledFaultRequested != 0U)
    {
        controlledFaultRequested = 0U;
        I2C_Inject_Controlled_Sda_Low(5U);
    }
}
```

> Not: `HAL_Delay(5)` yalnizca kontrollu fault injection icin SDA hattini 5 ms low tutar. Bu, recovery SCL pulse gecikmesi degildir. Recovery clock darbeleri `Delay_Us_Simple(5U)` ile mikro-saniye seviyesinde uretilir; 5 us low + 5 us high yaklasik 100 kHz SCL pulse hedefini verir. `HAL_Delay()` ISR icinde kullanilmaz. Daha ileri surumde 5 ms fault hold suresi non-blocking timer veya scheduler goreviyle olusturulabilir.

### 17.8. Recovery Fonksiyonu

```c
static HAL_StatusTypeDef I2C_Bus_Recover(void)
{
    HAL_StatusTypeDef retryStatus;
    uint32_t startCycle = DWT->CYCCNT;

    busState = BUS_STATE_RECOVERY_RUNNING;
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_SET);

    /* Zorunlu: GPIO ile SCL/SDA surmeden once I2C peripheral pin kontrolunu birakmalidir. */
    __HAL_I2C_DISABLE(&hi2c1);

    I2C1_Force_Gpio_OpenDrain();
    I2C_Manual_Clock_9_Pulses();
    I2C_Manual_Stop_Condition();
    I2C1_Restore_Alternate_Function();

    __HAL_I2C_ENABLE(&hi2c1);

    __HAL_I2C_CLEAR_FLAG(&hi2c1, I2C_FLAG_BERR);
    __HAL_I2C_CLEAR_FLAG(&hi2c1, I2C_FLAG_ARLO);
    __HAL_I2C_CLEAR_FLAG(&hi2c1, I2C_FLAG_NACKF);
    __HAL_I2C_CLEAR_FLAG(&hi2c1, I2C_FLAG_STOPF);

    retryStatus = I2c_Read_WhoAmI();

    lastI2cRecoveryCycles = (uint32_t)(DWT->CYCCNT - startCycle);
    if (lastI2cRecoveryCycles > maxI2cRecoveryCycles)
    {
        maxI2cRecoveryCycles = lastI2cRecoveryCycles;
    }

    if (retryStatus == HAL_OK)
    {
        i2cRecoveryCount++;
        consecutiveRecoveryFailCount = 0U;
        i2cRecoveryRequested = 0U;
        busState = BUS_STATE_RECOVERED;
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_RESET);
        return HAL_OK;
    }

    i2cRecoveryFailCount++;
    consecutiveRecoveryFailCount++;
    busState = BUS_STATE_RECOVERY_FAILED;
    return HAL_ERROR;
}
```

`__HAL_I2C_DISABLE()` / `__HAL_I2C_ENABLE()` ve `HAL_I2C_DeInit()` / `HAL_I2C_Init()` ayni sey degildir. Bu deneyde iki yontem de kabul edilebilir; ancak ogrenci hangi yontemi kullandigini ve recovery suresine etkisini raporda yazmalidir.

| Yontem | Ne yapar? | Ne zaman tercih edilir? | Risk / Bedel |
| :--- | :--- | :--- | :--- |
| `__HAL_I2C_DISABLE()` + `__HAL_I2C_ENABLE()` | I2C peripheral enable bitini kapatip acar, mevcut init ayarlarini genel olarak korur | Basit BUSY/timeout recovery icin ilk denenecek hizli yontem | HAL state veya peripheral ic durumu bozulduysa yetmeyebilir |
| `HAL_I2C_DeInit()` + `HAL_I2C_Init()` | HAL ve peripheral init akisinin daha genis bolumunu yeniden calistirir | Disable/enable sonrasi toparlanma yoksa, HAL state `HAL_BUSY` takili kaliyorsa veya pin/DMA/NVIC konfigurasyonu yeniden kurulmak isteniyorsa | Daha uzun surer; recovery deadline icinde DWT ile olculmelidir |

Pratik karar:

```text
1. Once hizli disable/enable recovery dene.
2. Tekrar okuma basarisizsa DeInit/Init recovery dene.
3. Her iki durumda da lastI2cRecoveryCycles degerini raporla.
```

### 17.9. Fault Manager

```c
static void Fault_Manager_Update(void)
{
    if (safeStateEntered != 0U)
    {
        busState = BUS_STATE_SAFE_STATE;
        return;
    }

    if (i2cRecoveryRequested != 0U)
    {
        busState = BUS_STATE_FAULT_DETECTED;
        (void)I2C_Bus_Recover();
    }

    if (consecutiveRecoveryFailCount >= I2C_RECOVERY_LIMIT)
    {
        Enter_Safe_State();
    }
}

static void Enter_Safe_State(void)
{
    safeStateEntered = 1U;
    busState = BUS_STATE_SAFE_STATE;

    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_13, GPIO_PIN_SET);
    HAL_GPIO_WritePin(SPI_CS_GPIO_Port, SPI_CS_Pin, GPIO_PIN_SET);

    (void)HAL_SPI_DMAStop(&hspi1);
    __HAL_I2C_DISABLE(&hi2c1);
}
```

Week 10'da watchdog ile sistem reset/recovery akisina baglanacaktir. Week 7'de safe-state, haberlesme cikislarini durdurup hatayi kalici olarak gorunur yapar.

---

## 18. Adim Adim Uygulama

### 18.1. Yukleme 1 - I2C Polling + Timeout

1. CubeMX'te I2C1 master modunu ve SDA/SCL pinlerini hazirlayin.
2. Sensorun 7-bit adresini datasheet'ten dogrulayin.
3. `I2c_Read_WhoAmI()` fonksiyonunu yazin.
4. Basarili okumada `i2cReadOkCount` sayacini artirin.
5. Hata durumunda `lastI2cHalStatus` ve `lastI2cIsrSnapshot` degerlerini saklayin.
6. Sensor kablosunu cekerek hata uretin veya B1/PC13 butonuyla kontrollu SDA-low fault injection tetikleyin.
7. Register View'de `I2C1->ISR` degerini inceleyin.

### 18.2. Yukleme 2 - SPI DMA Transfer

1. CubeMX'te SPI1 full-duplex master ve TX/RX DMA ayarlarini yapin.
2. CS pinini GPIO output olarak ayarlayin.
3. `spiTxBuffer[]` komut cercevesini hazirlayin.
4. `HAL_SPI_TransmitReceive_DMA()` ile transfer baslatin.
5. Transfer basinda CS low, bitiste CS high yapin.
6. Callback'te `spiDmaDoneCount` ve DWT surelerini guncelleyin.
7. Ana dongude heartbeat'in devam ettigini gosterin.

### 18.3. Yukleme 3 - I2C Bus Recovery

1. I2C normal okuma calisir halde baslayin.
2. Onerilen yontem olarak B1/PC13 butonuna basin; firmware, open-drain fault GPIO ile SDA hattini 5 ms low seviyeye ceksin. Manuel alternatif olarak SDA hattini kisa sure GND'ye cekebilirsiniz.
3. `I2c_Capture_Fault()` icinde snapshot alin.
4. `i2cRecoveryRequested = 1` yapin.
5. Fault manager `I2C_Bus_Recover()` fonksiyonunu calistirsin.
6. SCL hattinda 9 pulse ve STOP condition logic analyzer'da gorulsun.
7. Recovery sonrasi tekrar `WHO_AM_I` okunsun.
8. Recovery basarisizligi 3 kez ust uste olursa safe-state'e gecilsin.

---

## 19. Debug Bolumu

Debug asagidaki sirayla yapilmalidir.

### 19.1. Breakpoint

Konulacak breakpoint noktalar:

- `I2c_Read_WhoAmI()` hata donus noktasi.
- `I2c_Capture_Fault()` baslangici.
- `I2C_Bus_Recover()` baslangici.
- `HAL_SPI_TxRxCpltCallback()`.
- `Enter_Safe_State()`.

Breakpoint ile kontrol edilecekler:

- HAL status degeri.
- `I2C1->ISR` anlik durumu.
- Recovery requested flag'i.
- Callback'in gercekten DMA interrupt sonrasi calisip calismadigi.

### 19.2. Register View

I2C hata aninda su alanlar izlenmelidir:

```text
I2C1->ISR
I2C1->CR1
I2C1->CR2
GPIOx->IDR   // SDA/SCL seviyeleri
GPIOx->MODER // AF mi GPIO mu?
```

SPI transferinde su alanlar izlenebilir:

```text
SPI1->SR
SPI1->CR1
SPI1->CR2
DMA channel CNDTR
DMA interrupt flags
```

### 19.3. Memory View

Memory View'de izlenecek alanlar:

- `spiTxBuffer[]`
- `spiRxBuffer[]`
- `i2cRxByte`
- `lastI2cIsrSnapshot`

SPI DMA transferinden sonra `spiRxBuffer[]` CPU elle kopyalama yapmadan degismelidir.

### 19.4. Live Expressions

Live Expressions listesi:

```text
*((uint32_t *)0xE0001004)   // DWT->CYCCNT, SFRs listesinde DWT gorunmuyorsa
spiDmaDoneCount
spiDmaErrorCount
lastSpiDmaCycles
maxSpiDmaCycles
mainLoopCounter
spiLoopCounterStart
spiLoopCounterEnd
spiLoopCounterDelta
i2cReadOkCount
i2cTimeoutCount
i2cBusyFaultCount
i2cRecoveryCount
i2cRecoveryFailCount
lastI2cRecoveryCycles
maxI2cRecoveryCycles
controlledFaultInjectionCount
lastI2cIsrSnapshot
lastI2cHalStatus
lastI2cFault
busState
safeStateEntered
```

### 19.5. Call Stack

SPI DMA callback breakpoint'inde Call Stack su mantigi gostermelidir:

```text
DMA IRQ Handler
-> HAL_DMA_IRQHandler
-> HAL_SPI_TxRxCpltCallback
```

I2C error interrupt kullaniliyorsa Call Stack su akisa benzer:

```text
I2C error IRQ Handler
-> HAL_I2C_ER_IRQHandler
-> HAL_I2C_ErrorCallback
```

Polling I2C kullaniminda hata callback'i yerine HAL fonksiyonunun timeout donusu gorulebilir. Bu durumda Call Stack normal main loop akisindan gelir; bu raporda belirtilmelidir.

---

## 20. Performans ve Kaynak Kullanimi

### 20.1. SPI Throughput Hesabi

Rapor formulu:

```text
bit_count = transfer_byte_count * 8
ideal_bus_time_us = bit_count / spi_clock_mhz
measured_time_us = lastSpiDmaCycles / 170
software_overhead_us = measured_time_us - ideal_bus_time_us
```

Ornek tablo:

| Parametre | Deger |
| :--- | ---: |
| SPI clock | |
| Transfer byte | |
| Ideal bus time | |
| Olculen DMA completion time | |
| Overhead | |
| `spiDmaErrorCount` | |

### 20.2. I2C Recovery Sure Hesabi

```text
recovery_time_us = lastI2cRecoveryCycles / 170
```

Rapor tablosu:

| Parametre | Hedef | Olculen | Durum |
| :--- | ---: | ---: | :---: |
| Normal I2C read | < 2 ms | | |
| I2C timeout | 5 veya 10 ms | | |
| 9 pulse duration | ~90 us hedef | | |
| Full recovery | < 100 ms | | |
| Recovery fail count | 0 normal | | |

### 20.3. CPU Kullanimi Yaklasimi

SPI DMA sayesinde CPU transfer boyunca polling yapmaz. Yaklasik CPU aktif suresi:

```text
CPU active time = transfer_start_overhead + DMA callback time + data validation time
```

Polling SPI ile karsilastirma icin opsiyonel olarak ayni transfer `HAL_SPI_TransmitReceive()` ile yapilip heartbeat jitter'i veya loop counter farki olculebilir.

### 20.4. Main Loop Counter ile Nicel Bloklanmama Kaniti

`HEARTBEAT_GPIO` veya scheduler marker, CPU'nun tamamen kilitlenmedigini fiziksel olarak gosterir. PA5 sadece SPI1_SCK icin kullanilmiyorsa heartbeat olarak secilebilir. Bunu sayisal hale getirmek icin ana dongude `mainLoopCounter` artirilir. SPI DMA transferi baslarken sayaç degeri `spiLoopCounterStart`, DMA callback geldiginde `spiLoopCounterEnd` olarak saklanir.

```text
spiLoopCounterDelta = spiLoopCounterEnd - spiLoopCounterStart
```

Yorum:

- `spiLoopCounterDelta > 0` ise DMA transferi surerken CPU ana donguye donebilmis demektir.
- Polling SPI karsilastirmasinda ayni transfer boyunca bu deger 0 veya cok daha dusuk olur.
- Bu deger mutlak CPU utilization yuzdesi degildir; loop icerigi, compiler optimizasyonu ve interrupt yukune bagli karsilastirmali bir bloklanmama gostergesidir.

Raporlanacak ek alanlar:

| Test | `lastSpiDmaCycles` | `spiLoopCounterDelta` | Yorum |
| :--- | ---: | ---: | :--- |
| SPI DMA | | | CPU main loop'a donebildi mi? |
| SPI polling opsiyonel | | | DMA ile fark ne kadar? |

---

## 21. Beklenen Ciktilar

Normal calismada:

- `i2cReadOkCount` duzenli artar.
- `i2cTimeoutCount == 0` kalir.
- `spiDmaDoneCount` duzenli artar.
- `spiDmaErrorCount == 0` kalir.
- `HEARTBEAT_GPIO` heartbeat duzenlidir.
- SPI SCK paketleri beklenen periyotta gorulur.

Fault injection sirasinda:

- `i2cTimeoutCount` veya `i2cBusyFaultCount` artar.
- `lastI2cIsrSnapshot` hata anini saklar.
- PB12 fault marker aktif olur.
- SCL hattinda 9 recovery pulse gorulur.
- Recovery basariliysa `i2cRecoveryCount` artar ve okuma devam eder.
- Recovery basarisizligi ardisik limit asarsa PB13 safe-state marker aktif olur.

---

## 22. Fault Senaryolari

### 22.1. Fault 1 - I2C Sensor Kablo Cekme

Senaryo: Sensorun SDA/SCL veya VCC hattini kontrollu sekilde ayirin.

Beklenen:

- I2C okuma basarisiz olur.
- HAL status `HAL_TIMEOUT` veya `HAL_ERROR` olabilir.
- `NACKF` veya timeout gorulebilir.
- Recovery denenebilir ancak sensor fiziksel olarak yoksa tekrar okuma basarisiz kalir.
- Ardisik basarisizlikta safe-state'e gecilir.

### 22.2. Fault 2 - SDA Hattini Low Tutma

Senaryo: Onerilen yontem olarak B1/PC13 butonuna basin. Firmware, SDA hattina seri direnc uzerinden bagli open-drain fault GPIO pinini 5 ms boyunca low seviyeye ceker. Manuel alternatif olarak SDA hattini kisa sure GND'ye cekin.

Beklenen:

- Bus busy veya timeout gorulur.
- `controlledFaultInjectionCount` artar.
- Recovery requested set edilir.
- SCL hattina 9 pulse uretilir.
- SDA serbest kalirsa STOP condition sonrasi bus normale doner.

### 22.3. Fault 3 - SCL/SDA Kisa Devre

Senaryo: SDA ve SCL hatlarini kisa sure birbirine temas ettirin.

Beklenen:

- Bus error veya timeout gorulebilir.
- Sistem ana dongude donmamalidir.
- Recovery basarili veya basarisiz olarak siniflandirilmalidir.

### 22.4. Fault 4 - SPI MISO Cevapsiz

Senaryo: SPI sensor MISO hattini ayirin veya yanlis CS kullanin.

Beklenen:

- SPI transfer tamamlanabilir ancak veri gecersiz olur.
- SPI bus I2C gibi BUSY kilidine girmez.
- Uygulama veri dogrulama ile gecersiz cevabi ayiklamalidir.

---

## 23. Muhtemel Hatalar, Teshis ve Duzeltme

| Hata | Belirti | Muhtemel Sebep | Teshis | Duzeltme |
| :--- | :--- | :--- | :--- | :--- |
| I2C hic calismiyor | SDA/SCL hep low veya hep high | Pull-up yok, yanlis pin, yanlis AF | Logic analyzer, GPIO IDR | Pull-up ekle, CubeMX pinlerini kontrol et |
| `HAL_BUSY` surekli donuyor | BUSY flag temizlenmiyor | SDA low, yarim kalmis transfer | `I2C_ISR.BUSY`, SDA seviyesi | Bus recovery uygula, peripheral re-init |
| `HAL_TIMEOUT` | Transfer bitmiyor | Sensor yok, adres yanlis, clock sorunu | SCL/SDA capture | Adres ve kablolari kontrol et |
| `NACKF` | Adres veya register NACK | 7-bit/8-bit adres karisikligi | Logic analyzer address decode | HAL icin adresi sola kaydir |
| Recovery pulse gorulmuyor | SCL degismiyor | I2C `CR1.PE` hala 1, pin hala AF modunda veya open-drain yanlis | `CR1.PE`, GPIO MODER/OTYPER | Once `__HAL_I2C_DISABLE()` ile PE=0 yap, sonra GPIO open-drain yap |
| Recovery sonrasi I2C calismiyor | Hala HAL_BUSY | AF restore veya flag clear eksik | CR1.PE, MODER, ISR | DeInit/Init veya flag clear ekle |
| Kontrollu fault calismiyor | B1'e basilinca SDA low olmuyor | EXTI kapali, fault GPIO bagli degil, pin push-pull/high durumda | PC13 EXTI, FAULT GPIO MODER/OTYPER, SDA capture | PC13 EXTI enable et, fault pinini open-drain yap, seri direncle SDA'ya bagla |
| SPI veri kayik | WHO_AM_I yanlis | CPOL/CPHA yanlis | SPI decode | Datasheet'e gore mode sec |
| SPI DMA callback yok | Sayac artmiyor | DMA/NVIC kapali | DMA CNDTR, NVIC | DMA interrupt enable et |
| Heartbeat takiliyor | CPU bloklaniyor | Polling transfer veya uzun ISR | GPIO marker | DMA kullan, ISR kisalt |

---

## 24. Duzeltme Yontemleri

1. **I2C adresini dogrula:** Datasheet 7-bit adres verir; HAL fonksiyonlari genellikle sola kaydirilmis adres bekler.
2. **Pull-up direnclerini dogrula:** I2C open-drain hattinda high seviye direnclerle olusur.
3. **Logic analyzer decode kullan:** START, address, ACK/NACK ve STOP olaylarini gor.
4. **Recovery oncesi I2C peripheral'i disable et:** Peripheral aktifken (`CR1.PE = 1`) SCL/SDA pinlerinin kontrolu I2C donanimindadir. Manuel GPIO recovery icin once `__HAL_I2C_DISABLE()` ile `PE = 0` yapilmalidir.
5. **Pinleri AF moduna geri al:** Recovery sonrasi I2C'nin tekrar kontrol alabilmesi icin GPIO alternate function restore edilmeli.
6. **Flag temizligini unutma:** `BERR`, `ARLO`, `NACKF`, `STOPF` gibi flag'ler temizlenmezse sonraki transfer etkilenebilir.
7. **SPI CS zamanlamasini kontrol et:** CS transfer tamamlanmadan high olursa slave cevabi yarida keser.
8. **Callbackleri kisalt:** Uzun callback scheduler jitter'i ve interrupt latency uretir.

---

## 25. Dogrulama ve Kanitlama

Her iddia bir aracla kanitlanmalidir.

| Iddia | Kanit Araci |
| :--- | :--- |
| SPI DMA transfer yapiyor | Logic analyzer SCK/CS + `spiDmaDoneCount` |
| CPU SPI sirasinda bloklanmiyor | `HEARTBEAT_GPIO` veya scheduler marker + `spiLoopCounterDelta > 0` |
| I2C normal okuma calisiyor | SDA/SCL decode + `i2cReadOkCount` |
| I2C hata algilaniyor | `lastI2cHalStatus`, `lastI2cIsrSnapshot` |
| BUSY flag goruldu | Register View veya snapshot |
| 9 pulse recovery calisti | Logic analyzer SCL capture |
| Recovery sonrasi bus serbest | `I2C_ISR.BUSY == 0`, tekrar basarili okuma |
| Recovery sure limiti saglandi | DWT cycle -> mikro-saniye tablosu |
| Safe-state calisti | PB13 marker ve `safeStateEntered == 1` |

---

## 26. Olcum Tablolari

### 26.1. SPI DMA Olcum Tablosu

| Test | SPI Clock | Byte | Ideal Sure | Olculen Sure | `spiLoopCounterDelta` | Heartbeat Durumu | Hata Sayaci |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- | ---: |
| SPI DMA bos sistem | | | | | | | |
| SPI DMA scheduler yuklu | | | | | | | |
| Opsiyonel polling karsilastirma | | | | | | | |

### 26.2. I2C Normal ve Fault Tablosu

| Test | HAL Status | `I2C_ISR` Snapshot | `BUSY` | `NACKF` | Sonuc |
| :--- | :--- | :--- | :---: | :---: | :--- |
| Normal okuma | | | | | |
| Sensor yok | | | | | |
| SDA low fault | | | | | |
| Recovery sonrasi okuma | | | | | |

### 26.3. Recovery Timing Tablosu

| Parametre | Hedef | Olculen | Durum |
| :--- | ---: | ---: | :---: |
| SCL pulse sayisi | 9 | | |
| Tek pulse periyodu | ~10 us | | |
| 9 pulse toplam sure | ~90 us | | |
| Full recovery sure | < 100 ms | | |
| Recovery fail count | 0 normal | | |
| Safe-state threshold | 3 fail | | |

---

## 27. Teslim Edilecekler

Ogrenci asagidaki kanitlari teslim etmelidir:

1. SPI DMA transferini gosteren logic analyzer ekran goruntusu: SCK, CS, PB11 ve `HEARTBEAT_GPIO` birlikte gorunmeli. SPI1_SCK PA5 uzerindeyse PA5 heartbeat olarak kullanilmamalidir.
2. SPI DMA olcum tablosu: clock, byte sayisi, ideal sure, olculen sure, DWT cycle ve `spiLoopCounterDelta`.
3. I2C normal okuma ekran goruntusu: START, address, ACK, data, STOP decode edilebilmeli.
4. I2C fault anindaki `I2C_ISR` Register View veya `lastI2cIsrSnapshot` degeri.
5. B1/PC13 kontrollu SDA-low fault injection sonrasi 9 SCL pulse ekran goruntusu.
6. Recovery sonrasi tekrar basarili sensor okuma kaniti.
7. Live Expressions ekran goruntusu: recovery, hata ve `controlledFaultInjectionCount` sayaclari gorunmeli.
8. Muhtemel hata tablosundan en az bir hatanin teshis edilip duzeltildigini anlatan kisa not.
9. Kisa cevaplar bolumundeki sorularin cevaplari.
10. Git commit mesaji:

```text
Week 7: Validate SPI DMA transfers and I2C bus recovery
```

---

## 28. Lesson Plan Kapsama Kontrolu

Lesson plan Week 7 hedefleri ve bu dokumandaki karsiliklari:

- [x] **Learning objective karsilandi:** SPI/I2C protokollerinin sadece calismasi degil, hata durumunda toparlanmasi hedeflendi.
- [x] **SPI DMA kapsandi:** SPI transferi DMA ile yapildi, CPU bloklanmama ve timing olcumu eklendi.
- [x] **I2C Bus Recovery kapsandi:** SDA lock, BUSY/hata flag'i ve recovery state machine eklendi.
- [x] **Manual Clocking kapsandi:** SCL hattina 9 manuel pulse uretme kodu ve logic analyzer kaniti eklendi.
- [x] **Re-init kapsandi:** Pin restore, peripheral enable veya DeInit/Init alternatifi aciklandi.
- [x] **Kod evrimi kapsandi:** I2C polling -> SPI DMA -> I2C bus recovery olarak 3 yukleme tanimlandi.
- [x] **Logic analyzer beklentisi kapsandi:** SPI SCK, I2C SCL/SDA ve recovery pulse tablolarla verildi.
- [x] **Minimum verification kapsandi:** Bus fault sonrasi `< 100 ms` icinde toparlanma hedefi verildi.
- [x] **Fault injection kapsandi:** SDA low, SCL/SDA kisa devre, sensor kablo cekme ve SPI cevapsiz senaryolari eklendi.
- [x] **Kendini sina sorulari kapsandi:** I2C kilitlenmesi, 9 clock nedeni ve SPI bus recovery farki soruldu.

Bilincli duzeltme:

- Lesson plan'daki `I2C SR2 BUSY` ifadesi STM32G4 icin `I2C_ISR.BUSY` olarak duzeltilmistir. Bu, hedefin degistirilmesi degil, aileye uygun register adinin kullanilmasidir.

---

## 29. Ogrenilen Muhendislik Prensibi

Bu deneyin ana muhendislik dersi sudur:

> Dis dunya guvenilmezdir; firmware guvenilir olmak zorundadir.

SPI DMA bize CPU'nun veri tasimak yerine sistemi yonetmesi gerektigini ogretir. I2C bus recovery ise haberlesme hatasinin her zaman reset ile cozulmemesi gerektigini gosterir. Profesyonel sistem, hatayi once algilar, sonra siniflandirir, sonra mumkunse yerel olarak toparlanir. Toparlanamazsa safe-state'e gecer.

Bu bakis acisi, hobi seviyesindeki "sensor okumuyor, reset at" yaklasimindan farklidir. Endustriyel sistemde reset son care olmalidir; once olculebilir ve sinirli bir recovery denenmelidir.

---

## 30. Teknik Terimler Sozlugu

| Terim | Tanim |
| :--- | :--- |
| SPI | Master clock ile calisan, genellikle point-to-point seri haberlesme protokolu |
| I2C | Open-drain SDA/SCL hatlariyla calisan, adresli ve paylasimli seri bus |
| Open-drain | Cikis transistorunun hatti sadece low seviyeye cekmesi, high seviyenin pull-up ile olusmasi |
| Pull-up | Hatti direnc uzerinden VCC'ye ceken eleman |
| BUSY flag | I2C bus'in mesgul veya kilitli gorundugunu belirten durum flag'i |
| BERR | I2C bus error flag'i |
| ARLO | Arbitration lost, cok masterli durumda veya bus bozulmasinda gorulebilir |
| NACKF | Slave'in adres veya veri fazinda ACK vermedigini gosteren flag |
| Bus clear | I2C hattini manuel SCL clock darbeleriyle serbest birakma islemi |
| Recovery | Hata sonrasi sistemi resetlemeden ilgili alt sistemi calisir hale getirme islemi |
| DMA | Direct Memory Access, CPU'dan bagimsiz veri tasima birimi |
| Throughput | Birim zamanda aktarilan veri miktari |
| WCET | Worst Case Execution Time, bir kodun en kotu durumda aldigi maksimum sure |
| Deadline | Bir islemin tamamlanmasi gereken en gec zaman |
| Jitter | Periyodik olaylarin ideal zamanindan sapmasi |
| Safe-state | Sistem guvenilir calisamadiginda cikislarin veya islevlerin guvenli duruma alinmasi |

---

## 31. Kendini Sina

1. I2C hattinda SDA neden low seviyede takili kalabilir?
2. Neden bus clear icin 9 SCL pulse kullanilir?
3. STM32G4 uzerinde `BUSY` flag'i hangi register icinde izlenir?
4. SPI'da neden I2C gibi ortak bus recovery algoritmasi genellikle gerekmez?
5. SPI DMA transferi sirasinda CS pinini ne zaman high yapmak gerekir?
6. DMA buffer'i neden stack uzerinde tanimlanmamalidir?
7. `HAL_BUSY`, `HAL_TIMEOUT` ve `HAL_ERROR` arasindaki fark deneyde nasil ayirt edilir?
8. Recovery fonksiyonu neden I2C error callback icinde uzun uzun calistirilmamalidir?
9. Recovery basarili olsa bile neden recovery sayaci tutulmalidir?
10. Ardisik recovery basarisizliginda safe-state'e gecmek neden reset atmaktan daha ogretici bir davranistir?

---

## 32. Kalite Kontrol Listesi

Teslim oncesi kontrol:

- [ ] I2C normal okuma test edildi.
- [ ] I2C hata durumunda HAL status kaydedildi.
- [ ] `I2C_ISR` snapshot alindi.
- [ ] SPI DMA transferi calisti.
- [ ] SPI DMA callback sayaci artti.
- [ ] SPI transfer suresi DWT ile olculdu.
- [ ] SPI1_SCK PA5 uzerindeyse PA5 heartbeat olarak kullanilmadi; ayri `HEARTBEAT_GPIO` secildi.
- [ ] Heartbeat SPI DMA sirasinda durmadi.
- [ ] SDA low fault injection yapildi.
- [ ] Onerilen yontemde B1/PC13 ile kontrollu fault injection tetiklendi.
- [ ] SDA'ya bagli fault GPIO open-drain olarak ayarlandi ve push-pull HIGH surulmedi.
- [ ] SCL hattinda 9 recovery pulse logic analyzer ile goruldu.
- [ ] Manual STOP condition goruldu veya aciklandi.
- [ ] Recovery sonrasi I2C tekrar okuma yapti.
- [ ] Recovery toplam suresi hesaplandi.
- [ ] Recovery basarisizligi safe-state'e tasindi.
- [ ] Muhtemel hatalar tablosundan en az bir hata teshis edildi.
- [ ] Lesson plan kapsama kontrolu tamamlandi.
- [ ] Git commit mesaji hazirlandi.

---

## 33. Resmi Dokumantasyon Referanslari

Bu deneydeki register ve mimari kararlar asagidaki resmi kaynaklarla iliskilidir:

1. **STM32G4 Reference Manual (RM0440):** SPI, I2C, DMA/DMAMUX, GPIO alternate function, I2C `ISR` ve `ICR` flag davranislari.
2. **STM32G4 HAL Driver Documentation (UM2570):** `HAL_SPI_TransmitReceive_DMA`, `HAL_I2C_Mem_Read`, callback ve error handling davranislari.
3. **ARM Cortex-M4 Programming Manual (PM0214):** DWT Cycle Counter, NVIC interrupt latency ve exception akisi.
4. **NUCLEO-G491RE Board User Manual:** Pin mapping, Arduino/Morpho connector ve ST-LINK/VCP detaylari.

---

## 34. Gelistirme Onerileri

1. **I2C Interrupt veya DMA Surumu Ekleyin**
   Polling I2C yerine `HAL_I2C_Mem_Read_IT` veya DMA surumu kullanip ayni recovery state machine'i koruyun.

2. **Recovery Pulse Frekansini Parametrik Yapin**
   10 kHz, 50 kHz ve 100 kHz recovery pulse hizlarini deneyip hangi sensorun nasil tepki verdigini olcun.

3. **Bus Saglik Skoru Uretin**
   Recovery sayisi, NACK sayisi ve timeout sayisindan bir bus health metric hesaplayin.

4. **UART Telemetri Ekleyin**
   Week 2'deki non-blocking UART yontemiyle recovery olaylarini PC'ye ozet olarak gonderin.
   NUCLEO-G491RE uzerinde ST-LINK VCP kullanilacaksa USART2 PA2/PA3 hattinin ve ilgili solder bridge konfigürasyonunun kart uzerinde ST-LINK'e bagli oldugu kontrol edilmelidir.

5. **Safe-State'i Uygulama Kararina Baglayin**
   Sensor verisi kritikse motor/PWM cikisini durduran bir safe-state tasarlayin. Bu hafta sadece haberlesme safe-state'i uygulanmistir.

6. **EMI Testi Ekleyin**
   Uzun kablo, motor veya role yakininda I2C hata sayisinin nasil degistigini olcun. Pull-up degerlerini karsilastirin.

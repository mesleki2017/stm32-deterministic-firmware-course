# Week 8 - STM32G4 Hardware Acceleration: CORDIC ve FMAC Lab

## 1. Kisa Ozet

Bu deneyde STM32G4 icindeki iki donanimsal matematik hizlandirici incelenecektir:

1. **CORDIC:** Trigonometrik ve vektor tabanli hesaplari sabit nokta (fixed-point) formatinda hizlandirir.
2. **FMAC:** FIR/IIR filtreleme gibi carp-topla (multiply-accumulate) yogun islemleri CPU'dan ayirarak donanimda yurutur.

Bu hafta sadece `atan2f()` veya bir FIR filtresi yazmak hedef degildir. Hedef, ayni matematiksel islemin yazilim ve donanim surumlerini olcmek, cycle farkini kanitlamak, fixed-point donusum hatalarini gormek ve sinir degerlerde donanimsal hizlandirmanin nasil dogrulanacagini ogrenmektir.

Ana muhendislik sorusu sudur:

> CPU her matematik islemini kendisi yapmak zorunda mi, yoksa silikon icindeki ozel birimler daha deterministik ve daha dusuk yukle ayni isi yapabilir mi?

Week 8, Week4-6'daki ADC/DMA/timing olcum disiplinini ve Week7'deki fault/debug aliskanligini matematik hizlandiricilara tasir.

---

## 2. On Kosullar ve Onceki Hafta Baglantisi

Bu deney ileri seviye bir deneydir. CORDIC, FMAC, fixed-point veri formati, DWT cycle olcumu ve logic analyzer marker'lari birlikte kullanilacaktir.

Baslamadan once ogrencinin sunlari biliyor olmasi gerekir:

- Week4'ten ADC/DMA veri yolunun nasil RAM buffer'a aktigini.
- Week5'ten buffer ownership, overrun ve processing deadline mantigini.
- Week6'dan DWT Cycle Counter, GPIO marker, WCET ve timing budget olcumunu.
- Week7'den donanim periferigi hata durumlarini debug etme ve Live Expressions kullanma disiplinini.
- STM32CubeIDE icinde CubeMX peripheral enable, Register View, Memory View, Live Expressions ve Call Stack kullanimi.

Bu hafta ADC veri toplama tekrar uzun uzun anlatilmayacaktir. FMAC icin ana deney sentetik test vektoruyle yapilacak, ADC buffer entegrasyonu ise onceki haftalara baglanan ileri adim olarak verilecektir.

---

## 3. Teorik Arka Plan

### 3.1. Donanimsal Matematik Hizlandirma Nedir?

Bir mikrodenetleyicide matematik islemleri normalde CPU tarafindan komut komut yurutulur. `atan2f()`, `sinf()`, `cosf()` veya 32-tap FIR filtresi gibi islemler onlarca veya yuzlerce instruction gerektirebilir. Bu sure boyunca CPU baska gorevleri daha gec calistirir.

Hardware accelerator ise belirli bir is icin tasarlanmis ozel donanim birimidir. CPU girdiyi register veya RAM uzerinden verir, birim hesaplar, CPU sonucu okur. Bu, genel amacli CPU'ya gore daha hizli ve daha deterministik olabilir.

```text
Yazilim matematik:
CPU -> instruction stream -> FPU/ALU -> result

Donanimsal hizlandirma:
CPU -> peripheral registers/RAM -> CORDIC/FMAC hardware -> result
```

### 3.2. CORDIC Ne Yapar?

CORDIC (Coordinate Rotation Digital Computer), sin/cos, atan, atan2, magnitude ve benzeri trigonometrik/vektorel hesaplari kaydirma-toplama tabanli bir algoritmayla yapar. Donanimda uygulandiginda hizli, sabit sureye yakin ve enerji acisindan verimli calisir.

STM32G4 CORDIC birimi floating-point yerine fixed-point formatlarla calisir. Bu deneyde ana format **Q1.31** olarak ele alinacaktir.

Q1.31 mantigi:

```text
int32_t deger
1 sign bit + 31 fractional bit

+1.0'a cok yakin deger  ->  0x7FFFFFFF
0.0                     ->  0x00000000
-1.0                    ->  0x80000000
```

Bu format, float gibi gorunmez. Donusum yanlis yapilirsa CORDIC sonucu hizli ama yanlis olur.

### 3.3. FMAC Ne Yapar?

FMAC (Filter Mathematical Accelerator), filtreleme icin tasarlanmis donanimsal carp-topla birimidir. FIR ve IIR filtrelerde tekrar eden is sudur:

```text
y[n] = b0*x[n] + b1*x[n-1] + b2*x[n-2] + ... + bN*x[n-N]
```

Yazilimda bu islem dongu icinde carpma ve toplama yapar. FMAC'te katsayilar ve input buffer donanima verilir; donanim filtre sonucunu uretir.

Bu deneyde FMAC once sentetik bir `int16_t` test sinyaliyle dogrulanacaktir. ADC buffer baglantisi ileri adim olarak eklenecektir:

```text
Sentetik test vektoru -> FMAC FIR -> output buffer -> yazilim FIR ile karsilastirma

Opsiyonel ileri adim:
ADC DMA buffer -> scale/convert -> FMAC FIR -> application
```

### 3.4. Fixed-Point Neden Zor?

Floating-point kodda `0.5f`, `-0.25f`, `3.14159f` gibi degerler dogrudan kullanilir. Fixed-point kodda ise degerin hangi formatta oldugu bilinmelidir.

Yanlislar:

- Radyan ile dereceyi karistirmak.
- Q1.31 input araligini asmak.
- `1.0f` degerini dogrudan `int32_t` cast etmek.
- Saturation ve wraparound davranisini kontrol etmemek.
- CORDIC cikisini tekrar float'a cevirirken scale'i unutmak.

Bu yuzden Week8'de hiz kadar dogruluk da olculecektir.

---

## 4. Gercek Hayat Onemi

Donanimsal matematik hizlandirma su alanlarda dogrudan kullanilir:

- **Robotik gimbal ve stabilizasyon:** `atan2`, sin/cos ve filtreleme islemleri cok sik calisir. Gecikme artarsa kamera titrer.
- **Motor kontrol:** Park/Clarke donusumleri, aci hesaplari ve akim filtreleri deterministik surede bitmelidir.
- **Guc elektronigi:** Akim/gerilim ornekleri hizli filtrelenir; geciken filtre kontrol dongusunu bozar.
- **Medikal cihazlar:** Sinyal filtreleme ve feature extraction hesaplari deadline kacirmadan yapilmalidir.
- **Endustriyel otomasyon:** Titreşim, basinc veya pozisyon sinyalleri filtrelenirken CPU'nun haberlesme ve safety gorevlerine zaman ayirmasi gerekir.

Bu deneyin gercek dersi sudur:

> Hizi artirmak sadece benchmark kazanmak degildir; CPU'dan zaman geri kazanip sistemi daha deterministik hale getirmektir.

---

## 5. Sistem Mimarisi

```text
                         STM32G491RE

        +-------------------------------------------+
        | CPU / Main Loop / Test Manager            |
        |                                           |
        |  +------------------+                     |
        |  | Software Math    |                     |
        |  | atan2f / FIR     |                     |
        |  +--------+---------+                     |
        |           | DWT cycles                    |
        |           v                               |
        |  softwareCycles / softwareOutput          |
        |                                           |
        |  +------------------+                     |
        |  | CORDIC Task      |                     |
        |  | Q1.31 input      |                     |
        |  +--------+---------+                     |
        |           | peripheral registers          |
        |           v                               |
        |        CORDIC hardware                    |
        |           |                               |
        |           v                               |
        |  cordicCycles / cordicOutput              |
        |                                           |
        |  +------------------+                     |
        |  | FMAC FIR Task    |                     |
        |  | q15 test vector  |                     |
        |  +--------+---------+                     |
        |           | coefficients + samples        |
        |           v                               |
        |         FMAC hardware                     |
        |           |                               |
        |           v                               |
        |  fmacCycles / filteredOutput              |
        +-------------------------------------------+
```

Karar noktasi CPU'dur. Hesaplamayi yapan taraf yazilim, CORDIC veya FMAC olabilir. DWT ve GPIO marker'lar hangi yontemin ne kadar surdugunu fiziksel ve sayisal olarak kanitlar.

---

## 6. Veri Akis Diyagrami

### 6.1. CORDIC Veri Akisi

```text
float x,y test input
-> range check
-> float to Q1.31 conversion
-> CORDIC input register / HAL call
-> CORDIC calculation
-> Q1.31 output
-> float conversion
-> software atan2f result ile karsilastirma
-> DWT cycle table
```

### 6.2. FMAC FIR Veri Akisi

```text
testSignal_q15[]
-> software FIR reference
-> FMAC coefficient/load
-> FMAC input write
-> FMAC output read
-> output compare
-> cycle table
```

### 6.3. CORDIC ve FMAC Uygulama Pattern'i

Bu kisim tam HAL fonksiyon isimlerini ezberletmek icin degildir. STM32Cube/HAL surumune gore struct ve fonksiyon adlari degisebilir. Ogrenci kendi generated proje kodundaki handle ve init fonksiyonlarini kullanir; fakat uygulama sirasi asagidaki gibi korunur.

CORDIC `atan2` uygulama sirasi:

```text
1. CORDIC peripheral clock/init tamam mi?
2. Function = atan2 secildi mi?
3. Precision ve scale ayari RM0440'a gore kontrol edildi mi?
4. Input x/y float degerleri Q1.31 formatina cevrildi mi?
5. CORDIC hesap baslatildi mi?
6. Raw Q31 output okundu mu?
7. Output normalize angle ise radyana cevrildi mi?
8. Sonuc `atan2f()` referansi ile ayni birimde karsilastirildi mi?
9. DWT cycle ve GPIO marker olcumu kaydedildi mi?
```

FMAC FIR uygulama sirasi:

```text
1. FMAC peripheral clock/init tamam mi?
2. X1/X2/Y local memory araliklari cakismiyor mu?
3. FIR katsayilari q15 formatinda ve saturation riski kontrol edildi mi?
4. Coefficients FMAC'e yuklendi mi?
5. Input samples FMAC'e yazildi mi?
6. Output samples FMAC'ten okundu mu?
7. Software FIR output ile toleransli karsilastirma yapildi mi?
8. DWT cycle ve GPIO marker olcumu kaydedildi mi?
```

Bu iki liste, kod yazarken kontrol listesi gibi kullanilmalidir. Tam HAL API satirlari CubeMX'in urettigi proje ve kullanilan STM32CubeG4 surumune gore uyarlanir.

### 6.4. Opsiyonel ADC Baglantisi

```text
ADC DMA half-buffer
-> scale 12-bit ADC to q15
-> FMAC FIR
-> filtered value
-> application / telemetry
```

Bu opsiyonel akista ADC, DMA ve ping-pong buffer tekrar anlatilmaz; Week4-6 altyapisi kullanilir.

---

## 7. Zamanlama Analizi

### 7.1. Temel Metrikler

Bu deneyde asagidaki metrikler raporlanacaktir:

- **Software WCET:** `atan2f()` veya yazilim FIR fonksiyonunun en uzun cycle suresi.
- **CORDIC latency:** CORDIC hesap baslangici ile sonuc okuma arasindaki cycle suresi.
- **FMAC latency:** FMAC FIR input/output isleminin cycle suresi.
- **Speedup:** Yazilim cycle / donanim cycle.
- **Jitter:** Ayni islem tekrarlandiginda min/max cycle farki.
- **Error:** Donanim sonucu ile yazilim referans sonucu arasindaki sayisal fark.
- **Deadline margin:** Hesaplama suresinin ornekleme veya kontrol periyoduna gore kalan payi.

### 7.2. CORDIC Timing Budget

Ornek 170 MHz sistemde:

```text
software atan2f target      = olculecek, tipik yuzlerce cycle
CORDIC atan2 target         = olculecek, tipik onlarca cycle
control loop period         = 1000 us varsayim
deadline                    = control loop period icinde hesap bitmeli
```

Formul:

```text
time_us = cycles / 170
speedup = softwareCycles / cordicCycles
```

### 7.3. FMAC Timing Budget

Sentetik 32-tap FIR icin:

```text
tap count               = 32
block sample count      = 100
software FIR cycles     = olculecek
FMAC FIR cycles         = olculecek
```

Opsiyonel ADC baglantisinda FMAC isleme suresi, Week5/6'daki half-buffer deadline ile karsilastirilir.

### 7.4. Bu Islem Zamaninda Bitmezse Ne Olur?

- Kontrol dongusu eski aci veya eski filtre cikisiyla karar verir.
- DMA buffer isleme yetismezse eski veri uzerine yeni veri yazilabilir.
- CPU haberlesme, watchdog veya safety gorevlerine gec kalabilir.
- Ortalama CPU yuku dusuk olsa bile tek bir worst-case hesap deadline kacirabilir.

---

## 8. Donanim, Register ve Bellek Davranisi

### 8.1. CORDIC Donanim Davranisi

CORDIC birimi bir peripheral gibi davranir. CPU input degerlerini yazar, fonksiyon/precision/scale ayarlariyla hesaplatir ve sonucu okur.

Izlenecek kavramlar:

| Alan | Anlam |
| :--- | :--- |
| CORDIC function | `sin`, `cos`, `atan`, `atan2`, magnitude gibi secilen islem |
| Precision | Iteration sayisi / dogruluk-hiz dengesi |
| Scale | Input/output olcekleme |
| Input format | Q1.31 veya Q1.15 gibi fixed-point temsil |
| Output format | Sonucun hangi fixed-point formatta okundugu |

### 8.1.1. CORDIC Scale, Precision ve Fonksiyon Bazli Aralik

CORDIC `scale` ve `precision` ayarlari genel gecis ayarlari degildir; secilen matematik fonksiyonuna gore yorumlanmalidir. `sin/cos`, `atan2`, `sqrt`, magnitude gibi fonksiyonlar ayni input araligini ve ayni output scale'ini kullanmaz.

Deney kuralı:

```text
1. Kullanilacak CORDIC function secilir.
2. RM0440 CORDIC function/scale tablolarindan input araligi kontrol edilir.
3. Precision icin once dokumandaki onerilen aralikla baslanir.
4. Cycle ve hata tablosu doldurulur.
5. Daha sonra precision sweep opsiyonel olarak yapilir.
```

Baslangic icin precision degeri deneme-yanilma ile rastgele secilmemelidir. CORDIC fonksiyonu icin referans manualde onerilen precision/iteration araligindan baslanmali, sonra hiz-dogruluk etkisi olculmelidir.

> Kritik not: Scale yanlis ise CORDIC cok hizli ama tamamen yanlis sonuc uretebilir. Bu durumda sorun DWT olcumunde degil, input/output format yorumundadir.

### 8.1.2. CORDIC DMA Ownership Uyarisi

Bu deneyin ana rotasinda CORDIC polling/HAL call ile kullanilir. Daha ileri surumde CORDIC DMA ile kullanilacaksa register ownership kuralina uyulmalidir.

```text
CORDIC DMA aktifken:
DMA owns CORDIC_WDATA / CORDIC_RDATA akisina bagli transferi
CPU ayni anda CORDIC WDATA/RDATA register'larina manuel erisim yapmaz
```

DMA aktifken debug amaciyla CORDIC input/output data register'larini CPU ile okumak veya yazmak transfer state machine'ini bozabilir. Bu kural, Week7'deki SPI DMA buffer ownership kuralinin CORDIC register versiyonudur. CORDIC DMA kullaniliyorsa sonuc debug'u DMA tamamlanma flag'i veya RAM output buffer'i uzerinden yapilmalidir.

### 8.2. FMAC Donanim Davranisi

FMAC, katsayi ve veri buffer'lariyla calisir. FIR icin genel olarak:

```text
coefficient buffer -> FMAC
input sample       -> FMAC
state/history      -> FMAC internal memory
output sample      -> CPU reads
```

FMAC kullaniminda kritik noktalar:

- Katsayilar fixed-point formatta olmalidir.
- Filtre katsayilarinin toplami saturation uretmeyecek sekilde secilmelidir.
- Input ve output formatlari ayni kabul edilmemelidir; scale ve saturation kontrol edilmelidir.
- FMAC konfigürasyonu CubeMX/HAL surumune gore farkli API isimleri uretebilir; ogrenci kendi generated handle ve init fonksiyonlarini kullanmalidir.

### 8.2.1. FMAC Local Memory Yerlesimi

FMAC yalnizca CPU RAM'indeki dizilere bakan pasif bir fonksiyon degildir; kendi local memory alaninda X1, X2 ve Y buffer bolgeleriyle calisir. CubeMX veya HAL konfigürasyonunda bu buffer'larin base address ve size alanlari belirlenir.

Kontrol kurali:

```text
X1 buffer range = X1_BASE ... X1_BASE + X1_SIZE - 1
X2 buffer range = X2_BASE ... X2_BASE + X2_SIZE - 1
Y  buffer range = Y_BASE  ... Y_BASE  + Y_SIZE  - 1
```

Bu araliklar birbiriyle cakismamalidir ve FMAC local memory sinirini asmamalidir. Cakisma olursa FMAC bir buffer'i doldururken diger buffer'in verisini ezebilir; bu durumda firmware calisiyor gibi gorunur ama filtre cikisi anlamsiz olur.

Ornek guvenli yerlesim:

| Buffer | Base Address | Size | Gecerli Aralik |
| :--- | ---: | ---: | :--- |
| X1 input | 0 | 40 | 0 ... 39 |
| X2 coefficient | 40 | 32 | 40 ... 71 |
| Y output | 72 | 20 | 72 ... 91 |

Bu tablo sadece ornek baslangic yerlesimidir. Ogrenci kendi CubeMX/HAL ayarlarinda kullandigi tap sayisi, input block uzunlugu ve output uzunluguna gore ayni aralik hesabini yapmalidir.

Teslim kriteri: FMAC FIR yuklemesinde ogrenci, kullandigi X1/X2/Y base ve size degerlerini rapora yazmali ve araliklarin cakismadigini gostermelidir.

### 8.3. Bellek Davranisi

Bu deneyde dinamik bellek kullanilmaz.

```c
#define FIR_TAP_COUNT        32U
#define FIR_SAMPLE_COUNT     100U

static float atan2Inputs[4][2];
static int32_t cordicInputQ31[2];
static int32_t cordicOutputQ31[2];

static int16_t firInputQ15[FIR_SAMPLE_COUNT] __attribute__((aligned(4)));
static int16_t firOutputSoftwareQ15[FIR_SAMPLE_COUNT] __attribute__((aligned(4)));
static int16_t firOutputFmacQ15[FIR_SAMPLE_COUNT] __attribute__((aligned(4)));
static int16_t firCoefficientsQ15[FIR_TAP_COUNT] __attribute__((aligned(4)));
```

Buffer'lar global/static alanda tutulur. Stack uzerinde buyuk test vektoru veya filtre buffer'i tanimlanmaz.

### 8.4. Q Format ve Saturation

Q15 ornek:

```text
float -1.0 ... +0.9999  <->  int16_t -32768 ... +32767
```

Q31 ornek:

```text
float -1.0 ... +0.999999999  <->  int32_t -2147483648 ... +2147483647
```

Fixed-point donusumlerde saturation uygulanmalidir. `1.2f` gibi aralik disi deger wraparound ile sessizce yanlis sonucu uretmemelidir.

---

## 9. NVIC ve Interrupt Akisi

Week8'in temel rotasi polling/blocked accelerator call ile baslar; amac once hesaplama suresini net olcmektir. Daha ileri surumde CORDIC/FMAC interrupt veya DMA ile kullanilabilir.

Temel akış:

```text
Main Loop
-> GPIO math-start marker
-> DWT start
-> software/CORDIC/FMAC calculation
-> DWT stop
-> GPIO math-done marker
-> counters/table update
```

Interrupt kullanilacaksa kural:

- ISR icinde uzun tablo yazdirma yoktur.
- ISR sadece flag ve kisa marker gunceller.
- Sonuc dogrulama main loop tarafinda yapilir.

---

## 10. Deneyin Amaci

Deney sonunda ogrenci sunlari aciklayabilmelidir:

- `atan2f()` yazilim hesabi ile CORDIC hesabi arasindaki cycle farkini.
- Q1.31 formatina donusumun neden gerekli oldugunu.
- CORDIC sonucunun hizli olmasinin tek basina yeterli olmadigini; dogruluk ve sinir davranisinin da test edilmesi gerektigini.
- FIR filtrede FMAC'in CPU dongusunu nasil azalttigini.
- DWT ve GPIO marker ile matematik islemlerinin WCET degerini nasil kanitlayacagini.
- Fixed-point overflow, saturation ve wraparound risklerini.

---

## 11. Basari Kriterleri

Deney basarili sayilmak icin asagidaki kanitlar uretilmelidir:

1. **Software Baseline:** `atan2f()` veya `sinf/cosf` yazilim fonksiyonu DWT ile olculmeli, `softwareAtan2Cycles` raporlanmalidir.
2. **CORDIC Kaniti:** Ayni test girdisi CORDIC ile hesaplanmali, `cordicCycles` ve hizlanma orani raporlanmalidir.
3. **Dogruluk Kaniti:** CORDIC sonucu yazilim referansiyla karsilastirilmeli, hata tablosu doldurulmalidir.
4. **FMAC Kaniti:** 32-tap FIR filtresi yazilim ve FMAC ile calistirilmali, cycle farki raporlanmalidir.
5. **GPIO Marker Kaniti:** PB11/PB12 veya secilen marker pinlerinde hesap baslangic/bitis darbeleri logic analyzer'da gorulmelidir.
6. **Boundary Fault Kaniti:** 180/-180 derece veya Q format sinir degerlerinde wraparound/saturation davranisi test edilmelidir.
7. **DWT Kaniti:** `DWT->CYCCNT` veya Live Expressions adresi `*((uint32_t *)0xE0001004)` ile cycle counter'in arttigi dogrulanmalidir.

---

## 12. Gerekli Donanimlar

1. **STM32 Geliştirme Kartı:** NUCLEO-G491RE veya CORDIC/FMAC iceren uyumlu STM32G4 karti.
2. **Logic Analyzer veya Osiloskop:** Hesap baslangic/bitis GPIO marker'larini olcmek icin. 20 MHz ogrenci analyzer'i bu deneydeki us seviyeli marker'lar icin yeterlidir.
3. **USB Kablosu:** Programlama, debug ve opsiyonel ST-LINK VCP telemetri icin.
4. **Opsiyonel Analog Kaynak:** FMAC'i ADC buffer ile baglamak isteyenler icin potansiyometre veya sinyal jeneratörü.

---

## 13. Gerekli Yazilimlar

1. **STM32CubeIDE / CubeMX:** CORDIC, FMAC, GPIO, debug ve build icin.
2. **Logic Analyzer Yazilimi:** Marker pulse width ve periyot olcumleri icin.
3. **Seri Terminal:** Opsiyonel cycle tablosu telemetri icin. UART kullanilacaksa Week2'deki non-blocking UART yaklasimi tercih edilmelidir.

---

## 14. Deney Akisi ve Build/Yukleme Sayisi

Bu laboratuvar resmi olarak 4 ayri build ve 4 ayri karta yukleme ile yapilacaktir.

| Yukleme | Firmware Adi | Ana Amac | Olcum Ciktisi |
| :---: | :--- | :--- | :--- |
| 1 | Software Math Baseline | `atan2f()` ve yazilim FIR cycle olcumu | `softwareAtan2Cycles`, `softwareFirCycles` |
| 2 | CORDIC Acceleration | Ayni vektorleri CORDIC ile hesaplamak | `cordicCycles`, hata ve hizlanma tablosu |
| 3 | FMAC FIR | Sentetik q15 vektoru FMAC FIR ile filtrelemek | `fmacCycles`, output compare |
| 4 | Boundary Fault Test | Q format sinirlari, 180/-180 wraparound, saturation | error counters, boundary table |

Ek build/yuklemeler hata duzeltme veya olcum tekrari icindir.

---

## 15. CubeMX Konfigurasyonu

### 15.1. Clock Ayarlari

- SYSCLK: 170 MHz hedeflenir.
- DWT cycle hesaplari `CPU_MHZ = 170U` varsayimina gore yapilir.
- Clock dogrulama Week1/Week6'da yapildigi icin burada tekrar edilmez; ancak raporda sistem clock degeri yazilmalidir.

### 15.2. CORDIC Ayarlari

CubeMX'te CORDIC peripheral enabled yapilir. HAL surumune gore function/precision ayari runtime config ile de yapilabilir.

Onerilen baslangic:

| Ayar | Deger | Not |
| :--- | :--- | :--- |
| Function | atan2 veya sin/cos | Lesson plan hedefi |
| Input format | Q1.31 | Fixed-point egitimi icin |
| Output format | Q1.31 veya angle format | HAL/LL API'ye gore dogrulanir |
| Precision | Referans manualde onerilen araliktan basla | Hiz-dogruluk sweep opsiyonel |
| Scale | Secilen fonksiyona gore | RM0440 CORDIC scale/function tablosu kontrol edilir |

### 15.3. FMAC Ayarlari

CubeMX'te FMAC peripheral enabled yapilir.

Onerilen baslangic:

| Ayar | Deger | Not |
| :--- | :--- | :--- |
| Filter type | FIR | Week8 ana hedef |
| Tap count | 32 | Cycle farki gormek icin yeterli |
| Input format | q15 / int16_t | Basit ve olculebilir |
| Coefficient format | q15 / int16_t | Katsayi toplami saturation uretmeyecek |
| DMA | Ilk deneyde kapali | Once temel davranis olculur |
| Local memory layout | X1/X2/Y base ve size cakismayacak | Raporlanacak |

### 15.4. GPIO Marker Pinleri

| Pin | Gorev |
| :--- | :--- |
| PB11 | HW Math Start marker |
| PB12 | HW Math Done marker |
| `HEARTBEAT_GPIO` | Ana dongu canli marker, bosta uygun pin secilir |

PB11/PB12 Week7'de baska amacla kullanildiysa bu hafta bosta uygun pinlere tasinabilir. Raporlanan pinler mutlaka tabloya yazilmalidir.

---

## 16. CubeIDE USER CODE Yerlesimi

### 16.1. `/* USER CODE BEGIN Includes */`

```c
#include <math.h>
#include <stdint.h>
#include <stdbool.h>
#include <string.h>
```

### 16.2. `/* USER CODE BEGIN PD */`

```c
#define CPU_MHZ                    170U
#define FIR_TAP_COUNT              32U
#define FIR_SAMPLE_COUNT           100U
#define Q31_MAX_FLOAT              0.9999999995f
#define Q15_MAX_FLOAT              0.9999694824f
#define ERROR_LIMIT_Q15            4
```

### 16.3. `/* USER CODE BEGIN PV */`

```c
static float atan2TestVectors[][2] =
{
    {  0.7071067f,  0.7071067f },
    {  0.7071067f, -0.7071067f },
    { -0.7071067f, -0.7071067f },
    { -0.7071067f,  0.7071067f }
};

static int16_t firInputQ15[FIR_SAMPLE_COUNT] __attribute__((aligned(4)));
static int16_t firOutputSoftwareQ15[FIR_SAMPLE_COUNT] __attribute__((aligned(4)));
static int16_t firOutputFmacQ15[FIR_SAMPLE_COUNT] __attribute__((aligned(4)));
static int16_t firCoefficientsQ15[FIR_TAP_COUNT] __attribute__((aligned(4)));

volatile uint32_t softwareAtan2Cycles;
volatile uint32_t cordicAtan2Cycles;
volatile uint32_t softwareFirCycles;
volatile uint32_t fmacFirCycles;
volatile uint32_t maxSoftwareAtan2Cycles;
volatile uint32_t maxCordicAtan2Cycles;
volatile uint32_t maxSoftwareFirCycles;
volatile uint32_t maxFmacFirCycles;
volatile uint32_t cordicBoundaryErrorCount;
volatile uint32_t fmacMismatchCount;
volatile float lastSoftwareAtan2;
volatile float lastCordicAtan2;
volatile int32_t lastCordicRawQ31;
```

### 16.4. `/* USER CODE BEGIN 2 */`

```c
DWT_Init();
Prepare_Fir_Test_Data();
```

### 16.5. `/* USER CODE BEGIN 3 */`

```c
while (1)
{
    Run_Math_Benchmark_Task();
}
```

---

## 17. Kod Parcalari ve Aciklamalar

### 17.1. DWT Cycle Counter

```c
static void DWT_Init(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;

#if defined(DWT_LAR)
    DWT->LAR = 0xC5ACCE55UL;
#endif

    DWT->CYCCNT = 0U;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
}

static uint32_t Cycles_To_Us(uint32_t cycles)
{
    return cycles / CPU_MHZ;
}

static bool DWT_IsEnabled(void)
{
    bool traceEnabled = ((CoreDebug->DEMCR & CoreDebug_DEMCR_TRCENA_Msk) != 0U);
    bool cycleEnabled = ((DWT->CTRL & DWT_CTRL_CYCCNTENA_Msk) != 0U);

    return (traceEnabled && cycleEnabled);
}
```

STM32CubeIDE'de DWT SFRs listesinde gorunmezse Live Expressions'a su ifade eklenebilir:

```c
*((uint32_t *)0xE0001004)
```

Bu adres `DWT->CYCCNT` adresidir.

`CYCCNT` degeri artmiyorsa yalnizca `0xE0001004` adresine bakmak yetmez. Once cycle counter enable bitinin set oldugu dogrulanmalidir:

```c
*((uint32_t *)0xE0001000)   /* DWT->CTRL */
```

`DWT->CTRL` icindeki `CYCCNTENA` biti 1 olmalidir. `DWT_Init()` fonksiyonu hem `CoreDebug->DEMCR.TRCENA` bitini hem de `DWT->CTRL.CYCCNTENA` bitini set eder. `CYCCNT` hep 0 kaliyorsa su sira izlenir:

```text
1. DWT_Init() gercekten cagrildi mi?
2. CoreDebug->DEMCR.TRCENA set mi?
3. DWT->CTRL.CYCCNTENA set mi?
4. Debug oturumu core'u durdurdugu icin sayac beklenen anda artmiyor olabilir mi?
```

Not: Bazi CMSIS/cekirdek konfigürasyonlarinda DWT register'lari kilitli gelebilir. Header dosyasi `DWT_LAR` alanini destekliyorsa `DWT_Init()` icindeki kosullu unlock satiri kullanilir. `DWT->LAR` alanini kosulsuz yazmak dogru degildir; bazi STM32G4 proje header'larinda bu alan tanimli olmayabilir ve derleme hatasi olusturabilir.

`DWT_IsEnabled()` false donuyorsa cycle tablolarini doldurmayin. Once DWT init ve debug ayarlarini duzeltin; aksi halde hizlanma tablosu sayisal olarak gecersiz olur.

### 17.2. GPIO Marker Makrolari

```c
#define MATH_START()  HAL_GPIO_WritePin(GPIOB, GPIO_PIN_11, GPIO_PIN_SET)
#define MATH_DONE()   HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_SET)
#define MATH_CLEAR()  do { \
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_11, GPIO_PIN_RESET); \
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, GPIO_PIN_RESET); \
} while (0)
```

Marker pinleri hesap suresini fiziksel olarak gormek icindir. Pin secimleri CubeMX'teki gercek projeye gore uyarlanabilir.

### 17.3. Float -> Q31 Donusumu

```c
static int32_t Float_To_Q31(float value)
{
    int32_t result;

    if (value >= Q31_MAX_FLOAT)
    {
        result = INT32_MAX;
    }
    else if (value <= -1.0f)
    {
        result = INT32_MIN;
    }
    else
    {
        result = (int32_t)(value * 2147483648.0f);
    }

    return result;
}

static float Q31_To_Float(int32_t value)
{
    return ((float)value) / 2147483648.0f;
}
```

Bu fonksiyon wraparound yerine saturation uygular. Boundary testte bu davranis ozellikle kontrol edilecektir.

### 17.4. Software atan2 Baseline

```c
static float Measure_Software_Atan2(float y, float x)
{
    uint32_t start;
    float result;

    MATH_CLEAR();
    MATH_START();
    start = DWT->CYCCNT;

    result = atan2f(y, x);

    softwareAtan2Cycles = (uint32_t)(DWT->CYCCNT - start);
    MATH_DONE();

    if (softwareAtan2Cycles > maxSoftwareAtan2Cycles)
    {
        maxSoftwareAtan2Cycles = softwareAtan2Cycles;
    }

    lastSoftwareAtan2 = result;
    return result;
}
```

### 17.5. CORDIC atan2 Iskeleti

HAL CORDIC API adlari STM32CubeIDE/HAL surumune gore kucuk farklar gosterebilir. Bu nedenle asagidaki kod, generated `hcordic` handle ve HAL dokumaniyla uyarlanacak bir iskelet olarak verilmiştir.

```c
static float Measure_Cordic_Atan2(float y, float x)
{
    uint32_t start;
    int32_t inputQ31[2];
    int32_t outputQ31[1];
    float result;

    inputQ31[0] = Float_To_Q31(x);
    inputQ31[1] = Float_To_Q31(y);

    MATH_CLEAR();
    MATH_START();
    start = DWT->CYCCNT;

    /*
     * CubeMX/HAL surumune gore:
     * 1. CORDIC function atan2 olarak configure edilir.
     * 2. inputQ31 yazilir.
     * 3. outputQ31 okunur.
     *
     * Ornek HAL akisi:
     * HAL_CORDIC_Configure(&hcordic, &cordicConfig);
     * HAL_CORDIC_Calculate(&hcordic, inputQ31, outputQ31, 1U, HAL_MAX_DELAY);
     */

    cordicAtan2Cycles = (uint32_t)(DWT->CYCCNT - start);
    MATH_DONE();

    if (cordicAtan2Cycles > maxCordicAtan2Cycles)
    {
        maxCordicAtan2Cycles = cordicAtan2Cycles;
    }

    lastCordicRawQ31 = outputQ31[0];
    result = Q31_To_Float(outputQ31[0]);
    lastCordicAtan2 = result;

    return result;
}
```

> Kritik not: CORDIC angle output'unun hangi araliga ve hangi scale'e karsilik geldigini HAL/LL dokumanindan dogrulayin. Rapor, CORDIC cikisinin radyan mi normalize angle mi olarak yorumlandigini acikca belirtmelidir.

`atan2` icin sik gorulen hata, Q1.31 cikisi dogrudan radyan sanmaktir. Kullanilan STM32G4 CORDIC ayari cikisi normalize aci olarak veriyorsa deger `angle / pi` anlamina gelir. Bu durumda radyan karsilastirmasi yapmadan once donusum su sekilde uygulanir:

```c
#define PI_F    3.14159265358979323846f

static float Cordic_NormalizedAngle_To_Rad(int32_t angleQ31)
{
    return Q31_To_Float(angleQ31) * PI_F;
}
```

Bu nedenle `lastCordicAtan2` degiskenine yazilan degerin birimi raporda acik yazilmalidir: `normalized angle` veya `radian`. Yazilim referansi `atan2f()` radyan urettigi icin hata tablosunda iki taraf ayni birime cevrilmeden karsilastirma yapilmaz.

### 17.6. Q15 FIR Test Verisi

```c
static int16_t Float_To_Q15(float value)
{
    int16_t result;

    if (value >= Q15_MAX_FLOAT)
    {
        result = INT16_MAX;
    }
    else if (value <= -1.0f)
    {
        result = INT16_MIN;
    }
    else
    {
        result = (int16_t)(value * 32768.0f);
    }

    return result;
}

static void Prepare_Fir_Test_Data(void)
{
    for (uint32_t i = 0; i < FIR_SAMPLE_COUNT; i++)
    {
        float sample = ((i % 16U) < 8U) ? 0.5f : -0.5f;
        firInputQ15[i] = Float_To_Q15(sample);
    }

    for (uint32_t k = 0; k < FIR_TAP_COUNT; k++)
    {
        /* Basit moving average: toplam katsayi yaklasik 1.0 */
        firCoefficientsQ15[k] = Float_To_Q15(1.0f / (float)FIR_TAP_COUNT);
    }
}
```

### 17.7. Software FIR Baseline

```c
static void Measure_Software_Fir(void)
{
    uint32_t start;

    MATH_CLEAR();
    MATH_START();
    start = DWT->CYCCNT;

    for (uint32_t n = 0; n < FIR_SAMPLE_COUNT; n++)
    {
        int32_t acc = 0;

        for (uint32_t k = 0; k < FIR_TAP_COUNT; k++)
        {
            if (n >= k)
            {
                acc += ((int32_t)firInputQ15[n - k] * (int32_t)firCoefficientsQ15[k]);
            }
        }

        acc = acc >> 15;

        if (acc > INT16_MAX)
        {
            acc = INT16_MAX;
        }
        else if (acc < INT16_MIN)
        {
            acc = INT16_MIN;
        }

        firOutputSoftwareQ15[n] = (int16_t)acc;
    }

    softwareFirCycles = (uint32_t)(DWT->CYCCNT - start);
    MATH_DONE();

    if (softwareFirCycles > maxSoftwareFirCycles)
    {
        maxSoftwareFirCycles = softwareFirCycles;
    }
}
```

### 17.8. FMAC FIR Iskeleti

FMAC HAL API ayrintilari CubeMX/HAL surumune gore degisebilir. Bu bolumde beklenen mimari akis verilir. Ogrenci generated FMAC init koduna gore fonksiyon adlarini uyarlamalidir.

```c
static void Measure_Fmac_Fir(void)
{
    uint32_t start;

    MATH_CLEAR();
    MATH_START();
    start = DWT->CYCCNT;

    /*
     * Beklenen FMAC akisi:
     * 1. FMAC FIR filtre parametrelerini configure et.
     * 2. firCoefficientsQ15[] katsayilarini FMAC'e yukle.
     * 3. firInputQ15[] orneklerini FMAC input'a ver.
     * 4. firOutputFmacQ15[] sonuc buffer'ini oku.
     *
     * CubeMX/HAL generated isimleri projeye gore dogrulanmalidir.
     */

    fmacFirCycles = (uint32_t)(DWT->CYCCNT - start);
    MATH_DONE();

    if (fmacFirCycles > maxFmacFirCycles)
    {
        maxFmacFirCycles = fmacFirCycles;
    }
}
```

### 17.9. FMAC Sonuc Karsilastirma

```c
static void Compare_Fir_Outputs(void)
{
    fmacMismatchCount = 0U;

    for (uint32_t i = 0; i < FIR_SAMPLE_COUNT; i++)
    {
        int32_t diff = (int32_t)firOutputSoftwareQ15[i] - (int32_t)firOutputFmacQ15[i];

        if (diff < 0)
        {
            diff = -diff;
        }

        if (diff > ERROR_LIMIT_Q15)
        {
            fmacMismatchCount++;
        }
    }
}
```

---

## 18. Adim Adim Uygulama

### 18.1. Yukleme 1 - Software Math Baseline

1. CubeMX'te GPIO marker pinlerini hazirlayin.
2. `DWT_Init()` fonksiyonunu ekleyin.
3. `Measure_Software_Atan2()` fonksiyonunu calistirin.
4. `Measure_Software_Fir()` fonksiyonunu calistirin.
5. Live Expressions'ta cycle degerlerini izleyin.
6. Logic analyzer'da PB11/PB12 marker pulse genisligini olcun.

### 18.2. Yukleme 2 - CORDIC Acceleration

1. CubeMX'te CORDIC peripheral'i enable edin.
2. CORDIC function ayarini atan2 veya sin/cos icin yapin.
3. Float test vektorlerini Q1.31 formatina donusturun.
4. CORDIC hesap suresini DWT ile olcun.
5. Yazilim sonucu ile CORDIC sonucunu karsilastirin.
6. Fark tablosunu doldurun.

### 18.3. Yukleme 3 - FMAC FIR

1. CubeMX'te FMAC peripheral'i enable edin.
2. 32-tap moving average katsayilarini hazirlayin.
3. Sentetik q15 test sinyalini olusturun.
4. Yazilim FIR baseline'i calistirin.
5. FMAC FIR iskeletini generated HAL API'ye gore uyarlayin.
6. Output buffer'lari karsilastirin.
7. Cycle ve speedup tablosunu doldurun.

### 18.4. Yukleme 4 - Boundary Fault Test

1. `x,y` vektorlerini 180/-180 derece sinirlarina yakin secin.
2. `x = -1.0f, y = +0.0f` ve `x = -1.0f, y = -0.0f` gibi sinir durumlari deneyin.
3. Q1.31 saturation davranisini test edin.
4. `1.2f`, `-1.2f` gibi aralik disi inputlarin clamp edildigini dogrulayin.
5. CORDIC sonucunda beklenmeyen wraparound varsa `cordicBoundaryErrorCount` artirin.

---

## 19. Debug Bolumu

### 19.1. Breakpoint

Breakpoint noktalar:

- `DWT_Init()`
- `Measure_Software_Atan2()`
- `Measure_Cordic_Atan2()`
- `Measure_Software_Fir()`
- `Measure_Fmac_Fir()`
- `Compare_Fir_Outputs()`

### 19.2. Register View

Izlenecek alanlar:

```text
CORDIC registers / status
FMAC registers / status
GPIO output data registers
DWT->CYCCNT veya Live Expressions adresi
```

SVD/SFR listesinde DWT gorunmuyorsa Live Expressions:

```c
*((uint32_t *)0xE0001004)
```

### 19.3. Memory View

Izlenecek buffer'lar:

- `firInputQ15`
- `firCoefficientsQ15`
- `firOutputSoftwareQ15`
- `firOutputFmacQ15`
- `cordicInputQ31`
- `cordicOutputQ31`

### 19.4. Live Expressions

```text
*((uint32_t *)0xE0001004)
softwareAtan2Cycles
cordicAtan2Cycles
softwareFirCycles
fmacFirCycles
maxSoftwareAtan2Cycles
maxCordicAtan2Cycles
maxSoftwareFirCycles
maxFmacFirCycles
lastSoftwareAtan2
lastCordicAtan2
lastCordicRawQ31
cordicBoundaryErrorCount
fmacMismatchCount
```

### 19.5. Call Stack

Bu deneyde temel akış main loop tarafindan tetiklenir:

```text
main()
-> Run_Math_Benchmark_Task()
-> Measure_Software_Atan2() / Measure_Cordic_Atan2()
```

FMAC veya CORDIC interrupt kullanilirsa callback akisi ayrica raporlanmalidir.

---

## 20. Performans ve Kaynak Kullanimi

### 20.1. Cycle -> Mikro-saniye

```text
time_us = cycles / 170
```

GPIO marker pulse genisligi ile DWT cycle olcumu ayni fiziksel sureyi gostermelidir. Ornek:

```text
100 cycle / 170 MHz = 0.588 us
```

Logic analyzer'da PB11/PB12 veya secilen marker pinleri arasinda olculen pulse genisligi, `cycles / 170` hesabiyla ayni mertebede olmalidir. Kucuk farklar HAL GPIO yazma overhead'i, analyzer resolution ve interrupt etkilerinden kaynaklanabilir. Buyuk fark varsa DWT init, CPU clock varsayimi veya marker pin kodunun olculen bolgeyi gercekten sardigi kontrol edilmelidir.

### 20.2. Speedup Hesabi

```text
cordic_speedup = softwareAtan2Cycles / cordicAtan2Cycles
fmac_speedup   = softwareFirCycles / fmacFirCycles
```

### 20.3. CPU Load Yorumu

Hizlandirici kullanmak CPU'nun hic calismadigi anlamina gelmez. CPU hala:

- input format donusumu yapar,
- peripheral'i configure eder,
- sonucu okur,
- dogruluk kontrolu yapar.

Ancak agir matematik dongusu veya trigonometrik hesap donanima tasinir. Bu yuzden cycle kazanci yalnizca tek fonksiyon icin degil, tum kontrol dongusu icin yorumlanmalidir.

---

## 21. Beklenen Ciktilar

Normal calismada:

- `softwareAtan2Cycles > cordicAtan2Cycles` olmalidir.
- `softwareFirCycles > fmacFirCycles` hedeflenir.
- CORDIC sonucu yazilim referansina kabul edilebilir hata ile yakin olmalidir.
- FMAC output ile yazilim FIR output arasinda sinirli q15 fark olmalidir.
- `fmacMismatchCount == 0` veya raporda aciklanan kucuk tolerans icinde kalmalidir.

Fault/boundary testte:

- Aralik disi input clamp edilmelidir.
- Wraparound olursa hata sayaci artmalidir.
- 180/-180 derece sinirinda aci yorumunun normalize edilmesi gerektigi raporda aciklanmalidir.

---

## 22. Fault Senaryolari

### 22.1. Fault 1 - Q Format Aralik Disi Input

Senaryo: `1.2f` ve `-1.2f` gibi degerleri Q31/Q15 donusum fonksiyonuna verin.

Beklenen:

- Deger saturate edilir.
- Wraparound olusmaz.
- Boundary error sayaci artabilir veya raporda clamp davranisi aciklanir.

### 22.2. Fault 2 - 180/-180 Aci Siniri

Senaryo: `atan2f()` ve CORDIC atan2 sonucunu `x < 0`, `y` cok kucuk pozitif/negatif durumlarda karsilastirin.

Beklenen:

- Aci +pi ile -pi arasinda sicrama yapabilir.
- Bu matematiksel olarak normal olabilir; uygulama normalize etmelidir.
- Yanlis yorumlanirsa gimbal veya motor kontrolu ani yon degisimi sanar.

### 22.3. Fault 3 - FIR Saturation

Senaryo: Katsayi toplamini 1.0'dan buyuk yapin veya input genligini artirin.

Beklenen:

- Yazilim ve FMAC saturation davranisi karsilastirilir.
- Output clipping gorulebilir.
- `fmacMismatchCount` artabilir.

### 22.4. Fault 4 - Yanlis Scale

Senaryo: CORDIC cikisini yanlis scale ile float'a cevirin.

Beklenen:

- Cycle suresi iyi gorunur ama sonuc yanlistir.
- Bu deney hiz ve dogrulugun birlikte dogrulanmasi gerektigini gosterir.

---

## 23. Muhtemel Hatalar, Teshis ve Duzeltme

| Hata | Belirti | Muhtemel Sebep | Teshis | Duzeltme |
| :--- | :--- | :--- | :--- | :--- |
| DWT cycle hep 0 | Cycle sayaci artmiyor | DWT init yok, trace enable degil veya CYCCNTENA 0 | Live Expressions `0xE0001004`, `0xE0001000` | `DWT_Init()` cagir, `CYCCNTENA` bitini dogrula |
| CORDIC sonucu cok farkli | Hizli ama yanlis sonuc | Q format, function-specific input range veya angle scale yanlis | Raw Q31 ve float karsilastirma, RM0440 scale tablosu | HAL/LL CORDIC format ve scale dokumanini kontrol et |
| CORDIC DMA kilitleniyor | DMA tamamlanmiyor veya sonuc gelmiyor | DMA aktifken CPU WDATA/RDATA register'ina dokundu | DMA flag, CORDIC status, debug erisimleri | DMA aktifken CORDIC data register'larini CPU ile okuma/yazma |
| CORDIC HardFault | Peripheral clock/init eksik | CubeMX CORDIC enable edilmedi | Call Stack, RCC register | CORDIC clock/init etkinlestir |
| FMAC output sifir | Katsayi/input yuklenmedi | FMAC buffer/config eksik veya local memory layout yanlis | Memory View, FMAC status, X1/X2/Y base-size | Katsayi/input yukleme sirasini ve local memory araliklarini kontrol et |
| FMAC output anlamsiz | Kod calisiyor ama filtre sonucu sacma | X1/X2/Y local memory alanlari cakisti | X1/X2/Y aralik hesabi | Base/size degerlerini cakismayacak sekilde ayarla |
| FMAC mismatch fazla | Yazilim ve FMAC farkli scale | Q15 shift/saturation farkli | Output tablo karsilastirma | Scale ve saturation politikasini esitle |
| GPIO marker yok | Logic analyzer darbe gormuyor | Pin CubeMX output degil veya yanlis pin | GPIO ODR/MODER | Marker pinlerini dogrula |

---

## 24. Duzeltme Yontemleri

1. **Once yazilim referansini dogrula:** Donanim sonucu ancak guvenilir bir yazilim baseline ile karsilastirilabilir.
2. **Q formatini tek yerde tanimla:** Donusum fonksiyonlarini kopyala-yapistir ile cogaltma.
3. **DWT self-check yap:** `DWT->CYCCNT` artmiyorsa cycle tablolarini doldurma.
4. **GPIO marker ile fiziksel kanit al:** Debugger tek basina timing kaniti degildir.
5. **Boundary inputlari test et:** Sadece 45 derece gibi kolay degerlerle yetinme.
6. **FMAC API'yi generated projeye gore dogrula:** HAL surum farklari olabilir.
7. **CORDIC scale tablosunu kontrol et:** Her CORDIC fonksiyonu ayni input/output araligini kullanmaz.
8. **FMAC local memory araliklarini hesapla:** X1/X2/Y buffer alanlari cakismamalidir.

---

## 25. Dogrulama ve Kanitlama

| Iddia | Kanit Araci |
| :--- | :--- |
| Software baseline olculdu | DWT cycle + GPIO marker |
| CORDIC hiz kazanci var | `softwareAtan2Cycles` / `cordicAtan2Cycles` |
| CORDIC sonucu dogru | Yazilim atan2 fark tablosu |
| FMAC FIR calisti | Output buffer ve cycle tablosu |
| Fixed-point sinirlari guvenli | Boundary test ve error counter |
| DWT aktif | Live Expressions `*((uint32_t *)0xE0001004)` |
| DWT enable dogrulandi | `DWT->CTRL` adresi `*((uint32_t *)0xE0001000)` ve `CYCCNTENA` biti |
| Marker-DWT tutarliligi | Logic analyzer pulse width yaklasik `cycles / 170` us ile uyumlu |
| FMAC local memory guvenli | X1/X2/Y base-size araliklari cakismiyor |

---

## 26. Olcum Tablolari

### 26.1. CORDIC Karsilastirma

| Test | Software Cycle | CORDIC Cycle | Software us | CORDIC us | Speedup | Hata |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| atan2 Q1 | | | | | | |
| atan2 Q2 | | | | | | |
| atan2 Q3 | | | | | | |
| atan2 Q4 | | | | | | |

### 26.2. FMAC FIR Karsilastirma

| Test | Tap | Sample | Software Cycle | FMAC Cycle | Speedup | Mismatch |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Moving average | 32 | 100 | | | | |
| Saturation test | 32 | 100 | | | | |

### 26.3. Boundary Test Tablosu

| Input | Beklenen | Olculen | Durum |
| :--- | :--- | :--- | :--- |
| `x=-1, y=+0` | +pi veya normalize sinir | | |
| `x=-1, y=-0` | -pi veya normalize sinir | | |
| `value=1.2` | saturate | | |
| `value=-1.2` | saturate | | |

---

## 27. Teslim Edilecekler

1. Software `atan2f()` ve CORDIC cycle tablosu.
2. Software FIR ve FMAC FIR cycle tablosu.
3. Logic analyzer ekran goruntusu: math start/done marker pulse.
4. Live Expressions ekran goruntusu: cycle sayaclari ve error counter'lar.
5. CORDIC yazilim referans fark tablosu.
6. FMAC output mismatch tablosu.
7. CORDIC function/scale/precision ayarlarinin RM0440'a gore kontrol edildigini gosteren kisa not.
8. FMAC X1/X2/Y local memory base-size aralik tablosu.
9. Boundary fault test sonucu.
10. Kisa cevaplar.
11. Git commit mesaji:

```text
Week 8: Benchmark CORDIC and FMAC hardware acceleration with fixed-point validation
```

---

## 28. Lesson Plan Kapsama Kontrolu

- [x] **Learning objective karsilandi:** STM32G4 CORDIC ve FMAC donanimsal matematik hizlandirma olarak ele alindi.
- [x] **CORDIC kapsandi:** atan2/sin-cos hedefi, Q1.31 ve cycle olcumu verildi.
- [x] **FMAC kapsandi:** FIR filtre, sentetik q15 vektor ve opsiyonel ADC baglantisi verildi.
- [x] **Cycle Counting Profiling kapsandi:** DWT, cycle tabloları ve speedup formulleri eklendi.
- [x] **Kod evrimi kapsandi:** Yazilim baseline -> CORDIC -> FMAC -> boundary fault olarak 4 yukleme tanimlandi.
- [x] **Logic analyzer beklentisi kapsandi:** Math start/done marker pinleri verildi.
- [x] **Minimum verification kapsandi:** CPU cycle dususu ve output dogrulugu basari kriteri yapildi.
- [x] **Fault injection kapsandi:** 180/-180 siniri, saturation ve scale hatalari eklendi.
- [x] **Kendini sina sorulari kapsandi:** CORDIC fixed-point, FMAC FIR/IIR ve hiz gerekmese bile accelerator kullanimi soruldu.

---

## 29. Ogrenilen Muhendislik Prensibi

Bu deneyin ana dersi sudur:

> Hızlandırıcı kullanmak, sadece fonksiyonu degistirmek degil; veri formatini, dogrulugu, timing'i ve hata sinirlarini birlikte tasarlamaktir.

CORDIC ve FMAC, CPU'yu matematik yukunden kurtarabilir. Fakat yanlis Q format, yanlis scale veya dogrulanmamis saturation davranisi, cok hizli yanlis sonuclar uretir. Profesyonel tasarimda hiz kazanci ancak dogruluk ve timing kanitiyla anlamlidir.

---

## 30. Teknik Terimler Sozlugu

| Terim | Tanim |
| :--- | :--- |
| CORDIC | Trigonometrik/vektorel hesaplari fixed-point donanimla hizlandiran birim |
| FMAC | Filter Mathematical Accelerator; FIR/IIR filtreleri hizlandiran birim |
| Fixed-point | Ondalik degerlerin tamsayi icinde sabit olcek ile temsil edilmesi |
| Q1.31 | 1 sign + 31 fractional bit kullanan fixed-point format |
| Q15 | 16-bit fixed-point temsil, genellikle -1.0 ... +0.999 araligi |
| Saturation | Aralik disi degeri maksimum/minimum sinirda tutma |
| Wraparound | Aralik disi degerin tasip baska bir degere donmesi |
| WCET | Worst Case Execution Time, en kotu durum calisma suresi |
| Speedup | Yazilim suresinin donanim suresine orani |
| FIR | Finite Impulse Response filtre |
| IIR | Infinite Impulse Response filtre |

---

## 31. Kendini Sina

1. CORDIC neden float yerine fixed-point formatlarla calisir?
2. Q1.31 formatinda `1.0f` neden dogrudan temsil edilemez?
3. `atan2f()` sonucu ile CORDIC sonucu farkliysa once hangi uc seyi kontrol edersiniz?
4. FMAC FIR ile yazilim FIR cikisi neden birebir ayni olmayabilir?
5. Hız kritik degilse bile CORDIC/FMAC kullanmak neden faydali olabilir?
6. Cycle sayisi dusuk ama sayisal hata buyukse deney basarili sayilir mi?
7. Boundary test neden sadece kolay acilarla test yapmaktan daha degerlidir?

---

## 32. Kalite Kontrol Listesi

- [ ] DWT cycle counter aktif ve Live Expressions'ta artiyor.
- [ ] `DWT_IsEnabled()` true donuyor.
- [ ] GPIO marker pulse genisligi DWT cycle hesabiyla ayni mertebede.
- [ ] Software `atan2f()` baseline olculdu.
- [ ] CORDIC atan2 cycle olculdu.
- [ ] CORDIC sonucu yazilim referansi ile karsilastirildi.
- [ ] CORDIC function-specific scale/precision ayarlari referans manuale gore kontrol edildi.
- [ ] CORDIC DMA kullanildiysa CPU WDATA/RDATA register'larina DMA sirasinda erisilmedi.
- [ ] Q1.31 donusum fonksiyonu saturation uyguluyor.
- [ ] Software FIR baseline olculdu.
- [ ] FMAC FIR output buffer'i elde edildi.
- [ ] FMAC X1/X2/Y local memory araliklari cakismiyor.
- [ ] FMAC output yazilim FIR ile karsilastirildi.
- [ ] Logic analyzer marker pulse ekran goruntusu alindi.
- [ ] 180/-180 boundary testi yapildi.
- [ ] Lesson plan kapsama kontrolu tamamlandi.

---

## 33. Resmi Dokumantasyon Referanslari

1. **STM32G4 Reference Manual (RM0440):** CORDIC ve FMAC peripheral register ve davranislari.
2. **STM32G4 HAL Driver Documentation (UM2570):** CORDIC/FMAC HAL kullanim yaklasimi ve peripheral init akisi.
3. **ARM Cortex-M4 Programming Manual (PM0214):** DWT Cycle Counter ve exception/debug davranisi.
4. **NUCLEO-G491RE Board User Manual:** Pin mapping ve ST-LINK debug baglantilari.

---

## 34. Gelistirme Onerileri

1. **Precision Sweep Yapin**
   CORDIC precision ayarini degistirerek cycle ve hata farkini tabloya dokun.

2. **ADC Buffer Entegrasyonu Ekleyin**
   Week6'daki ADC DMA half-buffer'ini q15'e cevirip FMAC FIR'e baglayin.

3. **UART Telemetri Ekleyin**
   Cycle tablolarini non-blocking UART ile PC'ye gonderin. ST-LINK VCP kullanilacaksa USART2 PA2/PA3 hattinin kart uzerinde ST-LINK'e bagli oldugu kontrol edilmelidir; haberlesme gelmiyorsa NUCLEO-G491RE semasindaki ilgili SB17/SB18/SB22/SB23 solder bridge durumlarini kontrol edin.

4. **FMAC IIR Deneyi Ekleyin**
   FIR yerine basit bir IIR low-pass filtre kurup stability ve saturation davranisini karsilastirin.

5. **CORDIC sin/cos Lookup Karsilastirmasi**
   CORDIC sin/cos, `math.h` ve lookup table yaklasimlarini cycle/dogruluk acisindan karsilastirin.

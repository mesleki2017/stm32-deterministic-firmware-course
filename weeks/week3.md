
---

# 🟢 Week 3 — STM32 Nucleo G491RE Time-Triggered Scheduler & State Machine Lab

## 🎯 1. Amaç

Bu deneyde, bare-metal bir gömülü sistemde birden fazla görevin (Task) bir Gerçek Zamanlı İşletim Sistemi (RTOS) olmadan, zaman tetiklemeli (Time-Triggered) bir mimariyle nasıl deterministik olarak yönetileceği; Sonlu Durum Makineleri (State Machine) ile buton arklarının (Debounce) nasıl engelleneceği ve donanımsal sayaçlar (DWT) ile kritik zaman bütçelerinin nasıl izleneceği pratik olarak incelenecektir.

### 💡 1.0. Motivasyon: Ben Bunları Neden Öğreniyorum?

Gömülü yazılım dünyasında bir geliştirici olarak işe girdiğinizde veya profesyonel bir ürün tasarladığınızda, bu deneyde öğrendiğiniz kavramlar şu kritik problemleri çözecektir:

1. **Neden Kendi Scheduler'ımızı Yazıyoruz?**
   Piyasadaki her mikrodenetleyicide (özellikle düşük maliyetli ve kısıtlı kaynaklara sahip beyaz eşyalar, akıllı prizler veya otomotiv kapı kontrol ünitelerinde) bir RTOS çalıştırmak RAM ve Flash bütçesi (örn. <4KB RAM) nedeniyle imkansız veya gereksizdir. Ayrıca, emniyet-kritik sertifikasyon süreçlerinde karmaşık bir RTOS kernelini doğrulamak yerine, basit ve deterministik bir cooperative zamanlayıcıyı sertifikalandırmak çok daha kolay ve ucuzdur. Bu deney, RTOS yükü olmadan birden fazla görevi milisaniye hassasiyetinde nasıl yöneteceğinizi öğretir.

2. **Neden Lojik Analizör Kullanıyorum? (Neden Breakpoint Yetmez?)**
   Gerçek zamanlı sistemlerdeki kritik zamanlama hatalarını (örneğin bir motor sürücünün milisaniyelik gecikmeler yüzünden kilitlenmesi veya haberleşme paketlerinin kaçması) hata ayıklayıcı (debugger) ile durdurarak analiz edemezsiniz. İşlemciyi durdurduğunuz an fiziksel dünya durmaz, zaman akmaya devam eder. Lojik analizör, sistem çalışırken arka plandaki sinyalleri izlemenizi sağlayan en güçlü silahınızdır. Jitter ve CPU kullanım oranını fiziksel olarak ölçmek, bir gömülü yazılımcıyı masaüstü yazılımcısından ayıran temel beceridir.

3. **Neden Failsafe (Güvenli Çöküş) Tasarlıyoruz?**
   *"Yazılım er ya da geç hata yapacaktır."* Endüstriyel bir üründe (örneğin bir infüzyon pompası veya otonom araçta) bir görevin zaman bütçesini aşması veya kilitlenmesi durumunda sistemin hiçbir şey olmamış gibi çalışmaya devam etmesi can veya mal kaybına yol açar. Geliştirici olarak göreviniz sistemin çökmesini tamamen engellemek değil; **çöktüğünde bunu anında fark edip tehlikeli çıkışları (örn. motor gücünü) kapatarak sistemi güvenli bir duruma (Safe State) çekmektir.**

### 🔬 1.1. Deneyin Bilimsel Hipotezi
Cooperative (işbirlikçi) scheduler yapılarında, zaman paylaşılan kritik bir kaynaktır. Bloklayan tek bir görev (örn. Polling UART Transmit), sistemdeki diğer tüm bağımsız periyodik görevlerin zamanlama hassasiyetini (Jitter) zincirleme olarak bozarak determinizmi ortadan kaldırır.

### 🎓 1.2. Beklenen Öğrenme Çıktıları
Bu deney sonunda öğrencinin aşağıdaki mühendislik çıkarımlarını yapabilmesi beklenmektedir:
*   **Zamanın Kaynak Yönetimi:** Bare-metal cooperative sistemlerde zamanın ortaklaşa paylaşılan en kritik donanım kaynağı olduğunu kavramak.
*   **Blokaj Maliyeti:** Polling tabanlı bloklayan kodların scheduler üzerindeki yıkıcı etkisini analiz edebilmek ve non-blocking DMA TX mimarilerinin gerekliliğini sistem seviyesinde gerekçelendirebilmek.
*   **Fiziksel Zaman Analizi:** Mantıksal analizör (Logic Analyzer) kullanarak jitter ve görev periyot sapmalarını fiziksel olarak ölçebilmek.
*   **Failsafe Yaklaşımı:** WCET (En Kötü Senaryo Yürütme Süresi) ihlali durumlarında, sistemin güvenli bir moda (Failsafe/Safe-State) geçirilmesi zorunluluğunu anlamak.
*   **Kesme (ISR) Etkisi:** Kesmelerin asenkron doğasını ve bunların cooperative scheduler zamanlaması üzerindeki kaçınılmaz jitter etkisini kavramak.

### 🎯 1.3. Başarı Kriterleri (Acceptance Criteria)
Deneyin başarıyla tamamlanmış sayılması için öğrencinin aşağıdaki üç kriteri gözlemlemesi ve doğrulaması gerekir:
1.  **Jitter Tepe Noktası:** UART telemetri görevi (`Task 3`) inaktifken `Task 1` (LED) periyodundaki jitter mikrosaniyeler seviyesindeyken, UART aktifleştiğinde bu jitter'ın **milisaniyeler seviyesine (~1.2ms)** çıktığının lojik analizörde gözlemlenmesi.
2.  **Mühlet Aşımı (Overrun) Tespiti:** Sistem normal çalışırken `missedDeadlines` sayaçlarının **0** kalması; hata enjeksiyonu yapıldığında (LED görevi sabote edildiğinde) bu sayacın hızla arttığının Live Expressions ekranından gözlemlenmesi.
3.  **Güvenli Çöküş (Safe-State):** LED görevi kasıtlı olarak sabote edildiğinde, motor acil kapama pimi olan `PB0`'ın lojik-0 (GND) seviyesine düştüğünün ve `PA5` pimi üzerindeki Panic LED'inin hızlıca flaş yapmaya başladığının doğrulanması.

### 🔄 1.4. Deney Akışı ve Kod Yükleme Adımları
Bu laboratuvar çalışmasında adımları tam olarak kavramak için kod iki farklı aşamada build edilip karta yüklenecektir:
1.  **1. Yükleme (Temiz/Kararlı Durum - Bölüm 6):** Sistemdeki 3 periyodik görevin ve cooperative scheduler'ın normal, çakışmasız çalıştığı ana versiyon. Bu aşamada mantıksal analizör ile normal durum periyot/jitter ölçümleri yapılacaktır.
2.  **2. Yükleme (Hata Enjeksiyonu ve Failsafe - Bölüm 7):** LED görevine kasıtlı olarak $60\mu\text{s}$ gecikme eklenen ve WCET aşımı nedeniyle sistemin kendini korumaya (Failsafe) aldığı sabotaj versiyonu. Bu aşamada sistemin acil durum kapatma çıkışını (`PB0`) sıfırlaması ve hızlı Panic LED flaşörü ile kilitlenmesi gözlemlenecektir.

### 🛠️ 1.5. Gerekli Donanım ve Yazılım Listesi

Bu deneydeki fiziksel ölçümleri ve hata ayıklama işlemlerini gerçekleştirebilmek için aşağıdaki donanım ve yazılım araçlarına ihtiyaç duyulmaktadır:

#### **Donanım Bileşenleri:**
1. **STM32 Geliştirme Kartı:** [NUCLEO-G491RE](https://www.st.com/en/evaluation-tools/nucleo-g491re.html) (Cortex-M4 çekirdekli, 170 MHz SYSCLK).
2. **Mantıksal Analizör (Logic Analyzer):** En az 4 kanallı, USB arayüzüne sahip dijital sinyal yakalama cihazı.
3. **Bağlantı Kabloları:** Analizör kanallarını kart üzerindeki debug pinlerine bağlamak için dişi-dişi veya erkek-dişi jumper kablolar.
4. **USB Kablosu:** Kartı bilgisayara bağlamak, güç sağlamak ve hata ayıklamak (SWD) için USB Type-A - Micro-B kablosu.

#### **Yazılım Araçları:**
1. **STM32CubeIDE:** Kod geliştirme, derleme, register/hafıza izleme ve canlı değişken analizi (Live Expressions) için entegre geliştirme ortamı.
2. **PulseView (Sigrok):** Lojik analizörden gelen verileri görselleştirmek, periyot ölçmek ve jitter hesaplamak için kullanılan açık kaynaklı sinyal analiz yazılımı.

---

## 💻 2. Zamanlama (Scheduling) Yaklaşımları ve Endüstriyel Gerçeklik

Gömülü sistemlerde birden fazla görevin (LED, buton, haberleşme) yönetimi, sistemin sertifikasyon limitlerini ve donanım bütçesini doğrudan belirler. Endüstride "Cooperative" (İşbirlikçi) ve "Preemptive" (Öncelikli) yapılar birbirinin düşmanı değil, farklı tasarım gereksinimlerinin araçlarıdır.

### 2.1. RTOS Hakkındaki Yanılgılar ve Doğrular

Güvenlik kritik standartlarda (DO-178C, ISO 26262, IEC 62304) preemptive (öncelikli) RTOS kullanımı oldukça yaygındır ve karmaşık projelerde zorunluluktur. Ancak burada kritik bir ayrım vardır:

* **Standart RTOS:** FreeRTOS gibi açık kaynaklı yapılar dinamik bellek tahsisi (`malloc`) ve karmaşık yığın yönetimleri sebebiyle doğrudan güvenlik kritik sistemlerde (ek önlemler alınmadan) kullanılamaz.
* **Sertifikalı (Certified) RTOS:** Endüstride SafeRTOS, VxWorks Cert veya PikeOS gibi önceden doğrulanmış (Pre-qualified) ticari işletim sistemleri satın alınır. Bu sistemlerde dinamik bellek kullanımı tamamen yasaktır; her görev derleme zamanında statik olarak ayrılmış alanlarda (Static Allocation) çalışır. Geliştirici RTOS'un iç mekanizmasını değil, sadece kendi yazdığı kodun davranışını doğrulamakla yükümlüdür.

### 2.2. Neden Bu Laboratuvarda Kendi Scheduler Yapımızı Kuruyoruz?

Bu çalışmadaki amacımız RTOS'un alternatifi bir işletim sistemi yazmak değildir. Hedefimiz; çok düşük kaynaklı (RAM/Flash) işlemcilerde, RTOS'un getireceği context-switch ve çoklu yığın (Multi-stack) yüklerinden kaçınarak, kesmeler haricinde hiçbir kodun birbirini bölmediği Time-Triggered (Zaman Tetiklemeli) Bare-Metal mimarinin sınırlarını ve zafiyetlerini (Jitter, Interrupt Latency) donanım üzerinde çıplak gözle görmektir.

### 2.3. Bu Deney Neden "Bare-Metal" Kapsamına Giriyor?

Bu çalışmanın tamamen **Bare-Metal (Yalın Donanım)** mimari kapsamında değerlendirilmesinin temel sebepleri şunlardır:

1.  **İşletim Sistemi (OS/RTOS) Katmanının Olmaması:** Görevler (`Task1`, `Task2`, `Task3`) bir işletim sisteminin `xTaskCreate()` gibi API'leri ile değil, bizim C dilinde yazdığımız basit bir **Fonksiyon Göstericisi (Function Pointer)** dizisi (`User_Tasks[]`) ve bir `while(1)` döngüsüyle sırayla çağrılır.
2.  **Tek Bir Yığın (Single Stack) Paylaşımı:** RTOS mimarisinde her göreve RAM üzerinde ayrı bir Stack (yığın) ayrılır ve kernel yığınlar arasında bağlam geçişi (Context Switch) yapar. Bu bare-metal deneyde ise tüm görevler ve ana zamanlayıcı, işlemcinin ana yığınını (**Main Stack - MSP**) ortaklaşa kullanır.
3.  **Çekirdek Register'larına Doğrudan Erişim:** İşlemcinin en alt seviyedeki donanımsal birimlerine doğrudan müdahale edilir. DWT sayacını aktif etmek için `CoreDebug->DEMCR` ve `DWT->CTRL` register'larına, kesmeleri kapatmak için `__disable_irq()` çekirdek komutuna ve uyku için `__WFI()` komutuna doğrudan erişilir.
4.  **İşbirlikçi (Cooperative) Akış Kontrolü:** Görevlerin ne zaman çalışacağına karar veren mekanizma tamamen bizim yazdığımız matematiksel formüldür (`currentTime - lastRun >= period`). Bir görev işlemciyi bloke ederse, donanım veya OS bunu fark edip görevi durduramaz; kontrol tamamen yazılımcıdadır.
5.  **Donanımsal Zaman Referansı (SysTick / DWT):** Zamanı yöneten bir işletim sistemi "System Tick" kesme yöneticisi yoktur; doğrudan donanım saat vuruşları (SysTick ve DWT) referans alınır.

---

## ⏱️ 3. Zaman Belirliliği (Determinizm), WCET ve Kesme (Interrupt) Gerçekliği

Gerçek zamanlı bir sistemin kalbi deterministiktir. Sistem, girdilere her zaman öngörülen zaman bütçesi içinde yanıt vermelidir.

### 3.1. Temel Metrikler

* **WCET (Worst-Case Execution Time):** Bir görevin (Task) alabileceği en kötü senaryodaki maksimum çalışma süresidir.
* **Jitter (Zaman Sapması):** Periyodik bir görevin başlaması gereken an ile donanımda gerçek tetiklendiği an arasındaki varyanstır.
* **Interrupt Latency (Kesme Gecikmesi):** Dışarıdan bir kesme geldiğinde, CPU'nun mevcut işini bırakıp Kesme Servis Rutinine (ISR) dallanması arasında geçen süredir.

> **❗ Endüstriyel Gerçek:** Cooperative (işbirlikçi) bir sistemde, Task 1 çalışırken arkada bir kesme (örn. acil durum butonu kesmesi) tetiklenirse, Task 1'in yürütme akışı donanımsal olarak durdurulur ve ISR çalıştırılır. Dolayısıyla, bare-metal bir sistemde "asla kesinti olmaz" algısı yanlıştır. Kesmeler her zaman cooperative yapının determinizmini (Jitter oranını) doğrudan etkiler.

Sistemin mühlet aşımına (Deadline Miss) girmemesi için en dar zaman dilimindeki (Slot) zaman bütçesi formülü şu şekildedir:

$$
\sum_{i=1}^{N} \text{WCET}_i + \sum \text{ISR}_{\text{latency}} \lt \text{Slot Periyodu (10 ms)}
$$


### 3.2. Zamanlama ve Jitter Diyagramı (Cooperative Scheduler Akışı)

Aşağıdaki zaman çizgilerinde (Timeline), normal kararlı durum ile UART görevinin (Task 3) devreye girip 1.2ms boyunca işlemciyi bloke etmesi (Polling) arasındaki fark gösterilmiştir. Bu blokajın Task 1 ve Task 2 üzerinde oluşturduğu zincirleme zaman sapmasına (Jitter) dikkat ediniz.

#### 3.2.1. Metin Tabanlı Zaman Çizelgesi (Timeline) Analizi

##### 1. Normal Senaryo (Kararlı ve Öngörülebilir Akış)
Tüm periyodik görevler tam zamanında başlar, işlerini mikrosaniyeler içinde bitirir ve işlemci uykudan (WFI) uyanarak bir sonraki çevrime hazırlanır.

```text
Zaman (ms)   0.00         5.00        10.00        15.00        20.00
             |------------|------------|------------|------------|-->
İşlemci:     [T2][T1]     [T2]         [T2][T1]     [T2]         [T2][T1]
Durum:       |<- Uyku (WFI) --------->|<- Uyku (WFI) --------->|
Süreler:     T2 (Buton): 15µs, T1 (LED): 10µs. Kalan sürede CPU uykudadır.
```

##### 2. UART Blokajlı Senaryo (Zaman Sapması ve Jitter Oluşumu)
Varsayalım ki `t = 9.0 ms` anında 100ms periyotlu `Task 3` (UART TX) başlasın ve 1.2 ms sürsün (t = 10.2 ms anında biter). Bu durumda işlemci bloke olur:

```text
Zaman (ms)   9.00        10.00  10.20  10.210                             15.00
             |-----------|------|------|-----------------------------------|-->
Gelişmeler:              |      |      |
             [  Task 3 (Blokaj) ]      |
                         |      |      |
                         |      v      v (Blokaj Bitti)
                         |      [T1]   [T2] (Sırayla Çalışırlar)
                         |      10µs   15µs
                         |      |      |
                         |      |      +--> T2 Jitter = 0.210 ms (210µs)
                         |      +---------> T1 Jitter = 0.200 ms (200µs)
                         |
                         +--> T1 ve T2'nin Normalde Başlaması Gereken An (t = 10.00 ms)
```

> **💡 Jitter Sıralama Mantığı:** 
> `User_Tasks[]` dizisinde LED Görevi (`Task 1` - index 0) Buton Görevi'nden (`Task 2` - index 1) önce tanımlanmıştır. Bu nedenle, blokaj `10.20 ms` anında bittiğinde, zamanlayıcı sırasıyla önce `Task 1`'i çalıştırır (gecikmesi tam 200µs olur), ardından `Task 2`'yi çalıştırır (gecikmesi 200µs + 10µs = 210µs olur).

---

#### 3.2.2. Görsel Zamanlama Şeması (Mermaid Gantt Diyagramı)

Modern markdown okuyucularda (GitHub ve VS Code vb.) aşağıdaki grafiksel zaman şemalarını inceleyebilirsiniz:

```mermaid
gantt
    title Senaryo A: Normal Kararlı Durum (Zaman Birimi: µs)
    dateFormat  X
    axisFormat %s
    section CPU Akışı
    Task 2 (Button)   :active, t2_1, 0, 15
    Task 1 (LED)      :active, t1_1, 15, 25
    CPU Uykuda (WFI)   :crit, idle_1, 25, 5000
    Task 2 (Button)   :active, t2_2, 5000, 5015
    CPU Uykuda (WFI)   :crit, idle_2, 5015, 10000
    Task 2 (Button)   :active, t2_3, 10000, 10015
    Task 1 (LED)      :active, t1_2, 10015, 10025
    CPU Uykuda (WFI)   :crit, idle_3, 10025, 15000
```

```mermaid
gantt
    title Senaryo B: UART Blokajı Altında Jitter (Zaman Birimi: µs)
    dateFormat  X
    axisFormat %s
    section CPU Akışı
    Normal Akış (WFI)  :crit, idle_normal, 0, 9000
    Task 3 (UART TX)   :active, t3_block, 9000, 10200
    Task 1 (LED) - Gecikmiş :active, t1_delayed, 10200, 10210
    Task 2 (Button) - Gecikmiş :active, t2_delayed, 10210, 10225
    CPU Uykuda (WFI)   :crit, idle_post, 10225, 15000
```


---

## Week3-A 🔬 4. AŞAMA 1: STM32CubeMX Yapılandırması (Adım Adım)

Bu aşamada mikrodenetleyicimizin donanımsal altyapısını kuracağız. Her adımın gömülü yazılım mimarisindeki rolünü anlamak, sistemin kararlı çalışması için kritik öneme sahiptir.

### 4.1. Saat Hızı Yapılandırması (Clock Configuration)
* **Yapılacak İşlem:** SYSCLK değerini **170 MHz** (HSE/PLL aktif) olarak ayarlayın.
* **Neden Yapılıyor?:** Zamanlayıcımızın (Scheduler) temeli olan milisaniye hassasiyetli `SysTick` ve mikrosaniye ölçen `DWT` donanımları doğrudan işlemci ana frekansını (SYSCLK) referans alır. Kartın maksimum hızda (170 MHz) çalıştırılması, görevlerin yürütme sürelerini (WCET) kısaltarak boş zamanı (Idle) artırır.
* **Donanım Seviyesinde Ne Oluyor?:** Dışarıdaki 8 MHz osilatör (HSE) sinyali Phase-Locked Loop (PLL) donanımından geçirilerek frekansı 170 MHz'e katlanır. CPU, NVIC ve dahili çevre birimleri bu hızla beslenir.
* **Beklenen Sonuç:** İşlemci saat vuruş hızı 1 saniyede 170 milyon çevrime ulaşır.
* **Hata Olursa Ne Görülür?:** Eğer saat frekansı yanlış yapılandırılırsa (örn. varsayılan 16 MHz HSI kalırsa), DWT zaman hesabı formülümüz ($\frac{\text{CYCCNT}}{170}$) yanlış çalışacak, zamanlayıcı süreleri sapacak ve UART haberleşmesi yanlış baud rate nedeniyle bozulacaktır.

### 4.2. GPIO Giriş/Çıkış Yapılandırması
Sol panelden *Pinout & Configuration -> System Core -> GPIO* yolunu izleyerek aşağıdaki pinleri tanımlayın:
    *   **PA5:** `GPIO_Output` → Sistem Sağlık LED'i (Uyanıklık/Panic sinyali).
    *   **PB0:** `GPIO_Output` → Aktüatör / Motor Güvenlik Rölesi (E-STOP Çıkışı).
    *   **PB3 / PB4 / PB5:** `GPIO_Output` → Sırasıyla Task 1, Task 2, Task 3 Debug Pinleri (Lojik analizör için).
    *   **PA1:** `GPIO_Output` → Superloop Döngü Takip Pini (CPU Utilization ölçümü için).
    *   **PC13:** `GPIO_Input` → Mavi Buton (*Mavi buton donanım üzerinde harici Pull-Down direncine sahip olduğu için CubeMX üzerinde "No Pull" veya "Pull-Down" olarak bırakılmalıdır*).


* **Neden Yapılıyor?:** Logic Analyzer problarını bağlayarak yazılımsal scheduler olaylarını fiziksel gerilim seviyelerine (HIGH/LOW) çevirip izlemek için bu pinler gereklidir.
* **Donanım Seviyesinde Ne Oluyor?:** Çıkış tanımlanan pinlerin çıkış sürücü devreleri (Push-Pull) aktif edilir. Giriş pini (PC13) Schmitt Trigger devresi üzerinden işlemci veri hattına (`IDR` register) bağlanır.
* **Hata Olursa Ne Görülür?:** Eğer PB0 (Güvenlik rölesi) pini tanımlanmaz veya çıkış yönü ters yapılandırılırsa, acil durumda motor gücünü kesen donanım tetiklenemez, bu da donanımın kontrolsüz çalışmasına ve fiziksel hasara yol açar.

### 4.3. USART2 Haberleşme Yapılandırması
* **Yapılacak İşlem:** *Connectivity -> USART2* altından modu `Asynchronous`, Baud Rate değerini `115200`, Data Bits `8` olarak ayarlayın (Polling modunda).
* **Neden Yapılıyor?:** Bilgisayara telemetri verilerini göndermek için seri iletişim kanalı açılır. Bu haberleşmede polling (bloklayan) yöntemi seçilerek, haberleşmenin cooperative scheduler üzerindeki geciktirici ve jitter artırıcı etkisi lojik analizör ile ölçülecektir.
* **Donanım Seviyesinde Ne Oluyor?:** UART donanımının Baud Rate üreteci (BRR register) 115200 hıza göre ayarlanır. TX pini (PA2) alternatif fonksiyon (AF) moduna alınarak UART donanımına tahsis edilir.
* **Hata Olursa Ne Görülür?:** Baud Rate değeri bilgisayardaki alıcı programla (örn. PuTTY) eşleşmezse, ekranda anlamsız karakterler (garbage data) görülür.

### 4.4. Debug ve Timebase Yapılandırması
* **Yapılacak İşlem:** *System Core -> SYS* altından Debug seçeneğini `Serial Wire` olarak işaretleyin. *SYS -> Timebase Source* seçeneğinin varsayılan olarak `SysTick` (1 ms kesme periyodu) olduğunu doğrulayın. (HAL_GetTick() çözünürlüğünün 1 ms kalması bu ayara bağlıdır).
* **Neden Yapılıyor?:** İşlemciyi durdurup iç register'ları okuyabilmemiz ve `HAL_GetTick()` fonksiyonunun 1 ms hassasiyetinde referans üretebilmesi için gereklidir.
* **Donanım Seviyesinde Ne Oluyor?:** SWD portunun veri (SWDIO) ve saat (SWCLK) pinleri aktifleşir. ARM Cortex çekirdeğinin dahili `SysTick` sayacı 170.000 çevrimde bir (1 ms) kesme üretecek şekilde kurulur.
* **Hata Olursa Ne Görülür?:** Debug seçeneği 'No' olarak bırakılırsa, koda ilk yüklemeden sonra debugger üzerinden bir daha erişilemez, kart kilitlenir (SWD kilitlenmesi). Çözüm için kartı RESET basılı tutarak yükleme yapmak gerekir.

### 4.5. Kod Üretimi
* **Yapılacak İşlem:** *Project Manager* sekmesinden Toolchain'i `STM32CubeIDE` seçip *Generate Code* butonuna basın.

---

## 📝 5. AŞAMA 2: STM32CubeIDE Proje Yapısı ve Kodlama (Kararlı Durum)

Açılan projede `Core/Src/main.c` dosyasını bulun ve kodları kesinlikle belirtilen `USER CODE` yorum satırlarının arasına yazın.

### 🗺️ main.c Kod Yerleşim Haritası

CubeMX ile yeniden kod ürettiğinizde yazdığınız kodların silinmemesi için yerleşim şemasına kesinlikle uyun:

* **Struct Tanımları ve Prototipler:** `/* USER CODE BEGIN PV */` ve `/* USER CODE END PV */` arasına.
* **DWT & Faz Hizalama Başlatma:** `/* USER CODE BEGIN 2 */` ve `/* USER CODE END 2 */` arasına.
* **Ana Scheduler Loop:** `/* USER CODE BEGIN 3 */` ve `/* USER CODE END 3 */` arasına.
* **Görevlerin Fonksiyon Gövdeleri:** `/* USER CODE BEGIN 4 */` ve `/* USER CODE END 4 */` arasına.

### 5.1. Veri Yapıları ve Bildirimler (`/* USER CODE BEGIN PV */`)

> **💡 C Dilinde Fonksiyon Göstericisi (Function Pointer) Nedir?**
> Sıradan değişkenler bellekte veri saklarken, `void (*pTask)(void);` gibi fonksiyon göstericileri fonksiyon kodunun bellekte başladığı adresi saklar. `User_Tasks[i].pTask()` çağrısı yapıldığında, işlemci o adrese dallanır (jump). Bu sayede `if-else` veya `switch-case` blokları yazmadan, çalışma zamanında (runtime) dinamik olarak fonksiyon tetikleyebiliriz.

*Pedagojik Not: Buton tarama görevinin periyodu, yazılımsal debounce filtre süresine (20ms) tam uyum sağlaması için **5ms** olarak optimize edilmiştir.*

```c
/* USER CODE BEGIN PV */
typedef struct {
    void (*pTask)(void);      // Görev fonksiyonunun göstericisi
    uint32_t period;          // ms cinsinden periyot
    uint32_t lastRun;         // Son çalışma zaman damgası
    uint32_t missedDeadlines; // Kaçırılan periyot/mühlet (Missed Period / Overrun) sayacı
} Task_TypeDef;

// Görev fonksiyon prototipleri
void Task_LED_Blink(void);
void Task_Button_Scan(void);
void Task_UART_Telemetry(void);

// Zamanlayıcı tablosunun statik olarak oluşturulması
Task_TypeDef User_Tasks[] = {
    { Task_LED_Blink,      10,  0, 0 }, // 10ms periyot
    { Task_Button_Scan,     5,  0, 0 }, // 5ms periyot (Buton Filtreleme)
    { Task_UART_Telemetry, 100,  0, 0 }  // 100ms periyot
};

#define TASK_COUNT (sizeof(User_Tasks) / sizeof(Task_TypeDef))
/* USER CODE END PV */

```

### 5.2. Başlatma ve Faz Hizalaması (`/* USER CODE BEGIN 2 */`)

```c
/* USER CODE BEGIN 2 */
// DWT (Data Watchpoint and Trace) birimini mikrosaniye ölçümü için aktifleştir
/*
CoreDebug: ARM Cortex-M işlemci çekirdeğinin hata ayıklama (Debug) register'larının başlangıç adresini (genellikle 0xE000EDF0) işaret eden bir yapı (struct) göstericisidir.
->DEMCR: Debug Exception and Monitor Control Register (Hata Ayıklama İstisnası ve İzleme Kontrol Kaydedicisi) ifadesinin kısaltmasıdır. Çekirdeğin hata ayıklama ve izleme özelliklerini yöneten özel bir donanım kaydedicisidir.
|= (Bitwise OR Assignment): Bit düzeyinde VEYA işlemi yaparak kaydedicinin diğer bitlerindeki mevcut değerleri korur ve sadece hedef biti 1 (aktif) yapar (Read-Modify-Write işlemi).
CoreDebug_DEMCR_TRCENA_Msk: TRCENA (Trace Enable - İzleme Etkinleştirme) bitinin maske değeridir. CMSIS kütüphanelerinde bu değer (1UL << 24) olarak tanımlanmıştır, yani kaydedicinin 24. bitini temsil eder.
*/

CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;

// ⚠️ CORTEX-M4/M7 DWT LAR KİLİDİNİ AÇMA (TAŞINABİLİR VE GÜVENLİ YÖNTEM):
// Coresight mimarisinde DWT birimine yazma yapabilmek için önce kilidin açılması gerekir.
// Eğer debugger aktif değilse (örn. kart usb/batarya ile bağımsız çalışıyorsa), kilit açılmadan DWT->CTRL register'ına yazılan değerler donanım tarafından reddedilir.
// Cortex-M3 veya eski CMSIS kütüphanelerinde LAR kaydedicisi bulunmadığı için derleme hatasını önlemek amacıyla preprocessor kontrolü eklenmiştir.
#if defined(DWT_LAR_KEY)
DWT->LAR = 0xC5ACCE55;
#endif

// 2. DWT saat çevrim sayacını (CYCCNT) çalıştır
DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;

/*
Anahtar Görevi görür: DEMCR kaydedicisindeki TRCENA biti, DWT ve ITM (Instrumentation Trace Macrocell) gibi tüm izleme modüllerinin ana güç/etkinleştirme anahtarıdır.
Ardışık İlişki: Eğer bu satır ile global trace etkinleştirilmezse, hemen ardından gelen DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk; komutu (çevrim sayacını başlatma komutu) donanım tarafından görmezden gelinir ve işlemci saat çevrimlerini saymaya başlamaz.
*/

// 🛡️ Mimaride Initial Task Bunching (Başlangıç Görev Yığılması / Clashing) ve Faz Hizalaması Önlemi
// Sistem ilk açıldığında görevlerin aynı tick'te üst üste yığılmasını engellemek için zaman damgalarını eşitliyoruz.
uint32_t startupTick = HAL_GetTick();
for(uint8_t i = 0; i < TASK_COUNT; i++)
{
    User_Tasks[i].lastRun = startupTick;
}
/* USER CODE END 2 */

```

> **📏 DWT Çevrimini Zaman Birimine Çevirme (Zaman Ölçüm Formülü)**
> DWT birimi doğrudan işlemci saat çevrimlerini (CYCCNT) sayar. 170 MHz SYSCLK frekansında çalışan kartımızda çevrim sayısını mikrosaniyeye çevirme hesabı:
> 
> 
> $$
> \text{Zaman } (\mu\text{s}) = \frac{\text{DWT\_CYCCNT}}{\text{SYSCLK (MHz)}} = \frac{\text{DWT\_CYCCNT}}{170}
> $$
> 

> 
> Örnek: Eğer DWT sayacı bir görevin başında ve sonunda toplam 8500 saydıysa, bu $\frac{8500}{170} = 50\mu\text{s}$ anlamına gelir.

### 5.3. Ana Zamanlayıcı Döngüsü (`/* USER CODE BEGIN 3 */`)

```c
/* USER CODE BEGIN 3 */
while (1)
{
    // Superloop aktif: CPU'nun uyanık olduğunu izlemek için pini SET et
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_1, GPIO_PIN_SET);

    uint32_t currentTime = HAL_GetTick();
    uint8_t taskExecuted = 0;

    for (uint8_t i = 0; i < TASK_COUNT; i++)
    {
        if ((currentTime - User_Tasks[i].lastRun) >= User_Tasks[i].period)
        {
            // 🛡️ Kaçırılan Periyot (Period Omission / Starvation) Denetimi
            // 💡 AKADEMİK NOT: Gerçek bir 'Deadline Miss' tespiti için (currentTime - lastRun) > period 
            // kontrolü yapılmalıdır (yani görev ufacık bile gecikse hata sayılır). Ancak bu basit 
            // cooperative yapıda, ufak jitter'ları toleransla karşılayıp sadece "en az bir tam periyodun" 
            // tamamen kaçırıldığı (Task Starvation / Period Omission) kritik durumları yakalamak için 
            // 'period * 2' kontrolü yapılmıştır.
            if ((currentTime - User_Tasks[i].lastRun) > (User_Tasks[i].period * 2))
            {
                User_Tasks[i].missedDeadlines++;
            }

            // 🛡️ Faz Kaymasını (Phase Drift) Önlemek İçin Mutlak Ekleme Yapıyoruz
            // ⚠️ MİMARİ NOT: 'lastRun += period' kullanımı, geciken görevlerin zamanı 
            // "yakalamak" için arka arkaya (back-to-back) hızlıca çalıştırılmasına (Catch-Up) 
            // neden olur. Telemetri/veri kaydında bu istenirken; motor kontrol / PID gibi 
            // fiziksel kontrol döngülerinde bu ardışıklık zararlıdır. Kontrol döngülerinde 
            // telafi yerine faz sıfırlama (lastRun = currentTime) tercih edilmelidir.
            User_Tasks[i].lastRun += User_Tasks[i].period; 
            User_Tasks[i].pTask(); 
            taskExecuted = 1;
        }
    }
    
    // 🛡️ Endüstriyel Idle Pratiği: Eğer bu döngüde hiçbir task çalışmadıysa, 
    // CPU'yu bir sonraki SysTick kesmesine (1ms sonra) kadar uyku moduna alarak güç tasarrufu sağlayın.
    // İşlemci uyku moduna (WFI) girmeden hemen önce uyanıklık takibini sonlandırmak için pini RESET yapıyoruz.
    if (!taskExecuted)
    {
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_1, GPIO_PIN_RESET);
        __WFI(); // Wait For Interrupt - İşlemciyi askıya alır, SysTick ile uyandırır.
    }
}
/* USER CODE END 3 */

```

### 5.4. Görevlerin Tanımlanması (`/* USER CODE BEGIN 4 */`)

*Kritik Donanım Notu: NUCLEO-G491RE kartı üzerindeki mavi buton (PC13) donanımsal pull-down direncine sahiptir. Bu nedenle butona basıldığında pin `SET` (1) okur.*

```c
/* USER CODE BEGIN 4 */
// ======= GÖREV 1: SİSTEM SAĞLIK LED'İ =======
void Task_LED_Blink(void)
{
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_3, GPIO_PIN_SET); // Ölçüm Başlangıcı
    HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_3, GPIO_PIN_RESET); // Ölçüm Biti
}
```
Task_LED_Blink ile yapılan Lojik analizörde veya osiloskopta PB3 pinini izlediğinizde yukarı yönlü dar bir puls (kare dalga) görürsünüz. Bu pulsun yükselen kenarı (başlangıç) ile düşen kenarı (bitiş) arasındaki genişliği (süreyi) ölçerek, 
Task_LED_Blink
 görevinin işlemciyi tam olarak kaç mikrosaniye meşgul ettiğini (yani WCET - Worst-Case Execution Time değerini) donanımsal düzeyde hassas olarak ölçebilirsiniz. Bu görev için bu süre genellikle 10 µs'nin altındadır.

### 5.4.1. Buton Debounce Sonlu Durum Makinesi (FSM) Akış Şeması

FSM ile Bloklamayan Buton Debounce Çözüm:

FSM "Sonlu Durum Makinesi " mimarisinde Task_Button_Scangörevi 5 ms'de bir çok hızlıca çağrılır ve işlemciyi bloke etmeden butonun durumunu (BUTTON_IDLE, BUTTON_DEBOUNCE, BUTTON_PRESSED) kontrol edip hemen döner:
- İlk basım algılandığında BUTTON_DEBOUNCE durumuna geçilir.
- Görev her 5 ms'de bir çalışarak butonun durumunu kontrol eder. Eğer 4 çevrim boyunca (4 x 5 ms = 20 ms) buton kararlı şekilde basılı kalmışsa (lojik-1) buton gerçekten basılmış kabul edilir (BUTTON_PRESSED).
- Eğer bu 20 ms dolmadan buton lojik-0'a düşerse, bunun bir ark/gürültü olduğu anlaşılır ve işlemci bloke edilmeden durum anında BUTTON_IDLE konumuna geri çekilir.

Bu sayede hem mekanik arklar temizlenmiş olur hem de cooperative scheduler sistemin determinizmi (zaman kesinliği) korunur.

Buton basımı algılanırken arkların (bounce) hatalı tetikleme üretmesini engellemek ve temiz bir sinyal elde etmek için kullanılan Sonlu Durum Makinesinin geçiş şeması şu şekildedir:

```text
                +-----------------------------+
                |         BUTTON_IDLE         |<========================+
                +-----------------------------+                         |
                       |              ^                                 |
              Buton Basıldı        Gürültü/Ark                          |
              (Pin == 1)         (Pin == 0, <20ms)                      |
                       v              |                                 |
                +-----------------------------+                         |
                |       BUTTON_DEBOUNCE       |                         |
                +-----------------------------+                         |
                       |                                                |
               20ms Kararlı Filtre                                      |
               (4 x 5ms, Pin == 1)                                      |
                       v                                                |
                +-----------------------------+                         |
                |       BUTTON_PRESSED        |                         |
                |  (Güvenlik Rölesi = 1 / SET)|                         |
                +-----------------------------+                         |
                       |                                                |
                 Buton Bırakıldı                                        |
                   (Pin == 0)                                           |
                       +------------------------------------------------+
                                  (Güvenlik Rölesi = 0 / RESET)
```

```c
// ======= GÖREV 2: SONLU DURUM MAKİNESİ İLE BUTON DEBOUNCE =======
typedef enum { BUTTON_IDLE, BUTTON_DEBOUNCE, BUTTON_PRESSED } ButtonState_t;

void Task_Button_Scan(void)
{
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_4, GPIO_PIN_SET); // Ölçüm Başlangıcı
    
    static ButtonState_t state = BUTTON_IDLE;
    static uint32_t debounceCounter = 0;
    
    // Donanımsal yapı gereği: Basılınca SET (1), Bırakılınca RESET (0)
    GPIO_PinState pinReading = HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13);
    
    switch (state)
    {
        case BUTTON_IDLE:
            if (pinReading == GPIO_PIN_SET) {
                state = BUTTON_DEBOUNCE;
                debounceCounter = 0;
            }
            break;
            
        case BUTTON_DEBOUNCE:
            // 5ms'lik periyotta 4 adım saymak = 20ms yazılımsal filtre sağlar
            debounceCounter++;
            if (pinReading == GPIO_PIN_SET) {
                if (debounceCounter >= 4) { 
                    state = BUTTON_PRESSED;
                    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_0, GPIO_PIN_SET); // Güvenlik Rölesini Aktif Et
                }
            } else {
                state = BUTTON_IDLE; // Ark (Bounce) algılandı, kararsız durum, başa dön
            }
            break;
            
        case BUTTON_PRESSED:
            if (pinReading == GPIO_PIN_RESET) {
                state = BUTTON_IDLE;
                HAL_GPIO_WritePin(GPIOB, GPIO_PIN_0, GPIO_PIN_RESET); // Güvenlik Rölesini Kapat
            }
            break;
    }
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_4, GPIO_PIN_RESET); // Ölçüm Biti
}

/* 💡 GÖMÜLÜ YAZILIM MİMARİSİ TASARIM NOTU: 
   1. Bu fonksiyondaki 'state' ve 'debounceCounter' değişkenleri 'static' olarak tanımlanmıştır. 
      Bu durum fonksiyonu "non-reentrant" (yeniden girilemez) yapar ve sadece tek bir buton için 
      çalışmasını sağlar. Eğer sistemde birden fazla buton olsaydı:
      - static değişkenler kullanılamazdı (çakışırlardı).
      - Her butonun durumunu ve sayacını saklayan bir Struct (örn: Button_TypeDef) tanımlanmalıydı.
      - Fonksiyon bu struct yapısını pointer olarak alıp (örn: Task_Button_Scan(Button_TypeDef* btn)) 
        aynı kodu tüm butonlar için ortak çalıştırabilmeliydi.
   2. Butonun bırakılması (Release) durumunda herhangi bir gecikme (Debounce) uygulanmamış, buton reset 
      okunduğu an BUTTON_IDLE durumuna geçilmiştir. Güvenlik-kritik (örn. E-STOP) durumlarda sistemin 
      kapatılması en hızlı şekilde (anında) yapılmalıdır. Ancak normal buton işlevlerinde bırakma arkını 
      (release bounce) engellemek için basmada olduğu gibi bırakma durumunda da kısa bir filtreleme uygulanabilir.
*/

// ======= GÖREV 3: TELEMETRİ GÖNDERİMİ =======
void Task_UART_Telemetry(void)
{
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_5, GPIO_PIN_SET); // Ölçüm Başlangıcı
    
    // ⚠️ PEDAGOJİK UYARI: Bu basit örnekte konuyu karmaşıklaştırmamak adına 
    // polling (bloklayan) transmit kullanılmıştır. Bu işlem tam 14 karakter gönderir.
    // Karakter başına ~86µs harcanır ve cooperative scheduler (superloop) akışı 1.2ms boyunca bloke olur!
    // (Not: Kesmeler/Interruptlar çalışmaya devam eder ancak superloop görevleri yürütülemez.)
    // Gerçek endüstriyel tasarımlarda bu işlem kesinlikle DMA TX ile yapılmalıdır.
    uint8_t msg[] = "TELEMETRY OK\r\n";
    HAL_UART_Transmit(&huart2, msg, sizeof(msg) - 1, 10);
    
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_5, GPIO_PIN_RESET); // Ölçüm Biti
}
/* USER CODE END 4 */

```

> **👨‍🏫 Pedagojik Açıklama (Neden UART DMA TX Değil de Polling?):**
> 2. haftada UART'ı DMA üzerinden kullanmayı öğrenen öğrenciler, haklı olarak neden bu hafta tekrar bloklayan `HAL_UART_Transmit` (Polling) kullanıldığını soracaklardır. Onlara verilecek eğitmen yanıtı ve bu tercihin gerekçesi şudur:
> *"Çok haklısın, 2. haftadaki DMA bilgini unutmaman harika. Bu hafta cooperative zamanlayıcılarda bir görevin (UART) kendi kafasına göre hattı bloke etmesinin, lojik analizördeki diğer tertemiz görevlerin (LED ve Buton) periyodikliğini nasıl zincirleme bozduğunu (Jitter yayılımını) kendi gözlerinle ölçmeni istedik. Raporunda bu blokajın yarattığı hasarı matematiksel olarak gösterip, 2. haftadaki DMA TX mimarisini buraya nasıl entegre edeceğini tasarlamanı bekliyoruz."*

---

## 🟣 6. AŞAMA 3: Pratik Uygulama, Debug ve Ölçüm Adımları

### 6.1. STM32CubeIDE Kod Hatalarını Ayıklama (Debug)

Bu bölümde, profesyonel gömülü sistem mühendislerinin kullandığı ileri seviye hata ayıklama (debugging) tekniklerini STM32CubeIDE üzerinde pratik edeceğiz.

#### 6.1.1. Live Expressions ile Değişken İzleme
1. Kartınızı USB kablosu ile bilgisayara bağlayın.
2. Üst menüden *Run -> Debug* seçeneğine tıklayarak kodu karta yükleyin.
3. Sağ üst köşedeki **Live Expressions** penceresine gelin. Eğer bu pencere görünmüyorsa *Window -> Show View -> Live Expressions* seçeneğini tıklayın.
4. Tabloya sağ tıklayıp **Add Expression** diyerek `User_Tasks` dizisini ekleyin.
5. Kod çalışırken (F8 - Resume) `lastRun` değerlerinin sürekli güncellendiğini ve normal durumda `missedDeadlines` sayacının **0** olarak kaldığını doğrulayın.
6. **Öngörü ve İzleme:** Bölüm 7'de hata enjeksiyonu yaptığınızda (Task 1'i sabote ettiğinizde), `User_Tasks` altındaki `missedDeadlines` sayaçlarının (özellikle 5ms'lik Buton ve 10ms'lik LED görevlerinin) nasıl hızla arttığını buradan izleyin. Bu, **Task Starvation / Missed Deadline (Görev Açlığı ve Kaçırılan Mühlet)** durumunun debugger üzerindeki somut kanıtıdır.

> [!TIP]
> **İleri Seviye İzleme — Doğrudan Bellek Adresi (Pointer) Kullanımı:**
> Live Expressions penceresinde makro veya değişken adları kullanmak yerine, doğrudan donanımsal register adreslerini pointer tür dönüşümleriyle yazarak izleyebilirsiniz. 
> * RM0440 referans kitapçığındaki bellek haritasına göre `GPIOC` başlangıç adresi `0x48000800`'dür.
> * `Input Data Register (IDR)` ofset değeri `0x10`'dur. Bu durumda `GPIOC->IDR` register'ının tam fiziksel adresi `0x48000810` olur.
> * Live Expressions ekranına şu ifadeyi ekleyerek mavi butonun (`PC13` - Pin 13) anlık mantıksal durumunu (0 veya 1) izleyebilirsiniz:
>   `(*((uint32_t*)0x48000810) & 0x2000) >> 13`

#### 6.1.2. Breakpoint Kullanımı ve İşlemci Durumu
1. `main.c` dosyasındaki `Task_LED_Blink` fonksiyonunun başlangıç satırına (örneğin `HAL_GPIO_TogglePin` satırına) çift tıklayarak bir **Breakpoint (Kesme Noktası)** koyun.
2. Kod yürütülürken breakpoint noktasına ulaşıldığında CPU donacaktır.
3. **Donanımsal Arka Plan:** İşlemci durdurulduğunda (halted), Cortex-M çekirdeğindeki program sayacı (PC) ilgili satırda bekler. Ancak donanımsal çevre birimleri (timers vb.) varsayılan olarak arka planda çalışmaya devam edebilir. Debug modunda SysTick sayacının durdurulup durdurulmayacağı, CubeIDE hata ayıklama yapılandırmasındaki "apb timer freeze" ayarlarına bağlıdır.
4. Breakpoint'i kaldırmak için aynı satıra tekrar çift tıklayın ve kodu devam ettirin (Resume).

#### 6.1.3. Register İnceleme (SFRs - Special Function Registers)
1. Kod breakpoint üzerindeyken veya işlemci durdurulmuşken (Suspend - duraklat butonu), sağ üst bölmedeki **SFRs (Special Function Registers)** sekmesine tıklayın.
2. **GPIOA Giriş/Çıkış Registerlarını İnceleme:**
   * Listeden `GPIOA` birimini bulun ve genişletin.
   * `ODR` (Output Data Register) register'ını bulun. Buradaki bitlerin, LED'in durumuna göre (PA5 pimi için 5. bit) `1` veya `0` olarak değiştiğini gözlemleyin.
3. **DWT Registerlarını İnceleme:**
   * Listeden `DWT` birimini bulun ve genişletin.
   * `CYCCNT` (Cycle Counter) register'ını bulun. İşlemci her durdurulduğunda bu değerin ne kadar ilerlediğini görerek, iki duraklama noktası arasında geçen işlemci saat çevrimini donanımsal olarak okuyun.

#### 6.1.4. Memory View (Hafıza Görünümü) ile RAM İzleme
1. Yazdığınız kodlardaki değişkenler RAM üzerinde belirli fiziksel adreslerde saklanır.
2. Alt paneldeki **Memory** sekmesine tıklayın (Eğer yoksa *Window -> Show View -> Memory* yolunu izleyin).
3. **+ (Add Memory Monitor)** butonuna basın ve `User_Tasks` yazıp onaylayın.
4. Sistem, `User_Tasks` dizisinin RAM'deki fiziksel başlangıç adresini (örn. `0x200001B4`) otomatik olarak bularak o adresteki ham hafıza içeriğini (Hex veya Unsigned 32-bit Integer formatında) dökecektir.
5. Değişkenlerin ham bayt değerlerinin (Little-Endian formatında) RAM üzerinde nasıl saklandığını lojik olarak analiz edin.

#### 6.1.5. Call Stack (Çağrı Yığıtı) Analizi
1. `Task_LED_Blink` içindeki `HAL_GPIO_TogglePin` satırına bir breakpoint koyun ve kodun orada durmasını sağlayın.
2. Sol paneldeki **Debug** penceresinde yer alan **Call Stack** (veya *Thread [main]* hiyerarşisi) görünümünü inceleyin.
3. Stack üzerinde şu çağrı sırasını göreceksiniz:
   ```text
   Task_LED_Blink() at main.c: [Satır No]
   main() at main.c: [Satır No]
   ```
4. Bu hiyerarşi, işlemcinin o an yürüttüğü fonksiyona hangi yollardan dallandığını yığın (Stack) üzerinden takip etmenizi sağlar.

#### 6.1.6. Beklenen Fault Davranışları
1. **Failsafe Aşamasında Kesmelerin Kapatılması (`__disable_irq`):**
   * Bölüm 7'deki hata enjeksiyonu tetiklendiğinde `__disable_irq()` komutu çalıştırılır ve sistem `while(1)` döngüsüne girer.
   * Bu durumda işlemciyi duraklattığınızda (Suspend), Call Stack'te sadece `Task_LED_Blink()` içinde sonsuz döngü satırını görürsünüz. SysTick kesmesi (1ms) dahil tüm kesmeler kapatıldığı için `HAL_GetTick()` değeri artık ilerlemez.
2. **HardFault (Sistemin Çökmesi) Davranışı:**
   * Eğer yanlış bir pointer üzerinden geçersiz bir hafıza adresine (örn. `0xFFFFFFFF`) yazma yapmaya çalışırsanız, Cortex-M çekirdeği anında donanımsal bir **HardFault** üretir.
   * Bu durumda işlemci anında `stm32g4xx_it.c` dosyasındaki `HardFault_Handler()` kesme servis rutinine dallanır ve orada `while(1)` içinde kilitlenir.
   * Hata durumunda Call Stack penceresinde `HardFault_Handler()` ifadesini göreceksiniz. Hatanın kaynağını bulmak için SFRs sekmesinden `SCB` (System Control Block) -> `HFSR` (HardFault Status Register) register'larını incelemeniz gerekir.

### 6.2. Logic Analyzer Bağlantı Tablosu ve Jitter Hesabı

Mantıksal analizörünüzün kanallarını ve toprak (GND) hattını aşağıdaki gibi STM32 pinlerine bağlayın. PulseView yazılımında örnekleme hızını (Sample Rate) **2 MHz** veya daha yukarısına ayarlayın.

| Analyzer Kanalı | STM32 Pin | Ölçülen Mimari Birim | Beklenen Sinyal Formu |
| --- | --- | --- | --- |
| **CH1** | PA1 | CPU Utilization (Aktif/Idle) | CPU uyanıkken HIGH, uyku (WFI) modundayken LOW |
| **CH2** | PB3 | Task 1 (LED) WCET Süresi | Her 10ms'de bir, genişliği $<$ 50µs olan puls |
| **CH3** | PB4 | Task 2 (Buton) Periyodu | Her 5ms'de bir, genişliği $<$ 50µs olan puls |
| **CH4** | PB5 | Task 3 (UART) Gönderim Süresi | Her 100ms'de bir, genişliği ~1.2ms olan puls |

#### 🔌 Lojik Analizör Kart Üzeri Fiziksel Bağlantı Noktaları (CN Soketleri)

| Lojik Analizör Kanalı | STM32 Pini | Arduino Soketi (En Kolay Yer) | Morpho Konektörü (Alternatif) | Açıklama / Dikkat Edilecek Hususlar |
| :---: | :---: | :---: | :---: | :--- |
| **CH1** | PA1 | **CN8 - A1** | **CN7 - Pin 30** | Kartın sol alt tarafındaki CN8 dişi soketindeki A1 pindir. |
| **CH2** | PB3 | **CN9 - D3** | **CN10 - Pin 31** | Kartın sağ alt tarafındaki CN9 dişi soketindeki D3 pindir. |
| **CH3** | PB4 | **CN9 - D5** | **CN10 - Pin 27** | Pin ismi **D5**'tir, ancak işlemci bacağı **PB4**'tür. |
| **CH4** | PB5 | **CN9 - D4** | **CN10 - Pin 29** | Soket ismi **D4**'tür, ancak işlemci bacağı **PB5**'tir. |


> ⚠️ **ÖNEMLİ — NUCLEO-G491RE USART2 Lojik Analizör Bağlantı Uyarısı:**
> NUCLEO-G491RE kartında USART2 (PA2/PA3) varsayılan olarak ST-LINK (Sanal Seri Port - VCP) üzerinden bilgisayara bağlıdır. Kart üzerindeki `SB13` ve `SB14` lehim köprüleri kapalı, fakat bu pinleri dış Arduino/Morpho soketlerine bağlayan `SB62` ve `SB63` lehim köprüleri fabrika çıkışlı olarak **açıktır (boştur)**.
> * **Eğer USART2 TX (PA2) fiziksel sinyalini doğrudan lojik analizör ile ölçmek isterseniz:** Lojik analizör probunu doğrudan dış soketlerdeki PA2 pinine bağladığınızda sinyal göremezsiniz. Ölçümü lehim köprülerini değiştirmeden yapmak için probu doğrudan kart üzerindeki `CN3` (RX/TX) erkek pinlerine veya kart arkasındaki `SB13`/`SB14` lehim pedlerine dokundurarak almalısınız.
> * **Harici Cihaz Bağlantı Çakışması:** Eğer bu pinlere harici bir UART cihazı bağlayacaksanız, sinyal çakışmasını önlemek için kartın arkasındaki `SB13`/`SB14` köprülerini söküp, `SB62`/`SB63` köprülerini lehimle kapatmalısınız (bu durumda VCP devre dışı kalacaktır).
> * **Kolaylık/Alternatif:** Sadece telemetri görevinin işlemciyi bloke ettiği süreyi ölçmek için, ders kapsamında özel olarak tanımlanmış olan ve dış sokete bağlı **PB5 (Task 3 Debug Pin)** çıkışını lojik analizörden ölçmeniz tavsiye edilir.

#### 🎯 Adım Adım Ölçüm ve Matematiksel Jitter Hesabı

1. **Tetikleme (Trigger) Kurulumu:** 10ms'de bir çalışan `TASK1_LED` (PB3) kanalına *Rising Edge* (Yükselen Kenar) tetiklemesi kurun.
2. **Periyot Ölçümü:** Analizör yazılımından iki ardışık yükselen kenar arasındaki süreyi ölçün ($T_{\text{ölçülen}}$).
3. **Jitter Hesaplama:** Ölçtüğünüz periyodun hedef periyottan sapmasını iki farklı metrikle inceleyin:
   *   **Mutlak Jitter (Absolute Jitter):** Ölçülen periyodun hedef periyoda (10ms) olan mutlak uzaklığıdır:
       $$
       \text{Jitter}_{\text{mutlak}} = |T_{\text{ölçülen}} - 10\text{ms}|
       $$
   *   **Ardışık Çevrim Sapması (Cycle-to-Cycle Jitter):** İleri seviye ölçümlerde ardışık iki periyot arasındaki fark ölçülür. Bu, sinyalin anlık kararlılığını gösterir:
       $$
       \text{Jitter}_{\text{C2C}} = |T_{n} - T_{n-1}|
       $$


*Not: UART görevi tetiklendiğinde, işlemciyi 1.2ms bloke edeceği için Task 1'deki sapma miktarının (Jitter) tepe yapacağını ve her iki jitter değerinin de mikrosaniyelerden milisaniyelere fırlayacağını gözlemleyin.*

### 6.3. CPU Utilization (İşlemci Kullanım Oranı) Hesabı

Gömülü sistem mühendisliğinde, işlemcinin ne kadarının iş üretmek için harcandığı, ne kadarının boşta (Idle) kaldığı kritik bir tasarım girdisidir.

Bu deneyde güç tasarrufu için `__WFI()` (Wait For Interrupt) kullandığımızdan, CPU boş zamanlarında uyku moduna geçer. Bu sebeple yazılımsal sayaçlarla (`CPU_Idle_Counter`) doluluk ölçülemez (sayaç uyku sırasında durur). Bunun yerine iki farklı yöntemle CPU yükünü hesaplayabiliriz:

#### Yöntem A: Lojik Analizör Görev Oranı (Duty Cycle) Metodu
1. Lojik analizörde `PA1` (Superloop Yürütme pini) kanalını inceleyin.
2. `PA1` pini, işlemci herhangi bir periyodik görevi yürütürken lojik-1'de kalacak, tüm görevler bitip işlemci `__WFI()` ile uykuya daldığında ise lojik-0'a düşecektir.
3. Analizör yazılımından `PA1` kanalının **Duty Cycle (Görev Oranı)** değerini ölçün. Bu oran doğrudan **CPU Yükünü (%)** verir.

#### Yöntem B: Matematiksel Zaman Bütçesi Metodu
DWT veya Logic Analyzer ile ölçülen görev icra sürelerini (WCET) toplayarak teorik yükü hesaplayın:
*   $T_{Task1}$ (LED - 10ms periyot): ~10µs ($0.01\text{ ms}$)
*   $T_{Task2}$ (Buton - 5ms periyot): ~15µs ($0.015\text{ ms}$) $\rightarrow$ 10ms penceresinde 2 kez çalışır ($0.03\text{ ms}$)
*   $T_{Task3}$ (Telemetry - 100ms periyot): ~1.2ms $\rightarrow$ 10ms penceresine düşen ortalama yükü: $1.2\text{ms} / 10 = 0.12\text{ ms}$

$$
\text{Ortalama CPU Yükü} = \frac{0.01\text{ms} + 0.03\text{ms} + 0.12\text{ms}}{10\text{ms}} \times 100 \approx \%1.6
$$


*Not: UART telemetrisinin gönderildiği o anlık 10ms'lik dilimde ise anlık tepe (Peak) CPU yükü $\frac{0.01 + 0.015\times2 + 1.2}{10} \times 100 = \%12.4$ seviyesine çıkacaktır.*

> ⚠️ **KRİTİK GERÇEK ZAMANLI SİSTEM UYARISI:**
> Gerçek zamanlı sistemlerde (Real-Time Systems) düşük **ortalama** CPU yükü tek başına güvenli zamanlama (schedulability) garantisi **vermez**. Cooperative (işbirlikçi) scheduler yapılarında asıl kritik olan metrik, en uzun görevin çalışma süresi olan **En Kötü Senaryo Blokaj Süresi (Worst-Case Blocking Time)** ve buna bağlı olarak görevlerin en kötü durum yanıt süresidir (Worst-Case Response Time).
> Örneğin; ortalama CPU yükünüz %2 gibi çok düşük bir seviyede olsa dahi, tek bir görevin işlemciyi 20ms boyunca bloke etmesi, 5ms periyotlu bir başka görevin mühletini kaçırmasına ve sistemin çökmesine neden olur. Bu nedenle, zamanlama analizi yapılırken ortalama değerler yerine her zaman en kötü senaryolar (WCET ve Peak Blocking) temel alınmalıdır.

---

## Week3-B🧪 7. Fault Injection Lab: DWT Taşması (Overflow) Güvenlik Sınırı

**⚠️ DIKKAT — UYGULAMA SIRASI:** Bölüm 6'daki temiz ve kararlı sistem ölçümlerini tamamlamadan bu aşamaya **GEÇMEYİNİZ**.

### 7.1. Donanımsal Çevrim Sayacı ve Zaman Penceresi Aşımı

170 MHz sistem frekansında 32-bitlik bir sayaç yaklaşık **25.2 saniyede bir** taşarak sıfırlanır (`0xFFFFFFFF -> 0x00000000`). Bu sebeple, DWT tabanlı ölçümler sadece **kısa süreli görev pencerelerinde (Window-Limited)** güvenilirdir. Saniyeler süren işlemler bu sayaçla doğrudan ölçülemez.

#### 💡 Neden Hata Enjeksiyonu Yapıyoruz? (Deneyin Amacı)
1.  **Donanım Sınırlarını Keşfetmek:** DWT sayacının taşma sınırlarını bilmek, gerçek zamanlı işletim sistemlerinde (RTOS) veya çıplak metal zamanlayıcılarda kritik bir mimari kuraldır.
2.  **Güvenli Durum (Safe State / Failsafe) Mimarisi:** Otomotiv (ISO 26262) veya medikal (IEC 62304) standartlarda, bir görevin hedef süresini aşması (**WCET İhlali**) durumunda sistemin kendini otomatik olarak nasıl korumaya aldığını simüle etmek. Kasıtlı olarak LED görevini 60µs sürdürerek koruma mekanizmasının tetiklenmesini sağlıyoruz.

#### 📏 Taşma Güvenlikli Matematiksel Fark Hesabı (Unsigned Arithmetic)
Taşma durumunda zaman farkı hesabı nasıl güvenli kalır?
İşlemcilerde 32-bitlik **unsigned (işaretsiz)** aritmetik modulo $2^{32}$ kurallarına göre çalışır. Fark hesabı yaparken:
$$
\text{Süre} = \text{Bitiş} - \text{Başlangıç}
$$
Eğer sayaç tam bu esnada taşarsa (örneğin $\text{Başlangıç} = 0xFFFFFFF0$ ve $\text{Bitiş} = 0x00000010$), unsigned çıkarma işlemi olan $0x00000010 - 0xFFFFFFF0$ işlemcide doğrudan $0x00000020$ ($32$ çevrim) sonucunu üretir. Yani aradaki süre ölçülen pencere limitini (25.2 sn) aşmadığı sürece **çıkarma işlemi taşmaya karşı %100 korumalıdır.**

#### 🗺️ Kodun Hangi Bölümünü Değiştiriyoruz?
Bu deney adımında `main.c` dosyasındaki şu iki alan güncellenmektedir:
1.  **DWT Biriminin Aktif Edilmesi (`/* USER CODE BEGIN 2 */`):** DWT donanım register'ları aşağıdaki kod ile aktifleştirilir:
    ```c
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk; // Trace birimi aktif
    #if defined(DWT_LAR_KEY)
    DWT->LAR = 0xC5ACCE55;                    // DWT Kilidini aç (Cortex-M4/M7)
    #endif
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;     // Çevrim sayacı aktif
    ```
2.  **LED Görev Gövdesinin Güncellenmesi (`/* USER CODE BEGIN 4 */`):** Aşama 5'te yazılan basit `Task_LED_Blink` fonksiyonunun gövdesi tamamen silinerek, aşağıda yer alan **hata enjeksiyonlu ve koruma mekanizmalı** sürüm yerleştirilir.

### 7.2. Hata Enjeksiyonu ve Failsafe Deneyi

Otomotiv (ISO 26262) veya medikal (IEC 62304) standartlarda, bir görevin hedef zaman bütçesini aşması (WCET İhlali) durumunda sistemin kendini korumaya alması gerekir. Bu adımda `main.c` içerisindeki temiz `Task_LED_Blink` fonksiyon gövdesini tamamen silip, yerine aşağıdaki sabote edilmiş güvenli durum kodunu yerleştiriniz:

```c
/* USER CODE BEGIN 4 Bölümündeki eski Task_LED_Blink yerine yazılacaktır */
#define TASK1_MAX_ALLOWED_CYCLES  8500 // 170 MHz frekansta 50µs limit bütçesi

void Task_LED_Blink(void)
{
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_3, GPIO_PIN_SET); // Ölçüm Başlangıcı
    
    uint32_t taskStart = DWT->CYCCNT; // Ölçüm başlangıcı
 
    HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
    
    // ⚠️ HATA ENJEKSİYONU: Görevin içine kasıtlı 60µs meşguliyet döngüsü enjekte ediliyor.
    // Bu gecikme, izin verilen 50µs (8500 çevrim) bütçe limitini ihlal edecektir.
    uint32_t delayStart = DWT->CYCCNT;
    while (((uint32_t)(DWT->CYCCNT - delayStart)) < (60 * 170));

    // 🛡️ Donanımsal Taşma Güvenlikli Hesaplama (Modulo Aritmetiği)
    uint32_t taskEnd = DWT->CYCCNT;
    
    // 💡 PEDAGOJİK NOT: taskDuration süresine HAL_GPIO_TogglePin ve çevrim okuma 
    // gibi fonksiyonların kendi harcadığı çevrim süreleri (overhead) de dahil olur.
    // Bu nedenle ölçülen değer, enjekte edilen 60µs'den (10200 çevrim) birkaç çevrim daha fazladır.
    uint32_t taskDuration = (uint32_t)(taskEnd - taskStart); 

    if (taskDuration > TASK1_MAX_ALLOWED_CYCLES)
    {
        // [🛡️ Failsafe Mimarisi]: Sistem Güvenli Moda Geçiyor!
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_0, GPIO_PIN_RESET); // Aktüatör gücünü kes! (Motoru Durdur)
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET); // Sağlık LED'ini söndür
        
        // ⚠️ PANIC FLASHER: Sistem kritik hata durumunda kilitlenir ve dış dünyaya 
        // arıza durumunu görsel olarak bildirmek için sonsuz döngüde hızlıca flaş yapar.
        // (NOT: Donanımsal Watchdog henüz Week 10'da aktif edileceği için sistem şimdilik 
        // otomatik reset atmaz, bu flaşör durumunda süresiz kilitli kalır. Gerçek endüstriyel 
        // ürünlerde, bu tarz bir sonsuz döngüde takılı kalmak yerine donanımsal Watchdog (IWDG/WWDG) 
        // entegrasyonu ile işlemcinin otomatik olarak sıfırlanıp (reset) güvenli bir kurtarma (recovery) 
        // başlatması ZORUNLUDUR.)
        // 🛡️ GÜVENLİK NOTU: Sistem çöktüğünde (catastrophic failure), CPU'yu uyku moduna (WFI) 
        // sokmak yerine tüm kesmeleri kapatıp basit bir busy-loop ile beklemek en güvenli endüstriyel 
        // yöntemdir. Çünkü çökmüş bir sistemde bozuk interrupt servis rutinlerinin (ISR) 
        // tetiklenip kontrolsüz kod çalıştırması engellenmelidir. Güç tüketimi bu durumda önemsizdir.
        __disable_irq(); // Tüm kesmeleri kapat
        while(1)
        {
            HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
            for(volatile uint32_t delay = 0; delay < 200000; delay++); // Yapay hızlı gecikme
        }
    }

    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_3, GPIO_PIN_RESET); // Ölçüm Biti
}

```

*Kodu yükledikten sonra sistemin milisaniyeler içerisinde nasıl "Panic" durumuna geçtiğini ve `PB0` acil durum koruma çıkışının lojik-0'a düştüğünü gözlemleyiniz.*

---

## 📖 8. Terimler Sözlüğü

* 🔄 **Cooperative (İşbirlikçi) Zamanlayıcı:** Görevlerin CPU kontrolünü tamamen kendi rızalarıyla (fonksiyon sonuna gelerek) devrettiği, görev önceliğinin bulunmadığı basit multitasking mimarisidir.
* ⏱️ **WCET (Worst-Case Execution Time):** Donanımın ve yazılımın alabileceği en kötü durumdaki maksimum icra süresidir. Zaman bütçesi doğrulamalarında temel alınır.
* 📈 **Jitter (Zaman Sapması):** Periyodik bir olayın olması gereken teorik an ile gerçek donanımda yürütüldüğü an arasındaki varyans (zaman farkı) miktarıdır. İki ardışık periyot arasındaki sapmaya *Cycle-to-Cycle Jitter* denir.
* 🛡️ **Initial Task Bunching / Görev Yığılması (Task Clashing):** Zamanlayıcı başlatılmadan önce biriken süreler yüzünden, döngüye girildiği an bazı periyodik görevlerin aynı tick içerisinde çağrılarak sistemi anlık aşırı yüklemesidir. (RTOS'lardaki yüksek öncelikli görevlerin alt görevleri ezmesine ise *Task Starvation* denir.)
* ⚙️ **DWT (Data Watchpoint and Trace):** ARM Cortex-M işlemcilerde bulunan, döngü hassasiyetinde (cycle-accurate) zaman profil çıkarma ve donanımsal hata ayıklama işlemleri için kullanılan izleme birimidir.
* 🔒 **Failsafe (Güvenli Durum / Safe-State):** Kritik bir hata veya mühlet ihlali algılandığında, sistemin çevreye veya donanıma zarar vermesini önlemek amacıyla tüm tehlikeli çıkışları (motor, aktüatör vb.) kapatıp kendini kontrollü bir kilitlenme moduna almasıdır.
* ⏳ **Deadline Miss (Mühlet Aşımı / Overrun):** Periyodik bir görevin, kendisi için ayrılan zaman bütçesinde veya bir sonraki periyot başlangıcına kadar yürütülmesini tamamlayamaması durumudur.
* 🔁 **Reentrancy (Yeniden Girilebilirlik):** Bir fonksiyonun, yürütülmesi yarıda kesilip (kesmeler veya çoklu iş parçacıkları tarafından) tekrar çağrıldığında veri bozulmasına yol açmadan güvenle çalışabilme özelliğidir. Fonksiyon içindeki `static` veya global değişken kullanımı reentrancy özelliğini bozar.
* 💤 **__WFI (Wait For Interrupt):** İşlemciyi bir sonraki kesme (örn. 1ms SysTick) gelene kadar en düşük güç tüketimli uyku moduna alan ve CPU saatini donanımsal düzeyde askıya alan ARM çekirdek komutudur.

---

## ✅ 9. Kalite Kontrol ve Teslimat

* [ ] `HAL_Delay` içeren tüm yapılar koddan tamamen temizlendi.
* [ ] `__WFI()` komutu ile CPU'nun boş döngüde sahte yük üretmesi engellendi, güç tasarruflu idle yapısı kuruldu.
* [ ] Görev kontrol döngüsüne Deadline Miss / Overrun denetimi eklenerek `missedDeadlines` sayaçları entegre edildi.
* [ ] Initial Phase Alignment (İlk faz hizalaması) yapılarak boot esnasındaki yığılmalar (Initial Task Bunching) önlendi.
* [ ] DWT sayacının 170 MHz'deki 25 saniyelik donanımsal taşma sınırı analiz edildi.
* [ ] Kesmelerin (Interrupt) cooperative sistem üzerindeki potansiyel jitter etkisi teorik olarak kavrandı.
* [ ] Git commit mesajı standartlara uygun şekilde atıldı: *"Week 3: Implemented time-triggered bare-metal scheduler with DWT-based temporal monitoring"*

---

## 🧭 10. Laboratuvar Rapor Ödevi

1. Logic Analyzer ekranından aldığınız hatasız (kararlı durum) ve hatalı (Hata enjeksiyonlu) sinyal görüntülerini rapora ekleyiniz.
2. 115200 Baud hızında çalışan bir UART hattında 1 karakterin gönderilmesi yaklaşık 86 µs sürer. `Task_UART_Telemetry` fonksiyonu içerisinde toplam **14 karakter** gönderilmektedir. Bu polling tabanlı gönderim işlemi, sistemin toplam zaman bütçesini nasıl etkilemektedir? Çözüm için neden non-blocking DMA TX mimarisi seçilmelidir? Grafik çizerek teorik olarak açıklayınız. Ayrıca, bu 1.2ms'lik blokaj esnasında harici bir acil durum kesmesi (External Interrupt) tetiklenirse ne olur? Kesme servis rutini (ISR) ve normal scheduler görevlerinin periyodikliği/jitter'ı bu durumdan nasıl etkilenir?

---

## 📚 11. Resmi Dokümantasyon Referansları (Sources of Truth)

Bu deney föyünde yer alan mimari kararlar ve donanımsal limitler, STMicroelectronics ve ARM resmi kılavuzlarına dayanmaktadır. Kendinizi geliştirmek için aşağıdaki dokümanları inceleyebilirsiniz:

1.  **DWT 25.2sn Limiti:** `RM0440 (Reference Manual)` - *Section 45: Debug Support (DBG)* ve `PM0214 (Cortex-M4 Programming Manual)` - *Section 4.4: Data Watchpoint and Trace Unit (DWT)*. 170 MHz frekanstaki 32-bit taşma hesabı bu bölümlerdeki donanım sayaç mimarisiyle teyit edilmiştir.
2.  **__WFI() ve Low-Power Sleep:** `PM0214 (Programming Manual)` - *Section 2.2.8: Power Management* ve `RM0440` - *Section 5.3: Low-Power Modes*. WFI komutunun CPU clock kapama ve kesme ile uyanma mekanizması açıklanmıştır.
3.  **Failsafe & CPU Lockup Durumu:** `PM0214` - *Section 2.3.9: Lockup State* ve `RM0440` - *Section 21: Advanced-Control Timers (TIM1/TIM8) Break Function*. Çekirdek çökmesinin donanımsal olarak motor/PWM çıkışlarını nasıl anında kapatabildiği (Break girişi) detaylandırılmıştır.
4.  **Interrupt Jitter ve Asenkron IRQ:** `PM0214` - *Section 3: Nested Vectored Interrupt Controller (NVIC)*. Kesmelerin asenkron önceliklendirme ve preemption maliyetleri analiz edilmiştir.
5.  **UART Polling vs. DMA:** `UM2570 (Description of STM32G4 HAL Drivers)` - *Section 64: UART Hal Driver*. Polling modundaki bloke eden `while` döngüleri ve DMA modundaki callback mimarisi belgelenmiştir.
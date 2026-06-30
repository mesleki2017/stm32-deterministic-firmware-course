

# 🔵 Week 6 — STM32 Nucleo G491RE Deterministic Timing & Hardware Trigger Lab

## 🎯 1. Amaç

Bu deneyde, ADC örnekleme anının yazılım tarafından değil, doğrudan donanım zamanlayıcısı (Timer TRGO) tarafından belirlenmesi incelenecektir. Öğrenci; yazılım kesmeleriyle başlatılan ADC dönüşümlerindeki jitter etkisini, Timer TRGO ile tetiklenen ADC dönüşümlerindeki deterministik davranışla karşılaştıracak; örnekleme periyodu, ADC dönüşüm süresi, DMA tampon akışı ve veri işleme WCET değerlerini aynı zaman bütçesi içinde doğrulayacaktır.

Bu hafta, Week-4 ve Week-5'te kurulan ADC + DMA + ping-pong veri akışının zaman referansını yazılımdan donanıma taşır. Artık soru "ADC veri topluyor mu?" değildir. Soru şudur:

> ADC tam olarak ne zaman örnekliyor ve bunu kanıtlayabiliyor muyuz?

### 💡 1.0. Motivasyon: Ben Bunları Neden Öğreniyorum?

Gömülü sistemlerde bazı işler "yaklaşık zamanda" yapılamaz. Motor kontrolü, güç elektroniği, batarya yönetimi, medikal ölçüm ve titreşim analizi gibi alanlarda örnekleme anındaki küçük sapmalar bile ölçümün anlamını bozar.

1. **Neden ADC'yi Timer ile Tetikliyoruz?**
   Bir ADC dönüşümünü `HAL_TIM_PeriodElapsedCallback()` içinde `HAL_ADC_Start()` ile başlatırsanız, dönüşüm ancak CPU o kesmeye girip kodu çalıştırabildiğinde başlar. O anda daha yüksek öncelikli bir interrupt, Flash wait-state, DMA bus contention veya kritik bölüm varsa örnekleme gecikir. Timer TRGO kullanıldığında ise Timer update event'i ADC'ye iç donanım hattından gider; CPU meşgul olsa bile örnekleme anı sabit kalır.

2. **Neden Jitter Ölçüyoruz?**
   Sabit örnekleme frekansı, DSP ve kontrol sistemlerinin temel varsayımıdır. Jitter arttığında ölçülen sinyalde faz gürültüsü, spektral yayılma ve kontrol döngüsünde kararsızlık oluşabilir. Debugger breakpoint ile bu hatalar görülemez; çünkü işlemci durunca fiziksel zaman durmaz.

3. **Neden Timing Budget Hazırlıyoruz?**
   Gerçek zamanlı sistemde tek tek parçaların hızlı olması yetmez. Eğer her örnek tek tek işleniyorsa şu eşitsizlik her örnekleme penceresi için sağlanmalıdır:

   $$
   T_{\text{ADC}} + T_{\text{DMA/Callback}} + T_{\text{Processing WCET}} + T_{\text{ISR worst-case}} < T_{\text{sample}}
   $$

   Bu föyde ADC verisi DMA half-buffer bloklarıyla işlendiği için processing WCET ayrıca half-buffer dolma süresiyle karşılaştırılacaktır. Eğer bu bütçeler bozulursa sistem bir süre çalışıyor gibi görünür, sonra veri blokları gecikir, buffer taşar veya kontrol döngüsü eski veriyle karar verir.

### 🔬 1.1. Deneyin Bilimsel Hipotezi

Yazılım tabanlı ADC tetiklemede, interrupt gecikmeleri ve CPU yükü örnekleme anında ölçülebilir jitter oluşturur. Timer TRGO ile donanımsal tetiklemede ise ADC örnekleme başlangıcı CPU durumundan bağımsız hale gelir ve logic analyzer ile gözlenen tetik-dönüşüm ilişkisi mikro-saniye altı sapma sınırında kalır.

### 🎓 1.2. Beklenen Öğrenme Çıktıları

Bu deney sonunda öğrencinin aşağıdaki mühendislik çıkarımlarını yapabilmesi beklenmektedir:

* **Yazılım ve Donanım Tetikleme Ayrımı:** Timer interrupt içinde ADC başlatmak ile Timer TRGO üzerinden ADC tetiklemek arasındaki mimari farkı açıklayabilmek.
* **Jitter Analizi:** Logic analyzer kullanarak yazılım tetikleme jitter'ı ile donanımsal tetikleme kararlılığını karşılaştırabilmek.
* **Timing Budget Hesabı:** ADC dönüşüm süresi, callback süresi, veri işleme WCET ve örnekleme periyodu arasındaki güvenlik marjını hesaplayabilmek.
* **DMA Sürekliliği:** ADC verisinin DMA circular/ping-pong tamponla kesintisiz akmasını, CPU'nun sadece blok hazır olduğunda devreye girmesini doğrulayabilmek.
* **Fault Injection Disiplini:** Yüksek öncelikli interrupt veya yapay işlem yükü eklenince yazılım tetiklemenin nasıl bozulduğunu, TRGO mimarisinin neden daha sağlam kaldığını gözlemleyebilmek.

### 🎯 1.3. Başarı Kriterleri (Acceptance Criteria)

Deneyin başarıyla tamamlanmış sayılması için aşağıdaki kriterler ölçülmeli ve raporlanmalıdır:

1. **Yazılım Tetikleme Jitter'ı:** Timer callback içinde ADC başlatılan sürümde, yapay yük veya yüksek öncelikli interrupt eklendiğinde ADC start marker periyodunda ölçülebilir jitter görülmelidir.
2. **TRGO Kararlılığı:** Timer TRGO ile ADC tetiklenen sürümde Timer marker periyodu sabit kalmalı, mümkünse ADC EOC marker ile trigger-sonrası gecikme doğrulanmalı ve örnekleme jitter'ı hedef olarak **< 1µs** ölçülmelidir.
3. **Timing Budget Kanıtı:** İki ayrı zaman bütçesi karıştırılmadan raporlanmalıdır:
   * **Sample-level budget:** ADC conversion latency ve trigger jitter, 1kHz örnekleme için 1000µs sample period içinde değerlendirilir.
   * **Block-level budget:** DMA half-transfer ile işlenen bloklarda processing WCET, half-buffer dolma süresinden küçük olmalıdır. 128 örnek buffer ve 1kHz örnekleme için bu limit 64ms'dir.

   Örnek hedef:

   | Parametre | Hedef Değer | Durum |
   | :--- | :---: | :--- |
   | Timer period | 1000µs | Sabit |
   | ADC conversion latency | < 5µs | Ölçülür |
   | DMA HT/TC callback marker | < 20µs | Ölçülür |
   | Processing WCET | < 64ms half-fill deadline, ileri hedef < 800µs | DWT ile ölçülür |
   | Jitter | < 1µs | Logic analyzer |

4. **Overrun ve Buffer Ezilmesi Yok:** DMA half-transfer ve transfer-complete akışı sırasında `HAL_ADC_ERROR_OVR` oluşmamalıdır. Ayrıca CPU bir half-buffer'ı işlerken DMA'nın aynı half-buffer'ı tekrar doldurması engellenmeli veya `missedBlockCount` gibi bir sayaçla görünür hale getirilmelidir. Fault injection sırasında hata oluşursa sayaç artmalı ve öğrenci bunu raporda açıklamalıdır.

### 🔄 1.4. Deney Akışı ve Kod Yükleme Adımları

Bu laboratuvar **tam olarak 3 ayrı build ve 3 ayrı program yükleme** ile yapılacaktır. Her yükleme farklı bir firmware davranışını test eder. Öğrenci aynı dosya üzerinde kod/CubeMX ayarlarını değiştirip yeniden build edebilir; ancak raporda üç yüklemenin ölçümleri ayrı ayrı verilmelidir.

| Yükleme | Firmware Adı | Build/Upload Sayısı | Ana Amaç | Ölçüm Çıktısı |
| :---: | :--- | :---: | :--- | :--- |
| 1 | Software Trigger | 1 build + 1 upload | Timer interrupt içinde ADC başlatmanın jitter ürettiğini göstermek | PB8 ADC start marker periyodu, min/max/peak jitter |
| 2 | TRGO + DMA | 1 build + 1 upload | ADC örnekleme anını Timer TRGO'ya kilitlemek | PB8 timer marker kararlılığı, DMA HT/TC akışı |
| 3 | Timing Budget + Fault Injection | 1 build + 1 upload | Processing WCET, missed block ve safe-state davranışını doğrulamak | `maxProcessingCycles`, `processingOverrunCount`, `missedBlockCount`, `safeStateEntered` |

> Net sayı: Bu deneyin resmi akışında öğrenci **3 kez build yapacak ve karta 3 kez program yükleyecektir**. Ek build/upload yalnızca hata düzeltme veya ölçüm tekrarı içindir.

#### 1.4.1. Yükleme 1 — Software Trigger Firmware

Bu yükleme, bilinçli olarak jitter üreten karşılaştırma sürümüdür. Timer yalnızca CPU'ya interrupt üretir; ADC dönüşümünü başlatan gerçek komut CPU tarafından çalıştırılır.

**CubeMX / Konfigürasyon Durumu**

| Ayar | Değer | Not |
| :--- | :--- | :--- |
| TIM2 | 1kHz update interrupt enabled | ADC start komutu TIM2 callback içinde çalışır |
| ADC trigger | Software start veya external trigger disabled | TRGO bu aşamada kullanılmaz |
| ADC DMA | Kullanılmayabilir; basit IT veya polling ölçüm kabul edilir | Amaç veri akışı değil start jitter ölçmektir |
| PB8 | GPIO output marker | ADC start komutunun CPU tarafından ne zaman çalıştırıldığını gösterir |
| PB9 | ADC complete / IRQ marker | Varsa dönüşüm tamamlanma zamanını gösterir |
| EXTI PC13 | Enabled, TIM2'den yüksek öncelik | Fault injection için TIM2 ISR geciktirilir |

**Kod Adımları**

1. TIM2 callback içinde PB8'i HIGH yapın.
2. `HAL_ADC_Start_IT(&hadc1)` veya eşdeğer software ADC start çağrısını çalıştırın.
3. PB8'i LOW yapın.
4. ADC complete callback içinde PB9 kısa pulse üretin.
5. PC13/EXTI callback içine kontrollü `__NOP()` yükü ekleyin.

**Build ve Yükleme**

1. Projeyi build edin.
2. Firmware'i karta yükleyin.
3. Logic analyzer'ı PB8, PB9 ve PA5'e bağlayın.
4. Capture ayarını 20 MHz, 50-200ms kayıt süresi yapın.

**Ölçüm**

| Kanal | Ölçüm | Beklenen Sonuç |
| :---: | :--- | :--- |
| PB8 | Ardışık ADC start marker periyodu | Boş sistemde yaklaşık 1000µs |
| PB8 | EXTI yükü altında min/max periyot | Ölçülebilir jitter artışı |
| PB9 | ADC complete marker | PB8 sonrası gecikmeli pulse |
| PA5 | EXTI yük marker'ı | Buton/fault injection sırasında pulse |

**Raporlanacak Değerler**

* PB8 minimum periyot.
* PB8 maksimum periyot.
* Peak jitter.
* EXTI yükü eklendiğinde jitter'ın neden arttığı.

#### 1.4.2. Yükleme 2 — TRGO + DMA Firmware

Bu yükleme, deneyin asıl deterministik örnekleme sürümüdür. Timer update event, ADC external trigger kaynağı yapılır. CPU ADC'yi tek tek başlatmaz; ADC, TRGO geldikçe dönüşüme başlar.

**CubeMX / Konfigürasyon Durumu**

| Ayar | Değer | Not |
| :--- | :--- | :--- |
| TIM2 | 1kHz base timer | TRGO kaynağıdır |
| TIM2 TRGO | Update Event | ADC external trigger'a gider |
| TIM2 IRQ | Kapalı veya ölçüm için kullanılmıyor | TRGO ölçümü TIM ISR davranışına karışmamalıdır |
| ADC trigger | `TIM2_TRGO`, rising edge | Donanımsal tetikleme |
| ADC continuous mode | Disabled | ADC yalnızca TRGO ile dönmelidir |
| ADC DMA | Circular enabled | Ping-pong veri akışı |
| DMA interrupt | HT ve TC enabled | PB10/PB11 marker üretir |
| PB8 | Timer output/PWM marker tercih edilir | CPU jitter'ından bağımsız zaman referansı |
| PB10/PB11 | DMA HT/TC marker | Blok hazır olaylarını gösterir |

**Kod Adımları**

1. ADC + DMA hattını `HAL_ADC_Start_DMA()` ile hazır hale getirin.
2. TIM2 counter'ı sıfırlayın.
3. Bekleyen update flag varsa temizleyin.
4. TIM2 base timer'ı başlatın.
5. PB10 ve PB11 ile DMA half/full callback marker'ları üretin.
6. PB9 kullanılacaksa yalnızca gerçek ADC EOC/ADC IRQ marker olarak üretildiğini raporda belirtin.

**Build ve Yükleme**

1. Projeyi build edin.
2. Firmware'i karta yükleyin.
3. Logic analyzer'ı PB8, PB10, PB11 ve gerekirse PB9'a bağlayın.
4. Capture ayarını 20 MHz, 100-500ms kayıt süresi yapın.

**Ölçüm**

| Kanal | Ölçüm | Beklenen Sonuç |
| :---: | :--- | :--- |
| PB8 | Timer marker periyodu | 1000µs sabit |
| PB10 | DMA half-transfer marker | Yaklaşık her 128ms'de bir HT pulse; ilk HT yaklaşık 64ms sonra |
| PB11 | DMA transfer-complete marker | Yaklaşık her 128ms'de bir TC pulse |
| PB9 | Yalnızca gerçek EOC marker ise PB8 -> PB9 | Sabit trigger-sonrası gecikme |

**Raporlanacak Değerler**

* PB8 min/max periyot ve peak jitter.
* PB10/PB11 callback pulse genişliği.
* `adcHalfReadyCount` ve `adcFullReadyCount` düzenli artışı.
* `adcOverrunCount == 0` ve `missedBlockCount == 0` doğrulaması.

#### 1.4.3. Yükleme 3 — Timing Budget + Fault Injection Firmware

Bu yükleme, TRGO + DMA altyapısının zaman bütçesi zorlandığında nasıl davrandığını gösterir. Amaç sadece ADC'nin örneklemesini değil, veri işleme hattının yetişip yetişmediğini de kanıtlamaktır.

**CubeMX / Konfigürasyon Durumu**

| Ayar | Değer | Not |
| :--- | :--- | :--- |
| TIM2 TRGO + ADC DMA | Yükleme 2 ile aynı | Deterministik örnekleme korunur |
| DWT CYCCNT | Enabled | WCET cycle cinsinden ölçülür |
| PC13/EXTI veya yapay döngü | Enabled/eklenmiş | Fault injection için |
| PA5 | Status/Panic LED | Hata veya safe-state görünürlüğü |
| PB10/PB11 | Processing pulse marker | Processing süresini logic analyzer'da gösterir |

**Kod Adımları**

1. `Process_Adc_Block()` içinde DWT başlangıç ve bitiş cycle değerlerini ölçün.
2. `lastProcessingCycles` ve `maxProcessingCycles` değişkenlerini güncelleyin.
3. Kontrollü gecikme ekleyerek processing budget ihlali üretin.
4. `processingOverrunCount` ve `consecutiveProcessingOverruns` sayaçlarını artırın.
5. CPU aynı half-buffer'a yetişemezse `missedBlockCount` değerini artırın.
6. Hata eşiği aşılırsa `Enter_Safe_State()` veya debug sürümünü çalıştırın.

**Build ve Yükleme**

1. Projeyi build edin.
2. Firmware'i karta yükleyin.
3. Live Expressions penceresine sayaçları ekleyin.
4. Logic analyzer'ı PB8, PB10, PB11 ve PA5'e bağlayın.
5. Capture ayarını 20 MHz, 200ms-1s kayıt süresi yapın.

**Ölçüm**

| Ölçüm | Beklenen Sonuç |
| :--- | :--- |
| `maxProcessingCycles / 170` | Processing WCET mikro-saniye cinsinden bulunur |
| PB10/PB11 pulse genişliği | Fault injection ile büyür |
| `processingOverrunCount` | Budget aşılınca artar |
| `missedBlockCount` | CPU half-buffer deadline'ına yetişemezse artar |
| `safeStateEntered` | Eşik aşılırsa 1 olur |
| PB8/PB10/PB11 | Safe-state sonrası durur |

**Raporlanacak Değerler**

* `maxProcessingCycles` ve mikro-saniye karşılığı.
* Processing WCET'in 64ms half-buffer deadline ile karşılaştırması.
* `< 800µs` ileri hedefinin sağlanıp sağlanmadığı.
* `processingOverrunCount`, `missedBlockCount`, `safeStateEntered` değerleri.
* Safe-state sonrası marker darbelerinin durduğunu gösteren logic analyzer ekran görüntüsü.

#### 1.4.4. Öğrenci İçin Kısa Deney Rotası

1. **Build/Upload 1:** Software trigger firmware'i yükle, PB8 jitter ölç, EXTI yüküyle jitter'ı büyüt.
2. **Build/Upload 2:** TRGO + DMA firmware'i yükle, PB8'in sabit kaldığını ve PB10/PB11 DMA akışını ölç.
3. **Build/Upload 3:** Fault injection firmware'i yükle, DWT ile WCET ölç, sayaçları ve safe-state davranışını doğrula.

Bu üç rota tamamlandığında Week-6 deneyinin ana hedefi tamamlanmış kabul edilir.

### 🛠️ 1.5. Gerekli Donanım ve Yazılım Listesi

#### Donanım Bileşenleri

1. **STM32 Geliştirme Kartı:** NUCLEO-G491RE.
2. **Logic Analyzer:** En az 4 kanallı. Sadece 1kHz periyot gözlemi için 1 MHz çalışabilir; ancak **< 1µs jitter doğrulaması için yeterli değildir**. Bu deneyin jitter hedefini eğitim düzeyinde doğrulamak için 10 MHz veya üzeri gerekir. Öğrencilerin kullanacağı **20 MHz ucuz logic analyzer** bu laboratuvar için uygundur: 20 MHz'de zaman çözünürlüğü 50ns/sample olur ve 1kHz timer marker, yazılım jitter'ı, DMA callback aralıkları ve safe-state davranışı rahatça gözlemlenir. 24 MHz+ cihazlar daha rahat ölçüm marjı sağlar.
3. **Analog Giriş Kaynağı:** Potansiyometre, düşük frekanslı sinyal jeneratörü veya 3.3V sınırları içinde güvenli analog kaynak.
4. **Bağlantı Kabloları:** GND ortak olacak şekilde analyzer ve kart bağlantıları için jumper kablolar.
5. **USB Kablosu:** Güç, programlama ve ST-LINK VCP için.

#### Yazılım Araçları

1. **STM32CubeIDE:** CubeMX yapılandırması, derleme, debug ve Live Expressions için.
2. **PulseView/Sigrok veya Eşdeğer Logic Analyzer Yazılımı:** Periyot, jitter, duty cycle ve pulse width ölçümleri için.
3. **Seri Terminal:** UART telemetri istenirse 115200 baud, 8N1.

---

## 💻 2. Mimari Arka Plan: Yazılım Zamanı ve Donanım Zamanı

### 2.1. Yazılım Tetikleme Nedir?

Yazılım tetiklemede Timer yalnızca CPU'ya "zaman geldi" diye interrupt üretir. ADC'yi başlatan gerçek komut CPU tarafından çalıştırılır:

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if (htim->Instance == TIM2)
    {
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_8, GPIO_PIN_SET);
        HAL_ADC_Start_IT(&hadc1);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_8, GPIO_PIN_RESET);
    }
}
```

Bu modelde ADC start zamanı şu gecikmelere bağlıdır:

* Timer interrupt latency
* NVIC priority ve başka kesmeler
* Kesme kapalı geçirilen kritik bölgeler
* HAL fonksiyon overhead'i
* Flash/cache/bus erişim değişkenliği

### 2.2. Donanımsal TRGO Tetikleme Nedir?

TRGO (Trigger Output), Timer'ın update event veya compare event gibi olaylarını başka çevre birimlerine iç donanım hattı üzerinden göndermesidir. ADC external trigger kaynağı TIM2_TRGO seçilirse, ADC dönüşümü CPU komutu ile değil Timer olayıyla başlar.

Bu modelde CPU'nun görevi ADC'yi bir kez "tetik bekler" hale getirmektir:

```c
HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adcBuffer, ADC_BUFFER_LEN);
HAL_TIM_Base_Start(&htim2);
```

Sonrasında ADC dönüşüm anını Timer belirler.

> Önemli: `HAL_ADC_Start_DMA()` dönüşümü tek tek başlatmaz. ADC + DMA hattını hazırlar. Dönüşüm, Timer TRGO geldikçe başlar.

### 2.3. TRGO Neden Doğrudan Ölçülemez?

TRGO, mikrodenetleyicinin içinde taşınan dahili bir tetik sinyalidir. Logic analyzer probunu doğrudan "TRGO pinine" bağlayamazsınız. Bu yüzden deneyde dışarıya bir **Timer Marker** sinyali çıkarılır:

* Timer ile aynı periyotta çalışan bir output compare/PWM kanalı kullanılabilir.
* Veya yazılım karşılaştırma aşamasında PB8 GPIO marker olarak toggle edilebilir.
* Donanımsal TRGO aşamasında PB8, mümkünse Timer kanal çıkışı olarak yapılandırılır. Böylece marker CPU jitter'ından etkilenmez.

Bu ayrım kritiktir. Yazılım ile toggle edilen marker, TRGO'nun kendisini değil, CPU'nun o anki davranışını gösterir.

### 2.4. Neden Bare-Metal Kapsamında?

Bu deneyde RTOS yoktur. Zamanlama şu donanım ve bare-metal öğelerle yönetilir:

1. **Timer Register/Peripheral:** Örnekleme periyodunun gerçek sahibidir.
2. **ADC External Trigger:** Yazılımdan bağımsız dönüşüm başlangıcı sağlar.
3. **DMA Circular Mode:** ADC verisini CPU beklemeden RAM'e taşır.
4. **DWT Cycle Counter:** İşleme fonksiyonunun WCET değerini cycle hassasiyetinde ölçer.
5. **GPIO Marker Pinleri:** Zaman olaylarını fiziksel gerilim seviyesine çevirir.

---

## ⏱️ 3. Zaman Belirliliği, Jitter ve Timing Budget

### 3.1. Temel Metrikler

* **Sample Period:** İki ADC örnekleme olayı arasındaki hedef süredir. Bu deneyde ana hedef 1kHz, yani 1000µs'dir.
* **Trigger Jitter:** ADC'nin başlaması gereken an ile gerçekten başladığı an arasındaki sapmadır.
* **Conversion Latency:** Trigger olayından ADC dönüşümünün tamamlanmasına kadar geçen süredir.
* **Processing WCET:** Hazır veri bloğunu işleyen fonksiyonun en kötü durum çalışma süresidir.
* **Slack Time:** Örnekleme penceresinde kullanılmadan kalan güvenlik marjıdır.

### 3.2. Yazılım Tetikleme Zaman Çizelgesi

```text
Zaman        0us              1000us             2000us
             |-----------------|------------------|---->
TIM2 IRQ     ^                 ^                  ^
CPU          [ISR gecikmesi]   [başka ISR var]    [normal]
ADC Start       ^                    ^                 ^
Jitter          3us                 35us               4us
```

Burada Timer periyodu sabit olsa bile ADC start anı CPU gecikmelerine bağlıdır.

### 3.3. TRGO Tetikleme Zaman Çizelgesi

```text
Zaman        0us              1000us             2000us
             |-----------------|------------------|---->
TIM2 Update  ^                 ^                  ^
ADC Start    ^                 ^                  ^
CPU          [meşgul olabilir] [ISR çalışabilir]  [işleme]
Jitter       ~0                ~0                 ~0
```

Burada ADC start anı Timer donanımına kilitlidir. CPU sadece verinin hazır olduğunu sonradan öğrenir.

### 3.4. Timing Budget Formülü

1kHz örnekleme için:

$$
T_{\text{sample}} = 1000\mu s
$$

Bu föyde iki farklı deadline vardır ve karıştırılmamalıdır:

1. **Sample-level deadline:** ADC conversion latency ve trigger jitter, tek örnekleme periyodu olan 1000µs içinde değerlendirilir.
2. **Block-level deadline:** DMA half-transfer ile işlenen veri bloğu, aynı half-buffer DMA tarafından tekrar doldurulmadan önce bitmelidir.

Sample-level güvenli çalışma koşulu:

$$
T_{\text{ADC conversion}} + T_{\text{trigger jitter}} < 1000\mu s
$$

Block-level güvenli çalışma koşulu:

$$
T_{\text{processing WCET}} + T_{\text{DMA callback}} + T_{\text{ISR interference}} < T_{\text{half-fill}}
$$

128 örnek buffer ve 1kHz örnekleme için `T_half-fill = 64ms` olur. Föydeki `< 800µs` processing hedefi bu 64ms deadline'a göre büyük güvenlik marjı bırakmak için seçilmiştir.

Örnek bütçe:

| Bileşen | Örnek Değer | Ölçüm Yöntemi |
| :--- | ---: | :--- |
| ADC conversion latency | 2µs | PB8 marker -> PB9 EOC marker |
| DMA callback overhead | 8µs | PB10/PB11 pulse width |
| Processing WCET | 620µs | DWT cycle counter, 64ms half-fill deadline ile karşılaştırılır |
| Worst-case ISR interference | 40µs | Fault injection ile gözlem |
| Block-level toplam | 668µs | 64ms altında |
| Block-level slack | ~63.3ms | Güvenli marj |

---

## Week6-A 🔬 4. AŞAMA 1: STM32CubeMX Yapılandırması

### 4.1. Saat Hızı Yapılandırması

* **Yapılacak İşlem:** SYSCLK değerini 170 MHz olarak ayarlayın.
* **Neden Yapılıyor?:** Timer prescaler/period hesapları, ADC clock ve DWT cycle ölçümleri bu frekansa göre yorumlanacaktır.
* **Beklenen Sonuç:** DWT zaman dönüşümü için 1µs = 170 cycle kabul edilir.
* **Hata Olursa Ne Görülür?:** Timer periyodu, UART baud rate ve DWT mikro-saniye hesapları yanlış çıkar.

### 4.2. Timer Yapılandırması

Bu föyde örnek olarak **TIM2** kullanılacaktır.

* **Mode:** Internal Clock.
* **Prescaler ve Period:** 1kHz update event üretecek şekilde ayarlayın.
* **TRGO:** `Update Event` seçin.
* **Opsiyonel Marker Output:** TRGO ile aynı periyotta dışarı izlenebilir bir timer channel output/PWM ayarlayın.

170 MHz timer clock varsayımıyla örnek hesap:

```text
Timer tick = 1 MHz için Prescaler = 170 - 1
Update frequency = 1 kHz için Period = 1000 - 1
```

Bu durumda Timer her 1000µs'de bir update event üretir.

### 4.3. ADC Yapılandırması

* **ADC:** ADC1.
* **Resolution:** 12-bit.
* **Channel:** Potansiyometre veya güvenli analog kaynak bağlı olan kanal.
* **ADC Clock:** CubeMX'te ADC kernel clock değerini not edin. Örnek hesaplarda `170 MHz / 4 = 42.5 MHz` varsayımı kullanılacaktır.
* **Sampling Time:** İlk deney için sabit bir değer seçin, örneğin `47.5 ADC cycles`.
* **External Trigger Conversion Source:** `TIM2 TRGO`.
* **External Trigger Conversion Edge / Trigger Polarity:** `Rising Edge`.
* **Continuous Conversion Mode:** Disabled.
* **DMA Continuous Requests:** Enabled.
* **Overrun Behavior:** Overrun hata bayrağı izlenecek şekilde yapılandırın.

> Kritik not: TRGO kullanırken Continuous Conversion Mode açık bırakılırsa ADC Timer'ı beklemeden kendi kendine dönebilir. Bu deneyin amacı bozulur.

CubeMX'te bu ayar genellikle ADC regular conversion bölümünde şu iki alanla görünür:

| CubeMX Alanı | Seçilecek Değer | HAL Karşılığı |
| :--- | :--- | :--- |
| External Trigger Conversion Source | `Timer 2 Trigger Out event` / `TIM2_TRGO` | `ADC_EXTERNALTRIG_T2_TRGO` |
| External Trigger Conversion Edge | `Rising Edge` | `ADC_EXTERNALTRIGCONVEDGE_RISING` |

CubeMX'in ürettiği `MX_ADC1_Init()` içinde bu iki satırın oluştuğunu kontrol edin:

```c
hadc1.Init.ExternalTrigConv = ADC_EXTERNALTRIG_T2_TRGO;
hadc1.Init.ExternalTrigConvEdge = ADC_EXTERNALTRIGCONVEDGE_RISING;
```

Kanal yapılandırmasında sampling time değerini de kontrol edin:

```c
sConfig.SamplingTime = ADC_SAMPLETIME_47CYCLES_5;
```

ADC dönüşüm süresi, sampling time ve 12-bit conversion cycle toplamıyla yaklaşık hesaplanır:

$$
T_{\text{ADC}} = \frac{T_{\text{sampling cycles}} + T_{\text{conversion cycles}}}{F_{\text{ADC clock}}}
$$

12-bit ADC için conversion kısmı tipik olarak yaklaşık `12.5 cycle` kabul edilir. Örnek:

```text
ADC clock = 42.5 MHz
Sampling time = 47.5 cycle
Conversion cycles = 12.5 cycle
Total = 60 cycle
T_ADC = 60 / 42.5MHz = 1.41us
```

> Ölçüm notu: Sampling time değiştirilirse gerçek ADC conversion latency de değişir. PB8 -> PB9 gecikmesini ADC conversion latency olarak yorumlayabilmek için PB9'un gerçekten her ADC EOC olayında üretildiği doğrulanmalıdır. Yalnızca DMA half/full callback marker'ı kullanılıyorsa PB9, tek örnek dönüşüm süresini değil blok hazır olayını gösterir. Bu yüzden raporda ADC clock, sampling time ve PB9 marker'ının hangi olaydan üretildiği mutlaka yazılmalıdır.

### 4.4. DMA Yapılandırması

* **Mode:** Circular.
* **Data Width:** Peripheral half-word, memory half-word.
* **Increment:** Memory increment enabled.
* **Interrupts:** Half-transfer ve transfer-complete aktif.
* **Buffer:** En az 128 örnek önerilir.

Örnek:

```c
#define ADC_BUFFER_LEN 128
uint16_t adcBuffer[ADC_BUFFER_LEN];
```

1kHz örnekleme ve 128 örnek buffer için:

```text
Half buffer = 64 örnek = 64ms
Full buffer = 128 örnek = 128ms
```

Bu geniş pencere, ilk deney için işleme süresini rahat ölçmeyi sağlar.

### 4.5. GPIO Marker Pinleri

| Pin | Görev | Açıklama |
| :---: | :--- | :--- |
| PB8 | Timer/TRGO Marker | Tercihen timer output compare/PWM ile donanımsal marker; CubeMX pinout'ta seçilen TIM channel için doğrulanmalıdır |
| PB9 | ADC EOC Marker veya ADC IRQ Marker | ADC dönüşümü tamamlandığında kısa pulse; DMA-only sürümde her örnek EOC marker'ı otomatik oluşmaz |
| PB10 | DMA Half-Transfer Marker | `HAL_ADC_ConvHalfCpltCallback()` çalışma süresi |
| PB11 | DMA Transfer-Complete Marker | `HAL_ADC_ConvCpltCallback()` çalışma süresi |
| PA5 | Status/Panic LED | Hata veya normal durum göstergesi |

Marker pinleri logic analyzer için ölçüm sinyali ürettiğinden GPIO çıkış hızı özellikle ayarlanmalıdır:

| Ayar | Seçilecek Değer | Gerekçe |
| :--- | :--- | :--- |
| GPIO Output Level | Low başlangıç | Boot sırasında sahte pulse oluşmasını azaltır |
| GPIO Mode | Output Push Pull | Net HIGH/LOW marker üretir |
| GPIO Pull-up/Pull-down | No Pull | Harici analyzer girişini gereksiz yüklemez |
| Maximum Output Speed | Very High veya High | Kısa pulse kenarlarının yuvarlanmasını azaltır |

> Ölçüm notu: GPIO pinini 170MHz'de toggle etmeye çalışmak gerçekçi değildir; HAL tabanlı marker pulse'ları zaten çok daha yavaştır. Ancak mikro-saniye ve altı kenarları güvenilir görmek için PB8/PB9/PB10/PB11 marker pinlerini `High` veya `Very High Speed` yapmak gerekir. Logic analyzer örnekleme hızı da ölçülen pulse genişliğinin en az 5-10 katı olmalıdır.
>
> Eğer logic analyzer **1 MHz** örnekleme hızında çalışıyorsa zaman çözünürlüğü **1µs/sample** olur. Bu durumda 1kHz periyodu kabaca görebilirsiniz, fakat `< 1µs jitter` iddiasını kanıtlayamazsınız. 1 MHz ile raporda yalnızca "periyot yaklaşık 1ms ve büyük sapma yok" yorumu yapılmalıdır. `< 1µs` doğrulaması için en az 10 MHz, daha güvenli ölçüm için 24 MHz veya üzeri kullanılmalıdır.
>
> Öğrenci laboratuvarında kullanılan **20 MHz ucuz logic analyzer** için zaman çözünürlüğü **50ns/sample** olur. Bu deneyde ölçülen sinyaller analog ADC voltajı değil, PB8/PB9/PB10/PB11 gibi dijital marker pinleridir. 20 MHz cihaz 1kHz zamanlama deneyleri için yeterlidir; ancak çok kısa GPIO pulse'ları kaçırmamak için marker genişliği en az 1µs, tercihen 2-5µs yapılmalıdır.

### 4.6. Fault Injection EXTI Girişi

Yazılım tetikleme jitter'ını bilinçli olarak bozmak için Nucleo üzerindeki kullanıcı butonu EXTI kaynağı olarak kullanılacaktır.

| Kart Elemanı | STM32 Pin | CubeMX Mode | Pull Ayarı | Not |
| :--- | :---: | :--- | :--- | :--- |
| User Button / B1 | PC13 | `GPIO_EXTI13` | `No Pull` | NUCLEO-G491RE üzerinde mavi buton tipik olarak PC13 hattındadır |

> Kart revizyonu veya farklı Nucleo modeli kullanılıyorsa User Button pinini kartın user manual/schematic dosyasından doğrulayın. Bazı Nucleo kartlarda kullanıcı butonu PA0 olabilir. Bu föyde örnek pin **PC13** kabul edilmiştir.

### 4.7. NVIC ve Öncelikler

Bu deneyde özellikle kesme öncelikleri önemlidir:

* TIM2 IRQ, yazılım tetikleme aşamasında aktif kullanılır.
* ADC/DMA IRQ, veri hazır olaylarını yönetir.
* Fault injection için yüksek öncelikli bir timer veya EXTI interrupt kullanılabilir.

CubeMX'te **System Core -> NVIC** bölümünde örnek öncelik düzeni:

| Interrupt | Preemption Priority | Sub Priority | Amaç |
| :--- | :---: | :---: | :--- |
| `EXTI line[15:10] interrupts` | 0 | 0 | Fault injection için en yüksek öncelikli yük |
| `TIM2 global interrupt` | 2 | 0 | Yazılım tetikleme karşılaştırması |
| `DMA1 Channel ADC interrupt` | 3 | 0 | ADC DMA HT/TC olayları |

Bu sıralamada PC13/EXTI13 kesmesi TIM2 kesmesini bölebilir. Böylece yazılım tetikleme aşamasında ADC start anının yüksek öncelikli bir interrupt yüzünden gecikebildiği ölçülebilir.

Geliştirme önerisi:

* TRGO aşamasında TIM2 interrupt'ını kapatın veya yalnızca marker için kullanmayın. Timer interrupt açık kalırsa öğrenciler TRGO'nun değil, TIM ISR davranışının etkisini ölçebilir.

---

## 📝 5. AŞAMA 2: Kodlama ve Ölçüm Altyapısı

### 5.1. `main.c` Kod Yerleşim Haritası

CubeMX kod koruma bölgeleri içinde aşağıdaki yerleşim önerilir:

* **Global değişkenler:** `/* USER CODE BEGIN PV */`
* **DWT başlatma ve ADC/TIM start:** `/* USER CODE BEGIN 2 */`
* **Ana döngü ve state takibi:** `/* USER CODE BEGIN 3 */`
* **Callback fonksiyonları ve processing kodu:** `/* USER CODE BEGIN 4 */`

### 5.2. Veri Yapıları ve Global Değişkenler

```c
/* USER CODE BEGIN PV */
#define ADC_BUFFER_LEN              128U
#define CPU_MHZ                     170U
#define PROCESSING_BUDGET_US        800U  /* İleri hedef; asıl blok deadline half-fill süresidir. */
#define PROCESSING_BUDGET_CYCLES    (PROCESSING_BUDGET_US * CPU_MHZ)
#define PROCESSING_OVERRUN_LIMIT    3U
#define ADC_OVERRUN_LIMIT           1U

uint16_t adcBuffer[ADC_BUFFER_LEN];

volatile uint32_t adcHalfReadyCount = 0;
volatile uint32_t adcFullReadyCount = 0;
volatile uint32_t adcOverrunCount = 0;
volatile uint32_t missedBlockCount = 0;
volatile uint32_t processingOverrunCount = 0;
volatile uint32_t dwtSelfTestCycles = 0;
volatile uint32_t dwtSelfTestFailed = 0;
volatile uint32_t safeStateEntered = 0;
volatile uint32_t halfReady = 0;
volatile uint32_t fullReady = 0;
volatile uint32_t halfBusy = 0;
volatile uint32_t fullBusy = 0;

volatile uint32_t lastProcessingCycles = 0;
volatile uint32_t maxProcessingCycles = 0;

typedef enum
{
    FAULT_STATE_OK = 0,
    FAULT_STATE_TRANSIENT,
    FAULT_STATE_PERSISTENT,
    FAULT_STATE_SAFE_STATE
} FaultState_t;

volatile FaultState_t faultState = FAULT_STATE_OK;
volatile uint32_t consecutiveProcessingOverruns = 0;
volatile uint32_t consecutiveAdcOverruns = 0;
/* USER CODE END PV */
```

### 5.3. DWT Cycle Counter Başlatma

```c
/* USER CODE BEGIN 2 */
CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
#if defined(DWT_LAR_KEY)
DWT->LAR = 0xC5ACCE55;
#endif
DWT->CYCCNT = 0;
DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
/* USER CODE END 2 */
```

#### 5.3.1. DWT Self-Test: Sayaç Gerçekten Çalışıyor mu?

DWT başlatıldıktan hemen sonra sayaç değerinin ilerlediği doğrulanmalıdır. Aşağıdaki kısa self-test, `CYCCNT` değerinin iki okuma arasında artıp artmadığını kontrol eder:

```c
uint32_t dwtStart = DWT->CYCCNT;
for (volatile uint32_t i = 0; i < 1000U; i++)
{
    __NOP();
}
uint32_t dwtEnd = DWT->CYCCNT;

dwtSelfTestCycles = (uint32_t)(dwtEnd - dwtStart);
if (dwtSelfTestCycles == 0U)
{
    dwtSelfTestFailed = 1U;
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
}
```

Live Expressions penceresinde `dwtSelfTestCycles` değerinin **0'dan büyük** olduğunu doğrulayın. `dwtSelfTestFailed = 1` olursa DWT çalışmıyor demektir; bu durumda `CoreDebug->DEMCR`, `DWT->CTRL`, debug/trace ayarları ve varsa `DWT->LAR` kilit açma adımı kontrol edilmelidir.

### 5.4. Aşama 1: Yazılım Tetikleme Sürümü

Bu aşamada ADC external trigger kapalı veya software start modunda olmalıdır. TIM2 interrupt içinde ADC başlatılır.

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if (htim->Instance == TIM2)
    {
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_8, GPIO_PIN_SET);
        HAL_ADC_Start_IT(&hadc1);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_8, GPIO_PIN_RESET);
    }
}

void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_9, GPIO_PIN_SET);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_9, GPIO_PIN_RESET);
    }
}
```

Bu kodda PB8 darbesi yazılımın ADC start komutunu ne zaman çalıştırabildiğini gösterir. Jitter burada bilinçli olarak görünür hale getirilir.

### 5.5. Aşama 2: Donanımsal TRGO + DMA Sürümü

Bu aşamada ADC external trigger kaynağı TIM2_TRGO yapılır. ADC tek tek yazılım ile başlatılmaz.

Başlatma sırası önemlidir:

1. ADC + DMA hattını hazırla.
2. Timer sayacını sıfırla.
3. Bekleyen update flag varsa temizle.
4. Timer'ı başlat.
5. İlk TRGO, timer bir tam periyodu tamamladığında gelir.

```c
/* USER CODE BEGIN 2 */
HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adcBuffer, ADC_BUFFER_LEN);

__HAL_TIM_SET_COUNTER(&htim2, 0);
__HAL_TIM_CLEAR_FLAG(&htim2, TIM_FLAG_UPDATE);

HAL_TIM_Base_Start(&htim2);
/* USER CODE END 2 */
```

1kHz örnekleme için `HAL_TIM_Base_Start(&htim2)` çağrısından sonra ilk ADC dönüşümü yaklaşık **1000µs sonra** başlar. İlk DMA half-transfer callback ise 128 örnek buffer kullanıldığında 64 örnek toplandıktan sonra, yani yaklaşık **64ms sonra** gelir. Transfer-complete callback yaklaşık **128ms sonra** gelir.

> Kritik not: Bazı timer yapılandırmalarında `HAL_TIM_Base_Start()` öncesinde yazılım ile update event üretmek (`EGR.UG`) veya CubeMX init sırasında oluşan update flag'i temizlememek ilk tetik zamanını şaşırtabilir. Bu deneyde ilk örneğin deterministik yorumlanabilmesi için counter sıfırlanmalı ve update flag temizlenmelidir.

Eğer PB8 timer output channel olarak yapılandırıldıysa:

```c
HAL_TIM_OC_Start(&htim2, TIM_CHANNEL_1);
```

veya PWM marker kullanılıyorsa:

```c
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_1);
```

#### 5.5.1. PB9 ADC EOC Marker Hakkında Kritik Ayrım

PB9 ile ADC conversion latency ölçmek opsiyonel ve ileri seviye bir ölçümdür. DMA circular mode kullanıldığında HAL'in `HAL_ADC_ConvHalfCpltCallback()` ve `HAL_ADC_ConvCpltCallback()` fonksiyonları **her tek ADC örneğinde değil**, half-buffer ve full-buffer dolduğunda çağrılır. Bu callback'lerden üretilen marker, ADC conversion latency değil blok hazır zamanıdır.

Bu yüzden PB8 -> PB9 gecikmesini ADC conversion latency olarak raporlamak için PB9 marker'ının gerçekten ADC EOC/ADC IRQ olayından üretildiği ayrıca gösterilmelidir. Eğer bu yapılandırma yapılmadıysa öğrenciler şu iki ölçümü ayırmalıdır:

| Ölçüm | Geçerli Yorum |
| :--- | :--- |
| PB8 Timer marker periyodu | TRGO zaman tabanının kararlılığı |
| PB10/PB11 DMA callback marker | Half/full buffer hazır olma ve processing süresi |
| PB8 -> PB9, yalnızca gerçek EOC marker varsa | Yaklaşık ADC conversion + IRQ marker latency |

> Not: PB9 EOC marker'ı bir interrupt içinde üretildiğinde ölçülen değer yalnızca ADC analog conversion süresi değildir; ADC EOC sonrası interrupt latency ve GPIO marker süresini de içerir. Bu nedenle raporda "ADC conversion + IRQ marker latency" olarak adlandırmak daha dürüsttür.

### 5.6. ADC DMA Callback Markerları

HAL ADC DMA callback eşleşmesi aşağıdaki gibi sabitlenmelidir:

| DMA Olayı | HAL Callback | Marker Pin | Tampon Bölgesi |
| :--- | :--- | :---: | :--- |
| Half Transfer (HT) | `HAL_ADC_ConvHalfCpltCallback()` | PB10 | `adcBuffer[0]` ile ilk yarı |
| Transfer Complete (TC) | `HAL_ADC_ConvCpltCallback()` | PB11 | `adcBuffer[ADC_BUFFER_LEN / 2]` ile ikinci yarı |

İlk ölçümde callback pulse genişliğini logic analyzer'da kolay görmek için aşağıdaki **ölçüm kolaylığı modu** kullanılabilir. Bu mod eğitim amaçlıdır:

```c
void HAL_ADC_ConvHalfCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_10, GPIO_PIN_SET);
        adcHalfReadyCount++;
        Process_Adc_Block(&adcBuffer[0], ADC_BUFFER_LEN / 2U);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_10, GPIO_PIN_RESET);
    }
}

void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_11, GPIO_PIN_SET);
        adcFullReadyCount++;
        Process_Adc_Block(&adcBuffer[ADC_BUFFER_LEN / 2U], ADC_BUFFER_LEN / 2U);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_11, GPIO_PIN_RESET);
    }
}
```

> Kritik not: Gerçek üründe ağır işleme callback içinde yapılmaz. Callback yalnızca `halfReady/fullReady` flag set eder, işleme ana döngüde yapılır. Yukarıdaki sürüm sadece pulse genişliğini öğrencinin kolay görmesi için ölçüm yüzeyi olarak kullanılmalıdır.

İleri seviye teslimde önerilen **profesyonel mod**:

```c
void HAL_ADC_ConvHalfCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        adcHalfReadyCount++;
        if (halfBusy != 0U)
        {
            missedBlockCount++;
        }
        halfReady = 1U;
    }
}

void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        adcFullReadyCount++;
        if (fullBusy != 0U)
        {
            missedBlockCount++;
        }
        fullReady = 1U;
    }
}

while (1)
{
    Fault_Manager_Update();

    if (halfReady != 0U)
    {
        halfReady = 0U;
        halfBusy = 1U;
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_10, GPIO_PIN_SET);
        Process_Adc_Block(&adcBuffer[0], ADC_BUFFER_LEN / 2U);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_10, GPIO_PIN_RESET);
        halfBusy = 0U;
    }

    if (fullReady != 0U)
    {
        fullReady = 0U;
        fullBusy = 1U;
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_11, GPIO_PIN_SET);
        Process_Adc_Block(&adcBuffer[ADC_BUFFER_LEN / 2U], ADC_BUFFER_LEN / 2U);
        HAL_GPIO_WritePin(GPIOB, GPIO_PIN_11, GPIO_PIN_RESET);
        fullBusy = 0U;
    }
}
```

Bu yapıda `missedBlockCount`, ADC overrun oluşmasa bile CPU'nun DMA veri akışına yetişemediği durumları görünür yapar.

### 5.7. Processing WCET Ölçümü

```c
void Process_Adc_Block(uint16_t *buffer, uint32_t len)
{
    uint32_t start = DWT->CYCCNT;

    uint32_t sum = 0;
    for (uint32_t i = 0; i < len; i++)
    {
        sum += buffer[i];
    }

    volatile uint32_t avg = sum / len;
    (void)avg;

    uint32_t elapsed = (uint32_t)(DWT->CYCCNT - start);
    lastProcessingCycles = elapsed;

    if (elapsed > maxProcessingCycles)
    {
        maxProcessingCycles = elapsed;
    }

    if (elapsed > PROCESSING_BUDGET_CYCLES)
    {
        processingOverrunCount++;
        consecutiveProcessingOverruns++;
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
    }
    else
    {
        consecutiveProcessingOverruns = 0;
    }
}
```

### 5.8. ADC Error Callback

```c
void HAL_ADC_ErrorCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        if ((HAL_ADC_GetError(hadc) & HAL_ADC_ERROR_OVR) != 0U)
        {
            adcOverrunCount++;
            consecutiveAdcOverruns++;
        }
    }
}
```

### 5.9. Week-6 Hata Durumu Makinesi ve Safe-State Tanımı

Hata yönetimi tek bir `if` ile yapılmamalıdır. Week-6 için küçük ama açık bir hata durumu makinesi kullanılacaktır:

```text
FAULT_STATE_OK
    |
    | Tekil ADC overrun veya tekil processing budget ihlali
    v
FAULT_STATE_TRANSIENT
    |
    | Ardışık hata sayısı eşiği aşarsa
    v
FAULT_STATE_PERSISTENT
    |
    | Ölçüm güvenilirliği kaybolduysa
    v
FAULT_STATE_SAFE_STATE
```

Hata sınıflandırması:

| Durum | Anlam | Sistem Davranışı |
| :--- | :--- | :--- |
| `FAULT_STATE_OK` | Hata yok | Normal örnekleme ve işleme devam eder |
| `FAULT_STATE_TRANSIENT` | Tekil/geçici hata | Sayaç artırılır, sistem izlenir |
| `FAULT_STATE_PERSISTENT` | Ardışık hata | Safe-state hazırlığı yapılır |
| `FAULT_STATE_SAFE_STATE` | Ölçüm güvenilir değil | Timer ve ADC DMA durdurulur |

Örnek eşikler:

```c
#define PROCESSING_OVERRUN_LIMIT    3U
#define ADC_OVERRUN_LIMIT           1U
```

Fault manager fonksiyonu ana döngüde veya processing callback sonunda çağrılabilir:

```c
void Fault_Manager_Update(void)
{
    if (safeStateEntered != 0U)
    {
        faultState = FAULT_STATE_SAFE_STATE;
    }
    else if ((consecutiveProcessingOverruns > PROCESSING_OVERRUN_LIMIT) ||
             (consecutiveAdcOverruns > ADC_OVERRUN_LIMIT) ||
             (missedBlockCount > 0U) ||
             (dwtSelfTestFailed != 0U))
    {
        faultState = FAULT_STATE_PERSISTENT;
        Enter_Safe_State();
    }
    else if ((processingOverrunCount > 0U) || (adcOverrunCount > 0U))
    {
        faultState = FAULT_STATE_TRANSIENT;
    }
    else
    {
        faultState = FAULT_STATE_OK;
    }
}
```

Ana döngüde örnek kullanım:

```c
while (1)
{
    Fault_Manager_Update();

    if (faultState == FAULT_STATE_OK)
    {
        /* Normal düşük öncelikli işler burada yapılabilir. */
    }
}
```

Bu haftada kontrol edilen gerçek bir motor veya güç çıkışı yoktur. Bu yüzden safe-state, ölçüm sistemini güvenli biçimde durdurmak ve hatayı görünür hale getirmek olarak tanımlanır:

1. Timer durdurulur, yeni TRGO üretilmez.
2. ADC DMA durdurulur, yeni örnek akışı kesilir.
3. Hata durumu `safeStateEntered` ile kalıcı olarak işaretlenir.
4. PA5 hata göstergesi yakılır.
5. Ana döngü artık normal işleme yapmaz; sadece hata durumunda bekler.

```c
void Enter_Safe_State(void)
{
    safeStateEntered = 1U;
    faultState = FAULT_STATE_SAFE_STATE;

    HAL_TIM_Base_Stop(&htim2);
    HAL_ADC_Stop_DMA(&hadc1);

    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);

    __disable_irq();
    while (1)
    {
        /* Week-10'da bu kilitli hata modu watchdog ile reset/recovery akışına bağlanacaktır. */
    }
}
```

Eğer debug sırasında kesmeleri tamamen kapatmak istemezseniz, eğitim amaçlı daha yumuşak sürüm kullanılabilir:

```c
void Enter_Safe_State_Debug(void)
{
    safeStateEntered = 1U;
    faultState = FAULT_STATE_SAFE_STATE;
    HAL_TIM_Base_Stop(&htim2);
    HAL_ADC_Stop_DMA(&hadc1);
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
}
```

> Teslim kriteri: Safe-state sonrası PB8 Timer marker darbeleri durmalı, PB10/PB11 DMA callback darbeleri artık gelmemeli ve `safeStateEntered == 1` görülmelidir.

---

## 🟣 6. AŞAMA 3: Pratik Uygulama, Debug ve Ölçüm

### 6.1. Live Expressions ile İzlenecek Değişkenler

STM32CubeIDE Live Expressions penceresine şunları ekleyin:

```text
adcHalfReadyCount
adcFullReadyCount
adcOverrunCount
missedBlockCount
processingOverrunCount
consecutiveProcessingOverruns
consecutiveAdcOverruns
dwtSelfTestCycles
dwtSelfTestFailed
faultState
safeStateEntered
halfReady
fullReady
halfBusy
fullBusy
lastProcessingCycles
maxProcessingCycles
```

Yorumlama:

* `adcHalfReadyCount` ve `adcFullReadyCount` düzenli artmalıdır.
* `adcOverrunCount` normal çalışmada 0 kalmalıdır.
* `missedBlockCount` normal çalışmada 0 kalmalıdır; artıyorsa CPU bir half-buffer'ı işlerken DMA aynı bölgeye tekrar dönmüştür.
* `faultState` normal çalışmada `FAULT_STATE_OK` değerinde kalmalıdır.
* `dwtSelfTestCycles` 0'dan büyük olmalıdır.
* `dwtSelfTestFailed` 0 kalmalıdır.
* `maxProcessingCycles / 170` değeri mikro-saniye cinsinden en kötü işlem süresidir.
* `processingOverrunCount` artıyorsa zaman bütçesi ihlal edilmektedir.

### 6.2. Logic Analyzer Bağlantı Tablosu

Logic analyzer GND hattını mutlaka Nucleo GND hattına bağlayın.

Örnekleme hızı seçimi:

| Logic Analyzer Sample Rate | Zaman Çözünürlüğü | Bu Föyde Kullanım |
| :---: | :---: | :--- |
| 1 MHz | 1µs/sample | 1kHz periyodu görmek için yeterli, `< 1µs jitter` kanıtı için yetersiz |
| 10 MHz | 100ns/sample | `< 1µs jitter` için kabul edilebilir başlangıç |
| 20 MHz | 50ns/sample | Ucuz öğrenci analyzer'ları için uygundur; 1kHz marker ve `< 1µs` jitter hedefi eğitim düzeyinde ölçülebilir |
| 24 MHz+ | 41.7ns/sample veya daha iyi | Jitter ve kısa marker pulse ölçümü için daha rahat marj sağlar |

| Analyzer Kanalı | STM32 Pin | Ölçülen Mimari Birim | Beklenen Sinyal |
| :---: | :---: | :--- | :--- |
| CH1 | PB8 | Timer/TRGO marker | Her 1ms'de sabit pulse veya PWM kenarı |
| CH2 | PB9 | ADC EOC veya ADC IRQ marker | Trigger sonrası sabit gecikmeli kısa pulse; yalnızca EOC'tan üretilirse conversion latency yorumlanır |
| CH3 | PB10 | DMA Half Transfer, `HAL_ADC_ConvHalfCpltCallback()` | İlk yarım tampon hazır olduğunda pulse |
| CH4 | PB11 | DMA Transfer Complete, `HAL_ADC_ConvCpltCallback()` | İkinci yarım tampon hazır olduğunda pulse |
| CH5 | PA5 | Status/Panic LED | Hata veya overrun durumunda değişim |

### 6.3. Ölçüm 1: Yazılım Tetikleme Jitter'ı

1. Yazılım tetikleme firmware'ini karta yükleyin.
2. PB8 kanalında ardışık ADC start marker kenarlarını ölçün.
3. Sisteme yapay yük ekleyin:

```c
for (volatile uint32_t i = 0; i < 2000; i++)
{
    __NOP();
}
```

4. PB8 periyodundaki değişimi kaydedin.
5. Jitter hesabı:

$$
\text{Jitter}_{\text{mutlak}} = |T_{\text{ölçülen}} - 1000\mu s|
$$

6. En küçük, en büyük ve ortalama periyot değerlerini rapora yazın.

### 6.4. Ölçüm 2: TRGO Kararlılığı

1. Donanımsal TRGO firmware'ini karta yükleyin.
2. PB8 Timer marker periyodunu ölçün.
3. PB9 gerçek ADC EOC marker olarak üretilmişse PB8 ile PB9 arasındaki gecikmeyi ölçün. PB9 DMA callback veya blok marker'ı ise bunu ADC conversion latency olarak yorumlamayın.
4. Sisteme yapay CPU yükü ekleyin. Ana döngüde veya düşük öncelikli bir görevde yapılabilir.
5. PB8 periyodu ve PB8 -> PB9 gecikmesi değişiyor mu gözlemleyin.

Beklenen sonuç:

* PB8 periyodu sabit kalır.
* PB9 EOC marker ise PB8 -> PB9 gecikmesi sabit kalır.
* CPU yükü artsa bile ADC örnekleme zamanı kaymaz.

### 6.5. Ölçüm 3: Processing WCET

1. `maxProcessingCycles` değerini okuyun.
2. Mikro-saniyeye çevirin:

$$
T_{\mu s} = \frac{\text{cycle}}{170}
$$

3. Ölçülen değeri bütçe tablosuna yazın.
4. Half-buffer dolma süresiyle karşılaştırın:

```text
Half fill time = (ADC_BUFFER_LEN / 2) / sample_rate
```

128 örnek buffer ve 1kHz için:

```text
64 / 1000 = 64ms
```

Processing WCET bu **64ms block-level deadline** değerinden küçük olmalıdır. Föydeki `< 800µs` hedefi ise güvenli marj göstermek için seçilmiş ileri hedeftir; 1kHz sample period ile blok işleme deadline'ı aynı şey değildir.

### 6.6. CPU Load Yaklaşımı

Bu deneyde CPU load iki şekilde hesaplanabilir:

1. **Marker Pulse Duty Cycle:** PB10/PB11 pulse genişlikleri, half/full callback ve processing süresini gösterir.
2. **Matematiksel Ortalama:** Bir saniyede işlenen blok sayısı ile blok başına WCET çarpılır.

Örnek:

```text
sample_rate = 1000 Hz
buffer_len = 128
half block = 64 sample
HT callback frequency = 1000 / 128 = 7.8125 event/s
TC callback frequency = 1000 / 128 = 7.8125 event/s
total processing event frequency = 1000 / 64 = 15.625 event/s
processing_wcet_per_half_block = 300us
CPU active time per second = 15.625 * 300us = 4687.5us/s = 4.6875ms/s
CPU load approx = (4.6875ms / 1000ms) * 100 = 0.46875% ≈ 0.47%
```

Buradaki `15.625 event/s`, HT ve TC callback'lerinin **toplam** frekansıdır. Ayrı ayrı bakıldığında HT saniyede 7.8125 kez, TC saniyede 7.8125 kez çalışır.

> Kritik not: Ortalama CPU yükü düşük olsa bile tek bir processing bloğu half-fill süresini aşarsa veri akışı bozulur. Gerçek zamanlı güvenlikte ortalama değil, en kötü durum belirleyicidir.

---

## Week6-B 🧪 7. Fault Injection Lab: Yazılım Jitter'ı ve Bütçe İhlali

### 7.1. Fault Injection 1: Yüksek Öncelikli EXTI Interrupt ile Yazılım Tetiklemeyi Bozma

**Senaryo:** Yazılım tetikleme sürümünde TIM2 callback içinde ADC başlatılırken, mavi kullanıcı butonu olan **PC13 / EXTI13** üzerinden daha yüksek öncelikli bir interrupt çalıştırılır. Bu interrupt içine kısa ama değişken süreli bir yük eklenir.

CubeMX kontrol listesi:

* PC13 pini `GPIO_EXTI13` olarak ayarlı.
* `EXTI line[15:10] interrupts` NVIC'te enabled.
* EXTI preemption priority değeri TIM2'den daha yüksek. Örnek: EXTI = 0, TIM2 = 2.
* `stm32g4xx_it.c` içinde `EXTI15_10_IRQHandler()` oluşmuş ve HAL handler çağırıyor.

```c
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == GPIO_PIN_13) /* PC13: NUCLEO-G491RE User Button / B1 */
    {
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
        for (volatile uint32_t i = 0; i < 4000; i++)
        {
            __NOP();
        }
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
    }
}
```

**Gözlem:**

* PB8 ADC start marker periyodunda sapma oluşur.
* ADC start anı Timer periyodundan kopar.
* Jitter, yükün süresi ve interrupt önceliğine bağlı olarak artar.
* PA5 darbesi, fault injection interrupt'ının gerçekten çalıştığını gösterir.

**Beklenen Öğrenme:**

Yazılım tetikleme, Timer periyodu doğru olsa bile ADC örnekleme anını deterministik yapmaz.

### 7.2. Fault Injection 2: TRGO Sürümünde CPU'yu Meşgul Etme

**Senaryo:** TRGO sürümünde ana döngüye yoğun ama kesmeleri kapatmayan bir işlem yükü ekleyin.

```c
while (1)
{
    for (volatile uint32_t i = 0; i < 50000; i++)
    {
        __NOP();
    }
}
```

**Gözlem:**

* PB8 Timer marker sabit kalır.
* ADC dönüşümleri devam eder.
* DMA callback'leri gecikebilir, fakat örnekleme anı Timer'a kilitli kalır.

**Beklenen Öğrenme:**

TRGO örnekleme zamanını korur; ancak veri işleme bütçesi yine de aşılırsa sistem veri işleyemez. Donanımsal tetikleme bütün gerçek zamanlı problemleri çözmez, yalnızca örnekleme anını deterministik yapar.

### 7.3. Fault Injection 3: Processing Budget İhlali

**Senaryo:** `Process_Adc_Block()` içine kontrollü gecikme ekleyin.

```c
uint32_t delayStart = DWT->CYCCNT;
while (((uint32_t)(DWT->CYCCNT - delayStart)) < (900U * 170U))
{
    __NOP();
}
```

**Gözlem:**

* `lastProcessingCycles` ve `maxProcessingCycles` artar.
* `processingOverrunCount` artmaya başlar.
* PB10/PB11 pulse genişliği büyür.

**Savunma Mekanizması:**

Processing budget ihlali belirli sayıyı aşarsa sistem safe-state'e geçmelidir:

```c
if (processingOverrunCount > 10U)
{
    faultState = FAULT_STATE_PERSISTENT;
    Enter_Safe_State();
}
```

---

## 📊 8. Ölçüm Tabloları

### 8.1. Yazılım vs. TRGO Karşılaştırması

| Test | Min Periyot | Max Periyot | Peak Jitter | Not |
| :--- | ---: | ---: | ---: | :--- |
| Yazılım tetikleme, boş sistem | | | | |
| Yazılım tetikleme, interrupt yükü | | | | |
| TRGO tetikleme, boş sistem | | | | |
| TRGO tetikleme, CPU yükü | | | | |

### 8.2. Timing Budget Tablosu

| Bileşen | Ölçülen Cycle | Ölçülen Süre (µs) | Limit | Durum |
| :--- | ---: | ---: | ---: | :---: |
| ADC conversion latency | | | < 5µs | |
| DMA HT callback | | | < 20µs | |
| DMA TC callback | | | < 20µs | |
| Processing WCET | | | < 64ms half-fill deadline, ileri hedef < 800µs | |
| Block-level total worst-case | | | < 64ms | |

### 8.3. Hata Sayaçları

| Sayaç | Normal Çalışma | Fault Injection | Beklenen Yorum |
| :--- | ---: | ---: | :--- |
| `adcOverrunCount` | 0 | Artabilir | Veri akışı yetişmiyor |
| `missedBlockCount` | 0 | Artabilir | CPU işleme bitmeden DMA aynı half-buffer'a döndü |
| `processingOverrunCount` | 0 | Artmalı | WCET bütçesi ihlal edildi |
| `faultState` | `FAULT_STATE_OK` | `TRANSIENT/PERSISTENT/SAFE_STATE` | Hata sınıflandırması yapıldı |
| `maxProcessingCycles` | Sabitlenir | Artar | En kötü süre büyüdü |
| `safeStateEntered` | 0 | 1 olabilir | Sistem ölçümü güvenli şekilde durdurdu |

---

## 📖 9. Terimler Sözlüğü

* **TRGO (Trigger Output):** Timer'ın update/compare gibi olaylarını başka çevre birimlerine iç donanım hattı üzerinden ileten tetik sinyalidir.
* **External Trigger:** ADC'nin dönüşüme yazılım komutu yerine harici veya dahili donanım olayıyla başlamasıdır.
* **Jitter:** Periyodik bir olayın ideal zamanından sapmasıdır.
* **EOC (End of Conversion):** ADC dönüşümünün tamamlandığını belirten olay veya bayraktır.
* **DMA Circular Mode:** DMA'nın tampon sonuna gelince başa dönerek sürekli veri taşımasıdır.
* **WCET:** Bir kod bloğunun en kötü durumda alabileceği maksimum çalışma süresidir.
* **Slack Time:** Zaman bütçesinde kalan güvenlik payıdır.
* **Overrun:** Yeni veri geldiği halde eski veri zamanında işlenemediğinde oluşan veri kaybı veya veri geçersizliği durumudur.

---

## ✅ 10. Kalite Kontrol ve Teslimat

Teslim öncesi aşağıdaki maddeler kontrol edilmelidir:

* [ ] Yazılım tetikleme ve TRGO tetikleme ayrı ayrı test edildi.
* [ ] ADC continuous conversion mode kapalı, external trigger TIM2_TRGO olarak ayarlı.
* [ ] DMA circular mode aktif.
* [ ] Logic analyzer ekran görüntülerinde PB8, PB9, PB10 ve PB11 sinyalleri görünüyor.
* [ ] Yazılım tetikleme jitter'ı ile TRGO kararlılığı karşılaştırıldı.
* [ ] `maxProcessingCycles` DWT ile ölçüldü ve mikro-saniyeye çevrildi.
* [ ] `dwtSelfTestCycles > 0` ve `dwtSelfTestFailed == 0` olarak doğrulandı.
* [ ] Timing budget tablosu dolduruldu.
* [ ] `adcOverrunCount` normal çalışmada 0 kaldı.
* [ ] `missedBlockCount` normal çalışmada 0 kaldı.
* [ ] Processing WCET'in sample period ile değil half-buffer dolma süresiyle karşılaştırıldığı açıklandı.
* [ ] Fault injection sonucunda beklenen sayaçların arttığı gösterildi.
* [ ] Hata durumu makinesinin `OK -> TRANSIENT -> PERSISTENT -> SAFE_STATE` akışı gözlemlendi veya gerekçelendirildi.
* [ ] Safe-state tetiklenirse PB8/PB10/PB11 darbelerinin durduğu ve `safeStateEntered == 1` olduğu doğrulandı.
* [ ] Git commit mesajı standartlara uygun şekilde atıldı:

```text
Week 6: Validate deterministic ADC sampling with Timer TRGO and timing budget analysis
```

---

## 🧭 11. Laboratuvar Rapor Ödevi

1. Yazılım tetikleme ve TRGO tetikleme için logic analyzer ekran görüntülerini rapora ekleyiniz.
2. Her iki yöntemde PB8 periyot ölçümlerinden minimum, maksimum ve peak jitter değerlerini hesaplayınız.
3. PB9 gerçek EOC marker olarak üretildiyse PB8 -> PB9 gecikmesini ölçerek ADC conversion latency değerini yorumlayınız. PB9 blok marker ise bunu conversion latency olarak kullanmayınız.
4. `maxProcessingCycles` değerini mikro-saniyeye çevirip timing budget tablosuna ekleyiniz; değeri 64ms half-buffer deadline ve `< 800µs` ileri hedef ile ayrı ayrı karşılaştırınız.
5. Yapay CPU yükü eklendiğinde neden TRGO örnekleme anının bozulmadığını, fakat processing budget'ın yine de bozulabileceğini açıklayınız.
6. Motor kontrol veya güç elektroniği gibi bir uygulamada 1µs jitter'ın hangi fiziksel probleme dönüşebileceğini kısa bir örnekle tartışınız.

---

## 🛠️ 12. Geliştirme Önerileri

Week-6 föyünü daha da güçlendirmek için aşağıdaki genişletmeler yapılabilir:

1. **Timer Output Marker'ı Gerçek Donanımsal Yapın**
   PB8 marker'ını GPIO toggle yerine Timer output compare/PWM olarak üretin. Böylece marker da CPU jitter'ından bağımsız olur.

2. **Callback İçinde İşlemeyi İleri Seviyede Kaldırın**
   İlk deneyde ölçüm kolaylığı için processing callback içinde gösterilebilir. Daha profesyonel sürümde callback sadece flag set etmeli, işleme ana scheduler görevinde yapılmalıdır.

3. **DWT Ölçümlerini UART Telemetriye Bağlayın**
   `maxProcessingCycles`, `adcOverrunCount` ve jitter özetlerini bloklamayan UART DMA TX ile periyodik gönderin.

4. **Sample Rate Sweep Ekleyin**
   1kHz, 5kHz, 10kHz örnekleme hızlarında aynı timing budget tablosunu doldurun. Böylece öğrenciler sistemin hangi noktada marj kaybettiğini görür.

5. **Analog Sinyal Doğrulaması Ekleyin**
   Sabit frekanslı sinüs sinyali uygulanıp örnekleme jitter'ının FFT sonucunda nasıl faz/spektrum etkisi oluşturduğu Week-9'a köprü olarak gösterilebilir.

6. **NVIC Priority Deneyi Ekleyin**
   Yazılım tetikleme aşamasında TIM2 ve başka bir interrupt'ın önceliklerini değiştirerek jitter'ın nasıl değiştiğini ölçün.

---

## 📚 13. Resmi Dokümantasyon Referansları

Bu deneydeki mimari kararlar aşağıdaki resmi kaynaklarla ilişkilidir:

1. **STM32G4 Reference Manual (RM0440):**
   Timer master mode, TRGO selection, ADC external trigger, DMA circular mode ve ADC overrun davranışları.
2. **STM32G4 HAL Driver Documentation (UM2570):**
   `HAL_ADC_Start_DMA`, ADC callback yapısı, Timer HAL fonksiyonları ve DMA hata yönetimi.
3. **ARM Cortex-M4 Programming Manual (PM0214):**
   DWT cycle counter, NVIC interrupt latency, exception handling ve `__WFI` davranışı.
4. **STM32 NUCLEO-G491RE Board User Manual:**
   Pin mapping, Arduino/Morpho connector bağlantıları ve ST-LINK/VCP detayları.

---

## ❓ 14. Kendini Sına

1. TRGO kullanırken `HAL_ADC_Start_DMA()` neden her örneği tek tek başlatmaz?
2. Timer interrupt içinde `HAL_ADC_Start()` çağırmak neden Timer periyodu doğru olsa bile jitter oluşturur?
3. TRGO iç sinyal olduğu halde logic analyzer ile neyi ölçebiliriz, neyi ölçemeyiz?
4. ADC conversion latency ile processing WCET arasındaki fark nedir?
5. Ortalama CPU yükü düşükken sistem neden yine de gerçek zamanlı deadline kaçırabilir?
6. Continuous conversion mode TRGO deneyinde neden kapalı olmalıdır?

---

## 🏭 15. Endüstriyel Uygulama

**FOC Motor Kontrolü:** Üç fazlı motor sürücülerde akım örneklemesi PWM periyodunun belirli bir noktasında yapılmalıdır. Yazılım gecikmesiyle alınan akım örneği yanlış faz açısına denk gelirse kontrol algoritması hatalı tork üretir. Bu yüzden profesyonel motor kontrol sistemlerinde ADC tetikleme çoğunlukla Timer TRGO, Timer compare event veya gelişmiş timer break/trigger mekanizmalarıyla yapılır.

**Güç Elektroniği ve BMS:** Anahtarlama gürültüsünün yoğun olduğu sistemlerde ADC'nin ne zaman örneklediği, ne ölçtüğü kadar önemlidir. Donanımsal tetikleme, ölçümü gürültünün en az olduğu pencereye kilitlemek için kullanılır.


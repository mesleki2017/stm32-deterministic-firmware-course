---

# 🟡 Week 4 — STM32 ADC + DMA Sürekli Veri Toplama ve Fault Yönetimi Lab

## 🎯 1. Amaç

Bu deneyde, analog dünyadan gelen bir gerilimin STM32 üzerinde ADC (Analog-to-Digital Converter) ile sayısal değere çevrilmesi, bu değerin DMA (Direct Memory Access - Doğrudan Bellek Erişimi) ile CPU'yu meşgul etmeden RAM buffer'ına taşınması ve bu veri akışının debugger ile fiziksel olarak doğrulanması incelenecektir.

Bu haftanın ana fikri şudur:

> **CPU veri taşıyıcı değildir. CPU karar verici ve denetleyicidir.**

Öğrenci bu deney sonunda sadece `HAL_ADC_Start_DMA()` fonksiyonunu kullanmış olmayacaktır. ADC sonucunun önce hangi register'a düştüğünü, DMA'nın bu veriyi RAM'de hangi adrese yazdığını, callback fonksiyonlarının ne zaman çağrıldığını, circular buffer'da veri kaybı riskinin nasıl oluştuğunu ve sensör hatasının güvenli duruma nasıl taşınacağını gözlemleyerek açıklayacaktır.

### 🧭 1.0. Hızlı Yol Haritası

Bu belge uzun görünür; uygulamada izlenecek ana rota şudur:

1. CubeMX'te ADC, TIM2, DMA, NVIC ve debug pinlerini hazırla.
2. 1. yüklemede ADC trigger ayarını `Software Start` bırak, blocking ADC ile `one_second_loop_count` ölç.
3. 2. yüklemede yine `Software Start` kullan, interrupt ADC callback'ini ve call stack'i kanıtla.
4. 3. yüklemeden önce CubeMX'e dön, ADC trigger ayarını `TIM2 Update Event` yap, DMA + TIM2 akışını yükle.
5. `adc_buffer[]`, `CNDTR`, `adc_half_count` ve `adc_frame_count` değerlerini debugger'da izle.
6. 4. yüklemede fault senaryosu uygula, `fault_persistent` ve `FAULT_PIN` davranışını kanıtla.
7. Son olarak rapor için ekran görüntülerini ve kısa cevapları topla.

Bu akışta önce yazılım başlatmalı ADC'nin sınırları görülür, sonra örnekleme zamanı TIM2 donanımına taşınır.

### 💡 1.1. Motivasyon: Ben Bunları Neden Öğreniyorum?

Gömülü sistemlerde ölçüm zinciri çoğu zaman sistemin gözüdür. Akım, gerilim, sıcaklık, basınç, batarya hücre voltajı veya potansiyometre konumu doğru okunmazsa, yazılım doğru karar veremez.

1. **Neden ADC Öğreniyorum?**
   Gerçek dünya analogdur. Mikrodenetleyici ise sayısal değerlerle çalışır. Bir batarya hücresinin 3.72 V olup olmadığını, bir motorun fazla akım çekip çekmediğini veya bir sensör kablosunun kopup kopmadığını ADC olmadan anlayamazsınız.

2. **Neden DMA Kullanıyorum?**
   ADC sonucu her geldiğinde CPU'nun register okuyup RAM'e yazması küçük sistemlerde çalışır gibi görünür. Fakat örnekleme hızı arttıkça CPU veri taşımaktan uygulama mantığına zaman ayıramaz. DMA, ADC veri register'ındaki değeri CPU'ya sormadan RAM buffer'ına yazar. Böylece CPU ölçümü taşımak yerine ölçümü yorumlar.

3. **Neden Debugger ve Logic Analyzer Kullanıyorum?**
   "Kod çalıştı" demek yeterli değildir. `adc_buffer[]` gerçekten RAM'de değişiyor mu? DMA transfer sayacı azalıyor mu? Half-transfer callback geliyor mu? Heartbeat LED'i ADC akışı sırasında hâlâ düzenli mi? Bu deneyde her iddia debugger, memory view veya logic analyzer ile kanıtlanacaktır.

4. **Neden Fault Yönetimi Ekliyorum?**
   Sensör kopması, kısa devre, yanlış sampling time veya buffer overwrite sessiz veri kaybı üretebilir. Sessiz veri kaybı görünür bir çöküşten daha tehlikelidir. Güvenli sistem tasarımında geçersiz ölçüm fark edilmeli, latched edilmeli ve çıkışlar güvenli duruma alınmalıdır.

### 🔬 1.2. Deneyin Bilimsel Hipotezi

ADC örnekleme işlemi CPU tarafından polling ile yürütüldüğünde ana döngü bloke olur ve sistemin başka iş yapma kapasitesi düşer. ADC sonucu interrupt ile alındığında blokaj azalır fakat yüksek örnekleme hızlarında interrupt yükü artar. ADC + DMA + timer trigger mimarisinde veri taşıma yükü donanıma aktarılır ve CPU aynı zaman diliminde daha kararlı şekilde heartbeat, safety check ve uygulama mantığı çalıştırabilir.

### 🎓 1.3. Beklenen Öğrenme Çıktıları

Bu deney sonunda öğrencinin aşağıdaki mühendislik çıkarımlarını yapabilmesi beklenmektedir:

* **ADC Veri Yolu:** Analog girişten `ADC->DR` register'ına, oradan DMA ile `adc_buffer[]` RAM alanına giden veri yolunu açıklayabilmek.
* **ADC Saat Ağacı:** SYSCLK, bus clock, ADC kernel clock seçimi, ADC prescaler ve ADC conversion time arasındaki ilişkiyi açıklayabilmek.
* **Timer Trigger Zinciri:** TIM2 counter, ARR match, update event, TRGO ve ADC external trigger mux zincirini donanım seviyesinde açıklayabilmek.
* **CPU Blokajı:** Polling ADC kullanımının CPU'yu bekleme döngüsüne soktuğunu ve ana döngü performansını düşürdüğünü ölçebilmek.
* **Interrupt Gerçekliği:** Interrupt ADC'nin blokajı azalttığını fakat yüksek örnekleme hızlarında ISR yükü ve interrupt flooding riski doğurduğunu kavramak.
* **DMA Mimarisi:** DMA circular mode ve half/full transfer callback mantığını kullanarak kesintisiz veri toplama akışı kurabilmek.
* **Buffer Güvenliği:** ADC overrun ile DMA buffer overwrite kavramlarının farklı hata sınıfları olduğunu ayırt edebilmek.
* **Fault Yaklaşımı:** Geçersiz ADC değerini birkaç örnek üst üste doğruladıktan sonra latched fault haline getirip sistemi safe-state davranışına taşıyabilmek.

### 🎯 1.4. Başarı Kriterleri (Acceptance Criteria)

Deneyin başarıyla tamamlanmış sayılması için aşağıdaki kriterler gözlemlenmeli ve raporda kanıtlanmalıdır:

1. **Polling Blokajı:** Blocking ADC aşamasında `loop_counter` değerinin 1 saniyede DMA aşamasına göre belirgin biçimde daha az arttığı gözlemlenmelidir.
2. **Interrupt Callback Kanıtı:** Interrupt ADC aşamasında `HAL_ADC_ConvCpltCallback()` içine breakpoint koyulduğunda call stack üzerinden akışın ADC interrupt tarafından geldiği doğrulanmalıdır.
3. **DMA RAM Kanıtı:** DMA aşamasında `adc_buffer[]` Memory View'de CPU elle kopyalama yapmadan değişmelidir.
4. **Half/Full Transfer Kanıtı:** `adc_half_count` ve `adc_frame_count` sayaçlarının düzenli arttığı Live Expressions ekranında görülmelidir.
5. **Timer Trigger Kanıtı:** ADC dönüşümlerinin yazılımla sürekli başlatılmadığı; TIM2 `CNT == ARR` sonrası oluşan update event'in TRGO üzerinden ADC external trigger mux'a ulaştığı doğrulanmalıdır.
6. **Fault Safe-State:** Sensör kopması veya geçersiz değer senaryosunda `fault_persistent = 1` olmalı, `FAULT_PIN` aktif olmalı ve uygulama güvenli davranışa geçmelidir.

### 🔄 1.5. Deney Akışı ve Kod Yükleme Adımları

Bu laboratuvar çalışmasında kod dört farklı aşamada build edilip karta yüklenecektir:

1. **1. Yükleme - Blocking ADC:** CPU'nun ADC dönüşümü bitene kadar beklediği kötü örnek gözlemlenir.
2. **2. Yükleme - Interrupt ADC:** ADC sonucu callback ile alınır; CPU ana döngüde daha serbest kalır.
3. **3. Yükleme - DMA + TIM2 Trigger:** ADC dönüşümleri timer ile tetiklenir, DMA sonuçları circular buffer'a taşır.
4. **4. Yükleme - Fault Injection ve Safe-State:** Geçersiz ADC değeri veya sensör kopması latched fault üretir.

> **Uygulama Notu:** 1. ve 2. yüklemede ADC conversion yazılım tarafından başlatılır. Bu aşamalarda ADC trigger ayarı `Software Start` kalır. 3. yüklemeden önce CubeMX'e dönüp ADC trigger ayarını `TIM2 Update Event` olarak değiştirin ve kodu yeniden generate edin. 3. ve 4. yüklemede ADC conversion TIM2 update event ile tetiklenir.

### 🛠️ 1.6. Gerekli Donanım ve Yazılım Listesi

#### Donanım Bileşenleri

1. **STM32 Geliştirme Kartı:** NUCLEO-G491RE veya aynı ADC/DMA/TIM yapısına sahip uyumlu STM32 kartı.
2. **Potansiyometre veya Analog Sensör:** ADC girişine değişken analog gerilim vermek için.
3. **Mantıksal Analizör veya Osiloskop:** Timer, callback, heartbeat ve fault pinlerini gözlemlemek için.
4. **Jumper Kablolar:** Potansiyometre, GND, 3V3 ve debug pin bağlantıları için.
5. **USB Kablosu:** Programlama, debug ve güç için.

#### Yazılım Araçları

1. **STM32CubeIDE:** Kod geliştirme, build, debug, register view, memory view ve live expressions için.
2. **STM32CubeMX:** Clock, pin, ADC, TIM2, DMA ve NVIC konfigürasyonu için.
3. **PulseView veya Osiloskop Yazılımı:** Lojik analizör ölçümleri için.
4. **UART Terminal Programı:** Opsiyonel log çıktısı için.

---

## 💻 2. Teorik Arka Plan: ADC, DMA ve CPU'nun Rolü

ADC, analog gerilimi sayısal değere çeviren çevre birimidir. STM32G4 üzerinde 12-bit ADC kullanıldığında sayısal sonuç şu aralıktadır:

```text
2^12 = 4096 farklı seviye
0 ... 4095
```

Bu nedenle ADC sonucu için `uint16_t` kullanılır. `uint8_t` kullanılırsa 12-bit sonuç kırpılır ve ölçüm bozulur.

### 2.1. ADC Sonucu Nerede Oluşur?

Bir ADC conversion bittiğinde sonuç önce ADC'nin veri register'ına yazılır:

```text
Analog Input -> ADC Sample/Hold -> ADC Conversion -> ADC->DR
```

`ADC->DR` kalıcı veri saklama alanı değildir. Yeni conversion geldiğinde bu register güncellenir. Eğer veri zamanında okunmazsa ADC overrun oluşabilir.

### 2.2. DMA Ne Yapar?

DMA, CPU'dan bağımsız çalışan bir veri taşıma motorudur. ADC conversion tamamlandığında ADC bir DMA request üretir. DMA bu request üzerine `ADC->DR` register'ını okuyup RAM'deki buffer'a yazar.

```text
ADC->DR
   |
   v
DMA Engine
   |
   v
adc_buffer[] in RAM
```

Burada CPU'nun görevi veriyi taşımak değildir. CPU verinin anlamlı olup olmadığını kontrol eder, filtre uygular, fault yönetir veya uygulama kararını verir.

### 2.3. ADC Overrun ile DMA Buffer Overwrite Farkı

Bu iki kavram aynı değildir:

* **ADC Overrun:** ADC yeni sonucu üretir fakat önceki sonuç `ADC->DR` üzerinden zamanında alınamamıştır. Hata ADC register tarafındadır.
* **DMA Buffer Overwrite:** DMA circular buffer'ın başına döner ve CPU henüz işlememiş eski örneklerin üzerine yeni örnekleri yazar. Hata RAM buffer işleme temposu tarafındadır.

Deneyde `HAL_ADC_ErrorCallback()` ADC tarafı hataları görünür yapar. `missed_frame_count` ise ana döngünün DMA frame olaylarını kaçırma riskini görünür yapar.

---

## 🏭 3. Gerçek Hayat Önemi

ADC + DMA yapısı aşağıdaki sistemlerde doğrudan kullanılır:

* **Batarya Yönetim Sistemleri:** Hücre gerilimleri sürekli izlenir. Tek bir hücre yanlış okunursa aşırı şarj veya aşırı deşarj fark edilmeyebilir.
* **Motor Kontrol:** Faz akımı ve DC bus gerilimi düzenli örneklenir. Ölçüm gecikirse kontrol algoritması yanlış PWM kararı verebilir.
* **Endüstriyel Otomasyon:** Basınç, sıcaklık ve seviye sensörleri sürekli takip edilir. Sensör kopması sessiz kalırsa makine tehlikeli durumda çalışmaya devam edebilir.
* **Medikal Cihazlar:** Analog ölçüm zincirinde sessiz veri kaybı hasta güvenliği açısından kritik sonuçlar doğurabilir.

Endüstriyel gerçek şudur:

> **Ölçüm akışı bloklanırsa kontrol akışı da bozulur. Ölçüm hatası görünür yapılmazsa sistem yanlış veriye güvenmeye devam eder.**

---

## 🧭 4. Sistem Mimarisi ve Veri Akışı

Bu deneyde sistemin ana mimarisi aşağıdaki gibidir:

```text
Potansiyometre / Analog Sensör
        |
        v
ADC Analog Input Pin
        |
        v
TIM2 Counter
        |
        v
CNT == ARR
        |
        v
Update Event (UEV)
        |
        v
TIM2 TRGO (Trigger Output)
        |
        v
ADC External Trigger Mux
        |
        v
ADC Trigger Logic
        |
        v
ADC Conversion
        |
        v
ADC->DR
        |
        v
DMA Request
        |
        v
DMA Circular Transfer
        |
        v
adc_buffer[] in RAM
        |
        v
Main Loop: process + safety check
        |
        v
LED Heartbeat / FAULT_PIN / UART Log
```

Bu zincirde TIM2, sadece süre sayan pasif bir sayaç değildir. TIM2 bu deneyde **master timer** gibi davranır ve kendi update olayını TRGO hattı üzerinden ADC'ye donanımsal tetik olarak verir. ADC tarafında seçilen external trigger mux, bu TRGO kaynağını dinlediği için conversion yazılım komutu beklemeden başlar.

### 4.1. CPU'nun Rolü

CPU şu işleri yapar:

* Sistemi başlatır.
* Callback içinde sadece sayaç veya flag günceller.
* Ana döngüde buffer'ın dolmuş kısmını yorumlar.
* Geçersiz ölçümü sayar.
* Fault latched olduğunda çıkışları güvenli duruma alır.

CPU şu işi yapmaz:

* Her ADC sonucunu tek tek register'dan RAM'e kopyalamaz.

### 4.2. DMA'nın Rolü

DMA şu işi yapar:

* ADC conversion bittiğinde `ADC->DR` değerini okur.
* `adc_buffer[]` içine sırayla yazar.
* Buffer sonuna gelince circular mode sayesinde başa döner.
* Half-transfer ve transfer-complete olaylarıyla CPU'ya buffer durumunu bildirir.

---

## ⏱️ 5. Zamanlama Analizi

Bu deneyde zamanlama iki seviyede düşünülmelidir:

1. **ADC clock ve conversion süresi:** ADC'nin hangi saatle çalıştığı ve bir örneği bitirmesi için gereken zamandır.
2. **TIM2 trigger periyodu:** ADC conversion'ın ne sıklıkla başlatılacağını belirler.

Bu iki kavram aynı değildir.

### 5.1. ADC Conversion Time

ADC conversion time hesabında kullanılan `ADC clock`, CPU'nun çalıştığı SYSCLK ile otomatik olarak aynı değildir. STM32G4 gibi mikrodenetleyicilerde ADC'nin kendi **kernel clock** seçimi ve prescaler ayarı bulunur. Bu yüzden "CPU 170 MHz çalışıyor, ADC de 170 MHz çalışıyor" varsayımı yanlıştır.

ADC saat yolu genel olarak şu mantıkla düşünülür:

```text
Clock Source (HSE / HSI / PLL)
        |
        v
SYSCLK / PLL Clock Tree
        |
        v
Bus Clock Domain
        |
        v
ADC Kernel Clock Selection
        |
        v
ADC Prescaler
        |
        v
ADC Clock
        |
        v
ADC Sampling + Conversion
```

Bu zinciri bilmek öğrencinin şu soruları doğru cevaplamasını sağlar:

* "ADC clock kaç MHz?"
* "Conversion time hesabındaki bölme işleminde hangi frekansı kullanıyorum?"
* "TIM2 trigger periyodu ADC conversion süresinden kısa mı?"
* "Overrun sebebi timer'ın çok hızlı olması mı, ADC clock'un düşük olması mı, sampling time'ın uzun olması mı?"

Bu bilgi özellikle önemlidir çünkü ADC örnekleme sistemi iki ayrı zaman kaynağının birlikte doğru ayarlanmasına bağlıdır:

```text
TIM2 -> conversion'ı ne zaman başlatır?
ADC Clock -> conversion'ın ne kadar sürede biteceğini belirler.
```

12-bit ADC için conversion kısmı tipik olarak 12.5 ADC cycle olarak düşünülür. Toplam süre sampling time ile birlikte hesaplanır:

```text
Toplam ADC cycle = Sampling Time + 12.5
ADC conversion time = Toplam ADC cycle / ADC clock
```

Örnek:

```text
ADC clock       = 40 MHz
Sampling time   = 47.5 cycle
Resolution part = 12.5 cycle
Toplam          = 60 cycle

ADC conversion time = 60 / 40 MHz = 1.5 us
```

Kural:

```text
TIM2 Trigger Period >= ADC Conversion Time
```

Eğer TIM2 çok hızlı trigger üretirse ADC önceki conversion'ı bitirmeden yeni trigger gelebilir. Bu durumda ADC overrun, eksik örnek veya beklenmeyen callback davranışı görülebilir.

> **Öğrenci İçin Motivasyon:** ADC saat ağacını bilmek, sadece formül doldurmak için değildir. Gerçek bir sistemde ölçüm kaçırıldığında "DMA mı bozuk?", "ADC mi yavaş?", "timer mı çok hızlı?" sorularını ayırabilmek için gerekir. ADC clock yolu bilinmezse overrun hatası yanlış yerde aranır.

### 5.2. TIM2 TRGO Trigger Zinciri

STM32 dünyasında timer'lar sadece gecikme üretmek için kullanılmaz. Bir timer, başka çevre birimlerini donanımsal olarak tetikleyen **master timer** rolünü de üstlenebilir. Bu deneyde TIM2, ADC için zaman referansı üretir.

Donanım zinciri şu şekilde çalışır:

```text
TIM2 Counter (CNT)
        |
        v
CNT değeri ARR değerine ulaşır
        |
        v
Update Event (UEV) oluşur
        |
        v
TIM2 Master Mode, UEV olayını TRGO olarak dışarı verir
        |
        v
ADC External Trigger Mux, TIM2_TRGO kaynağını seçmişse bu olayı yakalar
        |
        v
ADC External Trigger Logic conversion başlatır
        |
        v
ADC conversion biter ve sonuç ADC->DR register'ına yazılır
```

Burada kritik ayrım şudur:

* **UEV (Update Event):** TIM2 içinde oluşan update olayıdır.
* **TRGO (Trigger Output):** TIM2'nin bu olayı başka peripheral'lara tetik olarak sunan çıkış yoludur.
* **ADC External Trigger Mux:** ADC'nin hangi donanımsal tetik kaynağını dinleyeceğini seçen yapıdır.

CubeMX'te `External Trigger Conversion Source = TIM2 Update Event` seçildiğinde, pratikte ADC trigger mux tarafında TIM2'nin TRGO/update kaynağı seçilmiş olur. TIM2 tarafında da master output trigger kaynağı update event olacak şekilde ayarlanmalıdır. Aksi halde timer çalışıyor olsa bile ADC conversion başlamayabilir.

#### 5.2.1. Öğrenci Bu Zinciri Neden Bilmelidir?

Öğrenci TIM2 TRGO trigger zincirini bilmelidir çünkü ADC + DMA deneyinin profesyonel tarafı burada başlar. Bu bilgi fazladan teori değildir; örneklemenin zamanını yazılım döngüsünden çıkarıp donanıma bağlayan temel ilkedir.

Eğer öğrenci sadece "TIM2 ADC'yi tetikliyor" derse ezberde kalır. Fakat şu zinciri anlarsa:

```text
TIM2 CNT
    |
    v
CNT == ARR
    |
    v
Update Event
    |
    v
TRGO
    |
    v
ADC External Trigger Mux
    |
    v
ADC Start Conversion
```

şunu kavrar: ADC örneği `while(1)` döngüsünün hızına, CPU yüküne, interrupt gecikmesine veya yazılımın o an ne yaptığına bağlı değildir. Timer donanımı periyodik olarak tetik üretir; ADC bu tetikle conversion başlatır; DMA sonucu RAM'e taşır. Bu, gerçek zamanlı veri toplamanın temelidir.

Bu zinciri bilmek özellikle şu nedenlerle önemlidir:

* **Doğru örnekleme frekansı:** 1 kHz örnekleme isteniyorsa bu değer `HAL_Delay`, loop hızı veya rastgele yazılım çağrısıyla değil TIM2 periyodu ile garanti edilir.
* **Düşük jitter:** Yazılım tetiklemesinde ADC başlama zamanı CPU yoğunluğuna göre kayabilir. TRGO ile ADC daha deterministik başlar.
* **Debug kabiliyeti:** Buffer değişmiyorsa öğrenci hatayı zincir üzerinde ayırabilir: TIM2 sayıyor mu, ARR doğru mu, TRGO update event mi, ADC trigger mux doğru kaynağı mı dinliyor, DMA transfer ediyor mu?
* **STM32 mimarisini anlama:** Timer'ların sadece delay veya LED blink için değil; ADC, PWM, motor kontrol, capture/compare ve senkron ölçüm işleri için kullanıldığını görür.
* **Endüstriyel kontrol sistemleri:** Motor akımı, batarya voltajı veya sensör verisi rastgele anlarda değil, kontrol döngüsünün belirlediği kesin zamanlarda örneklenmelidir.

Bu nedenle bu deneyde ölçüm değeri kadar ölçümün **ne zaman** alındığı da mühendislik verisi olarak ele alınır.

### 5.3. Buffer Zamanlaması

Örnek:

```text
ADC sample rate      = 1 kHz
ADC_BUFFER_SIZE      = 1000 örnek
Half buffer          = 500 örnek
Half callback süresi = 500 ms'de bir
Full callback süresi = 1000 ms'de bir
```

Bu durumda CPU'nun buffer'ın ilgili yarısını işlemek için yaklaşık 500 ms penceresi vardır. CPU bu süre içinde yetişemezse DMA circular mode ile başa döndüğünde eski verilerin üzerine yazabilir.

### 5.4. Blocking, Interrupt ve DMA Zaman Çizelgesi

#### Blocking ADC

```text
CPU: [ADC Start][Poll wait wait wait][Read][Process][ADC Start][Poll wait...]
```

CPU conversion bitene kadar bekler. Başka işler gecikir.

#### Interrupt ADC

```text
CPU Main Loop: [Other Work][Other Work][Other Work]
ADC IRQ:                         [Callback]
```

CPU bekleme döngüsünden kurtulur fakat her conversion interrupt üretirse ISR frekansı artar.

#### DMA ADC

```text
TIM2:      |trig|trig|trig|trig|trig|...
ADC:       [conv][conv][conv][conv]
DMA:          [write][write][write]
CPU:       [heartbeat][safety check][process frame]
Callback:                    [HT]                 [TC]
```

CPU tek tek örneklerle değil, buffer olaylarıyla ilgilenir.

---

## 🧠 6. Donanım, Register, Bellek ve NVIC Davranışı

### 6.1. Register Davranışı

| Birim | Register / Alan | Deneydeki anlamı |
|---|---|---|
| ADC | `ADC->DR` | Conversion sonucunun ilk yazıldığı register |
| ADC | `ADC->ISR` | EOC, OVR gibi ADC durum flag'leri |
| ADC | `ADC->CFGR` | External trigger, DMA enable ve conversion ayarları |
| RCC | `RCC->CCIPR` içindeki ADC clock selection alanı | ADC kernel clock kaynağını seçer |
| ADC Common | `ADC12_COMMON->CCR.PRESC` | ADC kernel clock üzerine prescaler uygular |
| TIM2 | `TIM2->CNT` | Timer'ın anlık sayım değeri |
| TIM2 | `TIM2->ARR` | Counter bu değere ulaşınca update event oluşur |
| TIM2 | `TIM2->CR2.MMS` | Master mode selection; update event'in TRGO olarak verilmesini seçer |
| DMA | `DMAx_ChannelY->CCR.EN` | DMA kanalının aktif olup olmadığını gösterir |
| DMA | `DMAx_ChannelY->CCR.CIRC` | Circular mode'un aktif olup olmadığını gösterir |
| DMA | `DMAx_ChannelY->CCR.MINC` | RAM adresinin her transferde artmasını sağlar |
| DMA | `DMAx_ChannelY->CNDTR` | Kalan transfer sayısını gösterir |
| DMAMUX | `DMAMUX1_ChannelX->CCR.DMAREQ_ID` | ADC request'in doğru DMA kanalına bağlandığını gösterir |
| NVIC | DMA IRQ enable | DMA HT/TC callback zinciri için gerekir |
| NVIC | ADC IRQ enable | ADC error callback ve interrupt ADC aşaması için gerekir |

### 6.2. Bellek Davranışı

`adc_buffer[]` global değişken olarak tanımlanır. Bu nedenle RAM'in global/static veri alanında durur. DMA bu alana doğrudan yazar.

```text
Flash        : Program kodu
Stack        : Fonksiyon lokal değişkenleri ve call stack
Heap         : Bu deneyde kullanılmaz
Global RAM   : adc_buffer[], sayaçlar, flag'ler
Peripheral   : ADC->DR, DMA register'ları
```

Bu deneyde dinamik bellek (`malloc`) kullanılmaz. DMA buffer'ın adresi sabit ve debugger ile izlenebilir olmalıdır.

### 6.3. NVIC ve Interrupt Akışı

DMA half/full transfer olayında akış şu şekildedir:

```text
DMA HT/TC Event
    |
    v
DMA Interrupt Pending Bit
    |
    v
NVIC Priority Check
    |
    v
DMA IRQ Handler
    |
    v
HAL DMA Handler
    |
    v
HAL_ADC_ConvHalfCpltCallback()
veya
HAL_ADC_ConvCpltCallback()
    |
    v
Main Loop flag/sayaç okur
```

Callback içinde ağır işlem yapılmaz. Çünkü callback ISR bağlamında çalışır. ISR uzarsa diğer interrupt'ların latency değeri artar ve sistem jitter üretir.

---

## Week4-A 🔧 7. AŞAMA 1: CubeMX Yapılandırması

Bu aşamada donanım konfigürasyonu hazırlanır. Uygulama mantığı CubeMX içine yazılmaz.

### 7.1. Saat Hızı Yapılandırması

* **Yapılacak İşlem:** SYSCLK değerini kartınıza uygun kararlı değere ayarlayın. NUCLEO-G491RE için Week 3 ile uyumlu olacak şekilde 170 MHz kullanılabilir.
* **ADC Kernel Clock Kontrolü:** Clock Configuration içinde ADC kernel clock kaynağını ve ADC prescaler ayarını kontrol edin. ADC clock değerini not alın; conversion time hesabında SYSCLK değil bu değer kullanılacaktır.
* **Neden Yapılıyor?:** ADC clock, timer clock ve CPU çalışma hızı doğrudan zamanlama analizini etkiler.
* **Donanım Seviyesinde Ne Oluyor?:** HSE/PLL yapılandırması CPU, timer ve peripheral clock domain'lerini besler. ADC ise seçilen ADC kernel clock ve prescaler üzerinden kendi conversion saatini üretir.
* **Beklenen Sonuç:** `HAL_GetTick()` 1 ms referans üretir, TIM2 beklenen trigger frekansını oluşturur.
* **Hata Olursa Ne Görülür?:** ADC conversion time hesabı, timer frekansı ve UART baud rate beklenenden sapabilir. ADC clock beklenenden düşükse TIM2 trigger periyodu güvenli görünmesine rağmen ADC conversion yetişemeyebilir.

### 7.2. GPIO Yapılandırması

Önerilen pinler:

| Pin | Mod | Önerilen label | Amaç |
|---|---|---|---|
| ADC giriş pini | `Analog` | ADC input kanalı | Potansiyometre veya sensör ölçümü |
| PA5 | `GPIO_Output` | `LED` | Heartbeat LED |
| PB3 | `GPIO_Output` | `DMA_CB` | ADC/DMA callback debug pini |
| PB4 | `GPIO_Output` | `MAIN_LOOP` | Main loop aktiflik/debug pini |
| PB5 | `GPIO_Output` | `FAULT` | Fault debug pini |

* **Neden Yapılıyor?:** Debug pinleri yazılım olaylarını fiziksel sinyale çevirir. Logic analyzer ile callback, main loop ve fault davranışı ölçülür.
* **Öğrenci Notu:** CubeMX'te GPIO label verirseniz kodda `LED_GPIO_Port`, `LED_Pin`, `DMA_CB_GPIO_Port`, `DMA_CB_Pin`, `FAULT_GPIO_Port` ve `FAULT_Pin` gibi okunabilir isimler oluşur.
* **Hata Olursa Ne Görülür?:** ADC pini analog modda değilse ölçüm sabit, gürültülü veya anlamsız olabilir.

### 7.3. ADC Yapılandırması

CubeMX içinde ADC1 için:

* ADC kanalını seçin.
* Resolution: `12-bit`
* Continuous Conversion Mode: `Disabled`
* Sampling Time: İlk deneme için orta seviye bir değer seçin. Potansiyometre kararsızsa sampling time değerini artırın.

Deney fazına göre trigger ayarı:

| Aşama | ADC Trigger Ayarı | Neden |
|---|---|---|
| Blocking ADC | `Software Start` | `HAL_ADC_Start()` conversion'ı yazılımla başlatır |
| Interrupt ADC | `Software Start` | `HAL_ADC_Start_IT()` conversion'ı yazılımla başlatır |
| DMA + TIM2 | `TIM2 Update Event`, edge `Rising` | Örnekleme periyodu donanımsal timer ile belirlenir |
| Fault Final | `TIM2 Update Event`, edge `Rising` | Final sistem DMA + timer zinciriyle çalışır |

> **Faz Değişimi Notu:** Blocking ve interrupt denemelerini bitirmeden ADC trigger ayarını `TIM2 Update Event` yapmayın. 3. yükleme olan DMA + TIM2 aşamasına geçerken CubeMX'te bu ayarı değiştirip yeniden kod üretin.

DMA aşamasında ayrıca:

* DMA Continuous Requests: `Enabled`

* **Neden Yapılıyor?:** ADC dönüşümlerinin yazılım döngüsüyle değil timer event ile başlaması sağlanır.
* **Donanım Seviyesinde Ne Oluyor?:** TIM2 update event ADC trigger logic'e ulaşır ve conversion başlatır.
* **Hata Olursa Ne Görülür?:** Trigger yanlışsa ADC hiç çalışmayabilir veya sadece yazılımla başlatıldığında çalışır.

### 7.4. TIM2 Yapılandırması

TIM2, ADC dönüşüm zamanını belirleyen donanımsal tetikleyicidir.

Başlangıç için öğretici ve güvenli bir örnek:

```text
TIM2 trigger frequency = 1 kHz
Trigger period         = 1 ms
```

* **Yapılacak İşlem:** TIM2'yi 1 kHz update event üretecek şekilde ayarlayın.
* **Master Mode / TRGO Ayarı:** TIM2'nin master output trigger kaynağını `Update Event` yapın. CubeMX ekranında bu ayar çoğu projede *Trigger Output (TRGO)* veya *Master Output Trigger* olarak görünür.
* **Neden Yapılıyor?:** ADC örnekleme frekansı yazılım döngüsünden bağımsız hale gelir.
* **Donanım Seviyesinde Ne Oluyor?:** TIM2 counter `ARR` değerine ulaşınca update event üretir. Master mode ayarı bu update event'i TRGO hattına çıkarır. ADC external trigger mux, TIM2_TRGO/update kaynağını dinlediği için conversion başlar.
* **Hata Olursa Ne Görülür?:** Timer başlatılmazsa, TRGO update kaynağı yanlış seçilirse veya ADC external trigger kaynağı TIM2 ile eşleşmezse ADC conversion başlamaz, buffer değişmez.

### 7.5. DMA Yapılandırması

ADC için DMA ekleyin:

| Ayar | Değer |
|---|---|
| Direction | `Peripheral to Memory` |
| Mode | `Circular` |
| Peripheral Increment | `Disabled` |
| Memory Increment | `Enabled` |
| Peripheral Data Width | `Half Word` |
| Memory Data Width | `Half Word` |
| Priority | `Medium` veya `High` |

* **Neden Yapılıyor?:** ADC `DR` register'ından gelen 16-bit sonuçlar RAM'deki `uint16_t adc_buffer[]` alanına yazılır.
* **Hata Olursa Ne Görülür?:** Data width yanlışsa buffer değerleri bozulabilir. Memory increment kapalıysa bütün sonuçlar aynı adrese yazılır.

### 7.6. NVIC Yapılandırması

NVIC içinde:

* DMA channel interrupt enable edilmeli.
* ADC interrupt enable edilmeli.

* **Neden Yapılıyor?:** DMA HT/TC callback'lerinin ve ADC error callback'inin çalışması için interrupt hattı gereklidir.
* **Hata Olursa Ne Görülür?:** `adc_buffer[]` değişebilir ama callback sayaçları artmayabilir.

### 7.7. Kod Üretimi

* Project Manager sekmesinde IDE olarak STM32CubeIDE seçin.
* Generate Code çalıştırın.
* Uygulama kodunu yalnızca `USER CODE` bloklarına yazın.

---

## Week4-B 🧪 8. AŞAMA 2: CubeIDE Kod Yerleşimi ve Ortak Altyapı

Bu bölümde değişkenler ve yardımcı fonksiyonlar hazırlanır. Hepsini baştan eklemek mümkündür; fakat ilk kez uygulayan öğrenci için daha anlaşılır yöntem, değişkenleri ilgili aşamaya geçtikçe eklemektir.

### 8.1. USER CODE Blok Haritası

| Blok | Kullanım |
|---|---|
| `/* USER CODE BEGIN PV */` | Global değişkenler, buffer, sayaçlar, fault flag'leri |
| `/* USER CODE BEGIN PFP */` | `static` helper fonksiyon prototipleri |
| `/* USER CODE BEGIN 2 */` | Başlatma çağrıları: ADC, DMA, TIM2 |
| `/* USER CODE BEGIN 3 */` | Ana döngü: loop counter, heartbeat, safety check |
| `/* USER CODE BEGIN 4 */` | Callback'ler ve yardımcı fonksiyonlar |

> **Kopyalama Notu:** STM32CubeIDE'de `/* USER CODE BEGIN 3 */` çoğu projede zaten `while (1)` döngüsünün içindedir. Bu dokümandaki `while (1)` blokları okunabilirlik için tam akışı gösterir. Eğer dosyanızda `while (1)` zaten varsa, sadece döngünün içindeki satırları `USER CODE BEGIN 3` alanına yerleştirin.

### 8.2. Ortak Değişkenler

İlk olarak `/* USER CODE BEGIN PV */` içine aşağıdaki temel değişkenleri ekleyin:

```c
volatile uint32_t loop_counter = 0;
volatile uint32_t one_second_loop_count = 0;
volatile uint32_t last_measure_tick = 0;

volatile uint16_t adc_value = 0;
```

Interrupt aşamasına geçerken aynı bloğa şu bayrağı ekleyin:

```c
volatile uint8_t adc_sample_ready = 0;
```

DMA + TIM2 aşamasına geçerken aynı bloğa şu buffer ve sayaçları ekleyin:

```c
#define ADC_BUFFER_SIZE        1000U

uint16_t adc_buffer[ADC_BUFFER_SIZE];

volatile uint32_t adc_half_count = 0;
volatile uint32_t adc_frame_count = 0;
uint32_t handled_half_count = 0;
uint32_t handled_frame_count = 0;
volatile uint32_t missed_frame_count = 0;
volatile uint16_t adc_last_value = 0;
```

Fault aşamasına geçerken aynı bloğa şu limitleri ve fault sayaçlarını ekleyin:

```c
#define ADC_VALID_MIN          10U
#define ADC_VALID_MAX          4085U
#define INVALID_LIMIT          5U

volatile uint32_t invalid_sample_count = 0;
volatile uint8_t fault_persistent = 0;
```

> Not: `adc_buffer[]` DMA tarafından yazıldığı için global alanda tutulur. ISR ve main loop arasında paylaşılan sayaç/flag değişkenleri `volatile` tanımlanır. Sadece main loop içinde kullanılan `handled_half_count` ve `handled_frame_count` için `volatile` gerekmez.

### 8.3. Yardımcı Fonksiyon Prototipleri

`is_adc_value_valid()` ve `enter_safe_state()` fonksiyonları `main()` içinden çağrılacağı için `/* USER CODE BEGIN PFP */` içine prototiplerini ekleyin:

```c
static uint8_t is_adc_value_valid(uint16_t value);
static void enter_safe_state(void);
```

Bu prototipler, helper fonksiyonlar dosyanın daha aşağısında tanımlansa bile derleyicinin fonksiyon imzalarını önceden bilmesini sağlar.

### 8.4. Yardımcı Fonksiyonlar

`/* USER CODE BEGIN 4 */` içine şu helper fonksiyonlarını ekleyin:

```c
static uint8_t is_adc_value_valid(uint16_t value)
{
    if (value < ADC_VALID_MIN)
    {
        return 0;
    }

    if (value > ADC_VALID_MAX)
    {
        return 0;
    }

    return 1;
}

static void enter_safe_state(void)
{
    HAL_GPIO_WritePin(FAULT_GPIO_Port, FAULT_Pin, GPIO_PIN_SET);
    HAL_GPIO_WritePin(LED_GPIO_Port, LED_Pin, GPIO_PIN_RESET);
}
```

`FAULT_GPIO_Port`, `FAULT_Pin`, `LED_GPIO_Port` ve `LED_Pin` isimlerini CubeMX'te verdiğiniz GPIO label'larına göre kullanın. Label vermediyseniz CubeMX'in ürettiği doğrudan port/pin isimlerini kullanabilirsiniz; fakat lab boyunca sembolik isimler hata yapmayı azaltır.

---

## Week4-C 🔬 9. AŞAMA 3: 1. Yükleme - Blocking ADC Deneyi

Bu aşamada önce kötü örnek bilinçli olarak kurulur. Amaç, CPU'nun polling sırasında nasıl beklediğini görmektir.

### 9.1. Kod

`/* USER CODE BEGIN 3 */` içindeki `while (1)` döngüsünde şu akışı kullanın:

```c
while (1)
{
    loop_counter++;

    HAL_ADC_Start(&hadc1);
    HAL_ADC_PollForConversion(&hadc1, HAL_MAX_DELAY);
    adc_value = HAL_ADC_GetValue(&hadc1);

    if ((HAL_GetTick() - last_measure_tick) >= 1000U)
    {
        last_measure_tick = HAL_GetTick();
        one_second_loop_count = loop_counter;
        loop_counter = 0;
        HAL_GPIO_TogglePin(LED_GPIO_Port, LED_Pin);
    }
}
```

> Bu aşamadaki `HAL_MAX_DELAY` kullanımı bilinçli kötü örnektir. Amaç polling'in CPU'yu nasıl beklettiğini görünür yapmaktır; gerçek üründe sonsuz bekleme yerine timeout ve hata yönetimi düşünülmelidir.

### 9.2. Ne Yapılıyor?

ADC conversion yazılım tarafından başlatılır. CPU `HAL_ADC_PollForConversion()` içinde dönüşüm bitene kadar bekler.

### 9.3. Donanım Seviyesinde Ne Oluyor?

ADC conversion başlar. Conversion bitene kadar CPU polling döngüsünde kalır. Bu sırada başka işlere ayrılabilecek zaman azalır.

### 9.4. Nasıl Kanıtlanır?

Live Expressions ekranına şunları ekleyin:

```text
adc_value
loop_counter
one_second_loop_count
```

Beklenen gözlem:

* `adc_value` potansiyometre çevrilince değişir.
* `one_second_loop_count` bir değer üretir fakat DMA aşamasına göre daha düşük kalır.
* Heartbeat LED'i ADC polling akışıyla birlikte çalışır.

### 9.5. Hata Olursa Ne Görülür?

| Belirti | Muhtemel sebep | Teşhis |
|---|---|---|
| `adc_value` hep 0 | Yanlış ADC pini veya sensör GND'ye bağlı | Pinout ve bağlantıyı kontrol et |
| `adc_value` hep 4095 | Giriş 3V3'e kısa devre veya floating | Multimetre ile ADC pinini ölç |
| Kod `PollForConversion` içinde takılır | ADC başlatılamadı veya clock/trigger ayarı uyumsuz | ADC register view kontrol et |

---

## Week4-D ⚡ 10. AŞAMA 4: 2. Yükleme - Interrupt ADC Deneyi

Bu aşamada CPU polling beklemesinden çıkarılır. ADC sonucu callback içinde alınır.

### 10.1. Başlatma Kodu

`/* USER CODE BEGIN 2 */` içine:

```c
HAL_ADC_Start_IT(&hadc1);
```

### 10.2. Callback Kodu

`/* USER CODE BEGIN 4 */` içine:

```c
void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        adc_value = HAL_ADC_GetValue(hadc);
        adc_sample_ready = 1;
    }
}
```

### 10.3. Ana Döngü Kodu

`/* USER CODE BEGIN 3 */` içinde:

```c
while (1)
{
    loop_counter++;

    if (adc_sample_ready)
    {
        adc_sample_ready = 0;

        if (!is_adc_value_valid(adc_value))
        {
            invalid_sample_count++;
        }
        else
        {
            invalid_sample_count = 0;
        }

        HAL_ADC_Start_IT(&hadc1);
    }

    if ((HAL_GetTick() - last_measure_tick) >= 1000U)
    {
        last_measure_tick = HAL_GetTick();
        one_second_loop_count = loop_counter;
        loop_counter = 0;
        HAL_GPIO_TogglePin(LED_GPIO_Port, LED_Pin);
    }
}
```

### 10.4. Ne Yapılıyor?

ADC conversion bittiğinde interrupt oluşur. Callback sonucu okur ve `adc_sample_ready` flag'ini set eder. Ana döngü bu flag'i görüp örneği işler.

### 10.5. Donanım Seviyesinde Ne Oluyor?

```text
ADC EOC
   |
   v
ADC IRQ pending
   |
   v
NVIC
   |
   v
HAL_ADC_ConvCpltCallback()
```

### 10.6. Nasıl Kanıtlanır?

1. `HAL_ADC_ConvCpltCallback()` içine breakpoint koyun.
2. Debug sırasında breakpoint'e düşün.
3. Call Stack penceresinde akışın interrupt handler üzerinden geldiğini görün.
4. Live Expressions içinde `adc_sample_ready`, `adc_value`, `one_second_loop_count` değişkenlerini izleyin.

### 10.7. Mühendislik Notu

Interrupt ADC polling'e göre daha iyidir; fakat her ADC conversion bir interrupt üretirse yüksek örnekleme hızında CPU interrupt yönetmekten yorulabilir. Bu nedenle sürekli veri toplama için final çözüm DMA'dır.

---

## Week4-E 🚇 11. AŞAMA 5: 3. Yükleme - DMA + TIM2 Trigger Deneyi

Bu aşamada profesyonel veri yolu kurulur. ADC conversion'ları TIM2 update event ile başlar. DMA sonuçları circular buffer'a taşır.

### 11.1. Başlatma Kodu

`/* USER CODE BEGIN 2 */` içine:

```c
HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adc_buffer, ADC_BUFFER_SIZE);
HAL_TIM_Base_Start(&htim2);
```

Sıra önemlidir: Önce ADC + DMA hattı hazır edilir, sonra timer başlatılır. Timer önce başlarsa ilk trigger'lar DMA hazır değilken gelebilir.

### 11.2. DMA Callback Kodları

`/* USER CODE BEGIN 4 */` içine:

```c
void HAL_ADC_ConvHalfCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        adc_half_count++;
        HAL_GPIO_TogglePin(DMA_CB_GPIO_Port, DMA_CB_Pin);
    }
}

void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        adc_frame_count++;
        HAL_GPIO_TogglePin(DMA_CB_GPIO_Port, DMA_CB_Pin);
    }
}

void HAL_ADC_ErrorCallback(ADC_HandleTypeDef *hadc)
{
    if (hadc->Instance == ADC1)
    {
        fault_persistent = 1;
        enter_safe_state();
    }
}
```

> Callback içinde ağır işlem yapılmaz. Burada sadece sayaç artırılır ve debug pini toggle edilir.

### 11.3. Ana Döngü Kodu

`/* USER CODE BEGIN 3 */` içinde:

```c
while (1)
{
    loop_counter++;

    uint32_t current_frame_count = adc_frame_count;
    uint32_t current_half_count = adc_half_count;

    if (handled_half_count != current_half_count)
    {
        handled_half_count = current_half_count;
        adc_last_value = adc_buffer[(ADC_BUFFER_SIZE / 2U) - 1U];
    }

    if (handled_frame_count != current_frame_count)
    {
        if ((current_frame_count - handled_frame_count) > 1U)
        {
            missed_frame_count += (current_frame_count - handled_frame_count - 1U);
        }

        handled_frame_count = current_frame_count;
        adc_last_value = adc_buffer[ADC_BUFFER_SIZE - 1U];

        if (!is_adc_value_valid(adc_last_value))
        {
            invalid_sample_count++;

            if (invalid_sample_count >= INVALID_LIMIT)
            {
                fault_persistent = 1;
            }
        }
        else
        {
            invalid_sample_count = 0;
        }
    }

    if (fault_persistent)
    {
        enter_safe_state();
    }

    if ((HAL_GetTick() - last_measure_tick) >= 1000U)
    {
        last_measure_tick = HAL_GetTick();
        one_second_loop_count = loop_counter;
        loop_counter = 0;

        if (!fault_persistent)
        {
            HAL_GPIO_TogglePin(LED_GPIO_Port, LED_Pin);
        }
    }
}
```

### 11.4. Ne Yapılıyor?

* TIM2 belirli periyotta ADC conversion tetikler.
* ADC sonucu `ADC->DR` içine yazılır.
* DMA bu sonucu `adc_buffer[]` içine taşır.
* Buffer yarıya geldiğinde half callback, sona geldiğinde full callback çağrılır.
* Ana döngü bu sayaçlara bakarak buffer'ın dolmuş kısmını işler.

### 11.5. Nasıl Kanıtlanır?

Live Expressions:

```text
adc_half_count
adc_frame_count
adc_last_value
missed_frame_count
invalid_sample_count
fault_persistent
one_second_loop_count
```

Memory View:

```text
adc_buffer
```

Register View:

```text
RCC->CCIPR
ADC12_COMMON->CCR
TIM2->CNT
TIM2->ARR
TIM2->CR2
ADC1->DR
ADC1->ISR
DMAx_ChannelY->CCR
DMAx_ChannelY->CNDTR
DMAMUX1_ChannelX->CCR
```

Beklenen gözlem:

* `adc_buffer[]` değerleri potansiyometre çevrilince değişir.
* `CNDTR` transfer sırasında azalır ve circular mode'da yeniden yüklenir.
* `adc_half_count` ve `adc_frame_count` düzenli artar.
* `one_second_loop_count`, blocking aşamasına göre daha yüksek olur.

---

## Week4-F 🛡️ 12. AŞAMA 6: 4. Yükleme - Fault Injection ve Safe-State

Bu aşamada sensör veya ölçüm zinciri hatası görünür yapılır.

### 12.1. Fault Senaryoları

Aşağıdaki fault senaryolarından en az birini uygulayın:

1. Potansiyometre orta bacağını ADC girişinden çıkarın.
2. ADC girişini kısa süreli GND'ye bağlayın.
3. ADC girişini kısa süreli 3V3'e bağlayın.
4. Sampling time değerini çok kısa seçip ölçüm kararsızlığını gözlemleyin.
5. `ADC_BUFFER_SIZE` değerini bilinçli olarak çok küçültüp callback ritminin hızlanmasını inceleyin.

### 12.2. Beklenen Safe-State Davranışı

Geçersiz değer `INVALID_LIMIT` kadar üst üste görülürse:

```text
invalid_sample_count >= INVALID_LIMIT
        |
        v
fault_persistent = 1
        |
        v
enter_safe_state()
        |
        v
FAULT_PIN HIGH, heartbeat durur veya söner
```

### 12.3. Neden Fault Latch Kullanılıyor?

Anlık bir ölçüm gürültüsü sistemi hemen kapatmamalıdır. Fakat hata birkaç örnek üst üste devam ederse sistem bunu kalıcı hata olarak ele almalıdır. `fault_persistent` latch görevi görür.

```text
Geçici sapma -> sayacı artır
Normal değer -> sayacı sıfırla
Üst üste hata -> fault latch
Fault latch -> safe-state
```

Gerçek ürünlerde bu latch çoğu zaman manuel reset, watchdog reset veya güvenli yeniden başlatma prosedürüyle temizlenir.

---

## 🔌 13. Logic Analyzer Bağlantı Tablosu

| Analyzer Kanalı | STM32 Pin | Ölçülen olay | Beklenen sinyal |
|---|---|---|---|
| CH1 | PA5 | Heartbeat LED | Fault yokken 1 saniyede bir toggle |
| CH2 | PB3 | DMA HT/TC callback debug | Buffer yarısı ve sonu doldukça toggle |
| CH3 | PB4 | Main loop debug pini | Opsiyonel: ana döngü canlılık ölçümü |
| CH4 | PB5 | Fault pin | Fault oluşunca HIGH |

### 13.1. Ölçüm Beklentisi

```text
DMA_CB_PIN : _|‾|___|‾|___|‾|___
HEARTBEAT  : ____|‾‾‾‾|____|‾‾‾‾|__
FAULT_PIN  : ___________________|‾‾‾‾‾
```

Öğrenci logic analyzer ekranında en az şu iki şeyi kanıtlamalıdır:

* ADC + DMA akışı sırasında heartbeat devam ediyor.
* Fault anında `FAULT_PIN` belirgin şekilde aktif oluyor.

---

## 🧩 14. Kod Açıklamaları: Kritik Satırlar

### `HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adc_buffer, ADC_BUFFER_SIZE);`

ADC ve DMA hattını birlikte başlatır. HAL katmanının arkasında ADC DMA request üretimi aktif edilir, DMA source adresi ADC data register'a, destination adresi `adc_buffer[]` başlangıcına ayarlanır.

### `HAL_TIM_Base_Start(&htim2);`

TIM2 counter'ı başlatır. Update event oluştuğunda ADC external trigger logic conversion başlatır.

### `adc_buffer[]`

DMA'nın yazdığı gerçek RAM alanıdır. Debugger Memory View ile izlenmelidir. Cache'siz STM32G4 sistemlerde ek cache temizleme gerekmez.

### `adc_half_count` ve `adc_frame_count`

ISR ile main loop arasında olay taşıyan sayaçlardır. Callback içinde ağır iş yapmak yerine bu sayaçlar artırılır.

### `missed_frame_count`

Ana döngü birden fazla full-frame olayını kaçırırsa artar. Bu, donanım ADC overrun ile aynı şey değildir; CPU'nun circular buffer işleme temposuna yetişemediğini gösterir.

### `fault_persistent`

Sistemin geçici hata değil, kalıcı hata durumuna geçtiğini gösterir. Fault latch gibi davranır.

---

## 🐞 15. Debug Bölümü

Debug bu deneyin zorunlu parçasıdır.

### 15.1. Breakpoint

Şu fonksiyonlara breakpoint koyun:

```text
HAL_ADC_ConvCpltCallback
HAL_ADC_ConvHalfCpltCallback
HAL_ADC_ErrorCallback
enter_safe_state
```

Beklenen:

* DMA aşamasında half/full callback breakpoint'leri düzenli tetiklenir.
* Fault senaryosunda `HAL_ADC_ErrorCallback` veya `enter_safe_state` tetiklenir.

### 15.2. Register View

Kontrol edilecek register'lar:

| Kontrol | Register / Alan | Beklenen |
|---|---|---|
| ADC clock kaynağı | `RCC->CCIPR` ADC selection alanı | CubeMX'te seçilen ADC kernel clock kaynağıyla uyumlu |
| ADC prescaler | `ADC12_COMMON->CCR.PRESC` | Conversion time hesabında kullanılan prescaler ile uyumlu |
| Timer sayıyor mu | `TIM2->CNT` | Timer başlatıldıktan sonra değişir |
| Timer periyodu | `TIM2->ARR` | 1 kHz update ayarına uygun değer |
| TRGO kaynağı | `TIM2->CR2.MMS` | Master trigger kaynağı update event olacak şekilde ayarlı |
| ADC data | `ADC1->DR` | Potansiyometreye göre değişir |
| ADC flags | `ADC1->ISR` | EOC/OVR durumları izlenebilir |
| DMA enable | `DMAx_ChannelY->CCR.EN` | Start DMA sonrası set |
| Circular mode | `DMAx_ChannelY->CCR.CIRC` | Circular seçildiyse set |
| Memory increment | `DMAx_ChannelY->CCR.MINC` | Set |
| Transfer count | `DMAx_ChannelY->CNDTR` | Azalır ve yeniden yüklenir |
| DMAMUX source | `DMAMUX1_ChannelX->CCR.DMAREQ_ID` | ADC request'e bağlı |

### 15.3. Memory View

`adc_buffer[]` adresini Memory View'de açın. Potansiyometreyi çevirin. Buffer değerlerinin canlı değiştiğini görün.

Bu gözlem şu iddiayı kanıtlar:

> DMA, CPU elle kopyalama yapmadan RAM'i güncelliyor.

### 15.4. Live Expressions

Şunları izleyin:

```text
adc_value
adc_last_value
adc_half_count
adc_frame_count
missed_frame_count
invalid_sample_count
fault_persistent
one_second_loop_count
```

### 15.5. Call Stack

Callback breakpoint'inde durduğunuzda Call Stack penceresini inceleyin. Akışın main loop'tan değil interrupt handler üzerinden geldiğini görün.

### 15.6. Fault Analysis

Fault oluştuğunda:

* `fault_persistent` set olur.
* `FAULT_PIN` HIGH olur.
* Heartbeat durur veya LED söner.
* Sistem ölçüm değerini körlemesine kullanmaya devam etmez.

---

## 📊 16. Performans ve Kaynak Kullanımı

Bu deneyde basit performans metriği olarak `one_second_loop_count` kullanılır.

| Aşama | Beklenen davranış |
|---|---|
| Blocking ADC | En düşük veya düşük ana döngü sayısı |
| Interrupt ADC | Blocking'e göre daha yüksek ana döngü sayısı |
| DMA ADC | En rahat ana döngü davranışı |

Not: Mutlak sayı kart clock ayarına, optimizasyon seviyesine ve ADC sampling ayarına göre değişir. Önemli olan aynı sistemde üç yöntemi karşılaştırmaktır.

### 16.1. ISR Frekansı

DMA buffer 1000 örnek, sample rate 1 kHz ise:

```text
Half callback = 2 Hz
Full callback = 1 Hz
Toplam DMA callback = 3 olay/saniye
```

Interrupt ADC her örnekte callback üretirse:

```text
1 kHz örnekleme = 1000 interrupt/saniye
```

Bu fark DMA'nın neden daha ölçeklenebilir olduğunu gösterir.

---

## ✅ 17. Beklenen Çıktılar

Deney sonunda aşağıdaki çıktılar alınmalıdır:

* Blocking ADC aşamasında `one_second_loop_count` ölçülür.
* Interrupt ADC aşamasında callback ve call stack kanıtlanır.
* DMA aşamasında `adc_buffer[]` Memory View'de canlı değişir.
* DMA `CNDTR` register'ı azalır ve circular mode'da yeniden yüklenir.
* `adc_half_count` ve `adc_frame_count` düzenli artar.
* Logic analyzer'da callback debug pinleri ve heartbeat görünür.
* Fault senaryosunda `fault_persistent` set olur ve `FAULT_PIN` aktif olur.

---

## 🧯 18. Muhtemel Hatalar, Teşhis ve Düzeltme

| Hata / Belirti | Muhtemel sebep | Teşhis yöntemi | Düzeltme |
|---|---|---|---|
| `adc_buffer[]` değişmiyor | TIM2 başlamadı | `HAL_TIM_Base_Start` ve TIM2 register kontrolü | TIM2 başlatma kodunu ekle |
| Callback gelmiyor ama buffer değişiyor | NVIC DMA IRQ kapalı | NVIC ve DMA interrupt enable kontrolü | DMA interrupt enable et |
| `adc_value` hep 0 | ADC pini GND'de veya yanlış kanal | Multimetre ve CubeMX pinout | Doğru ADC kanalını seç |
| `adc_value` hep 4095 | ADC pini 3V3'e bağlı veya floating | ADC pin voltajını ölç | Bağlantıyı düzelt, gerekirse pull düzenle |
| Ölçüm kararsız | Sampling time çok kısa | Sampling time artırıp tekrar ölç | Sampling time değerini yükselt |
| `missed_frame_count` artıyor | CPU frame işleme ritmine yetişemiyor | Live Expressions | Callback'i hafiflet, buffer büyüt |
| ADC overrun oluşuyor | Trigger conversion süresinden hızlı | ADC ISR/OVR flag kontrolü | TIM2 frekansını düşür veya sampling ayarını düzelt |
| Memory View anlamsız değer gösteriyor | Data width uyumsuz | DMA data width ayarları | Peripheral/Memory width `Half Word` yap |

---

## 🧪 19. Doğrulama ve Kanıtlama Planı

Rapor için aşağıdaki kanıtları toplayın:

1. Blocking ADC için `one_second_loop_count` ekran görüntüsü.
2. Interrupt ADC callback breakpoint ve call stack ekran görüntüsü.
3. DMA aşamasında `adc_buffer[]` Memory View ekran görüntüsü.
4. ADC saat ağacı kanıtı: ADC kernel clock seçimi, prescaler ve hesaplanan ADC clock.
5. TIM2 trigger zinciri kanıtı: `TIM2->CNT`, `TIM2->ARR`, `TIM2->CR2.MMS` ve ADC external trigger ayarı.
6. DMA register görüntüsü: `CCR`, `CNDTR`, `ISR` veya kartınızdaki karşılıkları.
7. Live Expressions: `adc_half_count`, `adc_frame_count`, `missed_frame_count`.
8. Logic analyzer: Heartbeat + DMA callback debug pinleri.
9. Fault senaryosu: `fault_persistent` ve `FAULT_PIN` kanıtı.

---

## 🧭 20. Kalite Kontrol ve Teslimat

* [ ] ADC pini analog moda alındı.
* [ ] ADC 12-bit çözünürlükte yapılandırıldı.
* [ ] ADC kernel clock kaynağı ve ADC prescaler değeri kontrol edildi.
* [ ] ADC conversion time hesabında SYSCLK değil gerçek ADC clock kullanıldı.
* [ ] TIM2 update event ADC external trigger kaynağı olarak seçildi.
* [ ] TIM2 master output trigger / TRGO kaynağı `Update Event` olarak ayarlandı.
* [ ] TIM2 başlatıldı.
* [ ] DMA `Peripheral to Memory` ve `Circular` mode olarak ayarlandı.
* [ ] DMA data width `Half Word` ve `adc_buffer[]` tipi `uint16_t` uyumlu.
* [ ] NVIC'de ADC ve DMA interrupt enable edildi.
* [ ] Blocking / interrupt / DMA aşamaları ayrı ayrı build edilip yüklendi.
* [ ] `adc_buffer[]` Memory View ile doğrulandı.
* [ ] `adc_half_count` ve `adc_frame_count` artışı doğrulandı.
* [ ] `missed_frame_count` anlamı raporda açıklandı.
* [ ] Fault senaryosu çalıştırıldı ve `fault_persistent` kanıtlandı.
* [ ] Logic analyzer veya osiloskop ekran görüntüsü alındı.
* [ ] Git commit mesajı standartlara uygun atıldı: `"Week-4: ADC DMA continuous sampling and fault handling"`

---

## 📝 21. Laboratuvar Rapor Ödevi

1. Blocking, interrupt ve DMA aşamalarında 1 saniyelik `one_second_loop_count` değerlerini karşılaştırın. Hangi yöntem CPU'ya daha fazla ana döngü zamanı bırakıyor?
2. ADC conversion sonucu ilk olarak hangi register'a yazılır?
3. DMA bu veriyi hangi register'dan okuyup RAM'de nereye yazar?
4. ADC clock SYSCLK ile aynı şey midir? ADC clock hangi saat zincirinden gelir?
5. ADC conversion time hesabında hangi frekans kullanılmalıdır?
6. TIM2 `CNT == ARR` olduktan sonra ADC conversion'a kadar hangi donanımsal zincir oluşur?
7. TRGO nedir ve TIM2 bu deneyde neden master timer gibi davranır?
8. ADC external trigger mux ne işe yarar?
9. `ADC overrun` ile `DMA buffer overwrite` arasındaki farkı kendi cümlelerinizle açıklayın.
10. Half-transfer callback neden vardır?
11. Callback içinde neden ağır işlem yapılmaz?
12. DMA CPU ihtiyacını tamamen ortadan kaldırır mı? Neden?
13. Sensör kopması neden her zaman doğrudan 0 veya 4095 üretmeyebilir?
14. `fault_persistent` neden geçici fault flag'inden daha güvenli bir yaklaşımdır?

---

## 📖 22. Teknik Terimler Sözlüğü

* **ADC (Analog-to-Digital Converter):** Analog gerilimi sayısal değere çeviren çevre birimi.
* **DMA (Direct Memory Access):** CPU'yu meşgul etmeden peripheral ve RAM arasında veri taşıyan donanım birimi.
* **ADC->DR:** ADC conversion sonucunun ilk yazıldığı data register.
* **SYSCLK:** CPU ve birçok bus/peripheral saat ağacını besleyen ana sistem saatidir.
* **ADC Kernel Clock:** ADC çevre biriminin conversion işlemlerinde kullandığı seçilebilir saat kaynağıdır.
* **ADC Prescaler:** ADC kernel clock frekansını bölerek ADC'nin gerçek çalışma saatini belirleyen ayardır.
* **Circular Mode:** DMA'nın buffer sonuna gelince tekrar buffer başına dönerek yazmaya devam etmesi.
* **Half Transfer:** DMA buffer'ın ilk yarısı dolduğunda oluşan olay.
* **Transfer Complete:** DMA buffer'ın tamamı dolduğunda oluşan olay.
* **ADC Overrun:** ADC'nin yeni sonucu üretmesine rağmen önceki sonucun zamanında alınamaması.
* **DMA Buffer Overwrite:** DMA'nın circular buffer'da CPU işlemeden eski verinin üzerine yeni veri yazması.
* **NVIC:** Cortex-M çekirdeğinde interrupt önceliklendirme ve yönlendirme birimi.
* **ARR (Auto-Reload Register):** Timer counter'ın periyot sonunda ulaşacağı değeri tutan register.
* **UEV (Update Event):** Timer counter periyot sonuna ulaştığında oluşan update olayı.
* **TRGO (Trigger Output):** Timer'ın update veya compare gibi olayları başka peripheral'lara tetik olarak gönderen çıkış yolu.
* **Master Timer:** Başka çevre birimlerini donanımsal olaylarla tetikleyen timer rolü.
* **Trigger Mux:** Bir peripheral'ın hangi donanımsal tetik kaynağını dinleyeceğini seçen çoklayıcı yapı.
* **Interrupt Latency:** Interrupt olayı ile ISR kodunun çalışmaya başlaması arasındaki gecikme.
* **ISR:** Interrupt Service Routine, kesme servis rutini.
* **Callback:** HAL katmanının donanım olayı sonrasında çağırdığı kullanıcı fonksiyonu.
* **Fault Latch:** Hata durumunun geçici flag yerine kalıcı hata durumuna alınması.
* **Safe-State:** Sistem hatasında çıkışların güvenli ve zararsız duruma çekilmesi.
* **Sampling Time:** ADC'nin analog giriş kapasitörünü örneklemek için ayırdığı süre.
* **CNDTR:** DMA kanalında kalan transfer sayısını gösteren register.

---

## 📚 23. Resmi Dokümantasyon Referansları (Sources of Truth)

Bu deneyde kullanılan mimari kararlar aşağıdaki resmi dokümanlarla doğrulanmalıdır:

1. **RM0440 - STM32G4 Reference Manual:** ADC, DMA, DMAMUX, TIM2 ve NVIC ile ilişkili peripheral register davranışları.
2. **UM2570 - STM32G4 HAL Drivers User Manual:** `HAL_ADC_Start_DMA`, ADC callback'leri, DMA callback zinciri ve HAL error callback davranışı.
3. **PM0214 - Cortex-M4 Programming Manual:** NVIC, interrupt latency, exception entry/exit ve çekirdek debug davranışları.
4. **NUCLEO-G491RE Board User Manual:** Kart pinleri, analog giriş bağlantıları, LED ve debug bağlantıları.

---

## 🧠 24. Öğrenilen Mühendislik Prensibi

Bu haftanın ana mühendislik dersi şudur:

> **Sürekli veri toplama sistemlerinde CPU'yu veri taşıma işine mahkum etmek yerine, veri yolunu donanıma bırak; CPU'yu doğrulama, karar ve güvenlik için kullan.**

Bir ölçüm zinciri sadece sayı üretmek değildir. Doğru örnekleme zamanı, doğru veri yolu, doğru buffer yönetimi, doğru interrupt yükü ve doğru fault davranışı birlikte tasarlanmalıdır. Profesyonel gömülü sistemlerde "çalışıyor" yeterli değildir; veri akışı ölçülmüş, RAM'de doğrulanmış, register seviyesinde izlenmiş ve hata durumunda güvenli davranış göstermiş olmalıdır.

Özellikle timer trigger zinciri burada kritik rol oynar. Çünkü ölçümün değeri kadar, ölçümün **ne zaman** alındığı da mühendislik verisidir. TIM2 -> TRGO -> ADC external trigger mux zinciri, bu zamanı yazılımın değişken çalışma süresinden ayırıp donanımsal ve tekrarlanabilir hale getirir.

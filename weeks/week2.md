# 🟢 Deney: UART DMA + IDLE Line ile Non-Blocking Haberleşme

**Platform:** STM32 NUCLEO-G491RE | **IDE:** STM32CubeIDE

---

## 🎯 Deneyin Amacı

**Ana Hedef:** CPU veri beklerken kilitlenmesin

**Bu sayede:**
- ✅ UART veri alırken LED yanıp sönmeye devam edecek
- ✅ CPU eş zamanlı olarak başka işler yapabilecek  
- ✅ Donanım (DMA) bağımsız olarak çalışacak

**Ana Ders:** *"DMA sayesinde donanım CPU'dan bağımsız çalışabilir."*

---

## 🧠 Öğrenme Hedefleri

| Konu | Açıklama |
|------|----------|
| **Blocking vs Non-Blocking** | İki yaklaşımın farkı ve kullanım yerleri |
| **DMA Prensibi** | Neden ve nasıl kullanılır |
| **UART IDLE Line** | Paket sonu detection |
| **Callback Mekanizması** | Interrupt'tan callback'e flow |
| **Interrupt Zinciri** | IRQHandler → Callback yolu |
| **Debugger Teknikler** | Register ve Memory incelemesi |
| **Paralel Çalışma** | CPU ve DMA eş zamanlı işlemi |

---

## 🧰 Gerekli Malzemeler

| Malzeme | Amaç |
|---------|------|
| **STM32 NUCLEO-G491RE** | Geliştirme kartı |
| **USB Kablo** | ST-LINK ile PC bağlantısı |
| **STM32CubeIDE** | Yazılım geliştirme ortamı |
| **STM32CubeMX** | Donanım konfigürasyonu |
| **PuTTY / Termite** | UART seri terminal |
| **Logic Analyzer** | *(opsiyonel)* Sinyal kontrolü |

---

## 📚 Teori Temelleri

### 1. Blocking UART (Basit UART)

```c
HAL_UART_Receive(...)
```

**Sorun:** CPU'yu veri gelene kadar bekletir (bloklanır)

**Sonuç:**
- ❌ LED yakamaz
- ❌ Hesap yapamaz  
- ❌ Paralel işlem yapamaz

### 2. DMA (Direct Memory Access)

**Konsept:** *"Veriyi ben taşırım, CPU uğraşmasın."*

**Nasıl çalışır:**
```
UART → DMA Controller → RAM (CPU karışmadan)
```

**Avantaj:** CPU başka işler yapar, donanım veri taşır

### 3. UART IDLE Line

**Tanım:** UART hattında belirli süre veri gelmezse otomatik olarak tetiklenir.
> 💡 **Donanım Detayı (IDLE Flag):** Son byte alındıktan sonra yaklaşık **1 frame (çerçeve) süresi** boyunca hat boş (High) kalırsa donanım tarafından otomatik oluşturulur.
> **Örnek Hesap (115200 Baud):** 1 bit süresi = 1/115200 ≈ 8.68 µs. 1 Frame (Start + 8 Data + Stop) = 10 bit. Yani 10 * 8.68 µs ≈ **86 µs**. 
> Hattaki veriden sonraki yaklaşık **86 mikrosaniyelik sessizlik**, IDLE kesmesini tetikler.

**Amacı:** "Paket/mesaj bitti" sinyali vermek

**Faydası:** Sabit boyut bilmeden paket algılama

---

## ⚙️ BÖLÜM 1: CubeMX Konfigürasyonu

### Adım 1: Yeni Proje Oluştur

1. **STM32CubeIDE** açılır
2. **File** → **New STM32 Project**
3. Board seçimi: **NUCLEO-G491RE** ara ve seç

### Adım 2: USART2 Konfigürasyonu

1. Sol panel: **Connectivity** → **USART2**
2. Ayarları yapılandır:

| Ayar | Değer |
|------|-------|
| Mode | Asynchronous |
| Baud Rate | 115200 |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |

### Adım 3: DMA Ayarları

1. **USART2** bölümünde **DMA Settings** bulunur
2. **Add** → **USART2_RX** ekle
3. DMA konfigürasyonu:

| Ayar | Değer |
|------|-------|
| Mode | Circular |
| Priority | High |
| Data Width | Byte |

### Adım 4: NVIC (Interrupt) Ayarları

1. **System Core** → **NVIC** menüsüne gidin.
2. Üst kısımdan **Priority Group** ayarının `4 bits for pre-emption priority` olduğundan emin olun (varsayılan budur, bu ayarda "Sub Priority" her zaman 0 olur).
3. Listeden **USART2 global interrupt** seçeneğini etkinleştirin (Enabled kutusunu işaretleyin) ✓
4. **Preemption Priority** sütunundaki değeri **1** olarak ayarlayın.
   > 💡 **Neden 1 yapıyoruz?** SysTick zamanlayıcısı (sistem saati) varsayılan olarak `0` (en yüksek) önceliğe sahiptir. UART kesmesini `1` yaparak, UART verisi işlenirken sistem saatinin donmasını (bloklanmasını) engelleriz. Böylece tam bir "Non-Blocking" akış elde ederiz.

### Adım 5: LED Kontrolü

- **PA5** board LED'i olarak tanımlanmış
- GPIO Output olarak kalsın (değiştirme)

### Adım 6: Kod Üret

**File** → **Generate Code** (Ctrl+S ile otomatik yapılabilir)

---

## 💻 BÖLÜM 2: Kod Yazımı

### Adım 1: DMA Buffer Tanımla

**Dosya:** `main.c` içinde `/* USER CODE BEGIN PV */` bölümüne:

```c
#define RX_BUF_SIZE 256

uint8_t rx_buffer[RX_BUF_SIZE];  // DMA'nın yazacağı RAM alanı
volatile uint16_t last_size = 0; // Gelen veri boyutu (Interrupt içinde değiştiği için volatile)
```

✅ **Yapılan:** DMA'nın veriyi depolayacağı RAM alanı oluşturuldu

> 💡 **Profesyonel İpucu (`volatile` Kavramı):** `last_size` değişkeni bir interrupt (kesme) içinde güncellenmektedir. Derleyiciler (Compiler), ana kod akışında değişmeyen değişkenleri optimize ederek sabit sayabilir. `volatile` anahtar kelimesi derleyiciye *"Bu değişken her an donanım veya interrupt tarafından değiştirilebilir, optimize etme ve her seferinde RAM'den oku"* komutunu verir.

### Adım 2: DMA Dinlemeyi Başlat

**Dosya:** `main.c` içinde `/* USER CODE BEGIN 2 */` bölümüne (while loop'tan önce):

```c
// DMA ile UART verilerini dinlemeyi başlat
HAL_UARTEx_ReceiveToIdle_DMA(
    &huart2,           // UART handle
    rx_buffer,         // Veri depolanacak yer
    RX_BUF_SIZE        // Buffer boyutu
);
```

✅ **Yapılan:** UART, veri geldiğinde otomatik olarak DMA'yı tetikleyecek

### Adım 3: Callback Fonksiyonu Yaz

**Dosya:** `main.c` en altında `/* USER CODE BEGIN 4 */` bölümüne:

```c
// UART IDLE olayı gerçekleştiğinde veya DMA buffer'ı dolduğunda (Transfer Complete / Half Transfer) çalışır
void HAL_UARTEx_RxEventCallback(
    UART_HandleTypeDef *huart,
    uint16_t Size
)
{
    if (huart->Instance == USART2)
    {
        last_size = Size;  // Kaç byte geldiğini kaydet

        // Açılış anındaki gürültüleri (Size = 0) yoksay
        if (Size > 0) {
            // Gelen veriyi echo olarak geri gönder
            HAL_UART_Transmit(&huart2, rx_buffer, Size, 100);
        }

        // NOT: DMA "Circular" modda olduğu için 
        // HAL_UARTEx_ReceiveToIdle_DMA tekrar ÇAĞRILMAZ.
        // Donanım arka planda dinlemeye otomatik devam eder.
    }
}
```
**Not:** HAL_UART_Transmit blocking çalışır. Bu deneyde basitlik için kullanılmıştır. Gerçek sistemlerde UART TX DMA veya interrupt tabanlı transmit tercih edilir.

> ⚠️ **Mühendislik Kuralı (Callback İşlem Süresi):** Kesme (Interrupt/Callback) içinde uzun süren işlemler yapmak (**HAL_Delay** beklemek veya **blocking transmit** kullanmak gibi) sistemin genel performansını mahveder ve diğer kesmelerin kaçırılmasına yol açar. Profesyonel sistemlerde callback içinde sadece veriler bir kuyruğa (Queue) atılır veya bir "flag" (bayrak) set edilir. İşin kendisi ana döngüde (`while(1)`) yapılır.

**Flow (Akış):**
1. Veri geldi → UART IDLE hattı tetiklendi.
2. Callback fonksiyonu çalıştı ve gelen veri echo yapıldı.
3. DMA kendi kendine başa sarıp dinlemeye devam etti.

> 💡 **KRİTİK BİLGİ: Circular (Dairesel) DMA vs Normal DMA**
> 
> Bu kodun önceki versiyonlarında veya internetteki bazı örneklerde callback içinde `HAL_UARTEx_ReceiveToIdle_DMA` komutunun **tekrar çağrıldığını** görebilirsiniz. Ancak bu durum **SADECE Normal DMA Modu** kullanılıyorsa gereklidir.
> 
> Biz CubeMX'te DMA'yı **Circular** modda ayarladık. Circular DMA'nın en büyük gücü donanımsal olarak hiç durmadan başa sararak çalışmasıdır. UART IDLE kesmesi tetiklendiğinde DMA **durmaz**, arka planda verileri toplamaya devam eder. Biz callback içinde zaten çalışan bu DMA'ya tekrar "Çalış" komutu gönderirsek sistem `HAL_BUSY` (meşgul) hatasına düşer ve kilitlenir. 
> 
> Circular mod kullandığımız için "ReceiveToIdle" komutunu sadece `main()` içinde while(1) döngüsüne girmeden önce **BİR KERE** çağırmamız yeterlidir. Bu, CPU'yu tamamen özgür bırakan **tam Non-Blocking** yapının temelidir.

### Adım 4: LED Yanıp Sönmeyi Ekle

**Dosya:** `main.c` içinde `while(1)` loop'a:

```c
// while (1) içinde
HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);  // LED'i aç/kapat
HAL_Delay(500);                          // 500ms bekle
```

**Amacı:** CPU'nun veri beklerken bile çalıştığını görmek

---

## ▶️ BÖLÜM 3: İlk Çalıştırma

1. **STM32 kartı USB ile PC'ye bağla**
2. **Run** (▶) tuşuna bas veya **Ctrl+F11**
3. **LED yanıp sönüyor mu kontrol et** (PA5)

✅ LED ritmik yanıyor → Devam et
❌ LED söndük → CubeMX ayarlarını kontrol et

---

## 🖥️ BÖLÜM 4: PuTTY ile UART Testi

### Adım 1: COM Port Bulma

1. **Device Manager** aç (Windows + X → Device Manager)
2. **Ports (COM & LPT)** bölümünde ST-LINK COM portunu bul
   - Örnek: `COM5`

### Adım 2: PuTTY Ayarları

1. **PuTTY** programını aç
2. Konfigürasyonu yap:

| Ayar | Değer |
|------|-------|
| Connection Type | Serial |
| Serial Line | COM5 (veya sizin portunuz) |
| Speed | 115200 |
| Data bits | 8 |
| Stop bits | 1 |
| Parity | None |

3. **Open** tuşuna bas

### Adım 3: Echo Testi

1. Terminale şunu yazıp **Enter**'e bas: `HELLO`
2. Terminal'de **HELLO** geri görünmelidir

✅ **Echo başarılı** → Sistem çalışıyor

---

## 🔍 BÖLÜM 5: Debugging ve Sistem Doğrulaması

**Bu bölüm en önemlidir. Sistemin gerçekten çalıştığını kanıtlayacaksınız.**

### DEBUG 1: Callback Tetikleniyor mu?

**Amacı:** Interrupt'ın callback'i çağırdığını doğrulamak

1. **Kod editöründe** callback fonksiyonuna breakpoint koy:
   ```c
   last_size = Size;  // ← Bu satıra breakpoint
   ```

2. **Debug Mode** başlat (Debug → Debug As → STM32 C/C++ Application)

3. **PuTTY**'den veri gönder: `ABC`

4. **Beklenen:** Kod breakpointte durmalı

✅ **Durdu** → Callback çalışıyor (Interrupt zinciri OK)
❌ **Durmadı** → NVIC veya ISR ayarlarını kontrol et

### DEBUG 2: Kaç Byte Geldiğini Kontrol Et

**Amacı:** Gelen veri boyutunun doğru kaydedildiğini kontrol etmek

1. **Debug → Expressions** penceresine ekle: `last_size`
2. Breakpoint'te durduktan sonra değeri kontrol et
3. **PuTTY**'den gönder: `HELLO` (5 karakter)

✅ **Beklenen değer:** `5`
❌ Değer 0 ise DMA ayarlarını kontrol et

### DEBUG 3: DMA RAM'e Yazıyor mu? (Kritik Test)

**Amacı:** CPU değil, DMA'nın veriyi yazıldığını kanıtlamak

1. Breakpoint'i kaldırın ancak **işlemciyi duraklatın (Suspend / ⏸️ tuşu)**. (STM32CubeIDE kod çalışırken değişken isimlerini adrese çeviremez!)
2. **Debug → Memory Browser** penceresini açın.
3. Adres çubuğuna şunu yazıp Enter'a basın: `&rx_buffer` (veya sadece `rx_buffer`)
4. Artık kodun çalışmasına devam ettirin (Resume / F8).
5. **PuTTY**'den gönder: `STM32`
6. Memory'de değişimi izleyin. (Gerekirse sayfayı yenilemek için Refresh ikonuna basın).

**Beklenen Sonuç:**

Memory'de şu hex değerler görülmelidir:
```
53 54 4D 33 32
```

ASCII karşılığı: `STM32`

✅ **Kanıt:** 
- CPU bu veriyi yazmadı
- **DMA yazıdı**
- Bu testin geçilmesi deneyin başarısının kanıtıdır ⭐

> 💡 **İPUCU: Canlı Veri İzleme (Live Expressions vs Memory Browser)**
> 
> IDE işlemciyi yormamak için kod akarken (Run) Memory Browser'ı otomatik **yenilemez**. Memory Browser sadece işlemci duraklatıldığında (Suspend) belleği tarar.
> 
> Verilerinizi program durmadan **"Canlı (Live)"** olarak izlemek istiyorsanız:
> 1. Sağ üst sekmelerden **Live Expressions** penceresini açın.
> 2. İzlemek istediğiniz değişkeni (`rx_buffer`) ekleyin.
> 3. Kod akarken bile PuTTY'den yazdığınız verilerin anında değiştiğini görebilirsiniz!

### DEBUG 4: Register İncelemesi

**Amacı:** UART flaglarının doğru çalıştığını izlemek

1. **Debug → Breakpoints & Watch** menüsü
2. **SFR (Special Function Registers)** bölümünü aç
3. **USART2** → **ISR** register'ını bulunuz
4. Bu bitleri izleyin:

| Bit | Anlam |
|-----|-------|
| **RXNE** | Veri UART FIFO'sunda |  
| **IDLE** | UART hattında hareketsizlik (paket bitti) |
| **ORE** | Overrun Error (veri kaybı) |

**Deney:**
- PuTTY'den veri gönderin
- ISR register'ındaki IDLE bitini izleyin  
- Bit flip'lenmesi gözlemleyin

✅ **IDLE biti değişiyor** → Sistem doğru çalışıyor

### DEBUG 5: Call Stack (Interrupt Zinciri)

**Amacı:** Interrupt'ın hangi fonksiyonları çağırdığını görmek

1. Callback'de breakpoint'de durun
2. **Debug → Call Stack** penceresini açın
3. Zinciri gözlemleyin:

```
┌──────────────────────────────────────┐
│ USART2_IRQHandler()       │  ← Hardware çağırır
├──────────────────────────────────────┤
│ HAL_UART_IRQHandler()     │  ← STM32 HAL
├──────────────────────────────────────┤  
│ HAL_UARTEx_RxEvent...()   │  ← Weak callback
├──────────────────────────────────────┤
│ main.c callback           │  ← Sizin kodunuz
└──────────────────────────────────────┘
```

✅ **Bu zincir gözlemlenir** → Interrupt akışı doğru

---

## 🚨 BÖLÜM 6: Sistem Sınırları ve DMA'nın Gücü

**Amacı:** Sistemde donanımsal bir hatanın (Overrun) **neden oluşmadığını** kanıtlamak.

### Test: Overrun Error (ORE) Üretmeye Çalışmak

1. Debug modunda kodu normal akışına bırakın (Run).
2. **PuTTY'de** çok hızlı ve büyük bir metin yapıştırın (örneğin500 karakterlik bir yazı dizisi).
3.    
```

  [000][001][002][003][004][005][006][007][008][009][010][011][012][013][014][015][016][017][018][019][020][021][022][023][024][025][026][027][028][029][030][031][032][033][034][035][036][037][038][039][040][041][042][043][044][045][046][047][048][049][050][051][END]

  veya

  [000][001][002][003][004][005][006][007][008][009][010][011][012][013][014][015][016][017][018][019][020][021][022][023][024][025][026][027][028][029][030][031][032][033][034][035][036][037][038][039][040][041][042][043][044][045][046][047][048][049][050][051][052][053][054][055][056][057][058][059][060][061][062][063][064][065][066][067][068][069][070][071][072][073][074][075][076][077][078][079][080][081][082][083][084][085][086][087][088][089][090][091][092][093][094][095][096][097][098][099][100][101][102][103][104][105][106][107][108][109][110][111][112][113][114][115][116][117][118][119][120][121][122][123][124][125][126][127][128][129][130][131][132][133][134][135][136][137][138][139][140][141][142][143][144][145][146][147][148][149][150][151][152][153][154][155][156][157][158][159][160][161][162][163][164][165][166][167][168][169][170][171][172][173][174][175][176][177][178][179][180][181][182][183][184][185][186][187][188][189][190][191][192][193][194][195][196][197][198][199][200][201][202][203][204][205][206][207][208][209][210][211][212][213][214][215][216][217][218][219][220][221][222][223][224][225][226][227][228][229][230][231][232][233][234][235][236][237][238][239][240][241][242][243][244][245][246][247][248][249][250][251][252][253][254][255][256][257][258][259][END]
  
   ```
4. Sistemi duraklatın (Suspend) ve **USART2 -> ISR** register'ında **ORE** (Overrun Error) bitini izleyin.

**Beklenen Sonuç:**
```
ORE = 0  ← Hata OLUŞMADI!
```

> 💡 **Önemli Ayrım (Buffer Overwrite vs Overrun Error):** Biz 256 byte boyutundaki `rx_buffer` alanına 260 byte gönderdik. DMA, **Circular (Dairesel)** modda çalıştığı için sona ulaştığında durmadı, başa sardı ve taşan veriyi ilk karakterlerin üzerine yazdı (Overwrite). Yani **RAM seviyesinde** (yazılımsal olarak) veri ezildi, ancak **Donanım seviyesinde** (UART register'ında) ORE hatası oluşmadı! Çünkü DMA işini kusursuz yaptı ve verileri register'dan hızla çekip aldı.

**Neden Hata Oluşmadı (Neden Başarısız Olamadık)?**
Normalde sadece CPU (Interrupt veya Blocking) kullanıyor olsaydık, CPU callback içindeki `HAL_UART_Transmit` işleminde veya başka bir ağır kesmede (ISR) meşgulken yeni veriler geldiğinde UART veri kaydedicisi (RDR) taşar ve donanım **ORE (Overrun Error)** bayrağını kaldırırdı. 

Ancak biz **DMA** kullanıyoruz! DMA, CPU'dan tamamen bağımsız, donanımsal bir veri taşıyıcısıdır. Çekirdek hızı (170 MHz) ile çalışan DMA için 115200 baud hızında gelen veriler (her byte arası ~86 µs) "aşırı yavaş" kalır. CPU başka bir fonksiyonda tamamen kilitlense bile, DMA arka planda UART register'ını donanım hızında okuyup RAM'e kopyalamaya devam eder. Bu sayede register hiçbir zaman taşmaz.

> 💡 **Ana Ders:** DMA sadece CPU yükünü hafifletmekle kalmaz, aynı zamanda asenkron veri akışlarında sistemin **Overrun gibi kritik veri kaybı hatalarına** düşmesini kesin olarak engeller. Bu test, DMA'nın gerçek gücünün kanıtıdır.

---

## 🧠 BÖLÜM 7: Deneyin Ana Öğretisi

**Bugün UART öğrenmediniz. Daha büyük bir şey öğrendiniz:**

> ### "CPU her işi yapmak zorunda değil."

**Bu ilke tüm modern embedded sistemlerin temelini oluşturur:**

| Teknoloji | Aynı Prensip |
|-----------|------|
| **SPI** | DMA ile veri transferi |
| **ADC** | DMA ile analog veri okuma |
| **SD Card** | DMA ile dosya yazma |
| **Ethernet** | DMA ile ağ paketleri |
| **Kamera** | DMA ile görüntü akışı |
| **Audio** | DMA ile ses işleme |

**Özet:** CPU asıl işine odaklanırken, **donanım bağımsız olarak** veri işler.

---

## ✅ Başarı Kontrol Listesi

Deney başarılı sayılması için tüm maddeleri işaretleyin:

- [ ] **LED yanıp sönüyor** (while loop çalışıyor)
- [ ] **Echo testi başarılı** (PuTTY'de geri görülüyor)
- [ ] **Callback tetikleniyor** (breakpoint'de durabilir)
- [ ] **last_size doğru değer taşıyor** (gelen byte sayısı)
- [ ] **Memory View'da veri görünüyor** (DMA yazıdı)
- [ ] **IDLE flag gözlemlendi** (ISR'de değişim)
- [ ] **CPU bloklanmıyor** (LED kesintisiz yanıyor)

**Tüm maddeleri işaretlediyseniz:** ✅ Deney başarılı

---

## 📚 Kaynaklar (Derinlemesine Öğrenme İçin)

| Dokümän | Konusu | İlgili Kısım |
|---------|--------|-------------|
| **RM0440** | STM32G4 Reference Manual | USART, DMA, NVIC |
| **AN4031** | STM32 UART, SPI, I2C with DMA | DMA kontroller mimarisi |
| **HAL Source** | STM32CubeG4 | `HAL_UARTEx_ReceiveToIdle_DMA()` |
| **AN2606** | STM32 Bootloader | Bellek haritası |

**Tavsiye:** Deney sırasında RM0440'ın USART bölümünü (Chapter 31) açık tutun

---

## 🎯 Sonraki Deney Aşamaları

Bu deneyi tamamladıktan sonra sıradaki adımlar (zorluk sırasına göre):

| # | Aşama | Amaç |
|---|-------|------|
| 1 | **Ring Buffer** | Sürekli veri depolama |
| 2 | **Double Buffer** | Veri işlenirken yeni veri alımı |
| 3 | **UART Command Parser** | Komut tabanlı iletişim |
| 4 | **ADC + DMA** | Analog veri okuma (paralel) |
| 5 | **FreeRTOS Queues** | Multi-tasking |
| 6 | **SD Card + DMA** | Yüksek hızlı veri kaydetme |

**İpucu:** Ring Buffer ile başlamak çoğu proje için en pratiktir

---

**Son Güncelleme:** 12 Mayıs 2026

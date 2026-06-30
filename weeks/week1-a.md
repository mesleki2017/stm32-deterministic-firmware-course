# 🧪 DENEY 1: STM32 G491RE Clock Mimarisi, Timer PWM ve CSS Mekanizması

Bu deney, STM32 mikrodenetleyicisinin en kritik bileşeni olan Clock (Saat) sistemini, Timer yapısını ve sistem güvenliği için geliştirilmiş Clock Security System (CSS) mekanizmasını anlamak için tasarlanmıştır.

---

## 1. 🎯 Deneyin Amacı
Bu deneyi tamamladığınızda şunları öğrenmiş ve kanıtlamış olacaksınız:
1.  **Clock Tree Yapılandırması:** Harici kristal (HSE) kullanarak sistemi maksimum performans (170 MHz) değerine ulaştırmak.
2.  **Timer Matematiği:** Sistem saatini bölerek (Prescaler/Period) hassas PWM sinyalleri üretmek.
3.  **CSS Mekanizması:** Harici saat kaynağı çöktüğünde sistemin nasıl NMI (Non-Maskable Interrupt) üreterek hayatta kaldığını gözlemlemek.
4.  **Etkileşimli Fault:** Kullanıcı butonu ile sistem hatasını simüle etmek.

---

## 2. 📚 Kavramlar (Terminoloji)
Deneye başlamadan önce şu terimlere hakim olmalısınız:
*   **RCC (Reset and Clock Control):** Mikrodenetleyicinin tüm birimlerine giden saat sinyallerini ve reset işlemlerini yöneten birim.
*   **HSE (High Speed External):** Kart üzerindeki fiziksel 24MHz kristalden gelen hassas saat kaynağı.
*   **HSI (High Speed Internal):** Mikrodenetleyicinin içindeki fabrika çıkışlı 16MHz RC osilatörü (Daha az hassas).
*   **PLL (Phase-Locked Loop):** Giriş frekansını çarparak veya bölerek çok daha yüksek frekanslar elde edilmesini sağlayan devre.
*   **CSS (Clock Security System):** HSE sinyali bozulursa bunu anında tespit edip sistemi güvenli iç kaynağa (HSI) geçiren güvenlik sistemi.
*   **NMI (Non-Maskable Interrupt):** CSS hatası gibi kritik durumlarda tetiklenen, hiçbir şeyin engelleyemediği en yüksek öncelikli kesme.
*   **PWM (Pulse Width Modulation):** Sinyalin genişliğini değiştirerek ortalama güç kontrolü veya veri iletimi sağlayan teknik.

---

## 3. 📂 Proje Yapısı ve Dosyalar
STM32CubeIDE projenizi oluşturduğunda şu dosyaların görevlerini bilmeniz gerekir:
*   **`main.c`:** Ana uygulama mantığının, çevre birimi başlatmalarının ve sonsuz döngünün bulunduğu dosyadır.
*   **`stm32g4xx_it.c`:** Tüm kesme (Interrupt) fonksiyonlarının (`NMI_Handler`, `SysTick_Handler` vb.) toplandığı yerdir.
*   **`stm32g4xx_hal_msp.c`:** Donanım Destek Paketi (MSP). Pinlerin fiziksel modları (AF, Analog vb.) ve çevre birimlerine giden saatlerin aktif edildiği düşük seviyeli dosyadır.
*   **`system_stm32g4xx.c`:** Mikrodenetleyiciye güç verildiğinde, `main` fonksiyonundan bile önce çalışan saat ağacı hazırlık kodlarını içerir.

---

## 4. 🛠 Gerekli Ekipmanlar
*   **STM32 Nucleo-G491RE** Geliştirme Kartı.
*   **Logic Analyzer** (Örnek: Saleae klonu).
*   **Jumper Kablolar**.
*   **STM32CubeIDE** Yazılımı.

---

## 5. 🏗 AŞAMA 1: STM32CubeMX Yapılandırması

### 5.1. Pin ve Birim Ayarları
1.  **RCC:** `System Core -> RCC` menüsüne girin. 
    *   `High Speed Clock (HSE)` -> **Crystal/Ceramic Resonator** yapın.
2.  **TIM1:** `Timers -> TIM1` menüsüne girin.
    *   `Clock Source` -> **Internal Clock** seçin. (Bu, timer'ın 170MHz APB hızında çalışmasını sağlar).
    *   `Channel 1` -> **PWM Generation CH1** olarak ayarlayın. (Otomatik olarak **PA8** pini seçilecektir).
3.  **GPIO (Buton):** `Pinout View` ekranında **PC13** pinini bulun ve üzerine tıklayarak **GPIO_Input** olarak seçin.
    *   *Not: Nucleo kartlarında bu pinde harici pull-up direnci bulunur, bu nedenle CubeMX GPIO ayarlarında "No pull-up and no pull-down" bırakılabilir. Buton **Active Low** (basıldığında 0) çalışır.*
4.  **GPIO (LED):** **PA5** pinini (LD2) **GPIO_Output** olarak seçin.

### 5.2. Clock Tree ve CSS Ayarları
`Clock Configuration` sekmesine geçin:
1.  **HSE Input:** `24 MHz` değerini girin.
2.  **CSS Aktif Etme:** Diyagramda HSE girişinin hemen sağında veya PLL giriş mux'ının yanında bulunan küçük **CSS** butonuna/kutucuğuna tıklayarak mavi (aktif) hale getirin.
    *   *Not: Eğer buton görünmüyorsa, HSE'nin bir kaynak olarak seçildiğinden emin olun.*
3.  **PLL Ayarları:**
    *   **PLL Source:** `HSE` seçin.
    *   **PLLM:** `/6`
    *   **PLLN:** `*85`
    *   **PLLR:** `/2`
4.  **SYSCLK Source:** `PLLCLK` seçin.
5.  **Sonuç:** HCLK, PCLK1 ve PCLK2 değerlerinin **170 MHz** olduğunu doğrulayın.

---

## 6. ⚙️ AŞAMA 2: Timer ve PWM Matematiği

TIM1 yapılandırma ekranında alt kısımda bulunan **Parameter Settings** sekmesine girin ve aşağıdaki gruplar altında belirtilen değerleri ayarlayın:

| Alt Menü (CubeMX) | Parametre | Değer | Açıklama |
| :--- | :--- | :--- | :--- |
| **Counter Settings** | **Prescaler (PSC)** | `169` | 170MHz / (169+1) = 1MHz taban frekansı |
| **Counter Settings** | **Counter Period (ARR)** | `1` | 1MHz / (1+1) = 500kHz PWM frekansı |
| **PWM Generation CH1** | **Pulse (CH1)** | `1` | Duty Cycle belirler (1 / 2 = %50) |

### 🧠 Hesaplama Formülü:
$$f_{PWM} = \frac{f_{TIM\_CLK}}{(PSC+1) \times (ARR+1)}$$
$$f_{PWM} = \frac{170,000,000}{(169+1) \times (1+1)} = \frac{170,000,000}{340} = 500,kHz$$

---

## 7. 💻 AŞAMA 3: Yazılım Kodlaması

### 7.1. `main.c` Dosyası
Sonsuz döngüden hemen önce PWM sinyalini başlatın ve buton kontrolünü ekleyin:

```c
/* USER CODE BEGIN 2 */
// 1. PWM sinyalini (PA8) aktif et
HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_1);
/* USER CODE END 2 */

/* USER CODE BEGIN WHILE */
while (1)
{
    // 2. Mavi butona basıldı mı kontrol et (PC13 genelde Active Low'dur)
    if (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == GPIO_PIN_RESET)
    {
        // 💥 FAULT SİMÜLASYONU: Saati boz ve HSI'ya düşür
        HAL_RCC_DeInit(); 
        
        // Bu noktadan sonra CSS tetiklenecek ve NMI_Handler çalışacaktır
    }
    /* USER CODE END WHILE */
}
```

> [!TIP]
> **GPIO Ayarlarını Kodda Görme:**
> Yaptığınız GPIO ayarlarının (Pull-up/Pull-down vb.) koda nasıl yansıdığını görmek için `main.c` içindeki `MX_GPIO_Init` fonksiyonuna bakabilirsiniz. Örneğin PC13 için:
> ```c
> GPIO_InitStruct.Pin = GPIO_PIN_13;
> GPIO_InitStruct.Mode = GPIO_MODE_INPUT;
> GPIO_InitStruct.Pull = GPIO_NOPULL; // Ayar buradadır
> HAL_GPIO_Init(GPIOC, &GPIO_InitStruct);
> ```


### 7.2. `stm32g4xx_it.c` Dosyası
NMI kesmesi içinde hatayı yakalayın ve LED ile bildirin. CubeIDE tarafından oluşturulan `NMI_Handler` fonksiyonu içindeki `USER CODE BEGIN NonMaskableInt_IRQn 0` bloğunu kullanın:

```c
void NMI_Handler(void)
{
  /* USER CODE BEGIN NonMaskableInt_IRQn 0 */
  
  // 1. CSS (Clock Security System) kesme bayrağını kontrol et
  if (__HAL_RCC_GET_IT(RCC_IT_CSS))
  {
    // 2. Bayrağı temizle (Sistemin hatayı algıladığını onaylar)
    __HAL_RCC_CLEAR_IT(RCC_IT_CSS);

    // 3. Kullanıcıya hatayı bildir (PA5 pinindeki Yeşil LED'i yak)
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);

    // 4. Güvenlik için sistemi burada sonsuz döngüde durdur
    // (Gerçek projelerde burada kurtarma senaryosu çalıştırılır)
    while(1);
  }
  
  /* USER CODE END NonMaskableInt_IRQn 0 */
  HAL_RCC_NMI_IRQHandler();
  /* USER CODE BEGIN NonMaskableInt_IRQn 1 */

  /* USER CODE END NonMaskableInt_IRQn 1 */
}
```

> [!TIP]
> **Neden iki tane `while(1)` var?**
> Sizin yazdığınız kodun sonundaki `while(1)` saat hatası durumunda sistemi hemen durdurur. En altta CubeIDE tarafından otomatik eklenen `while(1)` ise bir "emniyet kemeri"dir; saat hatası dışındaki diğer beklenmedik NMI kesmelerinde işlemcinin boşta kalmamasını sağlar. Silmenize gerek yoktur.

> [!WARNING]
> **Akıllı Kurtarma (Smart Recovery) Uygulayacaksanız Dikkat!**
> Eğer CSS hatası tetiklendikten sonra sistemi sonsuz döngüde kilitlemek yerine, `main.c` içerisine dönüp HSE'yi yeniden başlatmayı deneyen bir "Akıllı Kurtarma" (Smart Recovery) mekanizması yazacaksanız, her iki `while(1);` döngüsünü de **kaldırmalısınız**. Aksi takdirde işlemci `NMI_Handler` içinde hapsolur ve kurtarma kodunuz hiçbir zaman çalışmaz! Örnek kullanım:
>
> ```c
> void NMI_Handler(void)
> {
>   /* USER CODE BEGIN NonMaskableInt_IRQn 0 */
>   if (__HAL_RCC_GET_FLAG(RCC_IT_CSS))
>   {
>     __HAL_RCC_CLEAR_IT(RCC_IT_CSS);
>     HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
>     // while (1); // <--- BİRİNCİ DÖNGÜYÜ SİLİN (VEYA YORUMA ALIN)
>   }
>   /* USER CODE END NonMaskableInt_IRQn 0 */
>   
>   HAL_RCC_NMI_IRQHandler();
>   
>   /* USER CODE BEGIN NonMaskableInt_IRQn 1 */
>   // while (1) { } // <--- İKİNCİ DÖNGÜYÜ DE SİLİN (VEYA YORUMA ALIN)
>   /* USER CODE END NonMaskableInt_IRQn 1 */
> }
> ```

> [!IMPORTANT]
> **Yazılımsal Reset vs Donanımsal CSS:**
> `HAL_RCC_DeInit()` fonksiyonu saat ayarlarını yazılımsal olarak sıfırlar ancak bu işlem **NMI kesmesini tetiklemez.** CSS (Saat Güvenlik Sistemi) tamamen donanımsal bir mekanizmadır ve sadece HSE kristali **fiziksel olarak durduğunda** NMI üretir. 
> 
> **Simülasyonda LED Neden Yanıyor?**
> Bu deneydeki buton simülasyonunda LED'in yanması, saatin bozulmasının bir sonucu değil; koddaki "Butona basıldıysa LED'i yak" komutunun bir sonucudur. Gerçek bir CSS olayında ise LED'i yakan kod `stm32g4xx_it.c` içerisindeki `NMI_Handler` fonksiyonunda bulunur.


---

## 8. 🔬 AŞAMA 4: Ölçüm ve Test Prosedürü

1.  **Bağlantılar:** Logic analyzer'ın `CH0` ucunu **PA8** pinine, `GND` ucunu kartın **GND** pinine bağlayın.
2.  **Başlatma:** Kodu derleyip karta yükleyin.
3.  **Normal Durum:** Logic analyzer üzerinden **500 kHz** (%50 duty) tertemiz bir kare dalga gördüğünüzü doğrulayın.
4.  **Fault Tetikleme:** Kart üzerindeki **Mavi Butona** (User Button) basın.
5.  **Gözlem:**
    *   **LD2 (Yeşil LED)** anında yanmalıdır.
    *   Logic analyzer üzerindeki sinyal frekansı aniden **~47 kHz** seviyesine düşmelidir (Çünkü sistem 16MHz HSI kaynağına geri dönmüştür).

---

## 💡 Hata Giderme (Troubleshooting)
*   **Sinyal Yok:** PA8 pininin TIM1_CH1 olarak yapılandırıldığından ve `HAL_TIM_PWM_Start` komutunun çağrıldığından emin olun.
*   **LED Yanmıyor:** Butona basıldığında `HAL_RCC_DeInit()` fonksiyonunun çağrılıp çağrılmadığını debug modunda kontrol edin.
*   **Frekans Yanlış:** Prescaler ve Period değerlerinin `0` tabanlı olduğunu unutmayın (170 için 169 yazılmalıdır).

---

## 📝 Deney Raporu Soruları
1. HSE kristali fiziksel olarak bozulursa CSS mekanizması ne kadar sürede devreye girer? (Veri sayfasını inceleyin).
2. Sistem HSI'ya düştüğünde UART iletişimi neden bozulur?
3. NMI kesmesi içerisinde neden karmaşık kodlar (printf vb.) yazılmamalıdır?

---

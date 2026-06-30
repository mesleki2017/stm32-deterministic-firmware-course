## 1. 🛡️ Hafıza Güvenliği: Stack Canary ve MPU (Teorik Ek Bilgi)

Gömülü sistemlerde (özellikle tıp, havacılık veya motor kontrolü gibi kritik alanlarda) en çok korktuğumuz şey **"sessizce gerçekleşen hatalardır."** Çünkü bir hata bağırarak (sistemi çökerterek) geliyorsa, onu bulup çözersiniz. Ama sessizce geliyorsa, sisteminiz rastgele zamanlarda çıldırır ve günlerinizi "acaba nerede hata var" diyerek heba edersiniz.

İşte **"Stack Overflow" (Yığın Taşması)** tam olarak böyle sinsi bir hatadır.

### 1.1. Stack (Yığın) Nedir ve Neden Taşar?
C dilinde bir fonksiyon çağırdığınızda veya fonksiyon içinde lokal bir değişken (örneğin `int a = 5;`) oluşturduğunuzda, bunlar bellekte **Stack** adı verilen bölgeye yerleştirilir. Fonksiyon işini bitirip kapandığında o bölge temizlenir. 

Eğer siz:
- Çok büyük diziler oluşturursanız (örnek: `int veri[1000];`),
- Bir fonksiyon kendi kendini sürekli çağırırsa (recursive/özyinelemeli fonksiyon hatası),
- Çok derin fonksiyon çağrıları yaparsanız (A fonksiyonu B'yi, B fonksiyonu C'yi, C... 50 defa),

Stack için ayrılan hafıza sınırını aşarsınız. Buna **Stack Overflow** denir.

### 1.2. MPU Yoksa Bu Neden Saptaması İmkansız Bir Hatadır?
Normal bir STM32'de (eğer önlem almadıysanız) RAM'de sınırlar sadece "kağıt üzerinde" vardır. Stack bölgesinin hemen bitişiğinde genellikle **Global Değişkenlerin** tutulduğu bölge (.bss / .data) vardır.

Eğer Stack taşarsa, işlemci size hiçbir uyarı vermez. Gider, hemen yan taraftaki global değişkenlerinizin **üzerine yazar.** 
Örneğin; sistemde `motor_hizi = 100` olan global bir değişkeniniz vardır. Stack taşıp oraya `0` yazarsa, motorunuz aniden durur. Siz de haftalarca "Motor neden durdu, koda bakıyorum her şey doğru?" diye kafayı yersiniz. Çünkü kod doğru, ama hafızadaki veri gizlice ezildi!

İşte bu sinsi hatayı "görünür" (bağırarak gelen bir hata) kılmak için iki profesyonel yöntem kullanılır:

### Yöntem 1: Stack Canary (Kömür Madenindeki Kanarya)
Eskiden madenciler zehirli gazı tespit etmek için madene yanlarında sarı bir kanarya kuşuyla inerlerdi. Gaz sızıntısı olursa ilk kanarya etkilenir ve ölürdü; madenciler de bunu görüp kaçardı.

Yazılımdaki mantık da tam olarak budur:
1. Stack alanının en sonuna (uçurumun kenarına) özel, saçma ve sizin belirlediğiniz bir değer yazarsınız. Genelde bu `0xDEADBEEF` (Ölü İnek Eti - İngilizce'de sık kullanılan bir hex esprisidir) olur.
2. Ana döngünüzde (`while(1)` içinde) sürekli olarak bu adrese bakarsınız.
3. *"Acaba `0xDEADBEEF` hala orada duruyor mu?"* diye kontrol edersiniz.
4. Eğer değer `0xDEADBEEF` değil de başka bir şeye dönüşmüşse, anlarsınız ki Stack sınırını aşıp buraya kadar taşmış ve "Kanaryayı ezmiş!". O an anlarsınız ki sistemde bir hafıza taşması var ve sistemi güvenli modda kilitlersiniz.

**Dezavantajı:** Taşma olduktan "biraz sonra" haberiniz olur. Çünkü kontrolü sadece döngü sırası geldiğinde yaparsınız.

### Yöntem 2: MPU (Memory Protection Unit) ile Donanımsal Duvar
Bu, profesyonel dünyadaki en kesin ve "hard real-time" çözümdür.
MPU, STM32'nin içindeki donanımsal bir polis memurudur. Ona kurallar verirsiniz.

Dersiniz ki: *"Ey MPU, Stack'in bittiği adresten sonraki 32-Byte'lık alana mayın döşe. Burası 'NO ACCESS' (Erişim Yasak) bölgesi."*

Bunu yaptığınız an şunlar olur:
1. Kodunuz çalışırken Stack taşmaya başlar.
2. Taşma, sizin çizdiğiniz 32 byte'lık yasak sınıra **dokunduğu o ilk mikrosaniyede**, MPU polisi düdüğü çalar!
3. Donanım anında işlemi durdurur ve sistemi **MemManage_Handler** (Hafıza Yönetimi Hatası) isimli kesmeye fırlatır.
4. Yanlış giden hiçbir global değişken ezilmez, motor hızınız bozulmaz. Sistem anında durdurulup hata moduna geçtiği için "sessiz" bir hatayı, anında tespit edilen güvenli bir hataya dönüştürmüş olursunuz.

İşte profesyonel C kodlayıcıları (özellikle havacılık ve otomotivde) **"Umarım taşmaz" demezler. "Taşarsa anında yakalarım"** derler. Bu iki yöntem bunun ispatıdır.

---

## 2. 🗺️ Mini Ders: Linker Script Nedir?

Gömülü sistemlere yeni başlayanların en çok kafasını karıştıran dosya `.ld` (Linker Script) dosyasıdır. Çünkü C koduna benzemez ve içinde tuhaf bellek adresleri bulunur.

### 2.1. Linker (Bağlayıcı) Nedir?
Siz C kodunu yazıp "Build" tuşuna bastığınızda, derleyici kodlarınızı makine diline çevirir ama **"Bu kodlar ve değişkenler çipin neresine konulacak?"** sorusunun cevabını bilmez. İşte Linker, derleyicinin **Harita Mühendisidir**. `.ld` dosyasına bakarak hangi değişkenin RAM'de hangi adrese, hangi kodun Flash'ta hangi adrese yerleşeceğine karar verir.

### 2.2. Neden RAM Adreslerini Biz Belirliyoruz?
Çünkü standart bir C programında (örneğin bilgisayarınızda) Windows/Linux işletim sistemi hafızayı sizin yerinize yönetir. Ama mikrokontrolcülerde (STM32) işletim sistemi yoktur! İşlemciye RAM'in nerede başladığını, nerede bittiğini, donanımsal Stack'in hangi adresten büyümesi gerektiğini harita üzerinde çizerek **sizin** söylemeniz gerekir.

### 2.3. ORIGIN ve LENGTH Ne Demek?
* **ORIGIN:** Bir bellek bölgesinin (örneğin RAM) başlangıç adresidir. STM32G4 serisinde RAM genellikle `0x20000000` adresinden başlar.
* **LENGTH:** O bellek bölgesinin boyutudur (örneğin 112KB).
Linker bu ikisine bakarak "Tamam, RAM `0x20000000`'da başlıyor ve 112KB yerim var" der. Stack'i de genellikle `ORIGIN + LENGTH` formülüyle RAM'in **en sonuna** (çatı katına) yerleştirir.

### 2.4. Sembol Nedir ve Neden C Kodundan `extern` ile Erişiyoruz?
Linker dosyasında oluşturduğumuz `__StackGuard` veya `__StackCanary` gibi isimler birer **Sembol (Symbol)** olarak adlandırılır. 
* Bunlar C dilindeki gibi bellekte yer kaplayan **gerçek değişkenler değildir**. Sadece o adrese verilmiş **isim etiketleridir**.
* Bu etiketleri C kodu içinde kullanabilmek (örneğin MPU duvarını tam o adrese kurabilmek) için C derleyicisine şunu söylememiz gerekir: *"Ey derleyici, `__StackCanary` diye bir şey var ama arama, o burada (C dosyalarında) değil, Linker dosyasında dışarıdan (`extern`) gelecek bir adres etiketi."* İşte bu yüzden bu sembolleri C içine çekerken `extern uint32_t` kelimesini kullanırız.

---

## 3. 🔬 AŞAMA 5: Profesyonel MPU ve Canary Koruması (Adım A)

Bu aşamada endüstri standartlarına uygun olarak Stack (Yığın) boyutunu Linker dosyasında kesinleştireceğiz, hizalı (aligned) bir MPU bariyeri kuracağız ve ek bir güvenlik olarak Stack Canary yerleştireceğiz.

**🏗️ Fiziksel Hafıza (RAM) Haritası:**

Bu mimarinin çalışabilmesi için RAM'i şu şekilde katmanlara ayırıyoruz:

```text
0x20018000  <-- __StackTop (RAM'in En Üstü)
+-----------------------------------+
|                                   |
|           STACK (Yığın)           |
|       (Aşağı doğru büyür ↓)       |
|                                   |
+-----------------------------------+ <-- __StackLimit
|          CANARY (Şifre)           |
+-----------------------------------+ <-- __StackCanary
|       MPU GUARD (Yasak Bölge)     |
+-----------------------------------+ <-- __StackGuard
|                                   |
|          GLOBALS / HEAP           |
|       (Yukarı doğru büyür ↑)      |
|                                   |
+-----------------------------------+
0x20000000  <-- RAM'in Başlangıcı
```

*(Önemli Not: Yığın (Stack) aşağıya doğru, yani azalan adreslere doğru büyür. Canary şifremiz, C kodu içinden sürekli okuyup kontrol edebilmemiz için erişilebilir bölgededir. Guard (Duvar) ise MPU ile kilitlenmiş, asla erişilemez (NO_ACCESS) donanımsal yasak bölgedir.)*

### 3.1. `STM32G491RETX_FLASH.ld` (Linker) Dosyasına Eklenecekler

#### ⚠️ ÖNEMLİ: Orijinal Linker Script Yapısı
Dosyayı açmadan önce, mevcut `.ld` dosyasının yapısını anlamak kritiktir. Tipik bir STM32CubeIDE Linker script şu şekildedir:

```ld
/* Highest address of the user mode stack */
_estack = ORIGIN(RAM) + LENGTH(RAM);
_Min_Heap_Size  = 0x200;
_Min_Stack_Size = 0x400;
```

**Bu kısmın tamamını** bulup aşağıdaki yeni blokla değiştirin:

```ld
/* =========================================================================
   YENİ PROFESYONEL HAFIZA (RAM) HARİTASI
   ========================================================================= */

/* 1. Sistem gereksinimlerimizi baştan belirliyoruz */
_Min_Heap_Size  = 0x200;  /* Dinamik hafıza (malloc vb.) için ayırdığımız minimum alan */
_Min_Stack_Size = 0x400;  /* Lokal değişkenler ve fonksiyon çağrıları için 1 KB'lık Yığın Alanı */

/* 2. GÜVENLİK KONTROLÜ: Boyutlar RAM'i aşıyor mu? 
   (DİKKAT: Değişkenler tanımlandıktan SONRA kontrol edilmelidir!) */
ASSERT((_Min_Stack_Size + _Min_Heap_Size) <= LENGTH(RAM), "HATA: Heap ve Stack toplamı fiziksel RAM kapasitesini aşıyor!");

/* 3. Stack'in tepe noktası: RAM'in en son adresi (Stack buradan aşağı doğru büyür) */
__StackTop    = ORIGIN(RAM) + LENGTH(RAM);

/* 4. DONANIMSAL KORUMA DUVARI (MPU GUARD)
   Duvarı Stack'in ulaşabileceği en alt sınıra koyuyoruz. 
   Stack taşıp bu sınıra değdiği an MPU donanımı düdüğü çalacak! */
__StackGuard  = __StackTop - _Min_Stack_Size;

/* 5. YAZILIMSAL GÜVENLİK (CANARY)
   Kanaryayı, MPU duvarının hemen BİR ADIM ÜSTÜNE (32 byte üstüne) koyuyoruz.
   Böylece MPU duvarı Canary'i yutmaz, Canary güvenle okunabilir. */
__StackCanary = __StackGuard + 32;

/* 6. GERÇEK STACK SINIRI
   Uygulamamızın verilerinin yazılacağı en alt sınır Canary'nin de üstünden başlar. */
__StackLimit  = __StackCanary + 4;

/* Geriye uyumluluk için standart CubeIDE sembolünü koruyoruz */
PROVIDE(_estack = __StackTop);
```

#### 📐 Stack Boyutlandırma Formülü (Pratik Rehber)

Projeniz için uygun Stack boyutunu hesaplamak için aşağıdaki formülü kullanın:

```
_Min_Stack_Size = (Maksimum Fonksiyon Çağrısı Derinliği × 32) 
                + (Tüm Lokal Dizilerin Toplamı Boyutu)
                + (Güvenlik Marjı: 256-512 Byte)
```

**Örnek Hesaplama:**
- Maksimum çağrı derinliği: 10 fonksiyon (A→B→C→...→J)
- Her fonksiyonun ortalama lokal değişkenleri: ~20 Byte
- En büyük lokal dizi: `int sensor_buffer[100]` = 400 Byte

Hesap: `(10 × 32) + 400 + 256 = 320 + 400 + 256 = 976 Byte`

**Sonuç:** Minimum 0x400 (1024 Byte) yetecek, ancak güvenlik için 0x800 (2048 Byte) önerilir.

#### 🧠 Binary Maskeleme Tekniği Derinlemesine

Linker dosyası veya C kodunda göreceğiniz `& ~(GUARD_SIZE - 1)` ifadesi ilk bakışta kara büyü gibi görünse de, mikrodenetleyici programcılığında çok yaygın bir **donanım hizalama (Hardware Alignment)** tekniğidir.

**Neden Gerekli?**
- MPU donanımı, kendisine verilen bellek adresinin **kesinlikle 32'nin tam katı** (hizalı) olmasını şart koşar
- Aksi halde MPU yanlış adreslerde duvar kurup sistemin diğer bölgelerine zarar verebilir

**Nasıl Çalışır? (İkili Matematik)**

| Adım | İşlem | Sonuç |
|------|-------|-------|
| 1 | `GUARD_SIZE = 32` | `32 (0x20)` |
| 2 | `32 - 1 = 31` | `31 (0x1F)` |
| 3 | İkili gösterim | `31 = 0001 1111` |
| 4 | `~(NOT işlemi)` | `~0x1F = 0xFFFFFFE0 = 1110 0000` |
| 5 | `0x20000013 & 0xFFFFFFE0` | Son 5 bit sıfırlanır |
| 6 | Sonuç | `0x20000000` (32'nin tam katı!) |

**Pratik Örnek:**
```c
uint32_t adresi = 0x20000013;  // ❌ 32'nin katı DEĞİL
uint32_t hizali = adresi & ~31; // ✅ 0x20000000 (32'nin tam katı)
```

---

### 3.2. `main.c` Dosyasına Eklenecekler

> [!IMPORTANT]
> **CubeMX Ayarı (ÖNCELİKLE YAPILMASI GEREKEN):**
> 
> 1. Projenizin `.ioc` (CubeMX Konfigürasyon) dosyasını STM32CubeIDE içinde açın
> 2. Sol menüden **System Core** grubunu genişletin
> 3. **NVIC** sekmesine tıklayın
> 4. Açılan pencerede **Interrupt Table** bölümüne scroll yapın
> 5. Listeden **"Memory management fault"** satırını bulun
> 6. Sol tarafındaki **Enabled** sütununda checkbox'ı işaretleyin ✅
> 7. **Ctrl+S** ile kaydedin ve CubeMX otomatik olarak `stm32g4xx_it.c` dosyasını güncelleyecektir
> 
> **Adımlar Görüntü Tanımlaması:**
> - NVIC penceresi genellikle sağ panel üst kısmında yer alır
> - Interrupt listesi alfabetik sırayla dizilir
> - "Memory management" harfi 'M' ile başlayan satırların ortasında bulunur
> - Checkbox işaretlenince satırın arka plan rengi değişir (genellikle gri → beyaz)

**A. Tanımlamalar ve MPU/Canary Konfigürasyonu:**
`/* USER CODE BEGIN 0 */` bölgesine şu kodları ekleyeceğiz:

```c
/* USER CODE BEGIN 0 */
// --- HAFIZA GÜVENLİĞİ TANIMLAMALARI ---
#define STACK_CANARY 0xDEADBEEF // Yığının sonuna koyacağımız özel şifre (Ölü İnek Eti espirisi)
#define GUARD_SIZE   32         // MPU Donanım duvarımızın kalınlığı (32 Byte - Cortex-M mimarisine uygundur)

// Linker (.ld) dosyasında fiziksel olarak ayırdığımız bölgelerin adreslerini C koduna çekiyoruz.
// DİKKAT: Bunlar gerçek RAM değişkenleri değildir, Linker'ın oluşturduğu donanımsal adres sembolleridir.
extern uint32_t __StackGuard;   // MPU duvarının kurulacağı adres
extern uint32_t __StackCanary;  // Şifrenin yazılacağı adres

// 1. CANARY YERLEŞTİRME FONKSİYONU
// Sistemin başında şifremizi tehlike sınırına yazıyoruz.
void Stack_Canary_Init(void)
{
    *((uint32_t*)&__StackCanary) = STACK_CANARY;
}

// 2. SİNSİ HATA KONTROLCÜSÜ (Yazılımsal Kontrol)
// Her döngüde şifrenin bozulup bozulmadığını kontrol eder.
void Stack_Check(void)
{
    if (*((uint32_t*)&__StackCanary) != STACK_CANARY)
    {
        // EĞER KOD BURAYA GİRERSE: Stack sınırı aşmış ve şifremizi ezmiş demektir!
        while(1) {
            HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5); // Yeşil LED'i yakıp söndür
            
            // ÇOK KRİTİK BİLGİ: Sistem çöktüğünde SysTick Timer'ı durmuş olabilir.
            // Bu yüzden burada asla HAL_Delay() kullanılamaz, sonsuz beklemede takılı kalır.
            // Bunun yerine kaba bir 'for' döngüsü ile işlemciyi meşgul ederek gecikme yaratıyoruz.
            for(volatile int i=0; i<50000; i++); 
        }
    }
}

// 3. İNTİHAR FONKSİYONU (TEST İÇİN)
// Sistemi kasten çökertmek için kendi kendini çağıran fonksiyon.
// "__attribute__((noinline))" : Derleyicinin (Optimizer) bu gereksiz fonksiyonu silmesini zorla engeller.
__attribute__((noinline)) void Recursive_Test(void)
{
    volatile int dummy_array[50] = {0}; // Her çağırılışta RAM'den 200 Byte çalan dizi.
    
    // Optimizer'ın "bu dizi kullanılmıyor, sileyim bari" dememesi için 
    // değerini okuyup yapay bir işlem (++ operatörü) yapıyoruz.
    dummy_array[0]++; 
    
    Recursive_Test(); // Tekrar çağır (Sonsuz çöküş)
}

// 4. DONANIMSAL KORUMA DUVARI (MPU) AYARI
void MPU_Config(void)
{
    MPU_Region_InitTypeDef MPU_InitStruct = {0};

    HAL_MPU_Disable(); // Kurulum yaparken MPU geçici olarak kapatılmalıdır.

    // Duvarı, Linker dosyasında sadece MPU için özel olarak ayırdığımız '__StackGuard' adresine kuruyoruz.
    // Adresin donanımsal olarak tam hizalı (32'nin katı) olması için bitwise (bitsel) bir yuvarlama yapıyoruz.
    uint32_t base = ((uint32_t)&__StackGuard) & ~(GUARD_SIZE - 1);

    MPU_InitStruct.Enable = MPU_REGION_ENABLE;
    MPU_InitStruct.Number = MPU_REGION_NUMBER0;  // ⚠️ NOT: Bu projedeki ilk MPU bölgesidir (0). 
                                                  //    Eğer başka donanımsal korumalar eklenirse, 
                                                  //    bu numarayı (1, 2 vb.) artırın çakışması önlemek için.
    MPU_InitStruct.BaseAddress = base; 
    MPU_InitStruct.Size = MPU_REGION_SIZE_32B; // Duvar 32 Byte
    MPU_InitStruct.AccessPermission = MPU_REGION_NO_ACCESS; // EN ÖNEMLİSİ: Buraya Okuma/Yazma KESİNLİKLE YASAK!
    
    MPU_InitStruct.SubRegionDisable = 0x0;
    MPU_InitStruct.TypeExtField = MPU_TEX_LEVEL0;
    MPU_InitStruct.DisableExec = MPU_INSTRUCTION_ACCESS_DISABLE;
    MPU_InitStruct.IsShareable = MPU_ACCESS_NOT_SHAREABLE;
    MPU_InitStruct.IsCacheable = MPU_ACCESS_NOT_CACHEABLE;
    MPU_InitStruct.IsBufferable = MPU_ACCESS_NOT_BUFFERABLE;

    HAL_MPU_ConfigRegion(&MPU_InitStruct);
    
    // MPU_PRIVILEGED_DEFAULT: MPU ile kural (yasak) tanımlamadığımız diğer tüm bellek adreslerine 
    // sistemin varsayılan ayrıcalıklı (privileged) erişimine izin ver demektir.
    // (Bunu demezsek kurmadığımız diğer tüm RAM ve Flash bölgelerine de erişim kapanır!)
    HAL_MPU_Enable(MPU_PRIVILEGED_DEFAULT); // Ayarlar bitti, polisi göreve başlat.
}
/* USER CODE END 0 */
```

**B. Başlatma Sırası:**
`main()` fonksiyonunda, `HAL_Init()` sonrasında ve `SystemClock_Config()` öncesinde (veya sonrasında):

```c
int main(void)
{
  HAL_Init();

  /* USER CODE BEGIN Init */
  
  // DONANIMSAL KESME AYARI:
  // Eger MPU duvarına çarpılırsa, sistemin anlaşılmaz bir HardFault'a düşmek yerine 
  // direkt MemManage kesmesine gitmesi için bu bit'i aktif ediyoruz.
  // (CubeMX üzerinden aktif edilse dahi kodla bunu perçinlemek en güvenli yöntemdir).
  SCB->SHCSR |= SCB_SHCSR_MEMFAULTENA_Msk;
  
  SystemClock_Config();
  MX_GPIO_Init();

  MPU_Config();        // Polisi duvarın başına koy
  Stack_Canary_Init(); // Şifreyi duvara yakın bir yere yaz
  
  /* USER CODE END Init */

  while (1)
  {
  }
}
```

**C. Buton Kontrolü ve Canary Kontrolü (While Döngüsü):**
Sonsuz döngü `while(1)` içindeki eski kodu silip yerine aşağıdaki kodu ekleyeceğiz:

```c
    /* USER CODE BEGIN WHILE */
    while (1)
    {
        // 1. Her döngü turunda "Acaba stack sınırındaki şifre (Kanarya) bozulmuş mu?" diye bakarız.
        Stack_Check();

        // 2. Mavi Buton (PC13) Kontrolü. Buton basıldığında değeri '0' (RESET) olur.
        if (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == GPIO_PIN_RESET)
        {
            // Butona ilk basıldığı anın saatini kaydettik (Milisaniye cinsinden)
            uint32_t press_start = HAL_GetTick();
            
            // Kullanıcı butondan parmağını ÇEKMEDİĞİ SÜRECE bu döngüde bekleriz
            while(HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == GPIO_PIN_RESET)
            {
                // Mevcut zamandan, ilk basılma zamanını çıkartarak geçen süreyi buluyoruz.
                // Eğer buton 1000 ms (1 saniye) boyunca bırakılmazsa:
                if ((HAL_GetTick() - press_start) >= 1000)
                {
                    // 💥 UZUN BASIM ALGILANDI: MPU TESTİ!
                    // Sistemi bilerek çökertecek fonksiyonu çağırıyoruz. 
                    // İşlemci buradan öteye gidemeyecek ve MPU engeline çarpıp MemManage fault oluşacak.
                    Recursive_Test(); 
                }
            }
            
            // Eğer kod buraya ulaşabildiyse, yukarıdaki döngüden çıkmışız demektir.
            // Yani kullanıcı butonu 1 saniye dolmadan ÖNCE bırakmış (Kısa Basım).
            
        }
        else
        {
            // Butona hiç basılmıyorsa (Normal çalışma durumu)
            // Akıllı Kurtarma (Smart Recovery) Kodları Burada Çalışmaya Devam Eder...
        }
    /* USER CODE END WHILE */
```

### 3.3. `stm32g4xx_it.c` Dosyasına Eklenecekler

**MemManage_Handler Güncellemesi:**
Yığın taştığında donanımsal duvarımız (MPU) hatayı yakalar ve buraya düşürür.

```c
void MemManage_Handler(void)
{
  /* USER CODE BEGIN MemoryManagement_IRQn 0 */
  
  // İşlemci "NO ACCESS" verdiğimiz o 32-Byte'lık alana değdiği milisaniyede
  // her işi gücü bırakıp kendini bu kesmenin (interrupt) içine atar.
  // Bu bir donanımsal korumadır. Artık stack taşması etrafa zarar veremez.

  while (1)
  {
      // Sistemin bu hataya düştüğünü dışarıdan gözlemleyebilmek için
      // Yeşil LED'i orta hızda sürekli yakıp söndürüyoruz.
      HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5); 
      
      // HAL kütüphanesinin zamanlayıcısı (SysTick) bu hatada durabileceği için
      // HAL_Delay yerine boş bir 'for' döngüsüyle kaba bir gecikme yapıyoruz.
      for(volatile int i=0; i<200000; i++); 
  }
  /* USER CODE END MemoryManagement_IRQn 0 */
  while (1)
  {
  }
}
```

### 3.4. Beklenen Derleme Uyarıları (Warnings)

Projeyi derlediğinizde (Build) derleyicinin (GCC) çok akıllı olmasından dolayı iki adet sarı uyarı (warning) alacaksınız. **Bunlar hata değildir, kasıtlı yaptığımız işlemlerin sonucudur:**

1. `warning: variable 'dummy_array' set but not used`
   * **Sebebi:** Biz `dummy_array` dizisini sadece RAM'i (Stack) hızlıca şişirmek ve hafızayı bitirmek için oluşturduk. İçindeki veriyi hiçbir hesaplamada okuyup kullanmadığımız için derleyici "Bu dizi gereksiz, kullanmıyorsun" diyerek bizi uyarır. (Zaten sabotaj amacımız da tam olarak budur!)
2. `warning: infinite recursion detected`
   * **Sebebi:** `Recursive_Test()` fonksiyonu kendi kendini bir bitiş şartı olmadan sonsuza kadar çağırır. Derleyici bizi "Bu fonksiyon sistemi sonsuz bir döngüye sokup çökertecek" diye uyarır. MPU donanımını test etmek için tam olarak yapmak istediğimiz şey zaten sistemi kasten çökertmektir. 

*(Not: Profesyonel dünyada sarı uyarılara yer yoktur. Ancak bu bir güvenlik testi (Penetrasyon testi gibi) olduğu için derleyicinin uyarılarını bilerek göz ardı ediyoruz.)*

---

## 4. 🎯 Deneyin Sonucu: Ne Göreceğiz ve Ne Öğreneceğiz?

Kodları yükleyip kartı çalıştırdığınızda yaşayacağınız tecrübe, endüstriyel gömülü sistem mühendisliğinin temelini oluşturur.

### 👁️ Neler Göreceksiniz? (Fiziksel Sonuç)
1. Kart normal çalışırken hiçbir sorun olmayacak.
2. Mavi butona **1 saniye boyunca** basılı tuttuğunuzda, içerideki `Recursive_Test()` fonksiyonu tetiklenecek ve RAM'i son hızla doldurmaya başlayacak.
3. Yığın (Stack) büyüyüp, Linker'da kurduğumuz **MPU Duvarına** (`__StackGuard`) dokunduğu o ilk mikrosaniyede donanım düdüğü çalacak!
4. Sistem rastgele çökmek yerine, bizim yazdığımız `MemManage_Handler` içine düşecek ve **Yeşil LED çok hızlı bir şekilde yanıp sönmeye başlayacak**. 

### 🐞 Gerçek Öğrenme: Adım Adım Debug (Hata Ayıklama) Pratiği
Bu deney sadece "kodu kopyala, yapıştır ve LED'in yanmasını izle" deneyi **değildir**. Gömülü sistemlerde gerçek "Aha!" anı IDE içindeki hata ayıklama araçlarını kullandığınızda yaşanır. STM32CubeIDE (veya kullandığınız IDE) üzerinden şu adımları mutlaka uygulayın:

**Adım 1: Breakpoint (Kesme Noktası) Koyma**
* **Nasıl Yapılır:** `stm32g4xx_it.c` dosyasını açın. `MemManage_Handler` fonksiyonunun içindeki `while (1)` satırının solundaki gri boşluğa çift tıklayarak mavi bir nokta (Breakpoint) koyun. Ardından yukarıdaki "Böcek" butonuna basarak kodu Debug modunda başlatın.
* **Ne İşe Yarar:** Sistem MPU duvarına çarpıp çöktüğünde işlemci tam o satırda zamanı durduracaktır.
* **Neden Yapıyoruz:** Olay yerini (sistemin çöktüğü o ilk mikrosaniyeyi) dondurup suç mahallini inceleyebilmek için.

**Adım 2: Memory View (Hafıza Penceresi) ile Canary'i İzleme**
* **Nasıl Yapılır:** Kod Debug modunda çalışırken IDE'den *Window > Show View > Memory Browser* sekmesini açın. Arama kutusuna `&__StackCanary` yazıp Enter'a basın.
* **Ne Göreceksiniz:** O adreste `DEADBEEF` yazısını göreceksiniz.
* **Neden Bakıyoruz:** Butona basıp sistemi çökertmeden önce şifremizin RAM'de sapasağlam durduğunu kanıtlamak için. (Butona 1 saniye basıp sistem çökerek Breakpoint'te durduğunda buraya tekrar bakarsanız, şifrenin ezilip çöp verilere dönüştüğünü kendi gözlerinizle göreceksiniz!)

**Adım 3: Call Stack (Çağrı Yığını) Analizi**
* **Nasıl Yapılır:** Butona basılı tutup sistemi çökertin. Kod `MemManage_Handler` içindeki Breakpoint'te durduğunda, sol üstteki *Debug* penceresine (veya *Window > Show View > Debug*) bakın.
* **Ne Göreceksiniz:** İşlemcinin o anki hataya nereden geldiğini gösteren hiyerarşik bir liste göreceksiniz. Listenin en tepesinde `MemManage_Handler`, onun altında ise yüzlerce kez alt alta çağrılmış `Recursive_Test()` zincirini göreceksiniz.
* **Neden Bakıyoruz:** Cihazların rastgele çöktüğü durumlarda "Sistemi kim çökertti?" sorusunu cevaplamak için. Call Stack, size cinayet silahını (Recursive_Test) anında gösterir.

**Adım 4: SP (Stack Pointer) Register'ını İnceleme**
* **Nasıl Yapılır:** *Window > Show View > Registers* penceresini açın. Oradaki `General Purpose Registers` altında `SP` (R13) değerini bulun.
* **Ne Göreceksiniz:** `SP` değerindeki hex adresin, Linker dosyasında tanımladığımız `__StackGuard` (MPU sınırı) adresine kadar inmiş olduğunu göreceksiniz.
* **Neden Bakıyoruz:** İşlemcinin donanımsal yığınının (Stack) gerçekten de aşağıya (düşük adreslere) doğru büyüdüğünü ve tam MPU duvarına çarptığı an donanım tarafından kilitlendiğini matematiksel olarak ispatlamak için.

### 🧠 Ne Öğrenmiş Oldunuz? (Teknik Kazanım)
- **Hafıza Mimarisi:** Yazılımların donanım (RAM) üzerinde nasıl fiziksel bölgelere (Linker Script ile) ayrıldığını öğrendiniz.
- **Donanımsal Koruma:** MPU (Memory Protection Unit) ile bir bellek bölgesine "Mayın Döşemeyi" ve erişim yasağı (NO_ACCESS) koymayı öğrendiniz.
- **Yazılımsal Koruma:** MPU'yu aşabilecek ihtimallere karşı, sınır hattına "Stack Canary" (Özel Şifre) yerleştirmeyi ve bu şifrenin bütünlüğünü doğrulamayı öğrendiniz.

### 💡 "AHA!" Anı (Neden Çok Önemli Bir Şey Öğrendiniz?)
Standart veya hobi seviyesi kodlamada (örn. Arduino), bellek taştığında cihaz genellikle **rastgele anlarda kilitlenir, donar veya motorları tehlikeli şekilde açık bırakarak** reset atar. Bir geliştirici olarak bu hatanın nerede olduğunu bulmak için kodun her yerine `printf` yazarak **günlerinizi, hatta haftalarınızı** harcarsınız.

Bu deneyle birlikte gerçek bir "Senior" (Kıdemli) gömülü sistem mühendisinin felsefesini öğrendiniz: **"Sistemin hata yapmamasını umut etme. Hata yapıldığında, hatayı olduğu o ilk nanosaniyede yakala ve sistemi kontrollü, güvenli bir duruma (Fail-Safe) geçir."** Artık sessiz ve sinsi hataları, bağırarak gelen, kolayca tespit edilebilir hatalara dönüştürme gücüne sahipsiniz. Bu, otomotiv (ISO 26262) ve havacılık (DO-178C) yazılım standartlarının temel felsefesidir.

---

## 5. 📖 Terimler Sözlüğü

Bu eğitimde geçen bazı ileri seviye gömülü sistem terimlerinin, akılda kalıcı ve öğrenci dostu kısa açıklamaları:

* 👮 **MPU (Memory Protection Unit / Hafıza Koruma Birimi):** İşlemcinin içinde yaşayan donanımsal bir polis memurudur. Görevi "Şuraya girilebilir, buraya girilemez" şeklinde kurallar koymaktır. Bir kod yasaklı bir adrese (örneğin sizin NO_ACCESS dediğiniz yere) girmeye çalışırsa MPU anında düdüğü çalar ve sistemi kilitler.

* 📚 **Stack (Yığın):** C dilinde fonksiyonların kendi içinde kullandığı geçici değişkenlerin (örneğin `int a = 5;`) ve "Bu fonksiyon bitince nereye dönecektim?" bilgisinin saklandığı geçici karalama defteridir. Fonksiyon bitince o sayfa yırtılıp atılır (temizlenir). Cortex-M mimarisinde yüksek adresten düşük adrese doğru büyür.

* 💥 **Stack Overflow (Yığın Taşması):** Geçici karalama defterinizin (Stack) sayfasının bitip, masadaki diğer önemli evrakların (örneğin global değişkenlerin) üzerine taşarak onları ezmesi/bozması durumudur. Sistemin rastgele kilitlenmesine sebep olan ve bulunması en zor hatalardan biridir.

* 🐦 **Stack Canary (Kanarya):** Uçurumun kenarına bıraktığınız bir test nesnesidir (örn: `0xDEADBEEF` şifresi). Tıpkı eski madencilerin zehirli gazı tespit etmek için madene kanarya kuşu indirmesi gibi, eğer bellek taşarsa önce bu şifre ezilir. Siz de şifrenin bozulduğunu sürekli kontrol ederek "Eyvah, taşma var!" dersiniz.

* 🗺️ **Linker Script (`.ld` dosyası):** Derleyicinin harita mühendisidir. Yazdığınız C kodlarının, global değişkenlerin ve Stack gibi ayırdığınız alanların RAM ve Flash üzerinde **fiziksel olarak hangi adreslere** yerleştirileceğini belirleyen master plandır.

* 🚨 **MemManage (Memory Management Fault):** MPU polisinin kestiği ceza fişidir. MPU'nun "Girilemez" dediği bir adrese kod tarafından erişilmeye çalışıldığında, işlemci yaptığı her işi bırakıp doğrudan bu hatanın (kesmenin) içine atlar ve etrafa zarar verilmesini engeller. 

* ☠️ **HardFault:** İşlemcinin "Ben artık ne yapacağımı bilemiyorum, sistem feci şekilde çöktü" dediği ölümcül hataların toplandığı son duraktır. Özel bir önlem almazsanız (MemManage kesmesini açmazsanız) her türlü bellek hatası buraya düşer ve hatanın gerçek sebebini bulmak işkenceye dönüşür.

* ⏱️ **SysTick:** İşlemcinin kalp atışıdır (zamanlayıcısıdır). `HAL_Delay()` gibi fonksiyonlar bu kalp atışını sayarak zaman tutar. Ancak sistem çok kritik bir donanım hatasına (Fault) düştüğünde işlemcinin kalbi durabilir. Bu yüzden çökme sonrası (Fault Handler içinde) `HAL_Delay()` kullanılamaz, kaba bir `for` döngüsü ile işlemci oyalanır.

* 🎩 **Privileged / Unprivileged Access (Ayrıcalıklı / Kısıtlı Erişim):** Gömülü sistemlerde bazı kodların (İşletim sistemi veya çekirdek kodları) her şeye yetkisi vardır (Privileged). Bazı uygulamaların (Unprivileged) ise yetkileri kısıtlanmıştır. MPU ayarlarındaki `MPU_PRIVILEGED_DEFAULT` seçeneği, "Benim özel kural yazmadığım diğer RAM ve Flash bölgelerine sistemin ayrıcalıklı kodları erişmeye devam edebilsin" demektir. (Aksi halde işlemci her şeye kör olur ve sistem baştan çöker.)

---

## 6. 🛠️ Sorun Giderme (Zaman Hırsızları)

Bu deneyde öğrencilerin en çok vakit kaybettiği kritik noktalar ve "Neden?" sorularının cevapları aşağıdadır:

1.  **⚠️ Linker Script (.ld) Sentaks Hataları:**
    *   **Belirti:** Derleme sırasında kırmızı hata mesajları. Genellikle şuna benzer: `arm-none-eabi-ld: ./STM32G491RETX_FLASH.ld:110: syntax error`.
    *   **Teşhis:** Hata mesajındaki satır numarasına (örn: 110) gidin. Bir önceki satırda noktalı virgül (`;`) unutulmuş veya parantez kapatılmamış olabilir.
    *   **Çözüm:** Satır satır kopyalamak yerine blok olarak kopyalayın. Parantez ve küme ayraçlarının kapalı olduğundan emin olun. **Linker script dosyasında boşluk ve indentation çok önemlidir.**

2.  **⚠️ NVIC'ta MemManage Fault'u Aktif Etmemek:**
    *   **Belirti:** Stack taştığında sistem sessizce `HardFault_Handler`'a düşer, MPU tetiklenmez.
    *   **Teşhis:** Debug penceresindeki Call Stack'i inceleyince `HardFault_Handler` göreceksiniz.
    *   **Çözüm (İki Adımlı):**
        *   **1. CubeMX:** `NVIC` sekmesinde `Memory Management Fault` satırını bulun ve `Enabled` işaretleyin. Kaydedin.
        *   **2. Kod:** `SCB->SHCSR |= SCB_SHCSR_MEMFAULTENA_Msk;` satırını `main()` içine ekleyin.
    *   **Soru:** "İkisini de yapmalı mıyım?" **Evet.** CubeMX bir kez kod üretir, ancak elle yazmanız, bu bitin sistemin başlatılması sırasında kesinlikle aktif olduğundan emin olmanızı sağlar.

3.  **⚠️ `MPU_Config()` Çağrısının Unutulması:**
    *   **Belirti:** Butona basıldığında yeşil LED yanmaz, taşma yakalanmaz, sistem normal devam eder.
    *   **Teşhis:** `main()` içinde `MPU_Config();` satırı yok, veya yorum satırı içinde kalıp çalışmıyor.
    *   **Çözüm:** `HAL_Init()` sonrasında `SystemClock_Config()` sonrasında `MPU_Config();` ve `Stack_Canary_Init();` satırlarını eklediğinizden emin olun. Fonksiyonu tanımlamak yetmez, işlemcinin ilk açılışında polisi (MPU) göreve başlatmanız gerekir.

4.  **⚠️ Fault Handler İçinde `HAL_Delay` Kullanımı:**
    *   **Belirti:** Hata anında sistem donar, LED yanıp sönmez, hiçbir tepki vermez.
    *   **Teşhis:** Hata anında kod `MemManage_Handler` içinde `while(1)` döngüsünde asılı kalır, LED hiç hareket etmez.
    *   **Sebebi:** `HAL_Delay()` SysTick zamanlayıcısını kullanır. Hafıza hatası sırasında SysTick demiryolu çökmüş olabilir.
    *   **Çözüm:** `for(volatile int i=0; i<200000; i++);` döngüsünü kullanın.
    *   **Tuning:** Değer ayarlaması: 
        - 80 MHz işlemci + 200.000 döngü = ~100ms gecikme
        - LED çok hızlı yanıyorsa değeri **2 katına** çıkarın (400.000)
        - Çok yavaşsa **yarıya** azaltın (100.000)

5.  **⚠️ Extern Sembol Yazım Yanlışları:**
    *   **Belirti:** "undefined reference to `__StackGuard`" hatası, kod derlenmez.
    *   **Teşhis:** Derleyici hatası sırasında "undefined reference" göreceksiniz.
    *   **Sebebi:** Linker'daki ismi yanlış yazmış (büyük/küçük harf yanlışı) veya eksik `extern` kelimesi.
    *   **Çözüm:** Linker dosyasındaki sembol ismini (örn: `__StackGuard`) kopyalayıp C koduna yapıştırın. C dili ve Linker büyük/küçük harf duyarlıdır (Case Sensitive).

6.  **⚠️ Yanlış MPU Bölge Boyutu (32B Kuralı):**
    *   **Belirti:** MPU hiç tetiklenmiyor veya yanlış yerlerde tetikleniyor.
    *   **Sebebi:** Cortex-M MPU'su, bölge boyutunun kendi boyutu kadar bir adrese hizalanmasını (aligned) zorunlu kılar.
    *   **Çözüm:** 32 Byte (0x20) kullanın. Bu, Cortex-M4 ve M7 mimarisinde en ideal "ince duvar" boyutudur.
    *   **Sonraki:** Eğer daha büyük bölgeler korumak isterse, 64B, 128B, 256B vb. seçenekler vardır.

7.  **⚠️ MPU Bölge Numarası Çakışması:**
    *   **Belirti:** Kod derlenir, ama başka donanımsal kontroller (DMA, IWDG, vb.) beklendiği gibi çalışmaz.
    *   **Sebebi:** `MPU_REGION_NUMBER0` zaten başka bir koruma için kullanılıyor olabilir.
    *   **Çözüm:** Stack koruması için `MPU_REGION_NUMBER1`, `MPU_REGION_NUMBER2` vb. kullanın. Cortex-M4 tipik olarak 8 bölgeyi destekler (0-7).

8.  **⚠️ Debug Pencerelerine Erişememek (Analiz Yapamamak):**
    *   **Belirti:** "Canary'i göremiyorum", "SP Register nerede?", debug araçlarını bulamıyorum.
    *   **Çözüm:**
        * Memory Browser: `Window > Show View > Memory Browser` (veya `Memory 1`, `Memory 2`)
        * Registers: `Window > Show View > Registers`
        * Call Stack: `Window > Show View > Debug` (veya önceden açık olabilir)
    *   **NOT:** Debug modunda çalışırken bu pencerelerin sağ tarafında görülür. Normal Edit modunda kapanmış olabilir.

---

## 7. 📅 Gerçekçi Çalışma Planı (Örnek)

Bu deneyin sindirilerek tamamlanması için önerilen 3 günlük (toplam ~5.5 saat) takvim:

*   📅 **1. Gün (Akşam - 2 Saat):** 
    - Dokümanı Bölüm 1-2 oku, teorik kavramları anla
    - CubeMX'te projeyi kur, pin ayarlarını yap
    - **NVIC'ta Memory Management Fault'u aktif et**
    - Linker script bölümünü tamamen oku ve anla
    - `.ld` dosyasındaki değişiklikleri yap

*   📅 **2. Gün (Akşam - 2 Saat):** 
    - `main.c` ve `stm32g4xx_it.c` kodlarını ekle
    - Derleme hatalarını (Sorun Giderme 1, 5, 6) çöz
    - Satır satır debug edip derlendiğini doğrula
    - Karta yükle ve buton testiyle yeşil LED'in yandığını gör

*   📅 **3. Gün (Akşam - 1.5 Saat):** 
    - Debug moduna gir. Breakpoint koy
    - Memory View'dan `0xDEADBEEF` yazısını izle
    - Butona 1 saniye basıp sistem çökerek Breakpoint'te durum
    - SP Register değerinin değişimini gözlemle
    - Call Stack'de recursive çağrıları say ve "AHA!" anını yaşa

---

## 8. ✅ Kalite Kontrol Listesi

Kodlarınızı son bir kez kontrol etmeden karta yüklemeden önce, bu listeyi işaretleyiniz:

- [ ] `.ld` dosyasında `__StackGuard`, `__StackCanary`, `__StackLimit` sembolleri tanımlandı mı?
- [ ] `main.c`'de `extern uint32_t __StackGuard;` ve `extern uint32_t __StackCanary;` yazıldı mı?
- [ ] `MPU_Config()` fonksiyonu `main()` içinde çağrıldı mı?
- [ ] `Stack_Canary_Init()` fonksiyonu `main()` içinde çağrıldı mı?
- [ ] `SCB->SHCSR |= SCB_SHCSR_MEMFAULTENA_Msk;` satırı eklendi mi?
- [ ] CubeMX NVIC sekmesinde "Memory Management Fault" **Enabled** mi?
- [ ] `stm32g4xx_it.c`'de `MemManage_Handler()` doğru şekilde yazıldı mı?
- [ ] Derleme uyarıları sadece `dummy_array` ve `infinite recursion` hakkında mı?
- [ ] Derleme hataları sıfır mı?
- [ ] Kart kartı takılı ve USB kablolarla bağlantı kuruluyor mu?

---

## 9. 🎓 Sonraki Adımlar (İleri Çalışmalar)

Bu deneyi tamamladıktan sonra, gömülü sistem güvenliğini derinleştirmek için:

1. **FreeRTOS İntegrasyonu:** Gerçek bir işletim sistemi (RTOS) ile MPU ve Stack korumasını kombinle. Multi-task ortamında her görev kendi Stack'ini korumalıdır.

2. **Watchdog (IWDG):** Sistemi asılı kalmasına karşı korumak için bağımsız bir zamanlayıcı ekle.

3. **CRC Kontrolleri:** Kritik global veri yapılarının (motor kontrol değişkenleri vb.) CRC kontrol toplamları hesaplayarak veri bütünlüğünü kontrol et.

4. **Hardfault Analizi:** HardFault içinde register değerlerini kaydederek (Coredump) sorunları retroaktif olarak analiz et.

5. **Ünite Testleri:** Stack boyutu hesaplamalarını yapay olarak sınayacak test kodları yaz.


# Ogrenci Deney Yol Haritasi

Bu rehber, STM32 ders planindaki deneyleri yaparken her hafta kac kez firmware build edilip karta yuklenecegini bastan gormek icin hazirlandi.

Bazi haftalar tek firmware ile tamamlanir. Bazi haftalar ise bilerek birden fazla firmware yuklemesi ister. Bunun nedeni once basit veya riskli davranisi gormek, sonra daha profesyonel mimariye gecmek ve en sonunda hata durumunda sistemin nasil davrandigini kanitlamaktir.

---

## Week 1A - Clock, Timer PWM ve CSS

Bu hafta 1 ayri firmware yuklemesi yapilacak.

Bu yukleme, STM32'nin clock mimarisini ve harici saat hatasi durumunda CSS/NMI davranisini gormek icin kullanilacak.

1. Yukleme: Clock Tree, Timer PWM ve CSS davranisini dogrula
   - Onerilen branch: `student/week1-a-clock-css`

---

## Week 1B - Stack Canary, MPU ve Linker Script

Bu hafta 1 ayri firmware yuklemesi yapilacak.

Bu yukleme, bellek tasmasi gibi sessiz hatalari Stack Canary ve MPU ile gorunur hale getirmek icin kullanilacak.

1. Yukleme: Stack Canary, MPU guard bolgesi ve MemManage fault davranisini dogrula
   - Onerilen branch: `student/week1-b-stack-mpu`

---

## Week 2 - UART DMA + IDLE Line

Bu hafta 1 ayri firmware yuklemesi yapilacak.

Bu yukleme, UART haberlesmesini CPU'yu bloklamadan DMA ve IDLE Line ile yapmayi gosterecek.

1. Yukleme: UART DMA + IDLE Line ile non-blocking echo ve debug dogrulamasi yap
   - Onerilen branch: `student/week2-uart-dma-idle`

---

## Week 3 - Scheduler + State Machine

Bu hafta 2 ayri firmware yuklemesi yapilacak.

Her yukleme farkli bir zamanlama davranisini gosterecek.

1. Yukleme: Temiz scheduler ile gorevlerin kararli calistigini goster
   - Onerilen branch: `student/week3-1-stable-scheduler`
2. Yukleme: Hata enjeksiyonu ile missed deadline ve failsafe davranisini dogrula
   - Onerilen branch: `student/week3-2-fault-failsafe`

---

## Week 4 - ADC + DMA Data Highway

Bu hafta 4 ayri firmware yuklemesi yapilacak.

Her yukleme ADC veri toplama mimarisinin bir sonraki seviyesini gosterecek.

1. Yukleme: Blocking ADC davranisini gor
   - Onerilen branch: `student/week4-1-blocking-adc`
2. Yukleme: Interrupt ADC ile CPU'nun daha serbest kaldigini kontrol et
   - Onerilen branch: `student/week4-2-interrupt-adc`
3. Yukleme: DMA + Timer Trigger ile deterministik ornekleme kur
   - Onerilen branch: `student/week4-3-dma-timer-trigger`
4. Yukleme: Fault injection ile safe-state davranisini dogrula
   - Onerilen branch: `student/week4-4-fault-safe-state`

---

## Week 5 - Ping-Pong Buffer ve Overrun

Bu hafta 4 ayri firmware yuklemesi yapilacak.

Her yukleme veri sahipligi ve buffer mimarisi konusunda farkli bir riski veya cozum seviyesini gosterecek.

1. Yukleme: Single buffer riskini gor
   - Onerilen branch: `student/week5-1-single-buffer`
2. Yukleme: Yazilimsal ping-pong mantigini kur
   - Onerilen branch: `student/week5-2-ping-pong`
3. Yukleme: Circular DMA + HT/TC final mimarisini dogrula
   - Onerilen branch: `student/week5-3-circular-dma`
4. Yukleme: Fault injection ve backpressure davranisini olc
   - Onerilen branch: `student/week5-4-fault-backpressure`

---

## Week 6 - Deterministic Timing ve TRGO

Bu hafta 3 ayri firmware yuklemesi yapilacak.

Her yukleme yazilim tetiklemeden donanimsal tetiklemeye gecisin etkisini gosterecek.

1. Yukleme: Software trigger ile jitter davranisini gor
   - Onerilen branch: `student/week6-1-software-trigger`
2. Yukleme: TRGO + DMA ile deterministik ornekleme kur
   - Onerilen branch: `student/week6-2-trgo-dma`
3. Yukleme: Timing budget ve fault injection ile sinirlari test et
   - Onerilen branch: `student/week6-3-timing-fault`

---

## Week 7 - High-Speed Interfaces ve Bus Recovery

Bu hafta 3 ayri firmware yuklemesi yapilacak.

Her yukleme dis dunya haberlesmesinde farkli bir dayaniklilik davranisini gosterecek.

1. Yukleme: I2C polling + timeout davranisini gor
   - Onerilen branch: `student/week7-1-i2c-timeout`
2. Yukleme: SPI DMA transferi ile CPU'nun bloklanmadigini kanitla
   - Onerilen branch: `student/week7-2-spi-dma`
3. Yukleme: I2C bus recovery ile SDA lock durumundan toparlan
   - Onerilen branch: `student/week7-3-i2c-recovery`

---

## Week 8 - CORDIC ve FMAC Donanimsal Hızlandırma

Bu hafta 4 ayri firmware yuklemesi yapilacak.

Her yukleme ayni matematiksel isi farkli bir yontemle yapip hiz ve dogruluk farkini gosterecek.

1. Yukleme: Software math baseline olcumu yap
   - Onerilen branch: `student/week8-1-software-math`
2. Yukleme: CORDIC ile hizlanmayi olc
   - Onerilen branch: `student/week8-2-cordic`
3. Yukleme: FMAC FIR ile filtreleme performansini karsilastir
   - Onerilen branch: `student/week8-3-fmac-fir`
4. Yukleme: Boundary fault test ile Q format sinirlarini dogrula
   - Onerilen branch: `student/week8-4-boundary-fault`

---

## Week 9 - CMSIS-DSP FFT Pipeline

Bu hafta 4 ayri firmware yuklemesi yapilacak.

Her yukleme ham veriden real-time DSP hattina gecisin bir parcasini gosterecek.

1. Yukleme: Raw capture al ve PC tarafinda FFT referansi olustur
   - Onerilen branch: `student/week9-1-raw-capture`
2. Yukleme: CMSIS-DSP FFT'yi STM32 uzerinde calistir
   - Onerilen branch: `student/week9-2-cmsis-dsp-fft`
3. Yukleme: Real-time DMA pipeline ile blok islemeyi dogrula
   - Onerilen branch: `student/week9-3-realtime-pipeline`
4. Yukleme: Fault injection ile aliasing, leakage ve DSP overrun davranisini kanitla
   - Onerilen branch: `student/week9-4-fault-injection`

---

## Week 10 - Watchdog, Fault Taxonomy ve Safe-State

Bu hafta 5 ayri firmware yuklemesi yapilacak.

Her yukleme sistemin hata durumunda kendini taniyip guvenli davranmasini farkli bir acidan test edecek.

1. Yukleme: Reset cause baseline ile reset sebebini oku
   - Onerilen branch: `student/week10-1-reset-cause`
2. Yukleme: IWDG timeout ile donma durumunda reset davranisini olc
   - Onerilen branch: `student/week10-2-iwdg-timeout`
3. Yukleme: WWDG window ile erken/gec refresh davranisini test et
   - Onerilen branch: `student/week10-3-wwdg-window`
4. Yukleme: Fault taxonomy ile transient, persistent ve catastrophic hatalari ayir
   - Onerilen branch: `student/week10-4-fault-taxonomy`
5. Yukleme: Integrated safety loop ile watchdog refresh'i yalnizca sistem saglikliyken yap
   - Onerilen branch: `student/week10-5-integrated-safety`

---

## Genel Toplam

Bu egitim boyunca resmi deney akisi toplam 32 build ve 32 karta yukleme icerir.

Ek build ve yuklemeler hata duzeltme, olcum tekrari veya debug amacli yapilabilir. Raporda ise her haftanin resmi yukleme sonuclari ayri ayri verilmelidir.

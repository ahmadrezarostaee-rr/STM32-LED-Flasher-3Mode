# STM32-LED-Flasher-3Mode
STM32F1 firmware that drives 6 LEDs in 3 selectable blinking patterns (sequential chase, slow flash, fast flash) using button interrupts, a TIM2-based timer, and ADC voltage monitoring
STM32 LED Flasher (3 Mode)

فریمور STM32F1 که شش LED را در سه الگوی متفاوت چشمک‌زنی کنترل می‌کند و انتخاب الگو با سه دکمه (از طریق وقفه‌ی EXTI) انجام می‌شود. زمان‌بندی الگوها با تایمر TIM2 پایه‌گذاری شده و به‌صورت موازی، دو کانال ADC برای خوانش مقادیر آنالوگ (از جمله تبدیل یک کانال به ولتاژ) پایش می‌شوند. این پروژه با STM32CubeIDE ساخته شده است.

✨ ویژگی‌ها


کنترل ۶ پایه‌ی خروجی (LED) که در ۳ جفت گروه‌بندی شده‌اند
سه الگوی چشمک‌زنی قابل انتخاب از طریق دکمه:

حالت ۱ — چشمک‌زنی متوالی (Sequential Chase): جفت‌های LED به‌ترتیب و با تأخیر روشن/خاموش می‌شوند (مشابه راهنماهای متوالی خودرو)
حالت ۲ — چشمک‌زنی هم‌زمان آرام: همه‌ی LEDها با هم و با سرعت پایین‌تر چشمک می‌زنند
حالت ۳ — چشمک‌زنی هم‌زمان سریع: همه‌ی LEDها با هم و با سرعت بالاتر چشمک می‌زنند



انتخاب حالت با سه دکمه روی PA5، PA6 و PA7 از طریق وقفه‌ی External Interrupt (EXTI، لبه‌ی پایین‌رو)
زمان‌بندی الگوها با وقفه‌ی تایمر TIM2 (شمارنده‌های t1, t2, t3)
خوانش دو کانال ADC در حالت Polling؛ کانال ۰ به ولتاژ (۰ تا ۳.۳ ولت) تبدیل می‌شود


🔧 نقشه‌ی پایه‌ها (Pinout)

پایهعملکردPA5دکمه انتخاب حالت ۳ (ورودی، وقفه لبه‌ی پایین‌رو)PA6دکمه انتخاب حالت ۲ (ورودی، وقفه لبه‌ی پایین‌رو)PA7دکمه انتخاب حالت ۱ (ورودی، وقفه لبه‌ی پایین‌رو)PB1, PB12جفت اول LEDPB10, PB13جفت دوم LEDPB14, PB15جفت سوم LEDPA0 (ADC_CHANNEL_0)ورودی آنالوگ ۱ (با محاسبه‌ی ولتاژ)PA1 (ADC_CHANNEL_1)ورودی آنالوگ ۲


توجه: شماره‌ی دقیق پایه‌های ADC بر اساس فایل .ioc پروژه ممکن است متفاوت باشد.



📁 ساختار پروژه

.
├── Core/
│   ├── Src/
│   │   ├── main.c        # منطق اصلی، الگوهای چشمک‌زنی و خوانش ADC
│   │   └── gpio.c
│   └── Inc/
│       └── main.h
├── Drivers/               # کتابخانه‌های STM32 HAL/CMSIS
└── README.md

⚙️ نحوه‌ی کار برنامه


در ابتدای برنامه، GPIOها، واحد ADC و تایمر TIM2 مقداردهی اولیه شده و TIM2 در حالت وقفه (Interrupt) شروع به کار می‌کند.
هر بار که یکی از دکمه‌ها (PA5، PA6 یا PA7) فشرده شود، تابع HAL_GPIO_EXTI_Callback فراخوانی شده و یکی از پرچم‌های h1، h2 یا h3 را صفر می‌کند (و بقیه را یک)، که باعث فعال شدن یکی از حالت‌های چشمک‌زنی می‌شود.
در حلقه‌ی اصلی، ابتدا دو کانال ADC خوانده می‌شوند و سپس بر اساس مقدار پرچم‌های h1/h2/h3، یکی از توابع flasher_1()، flasher_2() یا flasher_3() اجرا می‌شود.
هر تابع flasher با استفاده از شمارنده‌های t1، t2 یا t3 (که توسط وقفه‌ی TIM2 افزایش می‌یابند) زمان‌بندی چشمک‌زنی خود را مدیریت می‌کند.


🚀 راه‌اندازی و کامپایل


پروژه را در STM32CubeIDE باز کنید.
سخت‌افزار را مطابق جدول Pinout سیم‌کشی کنید (LEDها روی پایه‌های GPIOB، دکمه‌ها روی PA5/PA6/PA7).
پروژه را Build کرده و روی برد STM32F1 خود Flash کنید.
با فشردن هرکدام از دکمه‌ها، الگوی چشمک‌زنی LEDها تغییر خواهد کرد.


🛣️ ایده‌هایی برای توسعه


جلوگیری از False Trigger دکمه‌ها با افزودن Debounce نرم‌افزاری یا سخت‌افزاری
استفاده از Interrupt یا DMA برای ADC به‌جای حالت Polling
اضافه کردن نمایش وضعیت ولتاژ خوانده‌شده روی یک نمایشگر یا ارسال آن از طریق UART
پارامتری کردن سرعت چشمک‌زنی هر حالت به‌جای مقداردهی ثابت در کد


STM32 LED Flasher (3 Mode)

An STM32F1 firmware project that drives six LEDs through three selectable blinking patterns, with pattern selection handled by three push buttons via EXTI interrupts. Timing for each pattern is driven by the TIM2 timer, while two ADC channels are read in parallel (one of them converted to a voltage value). Built with STM32CubeIDE.

✨ Features


Controls 6 output pins (LEDs) grouped into 3 pairs
Three selectable blinking patterns:

Mode 1 — Sequential chase: LED pairs light up one after another with a delay (similar to sequential turn-signal lights)
Mode 2 — Slow simultaneous flash: all LEDs blink together at a slower rate
Mode 3 — Fast simultaneous flash: all LEDs blink together at a faster rate



Mode selection via three buttons on PA5, PA6, and PA7 using External Interrupts (EXTI, falling edge)
Pattern timing handled through TIM2 interrupt-driven counters (t1, t2, t3)
Polling-based reading of two ADC channels; channel 0 is converted to a voltage value (0–3.3 V)


🔧 Pinout

PinFunctionPA5Button selecting Mode 3 (input, falling-edge interrupt)PA6Button selecting Mode 2 (input, falling-edge interrupt)PA7Button selecting Mode 1 (input, falling-edge interrupt)PB1, PB12LED pair 1PB10, PB13LED pair 2PB14, PB15LED pair 3PA0 (ADC_CHANNEL_0)Analog input 1 (converted to voltage)PA1 (ADC_CHANNEL_1)Analog input 2


Note: Exact ADC pin assignments may differ depending on the project's .ioc file.



📁 Project Structure

.
├── Core/
│   ├── Src/
│   │   ├── main.c        # Main logic, blink patterns, and ADC reads
│   │   └── gpio.c
│   └── Inc/
│       └── main.h
├── Drivers/               # STM32 HAL/CMSIS libraries
└── README.md

⚙️ How It Works


At startup, the GPIOs, ADC, and TIM2 are initialized, and TIM2 is started in interrupt mode.
Whenever one of the buttons (PA5, PA6, or PA7) is pressed, HAL_GPIO_EXTI_Callback is triggered and clears one of the flags h1, h2, or h3 (setting the others), which activates the corresponding blinking mode.
In the main loop, the two ADC channels are read first, then one of flasher_1(), flasher_2(), or flasher_3() is executed depending on which flag is active.
Each flasher function manages its own blink timing using the counters t1, t2, or t3, which are incremented by the TIM2 interrupt.


🚀 Build & Flash


Open the project in STM32CubeIDE.
Wire the hardware according to the pinout table (LEDs on GPIOB pins, buttons on PA5/PA6/PA7).
Build the project and flash it to your STM32F1 board.
Press any of the buttons to switch between the three LED blinking patterns.


🛣️ Ideas for Future Development


Add software or hardware debouncing to the buttons to prevent false triggers
Use interrupt or DMA mode for the ADC instead of polling
Display the measured voltage on a screen or send it over UART
Make the blink speed of each mode configurable instead of hardcoded

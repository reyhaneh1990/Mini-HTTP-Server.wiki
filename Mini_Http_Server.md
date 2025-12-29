1. 1. 1. * * * 1. > > Welcome to the Mini-HTTP-Server wiki!

1. 1. 1. * * * 1. > > <img width="1024" height="1536" alt="ChatGPT Image Dec 29, 2025, 12_45_49 PM" src="https://github.com/user-attachments/assets/b3c02cc5-d184-40fe-ac60-25b64177e2f2" />





## 1) Start

سرور از `main()` شروع می‌شود. اینجا فقط نقطه ورود برنامه است.

---

## 2) Load Config / Flags

اینجا تنظیمات را می‌خوانی:

* `port` (مثلاً 8080)
* `static_dir` (مثلاً `./static`)
* timeoutها (Read/Write/Idle)
* (اختیاری) env مثل `PORT`

**هدف:** تنظیم‌پذیر بودن سرور بدون تغییر کد.

---

## 3) Init Logger

یک logger آماده می‌کنی تا:

* هر درخواست ثبت شود
* خطاها قابل پیگیری باشند
* زمان پاسخ‌دهی را ببینی

**هدف:** دیباگ + فهمیدن رفتار سرور.

---

## 4) Setup Routes & Handlers

اینجا مسیرها (Route) و تابع‌های رسیدگی‌کننده (Handler) تعریف می‌شوند. مثال:

* `/` → صفحه اصلی
* `/health` → سلامت
* `/api/time` → JSON
* `/static/*` → فایل‌های استاتیک
* اگر هیچکدام نبود → `404`

**هدف:** وقتی درخواست آمد، بدانیم به کدام کد باید برود.

---

## 5) Create Listener (net.Listen یا http.ListenAndServe)

سرور روی پورت گوش می‌دهد:

* اگر موفق باشد: آماده دریافت اتصال می‌شود
* اگر خطا بدهد (پورت اشغال، دسترسی نداریم): برنامه می‌خوابد و خارج می‌شود

**نقطه تصمیم در فلوچارت:**

* `error` → Log Error → Exit
* `ok` → ادامه

---

## 6) Print "Server running"

یک پیام می‌زنی مثل:
`Server running on http://localhost:8080`

**هدف:** بدانیم سرور بالا آمده.

---

## 7) Shutdown Signal? (SIGINT / SIGTERM)

در پس‌زمینه گوش می‌دهیم:

* اگر کاربر `Ctrl+C` زد یا سیستم `SIGTERM` فرستاد → باید محترمانه خاموش شویم
* اگر نه → ادامه حلقه سرویس‌دهی

**این تصمیم همیشه تکرار می‌شود** چون هر لحظه ممکن است shutdown بخواهی.

---

## 8) Accept Connection

سرور یک اتصال جدید (TCP connection) می‌پذیرد:

* اگر `Accept()` خطا داد → لاگ می‌زنیم و دوباره تلاش
* اگر موفق بود → این اتصال باید پردازش شود

در سرورهای استاندارد Go، برای هر اتصال معمولاً یک goroutine درست می‌شود تا همزمان چند کاربر سرویس بگیرند.

---

## 9) Handle Connection (goroutine)

اینجا سراغ «اتصال» می‌روی. یعنی:

* درخواست را بخوانی
* تجزیه کنی
* پاسخ بدهی
* اتصال را ببندی (یا نگه داری)

---

## 10) Set Read/Write Deadlines (Timeout)

قبل از خواندن/نوشتن:

* ReadDeadline می‌گذاری که اگر کاربر کند بود یا داده نفرستاد، گیر نکنیم
* WriteDeadline می‌گذاری که اگر شبکه مشکل داشت، بی‌نهایت منتظر نمانیم

**هدف:** سرور هنگ نکند.

---

## 11) Read Request Bytes

از connection داده خام می‌خوانی (یا در `net/http` این کار خودش انجام می‌شود).

**تصمیم:**

* اگر درخواست ناقص/timeout → `400 Bad Request` یا `408 Request Timeout` → بستن اتصال
* اگر ok → ادامه

---

## 12) Parse Request

داده خام به ساختار تبدیل می‌شود:

* Method: GET/POST...
* Path: `/api/time`
* Headers
* Body (اگر وجود داشت)

**اگر parse خراب باشد** یعنی فرمت HTTP درست نیست → `400 Bad Request`

---

## 13) Match Route

سراغ routeها می‌روی تا بفهمی این Path مربوط به کدام handler است.

**تصمیم:**

* نبود → `404 Not Found`
* بود → ادامه

---

## 14) Execute Handler

handler اجرا می‌شود (مثلاً `apiTimeHandler`)

**نکته مهم:** اینجا ممکن است:

* خطا بدهی
* panic رخ دهد

---

## 15) Panic?

اگر panic شد:

* Recovery middleware آن را می‌گیرد
* `500 Internal Server Error` برمی‌گرداند
* سرور نمی‌خوابد

اگر panic نبود → ادامه طبیعی

---

## 16) Build Response (status, headers, body)

حالا باید پاسخ را بسازی:

* Status Code (200/404/500...)
* Headers (Content-Type, Content-Length...)
* Body (متن/JSON/فایل)

---

## 17) Write Response

پاسخ روی connection نوشته می‌شود و به کاربر برمی‌گردد.

---

## 18) Access Log / Metrics

بعد از پاسخ:

* لاگ می‌زنی: مسیر، زمان، status
* (اختیاری) متریک می‌سازی: تعداد درخواست‌ها، latency

---

## 19) Close Connection / Keep-Alive

تصمیم:

* اگر Keep-Alive فعال باشد و کلاینت بخواهد → اتصال باز می‌ماند و درخواست بعدی را می‌خوانی
* اگر نه → اتصال بسته می‌شود

(در `net/http` خود Go این را مدیریت می‌کند.)

---

## 20) Graceful Shutdown

اگر سیگنال shutdown آمد:

* Accept اتصال جدید را متوقف می‌کنی
* به goroutineهای در حال کار فرصت می‌دهی تمام شوند (با timeout)
* بعد برنامه خارج می‌شود

**هدف:** وسط پاسخ دادن، سرور قطع نشود.



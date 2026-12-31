# وضعیت ساخت همیار سیستم ۰٫۴٫۲۰

## مسیر جایگزین آماده: ساخت روی Runner عمومی ویندوز

سورس برنامه در مخزن خصوصی `Raminhashemi1/Hamyar-System` باقی می‌ماند. برای دور زدن مشکل تخصیص Runner در مخزن خصوصی، ساخت روی Runner عمومی Windows 2022 در مخزن `Ashpazbashi` انجام می‌شود.

Workflow:
`.github/workflows/build-hamyar-system-0.4.20.yml`

این Workflow سورس خصوصی را مستقیماً از مخزن خصوصی و از commit دقیق زیر Checkout می‌کند:
`51f63615534a7d98450c9369257666537dcf7f5a`

هیچ فایل سورسی به مخزن عمومی Commit یا Upload نمی‌شود. Checkout با `persist-credentials: false` انجام می‌شود و پوشه سورس خصوصی در پایان Job، حتی در صورت شکست، پاک می‌شود. فقط خروجی‌های نصب‌کننده، ZIP قابل‌حمل و SHA-256 پس از موفقیت آزمون‌ها به‌عنوان Artifact و Release منتشر می‌شوند.

## شواهد مسیر جایگزین

- Run عمومی کنترل Runner: `52923232764`؛ Windows Job `163848106581` و Ubuntu Job `163848107058` هر دو موفق شدند و Artifact ساختند.
- Build عمومی قبلی: Run `52919720533`؛ Windows Runner با `runner_id=1000086900` با موفقیت تخصیص یافت. Job فقط در مرحله اعتبارسنجی Secret متوقف شد؛ هیچ خطای کامپایل رخ نداد.
- کنترل Runner در مخزن خصوصی دوم: Run `52937853917` در `Monaghesat-Windows`؛ هر دو Job خصوصی Windows و Ubuntu با `runner_id=0` و بدون Step متوقف شدند.
- نتیجه: مسیر ساخت روی Runner عمومی قابل استفاده است؛ تنها پیش‌نیاز باقی‌مانده، Secret محدود و فقط‌خواندنی برای Checkout مخزن خصوصی است.

## تنها اقدام یک‌باره لازم از مالک حساب

یک Fine-grained Personal Access Token بسازید که فقط به مخزن خصوصی `Hamyar-System` دسترسی داشته باشد و مجوز `Contents: Read-only` داشته باشد. سپس مقدار آن را در مخزن عمومی `Ashpazbashi` با نام Secret زیر ذخیره کنید:

`HAMYAR_REPO_READ_TOKEN`

مسیر افزودن Secret:
`Ashpazbashi → Settings → Secrets and variables → Actions → New repository secret`

این Token را در چت ارسال نکنید و در فایل یا کد مخزن قرار ندهید. پس از ساخت موفق و تحویل نسخه، می‌توان Secret را حذف و Token را منقضی/لغو کرد.

پس از ثبت Secret، کافی است به من اطلاع دهید «Secret ثبت شد». با یک Commit کوچک در مسیر Trigger، Workflow ساخت را اجرا می‌کنم؛ نیازی به اجرای دستور یا دست‌کاری فایل توسط شما نیست.

## مراحل خودکار ساخت و کنترل کیفیت

1. Checkout سورس خصوصی از commit پین‌شده.
2. نصب .NET 10 و ابزار تولید آیکون.
3. Restore وابستگی‌ها.
4. اجرای SQLite/application smoke tests.
5. انتشار Windows x64 self-contained.
6. ساخت نصب‌کننده Inno Setup.
7. نصب بی‌صدا، اجرای self-test از برنامه نصب‌شده و حذف بی‌صدا.
8. ساخت ZIP قابل‌حمل و فایل SHA-256.
9. انتشار Release آزمایشی فقط پس از موفقیت همه مراحل و کنترل برابری Hash فایل‌های دانلودشده.
10. پاک‌کردن پوشه سورس خصوصی از Runner.

## وضعیت تحویل

- آخرین نسخه تأییدشده: `v0.4.19-test`.
- نسخه `0.4.20` هنوز Build و Smoke-test نشده است.
- تا تکمیل موفق Workflow، هیچ فایل ۰٫۴٫۲۰ را تأییدشده اعلام نمی‌کنیم.
- PR شماره ۱۵ در مخزن خصوصی Draft باقی می‌ماند.

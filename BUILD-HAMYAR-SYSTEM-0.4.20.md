# راه‌اندازی ساخت آزمایشی Hamyar System 0.4.20

این Workflow از Windows Runner مخزن عمومی استفاده می‌کند، اما سورس برنامه را فقط از مخزن خصوصی دریافت می‌کند. سورس در این مخزن عمومی Commit یا منتشر نمی‌شود؛ خروجی موردنظر فقط فایل نصب، ZIP و checksum است.

## پیش‌نیاز یک‌باره: دسترسی فقط‌خواندنی به سورس خصوصی

1. در GitHub وارد **Settings → Developer settings → Personal access tokens → Fine-grained tokens** شوید و یک Token جدید بسازید.
2. **Resource owner** را روی `Raminhashemi1` بگذارید.
3. در **Repository access** گزینه **Only select repositories** را انتخاب کنید و فقط `Hamyar-System` را انتخاب کنید.
4. در **Repository permissions** فقط دسترسی `Contents: Read-only` را بدهید. دسترسی Metadata به‌صورت پیش‌فرض Read-only است؛ هیچ دسترسی Write لازم نیست.
5. Token را ایجاد و همان لحظه کپی کنید؛ مقدار آن را در Issue، گفتگو، فایل یا Workflow قرار ندهید.
6. به مخزن عمومی `Raminhashemi1/Ashpazbashi` بروید و وارد **Settings → Secrets and variables → Actions → New repository secret** شوید.
7. نام Secret را دقیقاً `HAMYAR_REPO_READ_TOKEN` قرار دهید و Token را به‌عنوان مقدار آن ذخیره کنید.

## اجرای ساخت

1. در مخزن `Ashpazbashi` وارد تب **Actions** شوید.
2. Workflow با نام **Build Hamyar System 0.4.20 from private source** را باز کنید.
3. گزینه **Run workflow** را بزنید و شاخه `hamyar-system-build-0.4.20` را انتخاب کنید.
4. اجرای موفق باید تمام این مراحل را سبز کند: Checkout سورس خصوصی، تأیید Commit، Restore، SQLite/UI smoke tests، انتشار Windows x64، ساخت Inno Setup، نصب بی‌صدا، self-test برنامه نصب‌شده و حذف نصب.
5. فقط پس از موفقیت همه مراحل، Release آزمایشی `hamyar-system-v0.4.20-test` با فایل نصب، ZIP و `SHA256SUMS.txt` منتشر می‌شود.

## امنیت و محدودیت‌ها

- Secret فقط در تنظیمات Actions ذخیره می‌شود؛ مقدار آن در این فایل یا لاگ‌ها نباید افشا شود.
- Token را با دسترسی Write نسازید و برای کار دیگری استفاده نکنید.
- Workflow روی Commit مشخصی از مخزن خصوصی Pin شده است تا ساخت تکرارپذیر باشد.
- اگر Commit سورس عوض شد، Pin Workflow باید به Commit بازبینی‌شده جدید به‌روزرسانی شود.
- تا پیش از موفقیت Build و آزمون نصب، نسخه 0.4.20 قابل نصب یا تأییدشده تلقی نمی‌شود؛ آخرین نسخه آزمایشی معتبر قبلی `v0.4.19-test` است.

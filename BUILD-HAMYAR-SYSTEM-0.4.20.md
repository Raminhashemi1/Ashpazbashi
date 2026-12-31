# راهنمای ساخت همیار سیستم ۰٫۴٫۲۰

## وضعیت فعلی

Workflow ساخت ویندوز در همین شاخه قرار دارد:

`.github/workflows/build-hamyar-system-0.4.20.yml`

سورس برنامه در مخزن خصوصی `Raminhashemi1/Hamyar-System` باقی می‌ماند. Workflow عمومی فقط با مجوز خواندن، سورس را روی Runner ویندوز دریافت می‌کند و پس از موفقیت آزمون‌ها، فایل نصب و ZIP را منتشر می‌کند.

نسخه سورس برای این Build دقیقاً روی Commit زیر قفل شده است:

`10fc715076584d0bae2d9449085ca5869ed91dac`

## تنها اقدام لازم برای دسترسی خصوصی

در GitHub یک Fine-grained Personal Access Token بسازید با این محدودیت‌ها:

- Resource owner: `Raminhashemi1`
- Repository access: فقط `Hamyar-System`
- Repository permissions: `Contents: Read-only`

سپس در مخزن عمومی `Raminhashemi1/Ashpazbashi` بروید به:

`Settings → Secrets and variables → Actions → New repository secret`

نام Secret را دقیقاً این بگذارید:

`HAMYAR_REPO_READ_TOKEN`

مقدار Token را فقط در GitHub ثبت کنید؛ آن را در چت یا داخل کد قرار ندهید.

## اجرای Build

پس از ثبت Secret، از مسیر زیر Workflow را اجرا کنید:

`Actions → Build Hamyar System 0.4.20 from private source → Run workflow`

Branch را `hamyar-system-build-0.4.20` انتخاب کنید.

Workflow این کنترل‌ها را انجام می‌دهد:
1. دریافت سورس خصوصی در Commit مشخص‌شده؛
2. Restore و اجرای آزمون‌های SQLite و برنامه؛
3. انتشار نسخه Windows x64؛
4. ساخت Inno Setup؛
5. نصب بی‌صدا، اجرای self-test و حذف نصب؛
6. ساخت ZIP قابل‌حمل و SHA-256؛
7. انتشار عمومی فقط پس از موفقیت تمام کنترل‌ها و راستی‌آزمایی فایل‌های منتشرشده.

سورس خصوصی در پایان Job از Workspace پاک می‌شود و به مخزن عمومی Commit نمی‌شود.

## وضعیت انتشار

تا زمانی که Build، آزمون‌ها و راستی‌آزمایی نصب موفق نشده‌اند، نسخه ۰٫۴٫۲۰ آماده نصب محسوب نمی‌شود. آخرین نسخه آزمایشی معتبر قبلی `v0.4.19-test` است.

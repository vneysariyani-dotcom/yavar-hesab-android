یاور حساب - پروژه اندروید آماده ساخت APK با GitHub Actions

این پروژه یک اپلیکیشن ساده اندروید از نوع WebView است که لینک Apps Script شما را باز می‌کند:
https://script.google.com/macros/s/AKfycbxBD0-Ydb0D7qGIshgVYsyJly3PqJCCzhuUV0PN13adExsF3S_yz4yMJKfePz-v7m4a/exec

ساخت APK بدون نصب Android Studio:
1) این ZIP را استخراج کنید.
2) تمام محتویات پوشه را در ریشه Repository گیت‌هاب خود آپلود کنید؛ پوشه .github هم باید آپلود شود.
3) Commit کنید.
4) در GitHub وارد تب Actions شوید.
5) workflow با نام Build Yavar Hesab APK را انتخاب و Run workflow را اجرا کنید.
6) پس از پایان موفق (علامت سبز)، اجرای workflow را باز کنید و در پایین صفحه از بخش Artifacts فایل Yavar-Hesab-APK را دانلود کنید.
7) ZIP دانلودشده از Artifacts را باز کنید؛ فایل app-debug.apk داخل آن است. به گوشی منتقل و نصب کنید.

مهم:
- این APK پوسته اندرویدی برای نسخه آنلاین Apps Script است؛ داده‌ها و عملکرد اصلی همچنان به اینترنت و سرویس Google Apps Script وابسته‌اند.
- این پروژه فایل APK از پیش کامپایل‌شده نیست؛ GitHub Actions آن را می‌سازد.
- اگر برنامه وب‌سایت در مرورگر به‌درستی کار نکند یا Google ورود مجدد بخواهد، ممکن است در WebView نیز محدودیت مشابه رخ دهد.

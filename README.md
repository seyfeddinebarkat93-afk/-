# مساعد الأستاذ

تطبيق أندرويد يعمل دون إنترنت لإدخال النقاط والملاحظات وتصديرها إلى Excel.

## الحصول على ملف APK (دون تثبيت أي برنامج على حاسوبك)
1. أنشئ حسابا مجانيا على github.com ثم مستودعا جديدا (New repository).
2. ارفع كل محتويات هذا المجلد إلى المستودع (Add file ← Upload files)، مع المجلد المخفي `.github`.
3. افتح تبويب Actions ← Build APK ← Run workflow. انتظر نحو 5 دقائق.
4. افتح التشغيلة المكتملة، ونزّل `mosaid-alostadh-apk` من قسم Artifacts، فك الضغط ثم ثبّت `app-debug.apk` على هاتفك (فعّل «التثبيت من مصادر غير معروفة»).

## بديل بوجود Android Studio
`npm install && npx cap add android && npx cap sync android && npx cap open android`

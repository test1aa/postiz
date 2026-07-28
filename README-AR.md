# تشغيل Postiz على Dokploy

1. ارفع هذه الملفات إلى مستودع GitHub خاص أو عام مع الحفاظ على مجلد `dynamicconfig`.
2. في Dokploy أنشئ Compose جديدًا واختر مستودع GitHub.
3. استخدم المسار `./docker-compose.yaml`.
4. الصق متغيرات البيئة من `.env.example` بعد استبدال كلمات المرور.
5. انشر الخدمة.
6. من Domains أضف `postiz.abdalla.dpdns.org` واختر service=`postiz` وcontainer port=`5000` وHTTPS/Let's Encrypt.

لا تنشر منافذ PostgreSQL أو Redis أو Temporal للإنترنت.

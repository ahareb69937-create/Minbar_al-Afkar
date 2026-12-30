# النشر عبر Netlify

Netlify يستضيف المواقع الثابتة ودوال JavaScript فقط، ولا يشغّل خادم Python. لذلك:
1. **الخادم على Render:** ارفع المشروع إلى GitHub ← في Render اختر New ← Blueprint ← اختر المستودع (يقرأ `render.yaml` وينشئ التطبيق وقاعدة PostgreSQL وقرص المرفقات).
   بعد التشغيل نفّذ من Shell في Render: `python -m scripts.create_admin`
2. **الواجهة على Netlify:** في ملف `netlify/netlify.toml` ضع رابط تطبيقك على Render بدل `YOUR-APP.onrender.com`.
   في Netlify: Add new site ← Deploy manually ← اسحب مجلد `netlify` كاملًا (أو اربط المستودع واجعل Base directory = `netlify`).
3. عدّل `BASE_URL` في Render إلى رابط موقعك على Netlify، وأضف قيم واتساب وSMTP.
الآن يفتح الناس الموقع على رابط Netlify (أو نطاقكم الخاص)، وكل الطلبات تمر بأمان إلى الخادم.

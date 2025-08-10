# wPlace + World Map (Online)

لوحة رسم بالبكسلات مثل r/place مع تزامن حي (WebSocket) وطبقة خريطة العالم كمرجع.

## التشغيل محليًا
```bash
npm install
npm start
# افتح http://localhost:8080
```

## النشر على Render (سريع)
1) أنشئ Repo على GitHub وارفع الملفات.
2) في Render: New + Web Service → اختر الريبو.
3) Build Command: `npm install`
4) Start Command: `npm start`
5) بعد النشر سيظهر لك رابط عام.

## النشر على Railway
- New Project → Deploy from GitHub → اختر المشروع.
- Variables: لا شيء مطلوب.
- يعرض لك دومين عام مباشرة.

## صحّة الخدمة
- `GET /healthz` يعيد JSON مع بعض الإحصاءات.

# BEN MARKET — Full-Stack

نسخة كاملة من منصة BEN MARKET: واجهة عربية احترافية + Backend بـ Node.js وExpress وقاعدة بيانات SQLite.

## التشغيل المحلي

### 1. تشغيل الـ Backend

```bash
cd backend
cp .env.example .env
npm install
npm start
```

الـ API سيعمل على `http://localhost:4000/api`.

### 2. تشغيل الواجهة

في نافذة طرفية أخرى من جذر المشروع:

```bash
npm run serve:frontend
```

ثم افتح:

```text
http://localhost:8000
```

الواجهة مضبوطة مسبقًا في `frontend/js/config.js` للاتصال بـ:

```js
apiBaseUrl: "http://localhost:4000/api",
useMockData: false,
fallbackToDemoOnError: true
```

إذا لم يكن الـ Backend يعمل، ستعرض الواجهة البيانات التجريبية مؤقتًا بدل أن تتوقف.

## حساب تجريبي

```text
Email: seller@benmarket.test
Password: Seller123!
```

للتطوير المحلي فقط.

## بنية المشروع

```text
BEN_MARKET_FULLSTACK/
├── frontend/          # واجهة عربية RTL احترافية
├── backend/           # Node.js + Express + SQLite API
├── docker-compose.yml
├── package.json
└── README.md
```

## Docker

```bash
docker compose up --build
```

- الواجهة: `http://localhost:8000`
- الـ API: `http://localhost:4000/api/health`

ملحوظة: إعداد الواجهة الافتراضي يستخدم `localhost:4000` من متصفح المستخدم، لذلك يعمل مع Docker المحلي كما هو.

## الاختبارات

```bash
npm test
```

## قبل الإنتاج

- عطّل `SEED_DEMO_DATA`.
- غيّر عنوان الـ API في `frontend/js/config.js` إلى نطاق الإنتاج.
- اجعل `fallbackToDemoOnError: false`.
- قيّد CORS بنطاق الواجهة.
- استخدم HTTPS وPersistent Volume لقاعدة البيانات والنسخ الاحتياطي.
- أضف الدفع والشحن والتحقق من البائعين وسياسات المنصة قبل الإطلاق العام.

التفاصيل في `backend/README.md` و`frontend/docs/API_CONTRACT.md`.

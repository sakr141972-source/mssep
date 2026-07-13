# MSSEP — Mahmoud Sakr Smart Education Platform

> **المنصة التعليمية الذكية التي تُعيد تعريف التعليم في العالم العربي**

[![Version](https://img.shields.io/badge/Version-0.1--Foundation-blue.svg)](https://github.com/your-org/mssep)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-yellow.svg)](https://python.org)
[![React](https://img.shields.io/badge/React-19-cyan.svg)](https://react.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-teal.svg)](https://fastapi.tiangolo.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue.svg)](https://postgresql.org)
[![Redis](https://img.shields.io/badge/Redis-7-red.svg)](https://redis.io)
[![Docker](https://img.shields.io/badge/Docker-Enabled-blue.svg)](https://docker.com)

---

## المقدمة

**MSSEP** هي منصة تعليمية ذكية متكاملة، مصممة خصيصاً للعالم العربي، تجمع بين أحدث تقنيات الذكاء الاصطناعي، وتصميم الألعاب التعليمية، ونظام إدارة المحتوى المتطور، لتقديم تجربة تعليمية فريدة وممتعة للطلاب، وأدوات قوية للمعلمين والإداريين.

### ما الذي يميز MSSEP؟

| الميزة | الوصف |
|--------|-------|
| 🧠 **محرك الذكاء الاصطناعي** | توصيات ذكية، تصحيح آلي، مساعد دراسي |
| 🎮 **محرك الألعاب** | تحويل المنهج إلى ألعاب تفاعلية |
| 📊 **نظام التقارير** | تحليلات متقدمة لأداء الطلاب |
| 📝 **محرك الاختبارات** | اختبارات تكيفية مع مستوى كل طالب |
| 🔌 **نظام الإضافات** | SDK للمطورين لإنشاء إضافات |
| 🌐 **متعدد المنصات** | ويب، موبايل، ولوحة إدارة |

---

## هيكل المشروع (Monorepo)

```
MSSEP/
├── apps/
│   ├── web/              # واجهة الطلاب (React + Vite + Tailwind)
│   ├── admin/            # لوحة الإدارة (React + Vite + Tailwind)
│   ├── api/              # الخادم (FastAPI + PostgreSQL + Redis)
│   └── mobile/           # تطبيق الهاتف (React Native Web)
├── packages/
│   ├── ui/               # مكونات واجهة المستخدم المشتركة
│   ├── auth/             # نظام المصادقة المشترك
│   ├── games-engine/     # محرك الألعاب التعليمية
│   ├── quiz-engine/      # محرك الاختبارات التكيفية
│   ├── ai-engine/        # محرك الذكاء الاصطناعي
│   ├── reports/          # نظام التقارير والتحليلات
│   ├── shared/           # الأنواع والأدوات المشتركة
│   └── plugin-sdk/       # SDK للمطورين
├── database/
│   ├── migrations/       # ملفات الهجرة
│   ├── seeders/          # البيانات الابتدائية
│   ├── schemas/          # مخططات قاعدة البيانات
│   └── backups/          # النسخ الاحتياطية
├── docker/
│   ├── nginx/            # إعدادات Nginx
│   ├── postgres/         # إعدادات PostgreSQL
│   ├── redis/            # إعدادات Redis
│   ├── api/              # Dockerfile للـ API
│   └── web/              # Dockerfile للويب
├── docs/
│   ├── architecture/     # توثيق المعمارية
│   ├── api/              # توثيق API
│   ├── database/         # توثيق قاعدة البيانات
│   ├── deployment/       # توثيق النشر
│   ├── ui/               # توثيق واجهة المستخدم
│   └── plugins/          # توثيق الإضافات
├── scripts/              # سكربتات الأتمتة
├── .github/workflows/    # CI/CD
├── docker-compose.yml    # تشغيل كل الخدمات
├── .env.example          # المتغيرات البيئية
├── .gitignore
├── LICENSE
└── README.md
```

---

## المتطلبات

### للتشغيل بـ Docker (موصى به)

- [Docker](https://docker.com) ^26.0
- [Docker Compose](https://docs.docker.com/compose/) ^2.27

### للتطوير المحلي

- [Python](https://python.org) ^3.11
- [Node.js](https://nodejs.org) ^20
- [PostgreSQL](https://postgresql.org) ^16
- [Redis](https://redis.io) ^7

---

## التشغيل السريع 🚀

### الطريقة الأولى: Docker (الأسهل)

```bash
# 1. استنساخ المستودع
git clone https://github.com/your-org/mssep.git
cd mssep

# 2. نسخ ملف المتغيرات البيئية
cp .env.example .env

# 3. تشغيل كل الخدمات بضغطة واحدة
docker compose up -d

# 4. فتح المتصفح
open http://localhost:3000    # واجهة الطلاب
open http://localhost:3001    # لوحة الإدارة
open http://localhost:8000    # API docs (Swagger)
```

### الطريقة الثانية: التطوير المحلي

```bash
# 1. استنساخ المستودع
git clone https://github.com/your-org/mssep.git
cd mssep

# 2. إنشاء بيئة Python وتثبيت المتطلبات
cd apps/api
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# 3. في نافذة أخرى: تشغيل الويب
cd ../web
npm install
npm run dev

# 4. في نافذة أخرى: تشغيل لوحة الإدارة
cd ../admin
npm install
npm run dev
```

---

## خدمات Docker

| الخدمة | المنفذ | الوصف |
|--------|--------|-------|
| **web** | `3000` | واجهة الطلاب |
| **admin** | `3001` | لوحة الإدارة |
| **api** | `8000` | خادم FastAPI + Swagger UI |
| **postgres** | `5432` | قاعدة البيانات |
| **redis** | `6379` | التخزين المؤقت والجلسات |
| **nginx** | `80` | البروكسي العكسي (الإنتاج) |

---

## وثائق API

بعد تشغيل الخادم، يمكنك الوصول إلى:

- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc
- **OpenAPI Schema**: http://localhost:8000/openapi.json

---

## الأوامر المفيدة

```bash
# عرض سجلات الخدمات
docker compose logs -f api
docker compose logs -f web
docker compose logs -f admin

# إعادة بناء خدمة محددة
docker compose up -d --build api

# تنفيذ أوامر داخل الحاويات
docker compose exec api alembic upgrade head
docker compose exec api python seed.py

# إيقاف كل الخدمات
docker compose down

# إيقاف وحذف البيانات (⚠️)
docker compose down -v
```

---

## اختبار API

```bash
# صحة النظام
curl http://localhost:8000/health

# معلومات النظام
curl http://localhost:8000/info

# قائمة المستخدمين (مثال)
curl http://localhost:8000/api/v1/users
```

---

## النشر (Deployment)

### النشر باستخدام Docker Compose

```bash
# 1. نسخ ملفات الإعداد
cp .env.example .env
# عدل .env حسب بيئتك

# 2. تشغيل الإنتاج
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### النشر على السحابة

راجع [docs/deployment/](./docs/deployment/) للتفاصيل:

- [النشر على AWS](./docs/deployment/aws.md)
- [النشر على Google Cloud](./docs/deployment/gcp.md)
- [النشر على Azure](./docs/deployment/azure.md)

---

## المساهمة

نرحب بمساهماتكم! يرجى قراءة [CONTRIBUTING.md](./CONTRIBUTING.md) للإرشادات.

### خطوات المساهمة

1. Fork المستودع
2. إنشاء فرع جديد: `git checkout -b feature/amazing-feature`
3. Commit التغييرات: `git commit -m 'Add amazing feature'`
4. Push للفرع: `git push origin feature/amazing-feature`
5. فتح Pull Request

---

## الأمان

للإبلاغ عن ثغرات أمنية، يرجى إرسال بريد إلى: security@mssep.org

---

## الترخيص

هذا المشروع مرخص بموجب [MIT License](LICENSE).

---

## التواصل

- **الموقع**: https://mssep.org
- **البريد**: info@mssep.org
- **Twitter**: [@MSSEP](https://twitter.com/MSSEP)
- **Discord**: [انضم لمجتمعنا](https://discord.gg/mssep)

---

## الشكر

شكر خاص لكل من ساهم في بناء هذه المنصة، ولكل معلم ومعلمة يعملون بجد لتعليم أجيال المستقبل.

**صُنع بكل ❤️ في العالم العربي**

---

<div align="center">

**MSSEP — نُعلّم المستقبل**

</div>

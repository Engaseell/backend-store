# Storefront Backend Project 🛍️

هذا المشروع هو النظام الخلفي (Backend) لمتجر إلكتروني، يوفر واجهة برمجة تطبيقات (API) لإدارة المستخدمين، المنتجات، والطلبات. تم بناؤه باستخدام **Node.js** و **PostgreSQL** مع التزام كامل بمعايير **TypeScript**.

---

##  تعليمات التشغيل السريع (Quick Start)

لشغيل المشروع على جهازك بنجاح، اتبع الخطوات التالية:

### 1. إعداد قاعدة البيانات (Database Setup)
افتح **psql** وقم بإنشاء قاعدتي البيانات (للتطوير وللاختبار):
```sql
CREATE DATABASE storefront_dev;
CREATE DATABASE storefront_test;
POSTGRES_HOST=127.0.0.1
POSTGRES_DB=storefront_dev
POSTGRES_TEST_DB=storefront_test
POSTGRES_USER=postgres
POSTGRES_PASSWORD=ضع_باسوورد_قاعدة_بياناتك_هنا
ENV=dev
BCRYPT_PASSWORD=your-secret-password
SALT_ROUNDS=10
TOKEN_SECRET=your-jwt-secret

# تثبيت المكتبات المطلوبة
npm install

# إنشاء الجداول في قاعدة البيانات
npx db-migrate up

# تشغيل السيرفر
npm run dev
السيرفر سيعمل الآن على: http://localhost:3000

المسار,الطريقة,الوصف,الحماية
/products,GET,عرض كل المنتجات,عام
/products/:id,GET,عرض منتج معين,عام
/products,POST,إضافة منتج جديد,Token

المسار,الطريقة,الوصف,الحماية
/users,POST,تسجيل مستخدم جديد,عام
/users,GET,عرض كل المستخدمين,Token
/users/:id,GET,عرض مستخدم معين,Token

المسار,الطريقة,الوصف,الحماية
/orders,POST,إنشاء طلب جديد,Token
/orders/:id/products,POST,إضافة منتج لطلب معين,Token

كيف تعرف أن المشروع يعمل؟ (Verification)
قاعدة البيانات: عند تنفيذ npx db-migrate up يجب أن تنتهي العملية بكلمة [INFO] Done.

السيرفر: عند التشغيل، ستظهر رسالة starting app on: 0.0.0.0:3000.

بوستمان: عند إرسال طلب POST إلى /orders/1/products مع body يحتوي على productId و quantity سيصلك رد بـ 200 OK وبيانات الربط بنجاح.

## How to Run the Project
1. Install dependencies: `npm install`
2. Set up environment variables in `.env` file.
3. Run migrations: `db-migrate up`
4. Start the server: `npm run dev` 
5. Run tests: `npm run test`
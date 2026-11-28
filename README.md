# 📚 Readora Digital Bookstore | مكتبة ريدورا الرقمية

This is my project for the **Operating Systems Lab – Assignment #2 (Docker & GitHub)**.  
هذا مشروعي للواجب الثاني في **مختبر أنظمة التشغيل (Docker & GitHub)**، وهو عبارة عن موقع مكتبة رقمية قمت بتشغيله وتغليفه باستخدام **Docker** و**Docker Compose** حتى تشتغل كل أجزاء الموقع مع بعض بسهولة على أي جهاز.

---

## 💡 What's Inside? | مكونات المشروع

The project runs three main containers connected together via `docker-compose.yml` (يتكون المشروع من 3 حاويات رئيسية مربوطة مع بعض):

- **Frontend (`readora-client`)**: الواجهة الأمامية للموقع مبنية بـ React و Vite وتعمل عبر Nginx على المنفذ `3000`.
- **Backend (`readora-server`)**: السيرفر الخلفي مبني بـ Node.js & TypeScript لإدارة الطلبات وبيانات الكتب على المنفذ `8000`.
- **Database (`readora-postgres`)**: قاعدة بيانات PostgreSQL على المنفذ `5432` ومربوطة بـ Docker Volume حتى تبقى البيانات محفوظة وما تضيع لما نطفي الحاويات.

---

## 📁 Folder Structure | هيكلية المجلدات

- `client/` — كود الواجهة الأمامية، ملف إعداد `nginx.conf`، وملف البناء `Dockerfile`.
- `server/` — كود السيرفر الخلفي وملف البناء `Dockerfile`.
- `docs/screenshots/` — لقطات الشاشة التي تثبت نجاح البناء، وتشغيل الحاويات، وعمل الموقع.
- `docker-compose.yml` — الملف المسؤول عن تشغيل وربط الحاويات الثلاث مع بعض.

---

## 🚀 How to Run It | طريقة التشغيل

Make sure **Docker Desktop** is open and running, then run these steps:  
تأكد أن برنامج **Docker Desktop** شغّال على جهازك، ثم نفّذ الخطوات التالية:

1. **Clone the repository | نسخ المشروع:**
   ```bash
   git clone [https://github.com/Heboo18/Readora-Digital-Bookstore.git](https://github.com/Heboo18/Readora-Digital-Bookstore.git)
   cd Readora-Digital-Bookstore

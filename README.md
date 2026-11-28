# 📚 Readora Digital Bookstore | مكتبة ريدورا الرقمية

This project is developed for the **Operating Systems Lab – Assignments #2 & #3**. It started as a locally Dockerized digital bookstore web application and was then deployed to a live cloud production environment using **Docker**, **Docker Compose**, and **GitHub Codespaces (Cloud Linux VPS)**.  
هذا مشروعي لمختبر **أنظمة التشغيل (الواجب الثاني والثالث)**؛ بدأ كتطبيق مكتبة رقمية مغلّف بـ **Docker** على الجهاز المحلي، ثم تم نشره على سيرفر سحابي حقيقي (**Cloud VPS**) ليعمل أونلاين عبر الإنترنت.

---

## 🌐 Production URL | رابط الموقع الحي

The application is deployed and accessible live at:  
تم نشر الموقع وتشغيله سحابياً ويمكن الوصول إليه عبر الرابط التالي:

- **Live Web App (واجهة الموقع):** https://orange-system-g49rgqvprrq725vw-3000.app.github.dev/
- **API Health Endpoint (فحص السيرفر):** https://orange-system-g49rgqvprrq725vw-8000.app.github.dev/api/health

---

## 💡 What's Inside? | مكونات المشروع

The project runs three main containers connected together via `docker-compose.yml` (يتكون المشروع من 3 حاويات رئيسية مربوطة مع بعض):

- **Frontend (`readora-client`)**: الواجهة الأمامية للموقع مبنية بـ React و Vite وتعمل عبر Nginx على المنفذ `3000`.
- **Backend (`readora-server`)**: السيرفر الخلفي مبني بـ Node.js & TypeScript لإدارة الطلبات وبيانات الكتب على المنفذ `8000`.
- **Database (`readora-postgres`)**: قاعدة بيانات PostgreSQL على المنفذ `5432` ومربوطة بـ Docker Volume حتى تبقى البيانات محفوظة.

---

## ☁️ Deploying on a VPS (Production Guide) | خطوات النشر على السيرفر السحابي

Follow these steps to deploy the project on any Linux VPS (اتبع هذه الخطوات لتشغيل المشروع على أي سيرفر سحابي Linux):

### 1. Verify or Install Git & Docker | التحقق من تثبيت Git و Docker
Check if Git, Docker, and Docker Compose are installed on the VPS:
```bash
git --version
docker --version
docker compose version

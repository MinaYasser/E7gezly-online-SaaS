# 📅 ReservSaaS (إحجزلي.اونلاين - E7gezly.online)

<p align="center">
  <img src="images/logo_hq.png" alt="ReservSaaS Logo" width="200">
</p>

[**English Version Below**](#english-version)

---

## 🇪🇬 النسخة العربية

**إحجزلي.اونلاين (ReservSaaS)** هو منصة سحابية متكاملة كخدمة (SaaS) مصممة لإدارة الحجوزات والمواعيد والعملاء للمشاريع والأنشطة التجارية المختلفة (مثل الصالونات، العيادات، الملاعب، ومراكز التجميل). يوفر النظام لوحات تحكم ديناميكية وإدماج كامل مع تطبيق WhatsApp لإرسال التنبيهات التلقائية وتسهيل التواصل مع العملاء.

> 🔒 **ملاحظة أمنية:** هذا المستودع مخصص لتوثيق المشروع وشرح مميزاته للجمهور والمستثمرين، ولا يحتوي على الكود المصدري الفعلي للمشروع لحماية الملكية الفكرية.

---

### 🌟 المميزات الرئيسية للمنصة

#### 1. نظام الحجز الذكي والمرن
* **تعدد الفروع والخدمات:** دعم كامل للأنشطة التي تمتلك عدة فروع، مع إمكانية ربط الخدمات بفروع معينة وتحديد أسعار ومدة مخصصة لكل خدمة.
* **إدارة الموظفين والورديات:** توزيع العملاء على الموظفين المتاحين بناءً على تخصصاتهم وجدول عملهم اليومي.
* **إدارة الإجازات والعطلات:** إمكانية حظر فترات معينة أو عطلات رسمية للموظفين أو الفروع لمنع الحجوزات الخاطئة.

#### 2. لوحة تحكم الإدارة والمراقبة الفورية (Live Board)
* **تحديث فوري (Real-time updates):** لوحة تحكم تفاعلية تستخدم تقنية **SignalR** لتحديث المواعيد والحجوزات فورياً أمام موظفي الاستقبال دون الحاجة لتحديث الصفحة.
* **إدارة الحالات:** تتبع حالة الحجز (قيد الانتظار، تم الحضور، لم يحضر - No Show، مكتمل).
* **إحصائيات الأداء اليومي:** مراقبة الأرباح، عدد الحجوزات النشطة، والنسبة المئوية للحضور.

#### 3. إدماج الواتساب المؤتمت (WhatsApp Automation)
* **إرسال تأكيدات فورية:** بمجرد قيام العميل بالحجز، تصله رسالة تلقائية على الواتساب تحتوي على تفاصيل الموعد ورابط الحجز.
* **التذكير التلقائي بالمواعيد:** نظام خلفي يقوم بمسح الحجوزات القادمة وإرسال رسائل تذكيرية للعملاء قبل موعدهم بفترة محددة (مثلاً قبل 24 ساعة).
* **قوالب رسائل مخصصة:** لوحة تحكم للـ Super Admin والمستأجرين لتخصيص محتوى الرسائل وقوالب الواتساب لكل حالة.

#### 4. إدارة المستأجرين (Multi-Tenancy)
* **فصل كامل للبيانات:** كل نشاط تجاري (Tenant) له قاعدة بياناته المستقلة وإعداداته الخاصة وشعاره.
* **إدارة الاشتراكات والخطط:** لوحة تحكم للـ Super Admin لإدارة الاشتراكات الشهرية/السنوية للمستأجرين، وتتبع الفواتير، وتفعيل أو إيقاف الحسابات.
* **لوحة تحكم موظف الاستقبال:** واجهة مبسطة ومخصصة لموظفي الاستقبال للقيام بعمليات الحجز اليومي السريع بصلاحيات محددة.

#### 5. إدارة الاشتراكات والحزم (Packages & Memberships)
* **الحزم المسبقة الدفع:** إمكانية شراء العملاء لحزم خدمات (مثلاً 5 جلسات بسعر مخفض) وتتبع استهلاك الجلسات تدريجياً.
* **إدارة المديونيات والمستحقات:** تتبع المدفوعات الجزئية والمبالغ المتبقية على العملاء.

#### 6. نظام الـ API والـ Webhooks
* **الربط الخارجي:** دعم إرسال إشعارات فورية (Webhooks) للأنظمة الخارجية عند إنشاء حجز جديد أو تعديله، مما يتيح ربط المنصة ببرامج المحاسبة أو أنظمة إدارة علاقات العملاء (CRM).

---

### 🛠️ البنية البرمجية والتقنيات (Architecture & Tech Stack)

تم بناء المشروع باتباع أفضل المعايير المعمارية لضمان الأمان والسرعة والقدرة على التوسع:

* **Back-End Framework:** ASP.NET Core 8.0 (C#) باستخدام نمط MVC للوحة التحكم الرئيسية و Web API للربط.
* **Data Access & Migration:** Entity Framework Core مع نظام الـ Migrations لإدارة قواعد البيانات بشكل آلي وسلس.
* **Real-time Engine:** ASP.NET Core SignalR لإرسال التحديثات اللحظية للوحة المراقبة.
* **Identity & Security:** ASP.NET Core Identity لإدارة المستخدمين، الجلسات، ونظام الصلاحيات (Role-based Authorization) مع التحقق الأمني المستمر (Security Stamp Validation).
* **Database:** Microsoft SQL Server.
* **WhatsApp Gateway:** خدمة مصغرة مستقلة (Microservice) مبنية بـ Node.js باستخدام مكتبة `whatsapp-web.js` لتشغيل متصفح Headless Chromium لتسجيل الدخول الفوري ومحاكاة إرسال الرسائل بأمان.
* **Containerization & Deployment:** Docker & Docker Compose لتسهيل رفع النظام وتجربته محلياً أو على السيرفرات السحابية بضغطة زر.
* **Reverse Proxy & SSL:** Nginx Proxy Manager لإدارة النطاقات الفرعية (Subdomains) الخاصة بكل مستأجر وتركيب شهادات SSL تلقائياً عبر Let's Encrypt.

---

### 📈 مخطط عمل النظام (System Workflow)

```mermaid
graph TD
    A[العميل أو الموظف] -->|إنشاء حجز جديد| B(ASP.NET Core Web App)
    B -->|حفظ وتحديث البيانات| C[(MS SQL Server)]
    B -->|تحديث فوري عبر SignalR| D[لوحة التحكم اللحظية - Live Board]
    B -->|إرسال طلب إرسال رسالة| E(WhatsApp Service - Node.js)
    E -->|محاكاة واتساب ويب| F[هاتف العميل]
    B -->|إطلاق تنبيه خارجي| G[Webhooks / الأنظمة الخارجية]
```

---

### 📷 معرض صور النظام (System Showcase)

* **لوحة التحكم ومراقبة الحجوزات اللحظية (HQ Dashboard):**
  ![HQ Dashboard](images/dashboard_showcase.png)

---

<a name="english-version"></a>
## 🇺🇸 English Version

**ReservSaaS (E7gezly.online)** is a comprehensive cloud-based Software-as-a-Service (SaaS) platform designed for managing bookings, schedules, customers, and staff for various business sectors (such as beauty salons, medical clinics, sports venues, and spa centers). The platform features dynamic real-time dashboards and seamless WhatsApp automation for automated customer notifications and reminders.

> 🔒 **Security Notice:** This repository is dedicated to project documentation, architectural overview, and feature showcase. The proprietary source code is excluded to protect intellectual property.

---

### 🌟 Key Features

#### 1. Flexible & Smart Booking System
* **Multi-Branch & Service Support:** Full support for businesses with multiple locations. Services can be linked to specific branches, with custom pricing and durations.
* **Staff Scheduling & Shifts:** Allocate bookings to available staff members based on their specialties and daily working hours.
* **Leaves & Holiday Management:** Lock specific dates or public holidays for staff or branches to avoid booking overlaps.

#### 2. Live Board & Receptionist Dashboard
* **Real-Time Updates:** Powered by **SignalR**, the booking board updates live for receptionists instantly without page reloads.
* **Status Tracking:** Easily track booking states (Pending, Attended, No Show, Completed).
* **Daily Performance Metrics:** Monitor revenue, active bookings count, and customer attendance rates.

#### 3. Automated WhatsApp Integration
* **Instant Confirmation Messages:** Customers receive immediate WhatsApp notifications with booking details and reservation links upon booking creation.
* **Automated Reminders:** Background cron jobs scan upcoming reservations and send custom reminder messages (e.g., 24 hours prior to the appointment).
* **Custom Templates:** Super Admins and Tenants can define custom templates and messages for each status change.

#### 4. Multi-Tenant SaaS Engine
* **Data Isolation:** Each business tenant has its own isolated data workspace, configurations, and brand styling.
* **Subscription & Plan Management:** A comprehensive Super Admin panel to manage monthly/yearly tenant subscriptions, billing receipts, and account activations.
* **Role-Based Authorization:** Secure access levels separating Super Admins, Tenant Admins, Staff, and Receptionists.

#### 5. Packages & Memberships
* **Prepaid Packages:** Allows customers to buy bundles of services (e.g., 5 sessions at a discounted price) and decrement their balance progressively.
* **Debt & Outstanding Payments Tracker:** Track partial payments and remaining balances per customer.

#### 6. Webhooks & API Integration
* **External Integrations:** Trigger secure HTTPS webhooks when bookings are created, updated, or cancelled, enabling integration with accounting packages or CRMs.

---

### 🛠️ Architecture & Tech Stack

Designed and built following modern patterns for high availability, security, and scalability:

* **Back-End Framework:** ASP.NET Core 8.0 (C#) MVC & Web API.
* **Data Access:** Entity Framework Core with code-first migrations.
* **Real-Time engine:** ASP.NET Core SignalR.
* **Identity & Security:** ASP.NET Core Identity with custom Security Stamp Validation for real-time session termination.
* **Database:** Microsoft SQL Server.
* **WhatsApp Gateway:** A standalone Node.js microservice utilizing `whatsapp-web.js` running headless Chromium to authenticate and send WhatsApp notifications securely.
* **Containerization:** Docker & Docker Compose for rapid production deployment.
* **Reverse Proxy:** Nginx Proxy Manager managing dynamic tenant subdomains and automatic SSL provisioning via Let's Encrypt.

---

### 📷 System Showcase

* **SaaS Live Dashboard & Receptionist Board (HQ Dashboard):**
  ![HQ Dashboard](images/dashboard_showcase.png)

---

### 📞 Contact & Inquiries

For project inquiries, SaaS business setups, or system customization, feel free to reach out via GitHub or through our landing page.

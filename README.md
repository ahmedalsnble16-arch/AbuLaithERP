# نظام أبو ليث ERP | AbuLaithERP

نظام محاسبي وإداري ومخزني وإنتاجي متكامل لمعمل أبو ليث لإنتاج الكيك والنواشف.  
**An Offline-First Flutter & SQLite ERP system for accounting, inventory, production, showroom, and field distribution management.**

[![Platform](https://img.shields.io/badge/Platform-Android-green.svg)](#)
[![Framework](https://img.shields.io/badge/Framework-Flutter-02569B.svg)](#)
[![Database](https://img.shields.io/badge/Database-SQLite-003B57.svg)](#)
[![Backend](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-339933.svg)](#)

---

## 📋 المميزات | Features

- ✅ يعمل بدون إنترنت (Offline First) لضمان استمرارية العمل الميداني
- ✅ مزامنة تلقائية عند توفر الإنترنت
- ✅ تطبيقات مستقلة حسب صلاحيات المستخدمين
- ✅ إدارة الإنتاج والمخزون والمعرض والموزعين
- ✅ تقارير شاملة وكشف مقارنة
- ✅ واجهة عربية بالكامل (RTL)

---

## 👥 المستخدمون والصلاحيات | Roles & Permissions

| المستخدم | الصلاحيات |
| :--- | :--- |
| **المدير العام** | جميع الصلاحيات |
| **مدير الإنتاج** | الإنتاج وكشف المقارنة والمواد الخام |
| **مدير المخزن** | مخزن الإنتاج والمواد الخام والجرد |
| **مدير المعرض** | المبيعات والمعرض والمصروفات |
| **مدير الخزنة** | الخزنة والمصروفات وحسابات العمال والموردين |
| **مدير الموزعين** | تحميل وتصفية الموزعين |

---

## 🛠️ التقنيات المستخدمة | Tech Stack

- **Flutter** - تطبيقات الهاتف
- **SQLite** - قاعدة بيانات محلية (Offline-First)
- **Node.js + Express** - الخادم المركزي
- **PostgreSQL / SQLite** - قاعدة بيانات الخادم

---

## 📁 هيكل المشروع | Project Structure

```text
AbuLaithERP/
├── lib/
│   ├── apps/                  # تطبيقات المستخدمين المنفصلة
│   ├── config/                # الإعدادات، المظهر، المسارات
│   ├── core/                  # الخدمات الأساسية (قاعدة بيانات، مصادقة، شبكة)
│   ├── data/
│   │   ├── models/            # نماذج البيانات
│   │   ├── repositories/      # مستودعات البيانات
│   │   └── services/          # خدمات الأعمال
│   └── ui/                    # واجهات المستخدم (الشاشات والمكونات)
├── assets/                    # الأصول (صور، خطوط)
├── test/                      # اختبارات الوحدة
├── pubspec.yaml               # تبعيات المشروع
└── README.md                  # أنت هنا

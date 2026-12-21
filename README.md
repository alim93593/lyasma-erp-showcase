<p align="center"><img src="docs/brand/lyasma-mark-256.png" width="120" height="120" alt="Lyasma"></p>

# Lyasma ERP — ليزما

نظام إدارة موارد متكامل للشركات الصغيرة والمتوسطة: شركة واحدة أو أكثر، فروع، مخازن، مشتريات، مبيعات وكاشير، حسابات وخزينة، موظفين ومرتبات، تقارير. يعمل على ويندوز كبرنامج مكتبي، وبيشتغل أوفلاين على جهاز الكاشير، وبيتزامن مع السيرفر لما النت يرجع.

ده مستودع عرض عام. **الكود نفسه خاص ومش منشور هنا.** كل اللي في المستودع ده وصف للمنتج وشاشات حقيقية من التطبيق وهو شغال. مفيش أي بيانات عميل حقيقية، وكل الأسماء والأرقام في الصور بيانات تجريبية.

![شاشة تسجيل الدخول](docs/shots/01-login.png)

> الصور تحت متاخدة قبل اعتماد اللوجو النهائى، فشاشة الدخول فيها اللوجو القديم. هتتحدث أول ما التطبيق يتبنى تانى باللوجو الجديد.

---

## الصور: من إيه بالظبط؟

كل صورة هنا مأخوذة من التطبيق نفسه وهو شغال، مش رسم ولا تصميم فيجما ولا ماكيت:

| الصورة | إيه اللي فيها | إزاي اتاخدت |
| --- | --- | --- |
| `01-login.png` | شاشة تسجيل الدخول بالعربي (RTL) بالهوية واللوجو | بناء فعلي للتطبيق وتشغيله وتصويره |
| `02-admin-signin.png` | دخول إدارة المنصة (لوحة المالك) | نفس البناء، من غير أي بيانات |
| `03-shell-home.png` | التطبيق بعد الدخول: القائمة الجانبية بكل الأقسام، اسم الفرع، تبديل اللغة والثيم | نفس البناء بجلسة تجريبية محلية |

الشاشات اللي لسه ملهاش وجود في الكود مش مصوّرة ومش مرسومة. مكانها في [خريطة الطريق](docs/roadmap.md)، مكتوبة كخطة مش كصورة.

---

## لمين؟

لأي نشاط محتاج يمسك بيع ومخزون وحسابات في مكان واحد:

- **محلات التجزئة** — كاشير، باركود، مخزون، مرتجعات.
- **المطاعم والكافيهات** — باقة منفصلة: صالة وترابيزات، طلبات المطبخ، وصفات بتخصم من المخزون، دليفري.
- **الصيدليات** — باقة بدفعات الصلاحية وبدائل الدواء.
- **التخليص الجمركي** — باقة بشهادات ومستندات ومصاريف شحن.
- **المقاولات والخدمات والعيادات والجملة والمصانع** — نفس النواة، والفرق في الباقة اللي بتتفتح للشركة.

النواة واحدة لكل الأنشطة: أصناف وخدمات، عملاء وموردين، بيع وشراء، مخزون اختياري، حسابات، موظفين، تقارير، فروع، صلاحيات. الباقة بتغيّر الشاشات والخصائص اللي بتتفتح، مش الكود.

---

## الموديولات

الشاشة الرئيسية للتطبيق فيها سبعة أقسام: **الرئيسية، المبيعات، المخزون، المشتريات، الحسابات، التقارير، الإعدادات** — وكل دور بيشوف الأقسام المسموح له بيها بس.

تحت كل قسم فيه موديولات، والكود مقسّم عليها بنفس الترتيب:

| الموديول | فيه إيه |
| --- | --- |
| المبيعات | كاشير، فواتير، مرتجعات، ورديات، عروض وخصومات |
| المشتريات | فواتير شراء، موردين، أوامر شراء، استلام |
| المخزون | مخازن، أرصدة، تحويلات بين الفروع، جرد |
| الحسابات | قيود، خزينة وبنوك، سندات قبض وصرف، مراكز تكلفة |
| الموظفين والمرتبات | موظفين، حضور، مرتبات، سلف وخصومات |
| الشركاء | عملاء وموردين وأرصدة |
| التقارير | مبيعات، أرباح، مخزون، ضريبة، تقفيل يومية، كشف حساب |
| الإدارة | لوحة المالك: الشركات، الباقات، الاشتراكات، التفعيل |
| المزامنة | مزامنة الفروع والفرع الرئيسي |

التفاصيل الكاملة في [الخصائص](docs/features.md)، والباقات في [الباقات](docs/packs.md).

---

## المعمارية والتقنيات

- **التطبيق:** Flutter — ويندوز مكتبي أولاً، وواجهة واحدة متجاوبة (نفس الشاشة تتظبط على الشاشة الكبيرة والموبايل، من غير نسختين).
- **الحالة والبنية:** `flutter_bloc` للحالة، `go_router` للمسارات، `get_it` للحقن، `dartz` للنتائج والأخطاء، وبنية feature-first: كل موديول فيه `data` و`domain` و`presentation` جوّاه.
- **قاعدة البيانات المحلية:** Drift على SQLite، ملف قاعدة لكل شركة، عشان البرنامج يشتغل من غير نت.
- **الشبكة:** Dio على REST، كل الردود في غلاف واحد `ApiResponse<T>`، والتوكنز بتتجدّد في interceptor.
- **السيرفر:** NestJS + PostgreSQL، عزل كل شركة بـ `tenant_id` على كل جدول، صلاحيات لكل مسار، ومigrations مرقّمة.
- **الفلوس:** أعداد صحيحة بالقروش، مفيش كسور عشرية ولا فروق تقريب.
- **اللغة:** عربي أولاً بخط عربي كامل وRTL، وإنجليزي جنبه، وثيم فاتح وغامق.

أرقام حقيقية من المستودع (ديسمبر 2026):

| | العدد |
| --- | --- |
| ملفات Dart في التطبيق | 233 |
| ملفات اختبار في التطبيق | 81 |
| مواصفات مكتوبة (Spec Kit) | 20 |
| Controllers في السيرفر | 45 |
| مسارات API | 101 |
| جداول قاعدة البيانات | 36 |
| ملفات اختبار في السيرفر | 153 |
| Migrations | 38 |

التفاصيل في [المعمارية](docs/architecture.md).

---

## اللي شغال النهاردة واللي لسه

**شغال فعلاً في الكود:**

- تسجيل دخول حقيقي على السيرفر بأدوار (مش اختيار دور من قايمة).
- شاشة انتهاء الترخيص اللي بتمنع فتح البرنامج، مع بيانات التواصل.
- الهيكل الكامل للتطبيق: القائمة، الفروع، الصلاحيات، الثيم، اللغتين.
- شاشة تحصيل الكاشير، وشاشة ورديات المحاسب.
- لوحة إدارة المنصة: تسجيل دخول الإدارة، تفعيل الجهاز، إنشاء شركة.
- السيرفر: 101 مسار و36 جدول، منها المبيعات والمرتجعات والورديات والصلاحيات والتقارير والترخيص.
- الفلوس اتحوّلت لأعداد صحيحة بالقروش في كل المشروع.

**لسه مش شغال أو ناقص:**

- أغلب أقسام الشاشة الرئيسية لسه شاشات مؤقتة (placeholder) — المخزون والمشتريات والحسابات والتقارير والإعدادات.
- البيئة المنشورة شغالة فعلاً: 100 مسار من 101 على `/docs-json`، منها حفظ فاتورة البيع والأصناف والشركاء وستة مسارات تقارير، والـ CORS شغال.
- مفيش مزامنة بين الفرع والسيرفر لسه، ولا تحويلات بين المخازن، ولا جرد.
- الطباعة (إيصالات 58/80 مم وتقارير A4) متصممة ومش متوصّلة.
- البرنامج لسه ما اتبناش على ويندوز بشكل نهائي ولا اتجرب على جهاز حقيقي.

الجدول الكامل في [الحالة](docs/progress.md)، والخطة في [خريطة الطريق](docs/roadmap.md).

---

## التصميم (فيجما)

الشغل التصميمي الحقيقي في ملف قديم اسمه ERP SYSTEM DARK، فيه 28 فريم بيغطوا 18 شاشة، معظمها مطاعم ونقاط بيع. الملف اللي مربوط بالمشروع (Lyasma ERP) فيه طبقات قليلة ومفيش شاشات جاهزة. يعني التصميم مش مكتمل زي ما كان مخطط، وده مكتوب هنا بصراحة بدل ما نلف حولها.

---

## ملاحظات

- الكود في مستودع خاص. المستودع ده عرض فقط: وصف وشاشات، من غير أي سطر كود.
- مفيش أي بيانات عملاء أو شركات حقيقية في الصور ولا في الوصف.
- الأسعار والباقات مش منشورة هنا لأنها لسه مش نهائية.

---

# English

Lyasma is an integrated ERP for small and medium businesses: multi-company, multi-branch, multi-warehouse, with sales and POS, purchasing, inventory, accounting and treasury, HR and payroll, and reporting.

It is a Windows desktop application built with Flutter, designed to keep working offline on the cashier machine and sync with the server when a connection is available.

**This repository is a public showcase.** The source code is private and is not published here. Everything you see is a description of the product plus screenshots taken from the real application while it runs. No customer data appears anywhere; the names and numbers in the screens are sample data.

## What is here

- Screenshots from the running app: the sign-in screen, the platform admin sign-in, and the signed-in shell with its navigation.
- [Features](docs/features.md), [architecture and stack](docs/architecture.md), [industry packs](docs/packs.md), [API overview](docs/api.md).
- [What works today](docs/progress.md) and [what is planned](docs/roadmap.md).

## Stack

Flutter (desktop first, one responsive layout), flutter_bloc, go_router, get_it, drift on SQLite for the offline store, Dio over a single enveloped REST contract, and a NestJS + PostgreSQL server with per-company tenant isolation, per-route permissions and numbered migrations. Money is stored as integer piastres.

## Status

An early build with a real login, a real licence screen, the application shell, a cashier collection screen, an accountant shifts screen and the platform admin area. Most other sections are still placeholders, sync and printing are not wired yet, and the app has not been built on Windows for a final run. The deployed server serves 100 of the 101 routes, including invoice save, items, partners and the report routes, with CORS working. The honest breakdown is in [progress](docs/progress.md).

# راهنمای تکمیل قالب — Project Context (بخش ۲) و Current Task (بخش ۸)

این فایل مکمل [`ai-coding-agent-master-prompt-template.md`](../ai-coding-agent-master-prompt-template.md) است. برای هر فیلد: **چرا برای عامل هوش مصنوعی مهم است** + یک مثال از دنیای **وب‌اپلیکیشن** و یک مثال از دنیای **اپلیکیشن اندروید**. در انتها هم دو نمونهٔ کامل و آماده برای کپی آورده‌ام.

> نکتهٔ کلی دربارهٔ اندروید: خیلی از فیلدهای این جدول اصلاً برای وب طراحی شده‌اند (frontend/backend/database جدا). در اپلیکیشن موبایل، مرز بین این‌ها گاهی معنا ندارد یا شکل دیگری دارد — همان‌طور که در فیلدهای مربوطه توضیح داده‌ام.

---

## ۱. Project name
**چرا مهم است:** نامی است که عامل در کامیت‌ها، نام پکیج/ماژول‌ها و مستندات به آن ارجاع می‌دهد. کوتاه، یکتا و بدون ابهام باشد.

- 🌐 وب: `TaskFlow`
- 📱 اندروید: `RideMate Driver`

---

## ۲. One-line description
**چرا مهم است:** عامل را در یک جمله به «چرایی» وجود پروژه مسلط می‌کند؛ وقتی بعداً بین دو راه‌حل معماری مردد می‌ماند، همین جمله معیار تصمیم می‌شود.

- 🌐 وب: «داشبورد SaaS چندمستأجره برای مدیریت وظایف، اسپرینت و گزارش پیشرفت در تیم‌های ۱۰ تا ۲۰۰ نفره.»
- 📱 اندروید: «اپلیکیشن راننده برای پلتفرم تحویل کالا؛ باید در مناطق با پوشش ضعیف شبکه هم بدون قطعی کار کند (offline-first).»

---

## ۳. Target users / use case
**چرا مهم است:** تصمیم‌های UX، کارایی و حتی امنیت را شکل می‌دهد (کاربر سازمانی با کاربر عمومی نیازهای متفاوتی دارند).

- 🌐 وب: «مدیران پروژه و اعضای تیم؛ عمدتاً روی دسکتاپ، در ساعات اداری، با اتصال اینترنت پایدار.»
- 📱 اندروید: «رانندگان تحویل، اغلب حین رانندگی و با یک دست؛ گوشی‌های اندروید ورودی تا میان‌رده، اتصال شبکهٔ متغیر.»

---

## ۴. Platform(s)
**چرا مهم است:** مشخص می‌کند معماری باید بومی (native) باشد یا چندسکویی (cross-platform)؛ روی انتخاب فریم‌ورک، ابزار تست و مسیر انتشار مستقیماً اثر می‌گذارد.

- 🌐 وب: `web (responsive, desktop-first)`
- 📱 اندروید: `Android (native)` — اگر منظورتان چندسکویی است (Flutter / React Native / Kotlin Multiplatform)، همین‌جا صریحاً بنویسید؛ چون معماری و روش تست کاملاً فرق می‌کند.

---

## ۵. Frontend stack
**چرا مهم است:** بدون این، عامل ممکن است الگوی فریم‌ورک اشتباه (مثلاً Vue به‌جای React) پیشنهاد بدهد یا API ناسازگار با نسخهٔ نصب‌شده بنویسد.

- 🌐 وب: `Next.js 16 (App Router), TypeScript, Tailwind CSS, shadcn/ui`
- 📱 اندروید: `Kotlin, Jetpack Compose, Material 3`

*(در اندروید معمولاً به‌جای «frontend/backend» می‌گویید «کلاینت / بک‌اند remote» — فیلد بعدی را ببینید.)*

---

## ۶. Backend stack
**چرا مهم است:** تعیین می‌کند API چگونه نوشته و فراخوانی شود، و چه ابزار تستی لازم است.

- 🌐 وب: `Node.js + Express, REST API`
- 📱 اندروید — دو حالت رایج:
  - با بک‌اند اختصاصی: `Retrofit + OkHttp برای فراخوانی همان بک‌اند وب (Node/Express)`
  - بدون بک‌اند اختصاصی: `— بدون بک‌اند اختصاصی؛ Firebase (Firestore + Auth) به‌عنوان BaaS`

---

## ۷. Database
**چرا مهم است:** کوئری‌ها، migrationها و مدل داده مستقیماً به این وابسته‌اند.

- 🌐 وب: `PostgreSQL 16 + Prisma ORM`
- 📱 اندروید *(نکتهٔ کلیدی: اپ موبایل معمولاً دو پایگاه‌داده دارد)*:
  `لوکال: Room (روی SQLite) برای کش آفلاین و صف درخواست‌های ناموفق  |  ریموت: همان PostgreSQL بک‌اند، از طریق REST API`

---

## ۸. Infra / hosting
**چرا مهم است:** نحوهٔ دیپلوی، CI/CD و محدودیت‌های محیطی (مثل timeout سرورلس) را روشن می‌کند.

- 🌐 وب: `Vercel (frontend) + Docker روی AWS ECS (backend) + GitHub Actions برای CI/CD`
- 📱 اندروید: `Google Play Console (انتشار + کانال‌های internal/closed testing)، Firebase App Distribution برای بیلدهای QA، Fastlane + GitHub Actions برای امضا و انتشار خودکار، Firebase Crashlytics برای مانیتورینگ کرش`

---

## ۹. Package manager / build tool
**چرا مهم است:** عامل باید دقیقاً بداند با چه دستوری نصب/بیلد/تست کند.

- 🌐 وب: `pnpm + Turbopack`
- 📱 اندروید: `Gradle (Kotlin DSL) + Gradle Version Catalogs`

---

## ۱۰. Repository state
**چرا مهم است:** اگر مخزن از قبل وجود دارد، عامل باید طبق اصل «Explore» در بخش ۴ اول آن را بخواند، نه اینکه از صفر با کانونشن دلخواه خودش شروع کند.

- 🌐 وب: `existing — پروژهٔ ۱۸‌ماهه با ۴ مایکروسرویس؛ اول ساختار پوشهٔ apps/web را بخوان.`
- 📱 اندروید: `greenfield — چندماژولی طراحی شود: :app, :core-network, :core-database, :feature-tracking`

---

## ۱۱. Style guide / lint config
**چرا مهم است:** از تولید کدی که با بقیهٔ پروژه هم‌خوان نیست جلوگیری می‌کند.

- 🌐 وب: `.eslintrc (پیکربندی Next.js) + Prettier + eslint-plugin-tailwindcss برای ترتیب کلاس‌ها`
- 📱 اندروید: `ktlint + راهنمای رسمی Android Kotlin Style Guide گوگل؛ فایل .editorconfig در ریشهٔ مخزن`

---

## ۱۲. Non-functional requirements
**چرا مهم است:** محدودیت‌هایی که در کد دیده نمی‌شوند اما تصمیم معماری را عوض می‌کنند: مقیاس، تأخیر، آفلاین، انطباق قانونی.

- 🌐 وب: «۵۰۰۰ کاربر همزمان؛ p95 زمان پاسخ API زیر ۳۰۰ میلی‌ثانیه؛ انطباق با GDPR برای کاربران اروپایی؛ دسترس‌پذیری مطابق WCAG 2.2 AA.»
- 📱 اندروید: «آفلاین‌بودن کامل با همگام‌سازی صف پس از بازگشت شبکه؛ `minSdk = 26` (پوشش اکثریت دستگاه‌های فعال هدف)؛ `targetSdk = 36` (Android 16) — از ۳۱ اوت ۲۰۲۶ گوگل‌پلی اپ‌های جدید را فقط با این تارگت یا بالاتر می‌پذیرد؛ حجم AAB زیر ۱۵۰ مگابایت؛ پشتیبانی TalkBack.»
  *(منبع الزام targetSdk: support.google.com/googleplay/android-developer/answer/11926878 — چون این عدد سالانه توسط گوگل بالا می‌رود، هنگام استفادهٔ واقعی دوباره چک کنید.)*

---

## ۱۳. Explicitly out of scope
**چرا مهم است:** از scope creep توسط عامل جلوگیری می‌کند — صریحاً می‌گویید چه چیزی را **نباید** بسازد.

- 🌐 وب: «بدون اپ موبایل بومی در این فاز؛ بدون پرداخت درون‌برنامه‌ای (موکول به فاز ۲)؛ بدون چندزبانگی در v1.»
- 📱 اندروید: «بدون نسخهٔ iOS در این فاز؛ بدون بهینه‌سازی تبلت/فولدینگ در v1؛ بدون تم تاریک سفارشی (فقط از تم سیستم پیروی می‌کند).»

---

## بخش ۸ — Current Task
**فرق کلیدی با بخش ۲:** بخش ۲ یک‌بار برای کل عمر پروژه پر می‌شود؛ **این بخش را هر بار که کار تازه‌ای می‌خواهید، از نو می‌نویسید.** هرچه input/output/edge case/acceptance criteria دقیق‌تر باشد، احتمال درست‌دربیامدن خروجی در همان تلاش اول بیشتر است.

### 🌐 مثال کامل — وب
```
Add a "forgot password" flow.
- Input: email address, submitted from the existing form at /login.
- Output: on submit, email a time-limited (30 min) reset link; visiting the link shows
  a form to set a new password (min 10 chars, at least 1 number).
- Edge cases: unknown email → show the same generic "check your inbox" message (never
  reveal whether the account exists); expired/used token → clear error + a "resend" action;
  rate-limit to 5 requests per email per hour.
- Acceptance criteria: unit tests for token generation/expiry; integration test covering
  the full email → reset → login path; only a hash of the token is stored, never the raw value.
- Out of scope for this task: SMS-based reset; social-login accounts (no password to reset).
```

### 📱 مثال کامل — اندروید
```
Add offline queueing for failed "mark delivery complete" requests.
- Input: driver taps "Delivered" while offline, or the API call times out.
- Output: the action is saved to a local Room-backed queue and shown as "Pending sync";
  WorkManager retries with exponential backoff once connectivity returns; UI updates to
  "Synced" on success.
- Edge cases: app killed before sync — queue must survive process death; same delivery
  marked complete twice (once offline, once online before sync finishes) — dedupe by
  delivery ID; queue grows unbounded after days offline — cap at 200 items, oldest-first
  eviction with a visible warning banner.
- Acceptance criteria: WorkManager unit tests for retry/backoff behavior; Room DAO tests
  for the queue; a manual airplane-mode test plan documented in the PR description.
- Out of scope for this task: real-time driver-to-driver handoff; multi-device login
  conflict resolution.
```

---

## نمونهٔ کامل بخش ۲ — آمادهٔ کپی

### 🌐 وب (TaskFlow)
| Field | Value |
|---|---|
| Project name | TaskFlow |
| One-line description | داشبورد SaaS چندمستأجره برای مدیریت وظایف، اسپرینت و گزارش پیشرفت |
| Target users / use case | مدیران پروژه و اعضای تیم، ۱۰ تا ۲۰۰ نفره، عمدتاً دسکتاپ |
| Platform(s) | web (responsive, desktop-first) |
| Frontend stack | Next.js 16 (App Router), TypeScript, Tailwind CSS, shadcn/ui |
| Backend stack | Node.js + Express, REST API |
| Database | PostgreSQL 16 + Prisma |
| Infra / hosting | Vercel (frontend) + Docker on AWS ECS (backend) + GitHub Actions |
| Package manager / build tool | pnpm + Turbopack |
| Repository state | existing — read apps/web folder structure first |
| Style guide / lint config | .eslintrc (Next.js config) + Prettier |
| Non-functional requirements | 5k concurrent users, API p95 < 300ms, GDPR (EU users), WCAG 2.2 AA |
| Explicitly out of scope | native mobile app, in-app payments (phase 2), i18n (v1) |

### 📱 اندروید (RideMate Driver)
| Field | Value |
|---|---|
| Project name | RideMate Driver |
| One-line description | اپ راننده برای پلتفرم تحویل کالا، offline-first |
| Target users / use case | رانندگان تحویل، حین رانندگی، گوشی‌های میان‌رده |
| Platform(s) | Android (native) |
| Frontend stack | Kotlin, Jetpack Compose, Material 3 |
| Backend stack | Retrofit + OkHttp → همان بک‌اند Node/Express |
| Database | Local: Room (SQLite) برای کش/صف · Remote: PostgreSQL از طریق API |
| Infra / hosting | Google Play Console, Firebase App Distribution, Fastlane + GitHub Actions, Firebase Crashlytics |
| Package manager / build tool | Gradle (Kotlin DSL) + Version Catalogs |
| Repository state | greenfield — multi-module: :app, :core-network, :core-database, :feature-tracking |
| Style guide / lint config | ktlint + Android Kotlin Style Guide + .editorconfig |
| Non-functional requirements | offline-first, minSdk 26, targetSdk 36 (Android 16), AAB < 150MB, TalkBack |
| Explicitly out of scope | iOS version, tablet/foldable optimization (v1), custom dark theme |

---

**منابع فنی استفاده‌شده در مثال‌ها** (برای بررسی مجدد در آینده، چون این‌ها سالانه/فصلی به‌روزرسانی می‌شوند):
- نسخهٔ پایدار فعلی Next.js: releases.sh/vercel/nextjs
- الزام targetSdk گوگل‌پلی: support.google.com/googleplay/android-developer/answer/11926878

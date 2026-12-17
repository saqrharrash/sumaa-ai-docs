# سُمعة — Sumaa AI

**منصة SaaS متكاملة لإدارة السمعة الرقمية والرد الذكي على تقييمات Google Maps**

A complete SaaS platform for online reputation management and AI-powered Google Reviews responses — Arabic-first, English-supported, RTL/LTR.

**Live:** https://sumaa-ai.onrender.com · **Demo:** `admin@sumaa.test` / `password` · **Public sandbox:** `/sandbox`

## Screenshots / لقطات الشاشة

| لوحة القيادة Dashboard | صندوق التقييمات Inbox | البيئة التجريبية Sandbox |
|---|---|---|
| ![Dashboard](screenshots/dashboard.png) | ![Inbox](screenshots/inbox.png) | ![Sandbox](screenshots/sandbox.png) |

| معزز QR Booster | التقارير Insights |
|---|---|
| ![Booster](screenshots/booster.png) | ![Insights](screenshots/insights.png) |

---
---

# 🇸🇦 القسم العربي

## نظرة عامة

سُمعة (Sumaa) منصة متكاملة تحوّل تقييمات العملاء إلى ميزة تنافسية:

- **تحليل ذكي فوري** لكل تقييم: مشاعر، لهجة خليجية، جوانب (طعام/خدمة/نظافة/سعر)، درجة خطورة
- **3 ردود AI جاهزة** لكل تقييم (مختصر / مفصّل / تعويضي) بنبرة علامتك التجارية
- **صندوق وارد موحّد** لإدارة والرد والنشر على التقييمات
- **معزز QR** لتوجيه التقييمات الإيجابية إلى Google والسلبية إلى قناة داخلية
- **تقارير تنفيذية أسبوعية** PDF بسرد AI ونقاط قوة وضعف
- **REST API + Webhooks** للتكامل مع أي نظام
- **واجهة ثنائية اللغة** عربي/إنجليزي مع تبديل RTL/LTR فوري

## التقنيات

| الطبقة | التقنية |
|---|---|
| Backend | **Laravel 13** (PHP 8.4) — MVC + Service Layer + Jobs + Events |
| Frontend | **Livewire 4** (reactive UI بدون SPA) + **Tailwind CSS** + Alpine.js + ApexCharts |
| AI | **OpenAI** (GPT-4o-mini / GPT-4o structured output) عبر `AiGateway` interface + `HeuristicAiGateway` احتياطي يعمل بدون مفتاح API |
| Database | **PostgreSQL 16** (Neon) إنتاجاً · SQLite للتطوير — UUIDs + JSON columns |
| Auth & API | **Laravel Breeze** + **Sanctum** (scoped tokens + abilities) |
| PDF | **barryvdh/laravel-dompdf** للتقارير الأسبوعية |
| i18n | JSON translation files + middleware تلقائي للغة والاتجاه |
| DevOps | **Docker** multi-stage (Node assets + PHP 8.4 Apache) · **Render** (web service) · **Neon** (Postgres) · CI/CD عبر GitHub push |

## الوحدات

| المسار | الوحدة | الوظائف |
|---|---|---|
| `/dashboard` | لوحة القيادة | KPIs (متوسط التقييم، NPS، نسبة الرد)، اتجاه التقييم، تحليل الجوانب، ترتيب الفروع، قائمة التنبيهات الحرجة |
| `/inbox` | صندوق التقييمات | 4 تبويبات + فلاتر، توليد مسودات AI، نشر/نسخ/تجاهل، محاكاة تقييمات |
| `/smart-replies` | الرد الذكي | نبرة العلامة (خليجية/راقية/شبابية)، قواعد الرد التلقائي، الكلمات المحظورة |
| `/booster` | معزز QR | روابط تقييم لكل فرع، بوابة الفرز (4-5★→Google، 1-3★→شكوى داخلية)، صندوق الشكاوى |
| `/insights` | التقارير | تقرير أسبوعي بسرد AI، نقاط القوة/الضعف، تصدير PDF |
| `/developer` | مركز المطورين | API Keys بصلاحيات scoped، Webhooks مع HMAC-SHA256 + exponential backoff + dead-letter، سجل التسليم |
| `/settings` | الإعدادات | الفروع وربط Google Place ID، الفريق والصلاحيات RBAC، الباقات وحصص AI |
| `/sandbox` | بيئة تجريبية | صفحة عامة بدون تسجيل — الصق أي تقييم وشاهد التحليل والردود خلال ثوانٍ |

## البنية المعمارية

```
┌─────────────┐   ┌──────────────┐   ┌─────────────────┐
│  Livewire UI │   │   REST API   │   │  Public Pages   │
│  (Blade+TW)  │   │  (Sanctum)   │   │  /sandbox /f/*  │
└──────┬──────┘   └──────┬───────┘   └────────┬────────┘
       └─────────────────┼────────────────────┘
                         ▼
              ┌─────────────────────┐
              │  Services Layer     │
              │  ReviewIntelligence │──► AiGateway ──► OpenAI / Heuristic
              │  ReviewSyncService  │──► ReviewSource (Google/Mock)
              │  WebhookDispatcher  │──► DeliverWebhook job (backoff)
              └──────────┬──────────┘
                         ▼
              ┌─────────────────────┐
              │  PostgreSQL +       │
              │  tenant_id Global   │
              │  Scope (multi-tenant)│
              └─────────────────────┘
```

###Multi-Tenancy
كل جدول مرتبط بمستأجر عبر `tenant_id` + `BelongsToTenant` trait الذي يطبّق **Global Scope** تلقائياً — العزل بين المستأجرين مفروض على مستوى الاستعلامات، لا يمكن تجاوزه بالخطأ.

### AI Pipeline
1. **التحليل:** language detection → dialect (خليجية/فصحى/إنجليزية) → aspect extraction (طعام/خدمة/نظافة/انتظار/سعر) → sentiment scoring
2. **الرد:** توليد 3 صيغ ردود بنبرة العلامة عبر OpenAI structured output (أو قوالب heuristic ذكية بدون مفتاح)
3. **الاحتواء:** تقييمات 1-2★ تُصنّف Critical → حدث `CriticalReviewDetected` → تنبيه فوري
4. **التكلفة:** كل نداء AI يُسجّل في `ai_generations` (tokens, cost, latency, model)

### Webhooks الصادرة
`WebhookDispatcher` → جدول `webhook_deliveries` → `DeliverWebhook` job:
- توقيع `X-Sumaa-Signature: sha256=HMAC(timestamp.body, secret)`
- Exponential backoff: 1m → 5m → 30m → 2h → 12h ثم Dead-letter
- إعادة إرسال يدوية من `/developer`

## API v1

```
POST /api/v1/ai/analyze-and-reply        (scope: ai:generate)
POST /api/v1/booster/send-invite         (scope: booster:send)   ← idempotent
GET  /api/v1/locations/{id}/reviews      (scope: reviews:read)
POST /api/v1/reviews/{id}/publish-reply  (scope: reviews:reply)
GET  /api/v1/locations/{id}/analytics    (scope: analytics:read)
```

المصادقة: `Authorization: Bearer sk_live_...` — Rate limiting لكل مفتاح + Scopes دقيقة.

## التشغيل المحلي

```bash
composer install
npm install && npm run build
cp .env.example .env && php artisan key:generate
php artisan migrate:fresh --seed
php artisan serve
```

للـ jobs والمجدول:
```bash
php artisan queue:work
php artisan schedule:work
```

## متغيرات البيئة (.env)

| المتغير | الافتراضي | الوظيفة |
|---|---|---|
| `SUMAA_AI_PROVIDER` | `openai` | `openai` أو `heuristic` |
| `OPENAI_API_KEY` | فارغ | بدونه يعمل المحرك المحلي كاملاً |
| `SUMAA_GOOGLE_SYNC` | `false` | مزامنة Google Business Profile (يتطلب اعتماد Google) |
| `SUMAA_GOOGLE_PUBLISH` | `false` | النشر التلقائي على Google |
| `SUMAA_WHATSAPP_ALERTS` | `false` | تنبيهات WhatsApp Cloud API |
| `SUMAA_AUTO_REPLY_POSITIVE` | `false` | رد تلقائي للتقييمات الإيجابية فقط |
| `RUN_WORKERS` | `true` | queue + scheduler داخل الحاوية |

## النشر (Render + Neon)

- **Web service:** Docker multi-stage — Node يبني الأصول ثم PHP 8.4 Apache
- **Entry point:** `docker/entrypoint.sh` — يربط `$PORT`، يشغّل migrations + seed (idempotent)، config/route/view cache، queue worker + scheduler
- **DB:** Neon PostgreSQL (Frankfurt) عبر `DB_*` env vars
- أي push على `main` ينشر تلقائياً

## ملاحظات

- بدون `OPENAI_API_KEY` يعمل كل شيء عبر `HeuristicAiGateway` — مثالي للعروض التجريبية
- نشر ردود Google الفعلي يتطلب OAuth2 + اعتماد Google Business Profile API — الكود جاهز خلف `SUMAA_GOOGLE_PUBLISH`
- خطة Render المجانية: الخدمة تنام عند الخمول وتستغرق ~30 ثانية للإيقاظ

---
---

# 🇬🇧 English Section

## Overview

**Sumaa** is a complete SaaS platform that turns customer reviews into a competitive advantage:

- **Instant AI analysis** of every review: sentiment, Gulf dialect detection, aspect extraction (food/service/cleanliness/price/wait), severity scoring
- **3 ready AI replies** per review (short / detailed / compensation) in your brand tone
- **Unified inbox** to manage, reply to, and publish reviews
- **QR Booster** routing happy customers (4-5★) to Google and unhappy ones (1-3★) to a private complaint channel
- **Weekly executive PDF reports** with AI narrative, strengths & weaknesses
- **REST API + signed Webhooks** for any integration
- **Bilingual UI** Arabic/English with instant RTL/LTR switching

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | **Laravel 13** (PHP 8.4) — MVC + Service Layer + Jobs + Events |
| Frontend | **Livewire 4** (reactive UI, no SPA) + **Tailwind CSS** + Alpine.js + ApexCharts |
| AI | **OpenAI** (GPT-4o-mini / GPT-4o structured output) behind an `AiGateway` interface + `HeuristicAiGateway` fallback that works with no API key |
| Database | **PostgreSQL 16** (Neon) in production · SQLite for local dev — UUIDs + JSON columns |
| Auth & API | **Laravel Breeze** + **Sanctum** (scoped tokens + abilities) |
| PDF | **barryvdh/laravel-dompdf** for weekly reports |
| i18n | JSON translation files + locale/direction middleware |
| DevOps | **Docker** multi-stage (Node assets + PHP 8.4 Apache) · **Render** web service · **Neon** Postgres · GitHub push auto-deploy |

## Modules

| Route | Module | Features |
|---|---|---|
| `/dashboard` | Command Center | KPIs (avg rating, response rate), rating trend, aspect analysis, location ranking, critical alerts queue |
| `/inbox` | Reviews Inbox | 4 tabs + filters, AI draft generation, publish/copy/dismiss, review simulation |
| `/smart-replies` | Smart Reply Engine | Brand tone (Gulf/formal/youthful), auto-reply rules, banned words |
| `/booster` | QR Booster | Per-location review links, rating gate (4-5★→Google, 1-3★→internal complaint), complaint inbox |
| `/insights` | Reports | Weekly AI-narrated report, strengths/weaknesses, PDF export |
| `/developer` | Developer Hub | Scoped API keys, HMAC-signed webhooks with exponential backoff + dead-letter, delivery log |
| `/settings` | Settings | Locations & Google Place ID linking, team RBAC, plans & AI quotas |
| `/sandbox` | Live Sandbox | Public no-login demo — paste any review and see analysis + replies in seconds |

## Architecture

- **Multi-tenancy:** `tenant_id` on every table + `BelongsToTenant` trait applying a **Global Scope** — tenant isolation is enforced at the query level.
- **AI Pipeline:** `ReviewIntelligenceService` — dialect/sentiment/aspect analysis (heuristics → LLM structured output) → 3 reply drafts → critical alert → webhooks.
- **Webhooks:** `WebhookDispatcher` → `webhook_deliveries` → `DeliverWebhook` job with exponential backoff (1m/5m/30m/2h/12h) and dead-lettering.
- **Idempotency:** dedupe on `google_review_id`, rate limits on `booster/send-invite`, UUID primary keys everywhere.
- **Cost tracking:** `ai_generations` table logs tokens/cost/latency per AI call.

## API v1

```
POST /api/v1/ai/analyze-and-reply        (scope: ai:generate)
POST /api/v1/booster/send-invite         (scope: booster:send)   ← idempotent
GET  /api/v1/locations/{id}/reviews      (scope: reviews:read)
POST /api/v1/reviews/{id}/publish-reply  (scope: reviews:reply)
GET  /api/v1/locations/{id}/analytics    (scope: analytics:read)
```

Auth: `Authorization: Bearer sk_live_...` — per-key rate limiting + fine-grained scopes. Outbound webhooks are signed `X-Sumaa-Signature: sha256=HMAC(timestamp.body, secret)`.

## Local Setup

```bash
composer install
npm install && npm run build
cp .env.example .env && php artisan key:generate
php artisan migrate:fresh --seed
php artisan serve
```

For jobs & scheduler:
```bash
php artisan queue:work
php artisan schedule:work
```

## Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `SUMAA_AI_PROVIDER` | `openai` | `openai` or `heuristic` |
| `OPENAI_API_KEY` | empty | Without it the local engine handles everything |
| `SUMAA_GOOGLE_SYNC` | `false` | Google Business Profile sync (requires Google approval) |
| `SUMAA_GOOGLE_PUBLISH` | `false` | Auto-publish replies to Google |
| `SUMAA_WHATSAPP_ALERTS` | `false` | WhatsApp Cloud API alerts |
| `SUMAA_AUTO_REPLY_POSITIVE` | `false` | Auto-reply to positive reviews only |
| `RUN_WORKERS` | `true` | queue + scheduler inside the container |

## Deployment (Render + Neon)

- **Web service:** multi-stage Docker — Node builds assets, PHP 8.4 Apache serves
- **Entrypoint:** `docker/entrypoint.sh` — binds `$PORT`, runs migrations + seed (idempotent), config/route/view cache, queue worker + scheduler
- **DB:** Neon PostgreSQL (Frankfurt) via `DB_*` env vars
- Every push to `main` auto-deploys

## Notes

- Without `OPENAI_API_KEY` everything runs on `HeuristicAiGateway` — ideal for demos
- Real Google review publishing requires OAuth2 + Google Business Profile API approval — code is ready behind `SUMAA_GOOGLE_PUBLISH`
- Render free tier: services sleep on inactivity (~30s cold start)

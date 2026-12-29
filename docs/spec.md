# Folio — Product & Technical Spec

## 1. Overview & Core Flow
**Folio** is an AI site builder for one-page sites — portfolios, product landing pages, and link pages — for anyone who needs a polished page fast.
**Core flow:** `describe it` → `AI builds the page live` → `edit` → `publish` → `share`.

Visual truth: `docs/prototype/index.html` and `docs/prototype/editor.html` (colors, `Geist` + `Newsreader` typography, spacing, and components). Stack: Next.js App Router, strict TypeScript, Tailwind CSS, Prisma + Prisma Postgres, Clerk (auth & billing), PostHog, OpenAI SDK, Vercel Blob.

## 2. Features
- **Landing Page (`/`)**: Hero prompt box with quick-fill chips (*Portfolio*, *Landing page*, *Link page*), features bento, Free vs. Pro pricing, FAQ, and footer. Submitting a prompt stashes it across Clerk sign-up and auto-starts the live build. *(GitHub import is deferred post-v1.)*
- **Accounts & Dashboard (`/dashboard`)**: Clerk sign-up/sign-in. Lists user sites (Free: 1 site max; Pro: multiple sites), views summary, and links to editor, site settings, and billing.
- **Live AI Build**: From the user's prompt (or pasted resume), AI streams a design brief first, then generates and inserts one section at a time into the live canvas. First-time site draft is free (0 AI edit credits).
- **Templates (`/new`)**: Optional start with 3 templates — **Portfolio**, **Landing Page**, **Link Page** — filled by AI with the user's content.
- **Editor (`/editor/[id]`)**: 3-pane prototype layout:
  - *Left*: AI chat with `@element/section` targeting, undoable change cards, and suggestion chips (`ai_edit_applied`, 1 credit per edit).
  - *Center*: Desktop/mobile canvas, floating toolbar on click (inline text edit, bold/italic/align, link edit, image upload/replace, section move/duplicate/hide/delete), and `⌘Z`/Undo.
  - *Right*: **Look** panel (accent color, font pairs, corners, light/dark mode) and **Sections** panel (show/hide, reorder, duplicate, delete, AI add section).
- **Image Uploads**: Profile photo and project images uploaded via toolbar or drag-and-drop to Vercel Blob.
- **Publishing & Stats (`/s/[slug]`, `/dashboard/sites/[id]`)**: One-click publish with slug availability check. Settings manage slug, SEO title/description, and badge visibility (Pro). Stats show daily views and `?ref=`/referrer source.

## 3. Plans & Limits (via Clerk Billing, never stored as authoritative in DB)
- **Free ($0)**: 1 site, 10 AI edits/month (overridable via `free-ai-allowance`), "Made with Folio" badge shown, 7 days of view stats.
- **Pro ($9/mo)**: Multiple sites, 200 AI edits/month, badge removable, full view history by source.

## 4. Site Format & Safety Layer
- **Site data**: `{ theme: { mode, accent, displayFont, bodyFont, corners }, pageInfo: { title, description, hideBadge }, sections: [{ id, name, html, hidden? }] }`. Section `html` uses Tailwind classes and theme CSS variables.
- **Single mutation layer**: Both the UI editor and AI tools mutate sites exclusively via shared site functions (`setTheme`, `setPageInfo`, `insertSection`, `replaceSection`, `updateSectionHtml`, `reorderSections`, `toggleSection`, `deleteSection`).
- **Sanitizer (runs before every save)**: Strips `<script>`, `<iframe>`, `<form>`, `on*` attributes, `javascript:` URLs, and external `<img>` sources (only Vercel Blob URLs allowed; normal external `<a href>` links allowed).
- **Published isolation (`/s/[slug]`)**: Server-rendered HTML/CSS with **zero JS except a tiny view-counter beacon** (`sendBeacon`/`fetch` to `/api/views`). Never loads Clerk or PostHog client SDKs. Server records daily view + source in Postgres and forwards `site_viewed` to a separate PostHog project.

## 5. Analytics, Flag, Experiment & Survey
- **Typed events file (`lib/analytics.ts`)**: All events defined in one typed module; no raw string event names elsewhere.
- **Funnel**: `prompt_submitted` → `signed_up` → `site_generated` → `site_edited` → `site_published`.
- **Other events**: `ai_edit_applied`, `site_viewed` (separate PostHog project), `paywall_shown`, `checkout_started`, `subscription_started`.
- **LLM tracing**: Every OpenAI SDK call is traced in PostHog.
- **Feature flag**: `free-ai-allowance` (controls monthly Free AI edit limit, default `10`).
- **Experiment**: First-draft model comparison (`fast` vs. `strong` model) on `site_generated`.
- **Survey**: One PostHog survey question triggered after a user's first AI build.

## 6. Out of Scope
Custom domains, multiple pages per site, contact/lead forms, e-commerce, teams, and GitHub profile import.

## 7. Build Order (1 session/step, browser-verifiable)
1. **PostHog and the events file** — PostHog SDKs + typed `lib/analytics.ts`; fire a test event from the starter page and verify in PostHog.
2. **Landing page** — Prototype landing UI, prompt box + quick-fill chips, `prompt_submitted` event.
3. **Accounts & Dashboard shell** — Clerk auth (`signed_up`), protected `/dashboard`, and prompt-to-signup handoff.
4. **Site format, safety layer, and DB saving** — Prisma `Site`/`SiteView` schema, HTML sanitizer, shared mutation functions, and `/preview-test` rendering a sanitized sample site.
5. **Editor** — 3-pane editor with Look/Sections panels, inline text/style/link edits, desktop/mobile toggle, undo, and Postgres persistence (`site_edited`).
6. **AI build and chat edits** — Streaming design brief + section-by-section draft (`site_generated`), `@target` chat edits (`ai_edit_applied`), and PostHog LLM tracing.
7. **Templates** — Portfolio, Landing page, and Link page starter flow (`/new`) filled by AI from user input.
8. **Image uploads** — Vercel Blob upload endpoint, toolbar picker + drag-and-drop, and Blob-only image sanitization.
9. **Publishing, site views, and Dashboard stats/settings** — Slug claim + `/s/[slug]` (`site_published`), view-counter beacon (`site_viewed` to separate PostHog project + Postgres stats), and `/dashboard` stats + SEO/slug settings.
10. **Billing** — Clerk Billing Free vs. Pro ($9), site/edit quota enforcement, paywall modal (`paywall_shown` → `checkout_started` → `subscription_started`), and badge toggle.
11. **Flag, experiment, and survey** — `free-ai-allowance` flag, fast vs. strong first-draft experiment, and post-first-build survey.
12. **Deploy** — Production `.env.example`/Vercel env vars, Prisma Postgres migration, and live end-to-end check.

# WeedHub — CLAUDE.md

> Single source of truth for AI assistants working on this project.
> Updated: 27 November 2026 (slimmed; long reference moved to docs/). Serving Spanish only. See "Reference docs" below.

## What is WeedHub?

Spanish-language cannabis encyclopedia and community platform at **weedhub.info**. Target market: Latin America, starting with Mexico. Positioning for when cannabis becomes a legal business in Mexico.

**Owner/Developer:** Oswaldo (solo founder, technical, handles code + strategy)

## Tech Stack

- **Framework:** React Router v7 (SSR mode) + React 19
- **Database:** MongoDB + Mongoose 9
- **Styling:** Tailwind CSS v4 with oklch token system (dark + light theme)
- **Build:** Vite 7, ESM (`"type": "module"`)
- **Images:** Cloudinary (upload + transform + CDN). No stock photos: Pexels was removed 2026-11-22 (old URLs backed up in `backups/`). Strains without a real image render a type-colored initials card (`StrainThumb`) or a cartulina (`StrainSign`).
- **Email:** Resend (newsletter audiences)
- **Moderation:** Anthropic Claude Haiku (optional, for strain submissions)
- **AI Agent:** Vercel AI SDK + Claude (conversational strain recommender, streaming)
- **Image Generation:** fal.ai + Flux Schnell (`IMAGE_GEN_API_KEY`) — admin pipeline
- **Payments:** Stripe (B2B subscriptions for brands and dispensaries)
- **Design world:** "Rótulo y Cartulina" (Nov 2026 redesign) — hand-painted street signs + fluorescent market cards. Self-hosted fonts in `public/fonts/`: Bowlby One (rótulo lettering), Permanent Marker (cartulina names), Archivo variable (everything else, condensed via font-stretch). Tokens in `app/app.css`; light is default, `.dark` is the night wall. Direction contract: `.impeccable/surfaces/app-routes-index-tsx.md`.
- **Icons:** Lucide React
- **Deploy:** Docker (node:20-alpine, multi-stage build) + Vercel (weedhub-v2)
- **i18n:** code supports es/en/pt with prefix routing, but only **es** is served today (see Launch scope)

## Project Structure

```
app/
├── components/
│   ├── ui/           # Primitives (button, input, badge, share-button, etc.)
│   ├── layout/       # Layout components (navbar, footer, sidebar, newsletter-signup)
│   └── composite/    # Feature components (strain-card, review-card, terpene-radar, etc.)
├── content/          # i18n strings, articles, legal text, guides, glossary
├── lib/              # Server/shared modules (auth, db, seo, stripe, email, i18n, etc.)
├── models/           # Mongoose models (see table below)
├── routes/           # All pages, API routes, sitemap
├── services/         # Gamification + review services
├── types/            # TypeScript type definitions
└── constants/        # Shared constants (cannabis, effects, locations, gamification)
seed/
├── data/             # strains.json (870), cannabis.csv (2351), users.json, reviews.json
├── seed-full.ts      # Seeds 870 strains + 200 users + ~1500 reviews
└── migrate-*.ts      # Migration scripts
scripts/
├── gen-midjourney-prompts.ts   # Generates 870 Midjourney prompts from strains.json
├── upload-strain-cards.ts      # Bulk upload images to Cloudinary, updates strains.json
└── gen-social-posts.py         # Social media post template generator
prompts/                        # Generated Midjourney prompts (gitignored)
```

## Models (MongoDB)

| Model | Collection | Key Fields |
|-------|-----------|------------|
| User | users | email, username, passwordHash, role, level, badges[], points, following[], savedStrainsPublic |
| Strain | strains | name, slug, type (indica/sativa/hybrid), descriptionEs, terpenes[], effects[], flavors[], imageUrl, cannabinoidProfile, averageRatings, reviewCount |
| Review | reviews | userId, strainId, entityType, entityId, ratings (6 categories), method, context, effects[], status |
| Effect | effects | name, key, category (positive/negative), icon, labelEs/En/Pt, usageCount |
| StrainSubmission | strain_submissions | userId, strainData, status, moderationResult |
| SavedStrain | saved_strains | userId, strainId |
| Brand | brands | name, slug, ownerId, tier (free/premium/enterprise), isVerified, stripeCustomerId, stripeSubscriptionId, country, city, logo, products[] |
| Dispensary | dispensaries | name, slug, ownerId, tier, isVerified, stripeCustomerId, stripeSubscriptionId, address, mapCoords |
| Product | products | name, slug, brandId, category, thcContent, imageUrl |
| Post | posts | title, slug, body, authorId, category, upvotes, commentCount, status |
| GlossaryTerm | glossary_terms | term, slug, definition, locale, isActive |
| Article | articles | title, slug, body, category, author, tags, publishedAt, status, relatedStrains[] |
| LegalStatus | legal_statuses | country, status, details, updatedAt |
| QuickRating | quick_ratings | userId, strainId, rating (1-5) |

## Launch scope (23 Nov 2026, narrowed)

- **Spanish only.** `SUPPORTED_LOCALES = ["es"]`; `/pt/*` and `/en/*` 301 to Spanish (`app/routes/en-redirect.tsx`). pt translations stay in the DB (`*Pt` fields) for a future relaunch.
- **Feature flags** in `app/lib/features.ts` (constants): everything is on in dev, only `true` flags show in production. Off today: `foro`, `negocios` (marcas/dispensarios/productos), `pagos` (planes + Stripe), `top100`, `porCondicion` (/para). Hidden routes 404 and leave nav, sitemap and llms.txt. Business inquiries go to contacto@weedhub.info (manual).
- **Seed hidden, not deleted.** `seed/hide-seed.mjs` marks seed docs `source: "seed"`; the `hideSeed` mongoose plugin (`app/lib/seed-filter.server.ts`) filters them from every query unless `.setOptions({ includeSeed: true })`. Strain aggregates were snapshotted to `seedSnapshot` and reset. `--restore` undoes everything.
- **AI-native admin.** Every admin operation is a service (`app/services/*.server.ts`) exposed as an action (`app/ai/actions/*.server.ts`, registry in `app/ai/registry.server.ts`) and used by the admin route as a thin adapter. The admin agent (`/api/admin/ai`) and MCP (`/mcp`, `ADMIN_MCP_TOKEN`) share the 83 actions. Destructive actions require human confirmation. Full list: `docs/ADMIN-ACTIONS.md`.
- **Editorial review.** `app/services/content-review.server.ts` (service) → `/admin/revision` (UI route) + review actions in `app/ai/actions/content-review.server.ts` (agent). Records carry `revision.{status,reviewedAt,reviewedBy}`; only a human approves in the UI; agent edits reset to "pendiente". Strain `editorialNote` is public only when approved. Drafts: `npx tsx --env-file .env scripts/generate-editorial-notes.ts`.
- Admin agent model: `claude-opus-5-5`, effort medium, full chat history. Needs `ANTHROPIC_API_KEY`.
- Dev gotcha: models are registered with `mongoose.models.X || model(...)`; after changing a schema, restart the dev server or updates silently drop new fields.

## Data caveats (Nov 2026)

- Seed batch 2026-11-23 (`seed/seed-content.mjs`, removable with `--delete`): brands/products/dispensaries (fictional, unverified), magazine articles, forum threads, condition votes, quick ratings, saved strains, 14 users from BR/CO/AR/CL/UY. QA accounts via `seed/qa-accounts.mjs`.
- Locales served: es only (`SUPPORTED_LOCALES` in `app/lib/i18n.ts`). `/en/*` and `/pt/*` 301 to Spanish; en/pt strings remain in content files and the DB but are not served.
- All 1,570 reviews and 201 users were seeded on 2026-04-20 (`seed/data/reviews.json`); they are not real community activity. Owner decided to keep them for now. Don't write copy that calls them "real" or cites "miles de reseñas".
- Strain `effects` mix English and Spanish values; always go through `app/lib/effect-labels.ts` (`effectLabels`, `storedValuesFor`).
- No strain has `descriptions.pt`/`.en`; strain pages use `app/lib/strain-summary.ts` (data-built summary + FAQ) so pt/en pages aren't empty duplicates.

## Key Conventions

### Language
- All user-facing content in **Spanish** (Mexican Spanish)
- Code, comments, and variable names in **English**
- Flavors, effects, and terpene names are stored in Spanish

### Code Style
- ESM everywhere (`import`/`export`, no `require`)
- Server-only files suffixed `.server.ts`
- Zod 4 for validation
- `cn()` utility for conditional Tailwind classes (uses `clsx` + `tailwind-merge`)
- `inline style={{}}` for active/selected visual states (Tailwind `color-mix` arbitraries fail to compile)

### Component Patterns
- UI primitives in `components/ui/` — no business logic. Includes `ShareButton` (Web Share API + clipboard fallback)
- Composite components in `components/composite/` — feature-specific
- Layout components in `components/layout/` — page structure

### Error Boundaries
Key routes export `ErrorBoundary` for contained error handling: `strains.$slug`, `magazine.$slug`, `guias.$slug`. Root-level ErrorBoundary in `root.tsx`.

### Image Pipeline
**AI pipeline (active):** Admin generates images via `app/lib/image-gen.server.ts` (fal.ai + Flux Schnell). Prompt built from strain name/terpenes/type by `app/lib/strain-image-prompt.server.ts`. Images upload to Cloudinary and update `strain.imageUrl` automatically.
- Per-strain: edit dialog → "Generar con IA" button
- Bulk: `/admin/generate-images` — Top 100 queue, 5 parallel, real-time progress

**Midjourney pipeline (deprecated):** prompts exist in `scripts/gen-midjourney-prompts.ts` but the flow is replaced by the AI pipeline above.

`StrainThumb` renders `<img>` if `imageUrl` exists, otherwise a type-colored card with the strain's initials.

### Seeding
```bash
npm run seed              # Quick seed (~50 strains)
npm run seed:full         # Full seed (870 strains + 200 users + ~1500 reviews)
npm run seed:effects      # Seed effects collection
npm run seed:csv          # Import from cannabis.csv
```

### Stripe B2B Flow
1. User registers → creates brand/dispensary profile (free)
2. On brand/dispensary page: owner sees payment section
3. POST to `api/stripe/checkout` → redirects to Stripe Checkout (30-day trial)
4. On success: `api/stripe/webhook` sets `tier`, `isVerified: true`, stores `stripeCustomerId/SubscriptionId`
5. Manage/cancel: POST to `api/stripe/portal` → Stripe Customer Portal
6. Cancellation webhook → `tier: "free"`, `isVerified: false`

### Follow System
Users can follow other users. `profile.$username.tsx` shows follower/following counts, follow button uses `useFetcher` for optimistic UI. `api/users/:userId/follow` toggles `following[]` array.

## Reference docs (read when relevant)

- `docs/ROUTES.md` — full route map (public, auth, admin, API). Read when adding/changing routes or the sitemap.
- `docs/ENV.md` — environment variables. Read when touching config, integrations or deploy.
- `docs/AI-VISION.md` — AI architecture, current + planned AI features, AI conventions. Read when building AI features.
- `docs/STATUS.md` — historical done/pending/not-built list (July 2026). Read when planning work.
- `docs/ADMIN-ACTIONS.md`, `docs/FEATURES.md`, `docs/QA-ROADMAP.md`, `docs/SEO-AUDIT.md`, `docs/adr/`.
- AI server code: `app/lib/*.server.ts`; never throw to the user if an API key is missing (log + return null).

## Common Commands

```bash
npm run dev              # Dev server at localhost:5173
npm run build            # Production build
npm run typecheck        # Type check (runs react-router typegen + tsc)
npm run seed:full        # Full database seed (870 strains + 200 users + ~1500 reviews)

# Stripe dev (get webhook secret for local testing)
stripe listen --forward-to localhost:5173/api/stripe/webhook
```

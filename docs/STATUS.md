# Status (historical, July 2026)

> Moved from CLAUDE.md. Some items predate the Nov 2026 narrow launch (Spanish only, feature flags); CLAUDE.md wins on conflicts.


### Done ✅

**Core platform:**
- Full strain encyclopedia (3,036 strains, search, filter, detail pages, AggregateRating schema)
- Review system (6-category ratings, consumption context, effects tracking, helpful votes)
- Auth (session-based, role system: user/admin/moderator)
- User profiles with gamification (8+ badges, 5-level progression, points)
- Dual identity (username + anonymousHandle, default-anonymous publishing)
- Follow system (follow/unfollow, follower/following stats on profiles)
- Saved strains (private or public grid on profile)
- Onboarding flow (5 steps, captures experience/goals/methods/effects/metadata)
- Admin panel (14 sections: strains, reviews, submissions, effects, users, brands, products, dispensaries, categories, legal-status, glossary, articles, community, dashboard)
- Account deletion (`/profile/delete`) — anonymizes reviews, destroys session

**B2B / Monetization:**
- Brand directory + brand profiles (`/marcas`)
- Self-serve brand creation (`/marcas/registrar`)
- Brand profile editing (`/marcas/:slug/editar`, owner-gated)
- Dispensary directory + profiles + adding
- Stripe integration: checkout, webhook, Customer Portal
- 30-day free trial on Presencia Verificada
- Auto-verification on payment (webhook sets `isVerified: true`)
- Pricing page (`/planes`) with all tiers
- Subscription confirmation email

**SEO:**
- `buildMeta()` with hreflang (es, pt-BR, en, x-default) on all localized routes
- Sitemap with hreflang variants: strains (3,036×2, es/pt), glossary, guides, brands, dispensaries, magazine articles, community posts
- JSON-LD: WebSite, Organization (homepage), Product + AggregateRating (strains), Article + BreadcrumbList (magazine, guides), CollectionPage (magazine list), LocalBusiness (dispensaries)
- Locale-aware meta descriptions on all routes
- robots.txt: blocks `/api`, `/admin`, `/auth`, `/onboarding`, `/profile/edit`, `/logout`
- Plausible Analytics script (needs plausible.io account for `weedhub.info`)

**Content:**
- Magazine (`/magazine`) — article hub with categories, RSS feed
- Educational guides (`/guias`) — 10 guides in es/en/pt
- Cannabis glossary (`/glosario`) with definitions
- Mapa Verde (`/mapa-verde`) — legal status by country
- Condiciones médicas (`/para`) — browse strains by health goal
- AI strain recommender (`/recomendar`) — Claude-powered
- Community forums (`/comunidad`) — posts, categories, voting, comments
- Quick ratings (`/api/strains/:strainId/quick-rate`) — 1-5 stars without full review
- Top 100 strains (`/top-100`) — ranked by community rating
- Cannabis glossary (`/glosario`) — definitions, admin CRUD
- Mapa Verde (`/mapa-verde`) — legal status tracker by country, admin CRUD
- Condiciones médicas (`/para`) — browse strains by health goal, `helpsWithConditions` index

**UX / Conversion:**
- Newsletter section on homepage (above CTA)
- Newsletter CTA in onboarding step 5 (peak engagement)
- Share button (`ShareButton` component) on magazine articles and guide pages
- `OnboardingNewsletter` component — inline Resend form in step 5
- Error boundaries on key detail routes

**Email:**
- Welcome email on registration (`sendWelcomeEmail`) — sender: `contacto@weedhub.info`
- Subscription confirmation email (`sendSubscriptionConfirmationEmail`)
- New comment notification (`sendNewCommentEmail`) — fires when someone comments on your post
- New follower notification (`sendNewFollowerEmail`) — fires when someone follows you

**Analytics:**
- Vercel Analytics (`@vercel/analytics`) — page views, top pages, Core Web Vitals in Vercel dashboard

**Images:**
- AI image generation pipeline — fal.ai + Flux Schnell, per-strain + bulk Top 100

**UI / Design System:**
- Full DS Button refactor — zero legacy `btn btn-*` classes across all 40+ route files

### Pending 🔧
- **Stripe live mode:** Sandbox configured and tested; needs live price IDs + live secret key for production
- **RESEND_API_KEY:** Domain verified (`contacto@weedhub.info`), needs API key added to Vercel env
- **IMAGE_GEN_API_KEY:** fal.ai key needed to activate AI image generation
- **Google Search Console:** Submit sitemap, verify hreflang indexing
- **Rate limiting:** `/auth`, `/api/newsletter`, `/recomendar` have no throttling — Vercel Firewall rules (no code needed)
- **Sentry / error logging:** No production error tracking
- **Terpene name index:** Missing `{ "terpenes.name": 1 }` on Strain model — terpene filter does full scan

### Not Yet Built ❌
- **Conversational AI agent** — `/chat` or upgraded `/recomendar` with Vercel AI SDK + tool use (next priority)
- **Review forms for brands/dispensaries/products** — models exist, no submission UI
- **Reply notifications** — `CommentModel` has no `parentId` yet; add when threaded comments ship
- **Community full UX** — no rich text editor, no notification center
- **Brand analytics dashboard** — brands can't see their own traffic/review data
- **AI content tools (admin)** — strain description enrichment, article assistant, admin chat
- **Natural language search** — Claude-powered intent parsing over strain DB
- **Legal review** — privacy policy and terms for Mexican cannabis regulations

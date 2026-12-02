# Routes

> Moved from CLAUDE.md. Hidden-by-flag routes: see `app/lib/features.ts`.


### Public content (3 locales: es/pt/en)
- `/` — Landing page (hero, stats, featured strain, top strains, community voices, editorial teaser, newsletter section)
- `/strains` — Strain directory (search, filter by type/effect/terpene)
- `/strains/:slug` — Strain detail (ratings, reviews, terpene radar, similar strains, share)
- `/magazine` — Article hub (filtered by category, RSS link)
- `/magazine/:slug` — Article detail (full article, share button, newsletter, related strains)
- `/guias` — Educational guides hub (10 guides)
- `/guias/:slug` — Guide detail (share button, newsletter CTA)
- `/glosario` — Cannabis glossary
- `/glosario/:slug` — Glossary term detail
- `/community` — Community link (redirects to `/comunidad`)
- `/editorial` — Editorial link (maps to magazine)
- `/terminos` — Terms of service
- `/privacidad` — Privacy policy

### Single-locale public
- `/top-100` — Top 100 strains ranking
- `/mapa-verde` — Legal status by country
- `/mapa-verde/:country` — Country legal detail
- `/para` — Browse by medical condition
- `/para/:condition` — Condition strain list
- `/recomendar` — AI strain recommender
- `/magazine.rss` — RSS feed (20 latest articles)
- `/marcas` — Brand directory
- `/marcas/:slug` — Brand profile (payment section for owner)
- `/marcas/registrar` — Create brand (requires auth)
- `/marcas/:slug/editar` — Edit brand (owner or admin only)
- `/marcas/:slug/reclamar` — Claim unclaimed brand
- `/dispensarios` — Dispensary directory
- `/dispensarios/:slug` — Dispensary profile
- `/dispensarios/agregar` — Add dispensary
- `/productos` — Products directory
- `/productos/:slug` — Product detail
- `/comunidad` — Community posts (6 categories, sort by votes or date)
- `/comunidad/nuevo` — Create post (requires auth)
- `/comunidad/:slug` — Post detail
- `/planes` — Pricing page (brand/dispensary tiers)
- `/ds` — Design system preview

### Auth + profile
- `/auth` — Login / Register
- `/logout` — Destroy session
- `/onboarding` — 5-step user profile setup (experience, goals, methods, effects, metadata + newsletter CTA)
- `/profile` — Own profile
- `/profile/:username` — Public profile (follow, saved strains grid if public)
- `/profile/edit` — Edit profile (includes "Zona peligrosa" → delete account)
- `/profile/saved` — Saved strains list
- `/profile/delete` — Account deletion (confirm "ELIMINAR", anonymizes reviews)

### Admin panel (`/admin/*`)
`admin._index`, `admin.strains`, `admin.reviews`, `admin.submissions`, `admin.effects`, `admin.users`, `admin.product-categories`, `admin.brands`, `admin.products`, `admin.dispensaries`, `admin.legal-status`, `admin.glossary`, `admin.articles`, `admin.community`

### API routes
- `api/stripe/checkout` — Start Stripe Checkout session
- `api/stripe/webhook` — Stripe webhook handler (checkout.completed, subscription.updated, subscription.deleted)
- `api/stripe/portal` — Open Stripe Customer Portal
- `api/users/:userId/follow` — Follow/unfollow toggle
- `api/reviews/:reviewId/vote` — Helpful vote
- `api/posts/:postId/vote` — Upvote post
- `api/comments/:commentId/vote` — Upvote comment
- `api/strains/:strainId/quick-rate` — Star rating without full review
- `api/strains/:strainId/save` — Save/unsave strain
- `api/theme` — Toggle dark/light theme
- `api/newsletter` — Newsletter signup (Resend)
- `api/locale` — Switch locale cookie
- `api/strain-search` — Typeahead search (fuzzy Levenshtein ≤2)
- `api/admin/ai` — AI moderation call
- `sitemap.xml` — Dynamic sitemap (strains ×3 locales, glossary, guides, brands, dispensaries, magazine articles, community posts)

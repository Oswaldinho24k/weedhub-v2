# AI-Native Vision

> Moved from CLAUDE.md.


WeedHub is being built as an AI-native platform. AI is not a feature add-on — it's a first-class layer across both the public app and the admin. Every content, discovery, and operational workflow should have an AI path.

### Architecture

```
Vercel AI SDK (streaming, tool use, provider-agnostic)
    ↓
Claude (Anthropic) — reasoning, chat, content         fal.ai — image generation
    ↓                                                       ↓
Tool calls → MongoDB (real strain/user data)        Cloudinary (store + CDN)
```

- **Vercel AI SDK** is the primary layer for all conversational/streaming AI in the app
- **Claude Haiku** for fast, cheap tasks (moderation, search, quick suggestions)
- **Claude Sonnet** for quality tasks (full conversations, content generation)
- **fal.ai + Flux Schnell** for image generation (~$0.003/image)
- All agents have tool access to real WeedHub data (strains, effects, glossary) — not generic cannabis knowledge
- Provider-agnostic: swap models via env var without code changes

### AI Features — Current ✅

| Feature | Route / File | Model | Notes |
|---------|-------------|-------|-------|
| Strain submission moderation | `api/admin/ai` + `app/lib/moderation.server.ts` | Claude Haiku | Optional — skips if no API key |
| AI strain recommender (wizard) | `/recomendar` | Claude Haiku | 4-step structured wizard |
| AI image generation (per-strain) | `api/admin/generate-strain-image` + edit dialog | fal.ai Flux Schnell | Admin only, preview in dialog |
| AI image generation (bulk) | `/admin/generate-images` | fal.ai Flux Schnell | Top 100 queue, 5 parallel |

### AI Features — Planned 🔧

#### Web (user-facing)

**1. Conversational strain agent** — priority next feature
- Route: upgrade `/recomendar` or new `/chat`
- Stack: Vercel AI SDK + Claude Sonnet, streaming
- Tools the agent can call:
  - `searchStrains(filters)` — queries MongoDB, returns matching strains
  - `getStrainDetail(slug)` — full strain profile
  - `getEffectInfo(effectKey)` — effect description + common strains
  - `searchGlossary(term)` — definition lookup
- Context injected per request: user's experience level, preferred effects, consumption method (from `cannabisProfile`)
- Spanish, LATAM-aware system prompt
- No login required for basic queries; logged-in users get personalized context

**2. Natural language search**
- "algo relajante para el dolor de cabeza sin quedarse dormido" → strain results
- Replaces/augments the current fuzzy Levenshtein search at `api/strain-search`
- Claude parses intent → structured filters → MongoDB query

**3. Personalized homepage recommendations**
- For logged-in users: "Para ti" section on `/` based on saved strains + review history + onboarding profile
- Claude Haiku generates the filter set; MongoDB executes it

#### Admin (operational)

**4. Strain description enrichment**
- In edit dialog: "Mejorar descripción" button → Claude rewrites/translates descriptions (ES/EN/PT)
- Also: auto-suggest terpenes/effects/flavors from the description text

**5. Magazine article assistant**
- In article editor: AI drafts article body from a title + outline
- Auto-suggests SEO meta description, tags, related strains

**6. Admin chat (natural language queries)**
- "¿Cuántas reseñas se publicaron esta semana?" → Claude queries the DB via tools and answers
- Replaces hand-written MongoDB queries for non-technical admin tasks

### AI Conventions

- All AI server code lives in `app/lib/` with `.server.ts` suffix
- `app/lib/moderation.server.ts` — submission moderation
- `app/lib/image-gen.server.ts` — image generation (provider-agnostic wrapper)
- `app/lib/strain-image-prompt.server.ts` — prompt builder (color/structure logic)
- Future: `app/lib/ai-agent.server.ts` — conversational agent tools
- All AI calls are fire-and-forget where possible; never block user actions waiting for AI
- Always degrade gracefully: if API key missing → log + return null, never throw to user

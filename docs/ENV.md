# Environment Variables

> Moved from CLAUDE.md.


```
# Database + sessions
MONGODB_URI=            # MongoDB connection string
SESSION_SECRET=         # Session encryption (min 32 chars)

# Cloudinary (strain image upload + CDN)
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# Email (Resend) — sender: contacto@weedhub.info (domain verified ✅)
RESEND_API_KEY=
RESEND_AUDIENCE_ID=

# AI — Anthropic (moderation + conversational agent)
ANTHROPIC_API_KEY=

# AI — Image generation
IMAGE_GEN_API_KEY=      # fal.ai key (https://fal.ai/dashboard/keys)
IMAGE_GEN_PROVIDER=fal  # fal | replicate | openai

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Stripe (B2B self-serve)
STRIPE_SECRET_KEY=                   # sk_test_... or sk_live_...
STRIPE_WEBHOOK_SECRET=               # whsec_... (stripe listen --forward-to localhost:5173/api/stripe/webhook)
STRIPE_PRICE_PRESENCIA_BRAND=        # $49/mes — Presencia Verificada (marcas)
STRIPE_PRICE_DESTACADO_BRAND=        # $149/mes — Destacado (marcas)
STRIPE_PRICE_PRESENCIA_DISPENSARIO=  # $39/mes — Presencia Verificada (dispensarios)
STRIPE_PRICE_DESTACADO_DISPENSARIO=  # $99/mes — Destacado (dispensarios)
```

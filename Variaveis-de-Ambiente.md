# Variáveis de Ambiente

← [[Guia de Setup Local]] | [[Rodando os Testes]] →

---

> ⚠️ **NUNCA commite arquivos `.env` com valores reais no repositório.**  
> Commite apenas o `.env.example` com os nomes das variáveis e valores fictícios.

---

## Mobile — `apps/mobile/.env`

```env
# ── API ──
EXPO_PUBLIC_API_URL=https://api.vitasync.app/api/v1
EXPO_PUBLIC_API_URL_DEV=http://localhost:3000/api/v1

# ── Supabase Auth ──
EXPO_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=eyJhbGci...

# ── Google APIs ──
EXPO_PUBLIC_GOOGLE_MAPS_API_KEY=AIzaSy...
EXPO_PUBLIC_GOOGLE_PLACES_API_KEY=AIzaSy...

# ── Google OAuth (Fit + Drive) ──
EXPO_PUBLIC_GOOGLE_CLIENT_ID=xxxxx.apps.googleusercontent.com

# ── Sentry (monitoramento de erros) ──
EXPO_PUBLIC_SENTRY_DSN=https://xxxx@sentry.io/xxxx

# ── Feature flags ──
EXPO_PUBLIC_ENABLE_GOOGLE_FIT=true
EXPO_PUBLIC_ENABLE_GOOGLE_DRIVE=true
EXPO_PUBLIC_ENABLE_AI_INSIGHTS=false
```

---

## Backend — `apps/backend/.env`

```env
# ── Servidor ──
NODE_ENV=development
PORT=3000
HOST=0.0.0.0

# ── PostgreSQL (Supabase) ──
DATABASE_URL=postgresql://postgres:SENHA@db.xxxx.supabase.co:5432/postgres
DIRECT_URL=postgresql://postgres:SENHA@db.xxxx.supabase.co:5432/postgres

# ── MongoDB Atlas (feed social) ──
MONGODB_URI=mongodb+srv://vitasync:SENHA@cluster0.xxxx.mongodb.net/vitasync

# ── Upstash Redis (cache) ──
UPSTASH_REDIS_REST_URL=https://xxxx.upstash.io
UPSTASH_REDIS_REST_TOKEN=AXxx...

# ── Supabase Auth ──
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_SERVICE_ROLE_KEY=eyJhbGci...

# ── JWT ──
JWT_SECRET=uma-string-secreta-longa-e-aleatoria
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=30d

# ── Google OAuth ──
GOOGLE_CLIENT_ID=xxxxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=GOCSPX-xxxx

# ── OpenWeatherMap ──
OPENWEATHER_API_KEY=xxxx

# ── OpenAI (Pós-S3) ──
OPENAI_API_KEY=sk-proj-xxxx

# ── Resend (email) ──
RESEND_API_KEY=re_xxxx

# ── Sentry ──
SENTRY_DSN=https://xxxx@sentry.io/xxxx

# ── Railway (gerado automaticamente em produção) ──
RAILWAY_ENVIRONMENT=production
```

---

## Como obter cada chave

| Variável | Onde obter | Custo |
|----------|-----------|-------|
| SUPABASE_URL + ANON_KEY | supabase.com → projeto → Settings → API | Gratuito |
| MONGODB_URI | mongodb.com/atlas → Connect → Drivers | Gratuito |
| UPSTASH_REDIS | upstash.com → criar database | Gratuito |
| GOOGLE_MAPS_API_KEY | console.cloud.google.com → APIs → Maps | Gratuito até $200/mês |
| GOOGLE_PLACES_API_KEY | mesmo projeto do Google Cloud | Gratuito até $200/mês |
| GOOGLE_CLIENT_ID | console.cloud.google.com → OAuth 2.0 | Gratuito |
| OPENWEATHER_API_KEY | openweathermap.org → My API Keys | Gratuito até 1k/dia |
| OPENAI_API_KEY | platform.openai.com | Pago por uso |
| RESEND_API_KEY | resend.com | Gratuito até 3k/mês |

---

← [[Guia de Setup Local]] | [[Rodando os Testes]] →

---
---
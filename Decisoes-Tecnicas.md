#  Decisões Técnicas

← [[Rodando os Testes]] | [[Plano de Sprints]] →

---

> Por que escolhemos cada tecnologia? Todas as decisões relevantes documentadas aqui para referência futura.

---

## Por que Fastify e não Express?

| Critério | Fastify | Express |
|----------|---------|---------|
| Performance | ~2x mais rápido | Padrão |
| TypeScript | Suporte nativo com tipagem completa | Requer @types/express |
| Validação | JSON Schema embutido (fastify-schema) | Precisa de lib externa |
| Plugins | Sistema oficial de plugins | Middleware genérico |
| Maturidade | Estável desde 2018 | Padrão de mercado |

**Decisão:** Fastify pelo suporte nativo a TypeScript e pela performance superior sem custo de complexidade adicional.

---

## Por que WatermelonDB e não AsyncStorage ou MMKV?

| Critério | WatermelonDB | AsyncStorage | MMKV |
|----------|-------------|-------------|------|
| Estrutura | Banco relacional (SQLite) | Chave-valor | Chave-valor |
| Queries complexas | Sim (joins, filtros) | Não | Não |
| Performance | Alta (lazy loading) | Média | Alta |
| Sync com backend | Sync protocol embutido | Manual | Manual |
| Offline-first | Projetado para isso | Adaptável | Adaptável |
| Requisito professor | ✅ Exigido | ❌ | ❌ |

**Decisão:** WatermelonDB é exigência do professor e é a escolha correta para um app offline-first com dados relacionais.

---

## Por que Supabase Auth e não Firebase Auth?

| Critério | Supabase | Firebase |
|----------|---------|---------|
| Preço | Gratuito até 50k MAU | Gratuito até 10k/mês |
| Self-hosted | Possível | Não |
| PostgreSQL nativo | Sim | Não (Firestore) |
| Open source | Sim | Não |
| Vendor lock-in | Baixo | Alto |

**Decisão:** Supabase se integra melhor com PostgreSQL (nosso banco principal) e é open source.

---

## Por que Redux Toolkit e não Zustand ou Context API?

| Critério | Redux Toolkit | Zustand | Context API |
|----------|--------------|---------|-------------|
| DevTools | Excelente | Bom | Básico |
| RTK Query | Integrado | Não | Não |
| Boilerplate | Baixo (vs Redux puro) | Mínimo | Mínimo |
| Escalabilidade | Alta | Média | Baixa |
| Requisito professor | ✅ Exigido | ❌ | ❌ |

**Decisão:** Exigência do professor. RTK Query como bônus elimina a necessidade de libs extras para fetch/cache.

---

## Por que MongoDB para o feed social?

| Critério | MongoDB | PostgreSQL |
|----------|---------|-----------|
| Schema de posts | Variável (foto, treino, texto) | Fixo — exigiria JSONB |
| Volume de leituras | Otimizado para alto volume | Bom, mas menos otimizado |
| Agregações de feed | Pipeline nativo | Queries complexas |
| Reactions/Comments | Arrays nativos no documento | Tabelas extras |

**Decisão:** Posts do feed têm estrutura variável e alto volume de leituras. MongoDB é mais natural para isso.

---

## Por que Railway e não Heroku ou Render?

| Critério | Railway | Heroku | Render |
|----------|---------|--------|--------|
| Plano gratuito | $5 crédito/mês | Encerrado | Sim (sleep) |
| Deploy automático | Sim | Sim | Sim |
| PostgreSQL incluído | Sim | Pago | Sim |
| Cold start | Não tem | — | Sim (gratuito) |
| DX (experiência) | Excelente | Boa | Boa |

**Decisão:** Railway pelo custo zero no MVP e ausência de cold start (Render gratuito hiberna após inatividade).

---

## Por que Victory Native e não Recharts ou Chart.js?

| Critério | Victory Native | Recharts | Chart.js |
|----------|--------------|---------|---------|
| React Native | Nativo | Web (precisa wrapper) | Web (precisa wrapper) |
| Animações | Smooth | Limitadas | Limitadas |
| Tipos disponíveis | Line, Bar, Pie, Area... | Completo | Completo |
| Bundle size | Médio | Grande | Grande |

**Decisão:** Victory Native é feito especificamente para React Native — sem wrapping de componentes web.

---

← [[Rodando os Testes]] | [[Plano de Sprints]] →

---
---
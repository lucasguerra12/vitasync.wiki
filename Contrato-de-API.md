# Contrato de API

← [[Modelo de Dados]] | [[Sensores de Hardware]] →

---

> **82 endpoints · 10 domínios · REST + Fastify**  
> Base URL: `https://api.vitasync.app/api/v1`  
> Documento completo: `VitaSync_Contrato_API_v2.docx`

---

## Padrões Globais

### Envelope de Resposta
```json
// Sucesso
{
  "success": true,
  "data": { ... },
  "meta": { "cursor": "...", "hasMore": true, "total": 248 }
}

// Erro
{
  "success": false,
  "error": {
    "code": "NUTRIENT_NOT_FOUND",
    "message": "Nutriente não encontrado",
    "field": "nutrient_code"
  }
}
```

### Autenticação
| Tipo | Header | Uso |
|------|--------|-----|
| JWT | `Authorization: Bearer {token}` | 78 endpoints |
| PUBLIC | Nenhum | Login, registro, refresh |
| BIOMETRIC | `X-Biometric-Token: {token}` | Relatórios médicos |

### Rate Limiting
- 60 req/min por usuário (rotas normais)
- 10 req/min (rotas de IA e correlações)

---

## Domínio 1 — Auth `/api/v1/auth`

| Método | Rota | Auth | Descrição |
|--------|------|------|-----------|
| POST | `/register` | PUBLIC | Cria conta |
| POST | `/login` | PUBLIC | Login email+senha |
| POST | `/refresh` | PUBLIC | Renova access_token |
| POST | `/logout` | JWT | Invalida sessão |
| POST | `/biometric` | JWT | Valida biometria para ações sensíveis |

---

## Domínio 2 — Profile `/api/v1/profile`

| Método | Rota | Auth | Descrição |
|--------|------|------|-----------|
| GET | `/profile` | JWT | Perfil completo do usuário |
| PUT | `/profile` | JWT | Atualiza perfil e recalcula metas |
| POST | `/profile/conditions` | JWT | Adiciona condição crônica |
| DELETE | `/profile/conditions/:id` | JWT | Remove condição |

---

## Domínio 3 — NutriLens `/api/v1/nutrilens`

| Método | Rota | Auth | Descrição |
|--------|------|------|-----------|
| GET | `/meals` | JWT | Lista refeições por data |
| POST | `/meals` | JWT | Cria refeição com itens |
| GET | `/meals/:id` | JWT | Detalhes de uma refeição |
| DELETE | `/meals/:id` | JWT | Remove refeição |
| GET | `/foods/search` | JWT | Busca TACO full-text |
| GET | `/foods/:id/nutrients` | JWT | Perfil nutricional completo |
| GET | `/water` | JWT | Água do dia |
| POST | `/water` | JWT | Registra copo/porção |
| GET | `/nutrients/daily` | JWT | Micronutrientes acumulados |
| GET | `/recipes` | JWT | Sugestões de receitas |

---

## Domínio 4 — FitTrack `/api/v1/fittrack`

| Método | Rota | Auth | Descrição |
|--------|------|------|-----------|
| POST | `/workouts` | JWT | Inicia treino |
| POST | `/workouts/:id/routes` | JWT | Envia batch de pontos GPS |
| PATCH | `/workouts/:id` | JWT | Pausa ou finaliza treino |
| GET | `/workouts` | JWT | Histórico de treinos |
| GET | `/workouts/:id` | JWT | Detalhes + rota do treino |
| PUT | `/steps/today` | JWT | Upsert de passos (acelerômetro) |
| GET | `/steps` | JWT | Histórico de passos |
| POST | `/heart-rate` | JWT | Salva medição de FC (câmera) |
| GET | `/heart-rate` | JWT | Histórico de FC |
| POST | `/google-fit/sync` | JWT | Importa dados do Google Fit |
| GET | `/exercises` | JWT | Catálogo de exercícios |
| POST | `/exercises/sets` | JWT | Registra série completada |

---

## Domínio 5 — MindZen `/api/v1/mindzen`

| Método | Rota | Auth | Descrição |
|--------|------|------|-----------|
| POST | `/symptoms` | JWT | Registra sintoma + weather snapshot |
| GET | `/symptoms` | JWT | Histórico de sintomas |
| GET | `/symptoms/heatmap` | JWT | Dados para o heatmap do PainMap |
| GET | `/body-areas` | JWT | Áreas do corpo (SVG) |
| POST | `/mood` | JWT | Registra humor (upsert) |
| GET | `/mood` | JWT | Histórico de humor |
| POST | `/sleep` | JWT | Registra sono (upsert) |
| GET | `/sleep` | JWT | Histórico de sono |
| POST | `/weight` | JWT | Registra peso |
| GET | `/weight` | JWT | Histórico de peso |
| POST | `/meditation` | JWT | Registra sessão de meditação |
| GET | `/meditation` | JWT | Histórico de meditações |
| GET | `/medications` | JWT | Lista alarmes |
| POST | `/medications` | JWT | Cria alarme |
| PATCH | `/medications/:id` | JWT | Atualiza ou pausa alarme |
| DELETE | `/medications/:id` | JWT | Remove alarme |

---

## Domínio 6 — HealthPact `/api/v1/healthpact`

| Método | Rota | Auth | Descrição |
|--------|------|------|-----------|
| POST | `/groups` | JWT | Cria grupo |
| POST | `/groups/join` | JWT | Entra por código de convite |
| GET | `/groups/:id` | JWT | Detalhes do grupo |
| POST | `/checkins` | JWT | Check-in diário |
| GET | `/checkins` | JWT | Histórico de check-ins |
| GET | `/groups/:id/feed` | JWT | Feed cronológico |
| POST | `/posts` | JWT | Publica post |
| POST | `/posts/:id/react` | JWT | Reação em post |
| POST | `/posts/:id/comments` | JWT | Comentário em post |
| GET | `/challenges` | JWT | Desafios do grupo |
| POST | `/challenges` | JWT | Cria desafio |
| GET | `/badges` | JWT | Badges do usuário |

---

## Domínio 7 — Correlações e IA `/api/v1/insights`

| Método | Rota | Auth | Descrição |
|--------|------|------|-----------|
| POST | `/insights/run` | JWT | Dispara cálculo de correlações |
| GET | `/insights` | JWT | Lista correlações ativas |
| GET | `/insights/forecast` | JWT | Previsão de risco 3 dias |

---

## Domínio 8 — Relatórios `/api/v1/reports`

| Método | Rota | Auth | Descrição |
|--------|------|------|-----------|
| POST | `/reports` | BIOMETRIC | Gera PDF + CSV |
| GET | `/reports` | JWT | Lista relatórios |
| POST | `/reports/:id/share` | BIOMETRIC | Link compartilhável (48h) |
| DELETE | `/reports/:id/share` | JWT | Revoga link |
| POST | `/reports/backup` | JWT | Backup no Google Drive |

---

## Domínio 9 — Dashboard `/api/v1/dashboard`

| Método | Rota | Auth | Descrição |
|--------|------|------|-----------|
| GET | `/dashboard/today` | JWT | Agregado completo da tela Home |
| GET | `/dashboard/timeline` | JWT | Timeline de atividades do dia |

> `today` é cacheado no Redis por 5 minutos. Invalidado por qualquer POST de log.

---

## Domínio 10 — Sistema `/api/v1/system`

| Método | Rota | Auth | Descrição |
|--------|------|------|-----------|
| GET | `/notifications` | JWT | Notificações do usuário |
| PATCH | `/notifications/:id/read` | JWT | Marca como lida |
| PATCH | `/notifications/read-all` | JWT | Marca todas como lidas |
| GET | `/reference/body-areas` | JWT | Áreas do corpo para PainMap |
| GET | `/reference/sensations` | JWT | Tipos de sensação |
| DELETE | `/account` | JWT | Solicita exclusão (LGPD) |

---

## Resumo por Domínio

| Domínio | GET | POST | PATCH/PUT | DELETE | Total |
|---------|-----|------|-----------|--------|-------|
| Auth | 0 | 4 | 0 | 1 | 5 |
| Profile | 1 | 1 | 1 | 1 | 4 |
| NutriLens | 5 | 3 | 0 | 1 | 9 |
| FitTrack | 4 | 6 | 1 | 0 | 11 |
| MindZen | 8 | 6 | 1 | 1 | 16 |
| HealthPact | 4 | 6 | 0 | 0 | 10 |
| Insights/IA | 2 | 1 | 0 | 0 | 3 |
| Relatórios | 1 | 3 | 0 | 1 | 5 |
| Dashboard | 2 | 0 | 0 | 0 | 2 |
| Sistema | 3 | 0 | 2 | 1 | 6 |
| **Total** | **30** | **30** | **5** | **6** | **82** |

---

← [[Modelo de Dados]] | [[Sensores de Hardware]] →
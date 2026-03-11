 #Modelo de Dados

← [[Contrato de API]] | [[Sensores de Hardware]] →

---

> **37 tabelas PostgreSQL + 1 coleção MongoDB**  
> Documento completo: `VitaSync_Modelo_Dados_v2.docx`

---

## Domínios

| # | Domínio | Tabelas | Responsabilidade |
|---|---------|---------|-----------------|
| 1 | Usuários | 4 | Identidade, auth, perfil, sessões |
| 2 | NutriLens | 6 | Nutrição, TACO, micronutrientes, hidratação |
| 3 | FitTrack | 6 | Fitness, GPS, passos, exercícios, FC |
| 4 | MindZen | 7 | Dor, humor, peso, meditação, PainMap |
| 5 | Sono | 2 | Análise de sono + correlações |
| 6 | HealthPact | 8 | Social, grupos, check-ins, desafios, badges |
| 7 | Relatórios e IA | 3 | Correlações, relatórios PDF/CSV |
| 8 | Sistema | 4 | Notificações, alarmes, IDR, backups |

---

## Domínio 1 — Usuários

### `users`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | TEXT PK | CUID2 |
| email | TEXT UNIQUE | Login via Supabase Auth |
| display_name | TEXT | Nome exibido no app |
| timezone | TEXT | Ex: 'America/Sao_Paulo' |
| is_premium | BOOLEAN | Flag de acesso premium |
| created_at | TIMESTAMPTZ | Criação da conta |
| deleted_at | TIMESTAMPTZ | Soft delete — LGPD |

### `user_profiles`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| user_id | TEXT FK | Relação 1:1 com users |
| birth_date | DATE | Para calcular IDR por faixa etária |
| sex | TEXT | 'female', 'male', 'other' |
| weight_kg | NUMERIC | Peso atual |
| height_cm | NUMERIC | Altura em cm |
| activity_level | TEXT | 'sedentary' → 'very_active' |
| main_goal | TEXT | 'lose_weight', 'gain_muscle', 'reduce_stress' |
| daily_calorie_goal | INTEGER | TMB calculada Harris-Benedict |
| daily_water_goal_ml | INTEGER | Meta de água (padrão 2000ml) |
| daily_step_goal | INTEGER | Meta de passos (padrão 10.000) |
| google_fit_token | TEXT | OAuth token do Google Fit (RF23) |
| google_drive_token | TEXT | OAuth token do Google Drive (RF29) |

---

## Domínio 2 — NutriLens

### `food_reference` — Banco TACO
| Campo | Tipo | Descrição |
|-------|------|-----------|
| taco_id | INTEGER | ID na base TACO brasileira |
| name_pt | TEXT | 'Arroz, branco, cozido' |
| category | TEXT | 'grains', 'meats', 'vegetables'... |
| data_source | TEXT | 'taco', 'usda', 'custom' |

### `meals` — Refeições
| Campo | Tipo | Descrição |
|-------|------|-----------|
| user_id | TEXT FK | Dono da refeição |
| meal_type | TEXT | 'breakfast', 'lunch', 'dinner', 'snack' |
| logged_at | TIMESTAMPTZ | Momento real da refeição |
| input_method | TEXT | 'camera' ou 'manual' |
| total_kcal | NUMERIC | Cacheado para evitar recálculo |

### `water_logs` — Hidratação
| Campo | Tipo | Descrição |
|-------|------|-----------|
| amount_ml | INTEGER | Quantidade em ml |
| date | DATE | Data para agregação diária |
| source | TEXT | 'manual' ou 'reminder' |

---

## Domínio 3 — FitTrack

### `workouts` — Treinos
| Campo | Tipo | Descrição |
|-------|------|-----------|
| type | TEXT | 'run', 'walk', 'gym', 'cycling' |
| status | TEXT | 'active', 'paused', 'completed' |
| distance_m | NUMERIC | Distância em metros (GPS) |
| calories_burned | NUMERIC | Estimativa por peso + MET |
| avg_pace_s_per_km | INTEGER | Ritmo médio em s/km |
| google_fit_id | TEXT UNIQUE | Evita duplicata no sync |

### `workout_routes` — Pontos GPS
| Campo | Tipo | Descrição |
|-------|------|-----------|
| workout_id | TEXT FK | Treino dono desta rota |
| latitude | NUMERIC | Coordenada GPS |
| longitude | NUMERIC | Coordenada GPS |
| recorded_at | TIMESTAMPTZ | ~a cada 3 segundos |

### `step_logs` — Passos Diários
| Campo | Tipo | Descrição |
|-------|------|-----------|
| date | DATE UNIQUE | Data do registro |
| step_count | INTEGER | Total de passos (acelerômetro) |
| goal_reached | BOOLEAN | step_count >= meta |
| source | TEXT | 'accelerometer', 'google_fit' |

### `heart_rate_logs` — Frequência Cardíaca
| Campo | Tipo | Descrição |
|-------|------|-----------|
| bpm | INTEGER | Batimentos por minuto |
| source | TEXT | 'camera' (câmera + flash) |
| confidence | NUMERIC | Confiança 0-1 da medição |

---

## Domínio 4 — MindZen

### `symptoms` — PainMap
| Campo | Tipo | Descrição |
|-------|------|-----------|
| body_area_id | TEXT FK | Área do corpo afetada |
| sensation_type_id | TEXT FK | Tipo de sensação |
| intensity | INTEGER | Escala 0-10 |
| sleep_hours_ref | NUMERIC | Sono da noite anterior |
| mood_ref | INTEGER | Humor do dia |

### `mood_logs` — Diário de Humor
| Campo | Tipo | Descrição |
|-------|------|-----------|
| score | INTEGER | 1=Péssimo → 5=Ótimo |
| tags | TEXT[] | ['after_workout', 'stressed'...] |
| date | DATE UNIQUE | Um registro por dia |

### `meditation_sessions`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| session_type | TEXT | 'morning', 'breathing', 'sleep'... |
| planned_seconds | INTEGER | Duração planejada |
| actual_seconds | INTEGER | Duração real |
| completed | BOOLEAN | Chegou ao fim? |
| mood_before | INTEGER | Humor antes (1-5) |
| mood_after | INTEGER | Humor depois (1-5) |
| wakelock_used | BOOLEAN | Tela mantida ativa (RF16) |

---

## Domínio 5 — Sono

### `sleep_logs`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| sleep_start | TIMESTAMPTZ | Horário que dormiu |
| sleep_end | TIMESTAMPTZ | Horário que acordou |
| duration_minutes | INTEGER | Calculado automaticamente |
| quality_score | INTEGER | Qualidade 1-5 |
| interruptions | INTEGER | Vezes que acordou |

---

## Domínio 6 — HealthPact

### `health_groups`
| Campo | Tipo | Descrição |
|-------|------|-----------|
| invite_code | TEXT UNIQUE | Código de 6 chars para convite |
| score_today | INTEGER | Pontuação coletiva do dia |
| streak_days | INTEGER | Dias consecutivos completos |

### `challenges` — Desafios
| Campo | Tipo | Descrição |
|-------|------|-----------|
| title | TEXT | 'Caminhe 50km juntos esta semana' |
| type | TEXT | 'distance', 'steps', 'meditation'... |
| target_value | NUMERIC | Meta numérica |
| scope | TEXT | 'group' ou 'individual' |
| badge_id | TEXT FK | Badge desbloqueado ao completar |

### `badges` — Conquistas
| Campo | Tipo | Descrição |
|-------|------|-----------|
| code | TEXT UNIQUE | 'first_run', '7_day_streak'... |
| category | TEXT | 'fitness', 'nutrition', 'social'... |
| icon_url | TEXT | URL do SVG/PNG do badge |

---

## MongoDB — Coleção `posts`

Posts criados pelo usuário ficam no MongoDB por serem schema-free e de alto volume.

```json
{
  "_id": "ObjectId",
  "user_id": "CUID2 — referência ao PostgreSQL",
  "group_id": "CUID2",
  "type": "text | meal_photo | workout_recap | tip",
  "content": "Texto do post",
  "media_url": "URL da foto (opcional)",
  "workout_ref": { "workout_id": "...", "distance_km": 5.2 },
  "reactions": [{ "user_id": "...", "emoji": "🔥" }],
  "comments": [{ "_id": "...", "user_id": "...", "text": "..." }],
  "created_at": "ISODate"
}
```

---

## Índices Principais

| Tabela | Colunas | Tipo | Motivo |
|--------|---------|------|--------|
| step_logs | (user_id, date) | UNIQUE | Upsert diário de passos |
| mood_logs | (user_id, date) | UNIQUE | Um humor por dia |
| sleep_logs | (user_id, date) | UNIQUE | Um sono por data |
| workout_routes | (workout_id, recorded_at) | COMPOSTO | Rota em ordem cronológica |
| meal_nutrients | (user_id, nutrient_code, logged_at) | COMPOSTO | Motor de correlações |
| water_logs | (user_id, date) | COMPOSTO | Total de água do dia |

---

← [[Contrato de API]] | [[Sensores de Hardware]] →







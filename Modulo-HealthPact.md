# Módulo HealthPact 👥

← [[Modulo MindZen]] | [[Guia de Setup Local]] →

---

**Cor:** Rosa `#EC4899`  
**Requisitos:** RF18, RF19, RF20  
**Sprint:** 3 (feed, desafios, badges) e Pós-S3 (grupos avançados, score coletivo)

---

## Funcionalidades

| Feature | Sprint | RF |
|---------|--------|----|
| Feed de comunidade | 3 | RF19 |
| Desafios semanais | 3 | RF20 |
| Badges virtuais | 3 | RF20 |
| Grupos de saúde | Pós-S3 | — |
| Check-in diário | Pós-S3 | — |
| Score coletivo | Pós-S3 | — |

---

## Arquitetura Social

O feed usa **MongoDB** por ser schema-free e suportar alto volume de posts com estruturas variadas.

**Tipos de post:**
- `text` — texto livre
- `meal_photo` — foto de refeição com macros
- `workout_recap` — resumo de treino com mapa da rota
- `tip` — dica de saúde

---

## Sistema de Badges

| Badge | Como ganhar | Categoria |
|-------|------------|-----------|
| `first_run` | Primeiro treino GPS | Fitness |
| `7_day_streak` | 7 dias consecutivos com meta | Consistência |
| `water_week` | Meta de água 7 dias seguidos | Nutrição |
| `meditation_10` | 10 sessões de meditação | Mente |
| `step_10k` | 10.000 passos em um dia | Fitness |
| `group_founder` | Criar um grupo HealthPact | Social |
| `challenge_winner` | Vencer um desafio de grupo | Social |

---

## Desafios Semanais

Desafios pré-configurados renovados toda segunda-feira.

**Exemplos:**
- "Caminhe 50.000 passos esta semana"
- "Medite pelo menos 5 dias"
- "Beba 2L de água por 7 dias"
- "Complete 3 treinos de corrida"

---

← [[Modulo MindZen]] | [[Guia de Setup Local]] →
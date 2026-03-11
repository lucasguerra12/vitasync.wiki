#  Plano de Sprints

← [[Decisoes Tecnicas]] | [[Changelog]] →

---

## Visão Geral

| Sprint | Período | Entrega | RFs | Horas |
|--------|---------|---------|-----|-------|
| Sprint 1 | 10 Mar → 10 Abr | 10 Abril 2026 | 8 RFs | ~94h |
| Sprint 2 | 11 Abr → 8 Mai | 8 Maio 2026 | 12 RFs | ~130h |
| Sprint 3 | 9 Mai → 5 Jun | 5 Junho 2026 | 10 RFs | ~114h |
| Pós-S3 | Junho+ | Contínuo | Features extras | — |

---

## Sprint 1 — Fundação e Sensores Básicos

**Entrega:** 10 de Abril de 2026

### Requisitos entregues
| RF/RNF | Descrição | Sensor |
|--------|-----------|--------|
| RF30 | Onboarding interativo — 4 slides | — |
| RF1 | Cadastro de usuário com perfil de saúde | — |
| RF2 | Login com biometria | Biometria |
| RF3 | Dashboard com resumo diário | — |
| RF9 | Meta de calorias — Harris-Benedict | — |
| RF25 | Calculadora de IMC | — |
| RF4 | Contador de passos — acelerômetro + Headless JS | Acelerômetro |
| RF21 | Modo escuro automático — sensor de luz | Sensor de luz |
| RNF1 | Redux Toolkit configurado | — |
| RNF3 | WatermelonDB configurado | — |
| RNF9 | Git + CI/CD funcionando | — |

### Semana a semana
| Semana | Período | Foco |
|--------|---------|------|
| S1W1 | 10-16 Mar | Setup repo, Redux, WatermelonDB, navegação, design system, CI/CD |
| S1W2 | 17-23 Mar | Onboarding, perfil de saúde, Harris-Benedict, IMC, testes Jest |
| S1W3 | 24-30 Mar | Auth Supabase, biometria, sensor de luz, tema adaptativo |
| S1W4 | 31 Mar-6 Abr | Contador de passos Headless JS, dashboard completo |
| S1W5 | 7-10 Abr | Polish, testes, APK Sprint 1 |

---

## Sprint 2 — NutriLens + FitTrack + MindZen

**Entrega:** 8 de Maio de 2026

### Requisitos entregues
| RF/RNF | Descrição | Sensor |
|--------|-----------|--------|
| RF7 | Diário alimentar — câmera + TACO | Câmera |
| RF8 | Banco TACO offline | — |
| RF10 | Acompanhamento de água + notificações | — |
| RF5 | Mapa de corrida GPS | GPS |
| RF6 | Histórico de treinos | — |
| RF12 | Frequência cardíaca — câmera + flash | Câmera + Flash |
| RF14 | Lembretes de exercícios | — |
| RF15 | Exercícios guiados | — |
| RF11 | Meditação guiada com áudio | — |
| RF16 | Wakelock durante meditação | — |
| RF13 | Diário de humor | — |
| RF17 | Histórico de peso | — |

### Semana a semana
| Semana | Período | Foco |
|--------|---------|------|
| S2W1 | 10-16 Abr | NutriLens — câmera, TACO, água, notificações |
| S2W2 | 17-23 Abr | FitTrack — GPS, mapa, histórico, lembretes |
| S2W3 | 24-30 Abr | FC via câmera+flash, exercícios guiados |
| S2W4 | 1-8 Mai | MindZen — meditação, wakelock, humor, peso + APK Sprint 2 |

---

## Sprint 3 — Social + Export + Integrações + Testes

**Entrega:** 5 de Junho de 2026

### Requisitos entregues
| RF/RNF | Descrição |
|--------|-----------|
| RF18 | Compartilhamento de conquistas |
| RF19 | Feed de comunidade (MongoDB) |
| RF20 | Desafios semanais + badges |
| RF22 | Exportação CSV |
| RF24 | Sugestão de receitas |
| RF26 | Mapa de parques próximos |
| RF27 | Alarmes de medicamentos |
| RF28 | Análise de sono |
| RF23 | Google Fit sync (opcional) |
| RF29 | Backup Google Drive (opcional) |
| RNF7 | Acessibilidade completa |
| RNF8 | Jest > 70% + Detox 4 fluxos |
| RNF10 | Documentação final |

### Semana a semana
| Semana | Período | Foco |
|--------|---------|------|
| S3W1 | 8-14 Mai | Backend Fastify + Railway, feed MongoDB, compartilhamento |
| S3W2 | 15-21 Mai | Desafios+badges, receitas, parques, sono, alarmes |
| S3W3 | 22-28 Mai | CSV export, Google Fit, Google Drive, acessibilidade |
| S3W4 | 29 Mai-5 Jun | Testes Jest+Detox, CI/CD completo, docs, APK final |

---

## Pós-Sprint 3 — Features Exclusivas VitaSync

| Prioridade | Feature | Estimativa |
|-----------|---------|-----------|
| P1 | PainMap SVG interativo | 24h |
| P1 | Weather Snapshots automáticos | 12h |
| P1 | Motor de correlações Pearson | 20h |
| P1 | Insights de IA (gpt-4o-mini) | 10h |
| P2 | HealthPact grupos completos | 16h |
| P2 | Check-in diário + score coletivo | 12h |
| P2 | Score de saúde diário 0-100 | 14h |
| P3 | Relatório médico PDF | 16h |
| P3 | Previsão de risco 3 dias | 14h |
| P4 | Ciclo hormonal + correlação | 12h |
| P4 | Micronutrientes IDR completos | 10h |

---

← [[Decisoes Tecnicas]] | [[Changelog]] →

---
---

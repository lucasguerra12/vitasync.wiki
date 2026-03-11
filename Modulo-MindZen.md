# Módulo MindZen 🧘

← [[Modulo FitTrack]] | [[Modulo HealthPact]] →

---

**Cor:** Roxo `#8B5CF6`  
**Requisitos:** RF11, RF12 (FC), RF13, RF16, RF17, RF27, RF28  
**Sprint:** 2 (meditação, humor, peso) e Pós-S3 (PainMap, correlações)

---

## Funcionalidades

| Feature | Sprint | RF |
|---------|--------|----|
| Meditação guiada com áudio | 2 | RF11 |
| Modo não perturbe + wakelock | 2 | RF16 |
| Diário de humor | 2 | RF13 |
| Histórico de peso | 2 | RF17 |
| Alarmes de medicamentos | 3 | RF27 |
| Análise de sono | 3 | RF28 |
| PainMap SVG | Pós-S3 | — |
| Motor de correlações | Pós-S3 | — |

---

## Meditação Guiada

**Arquivos de áudio:** `apps/mobile/assets/audio/`

| Arquivo | Duração | Tipo |
|---------|---------|------|
| morning_5min.mp3 | 5 min | Manhã |
| breathing_box.mp3 | 4 min | Respiração quadrada |
| body_scan_10min.mp3 | 10 min | Body scan |
| sleep_15min.mp3 | 15 min | Sono |
| focus_7min.mp3 | 7 min | Foco |

**Wakelock durante meditação (RF16):**
```typescript
import { activateKeepAwakeAsync, deactivateKeepAwake } from 'expo-keep-awake';

// Ao iniciar meditação
await activateKeepAwakeAsync();

// Ao encerrar meditação
deactivateKeepAwake();
```

---

## PainMap SVG (Pós-S3)

O PainMap é um SVG interativo do corpo humano dividido em zonas clicáveis. Cada zona é um `<path>` com um ID correspondente a uma área do corpo na tabela `body_areas`.

**Fluxo:**
1. Usuário toca em uma área do SVG
2. Modal abre com escala de intensidade (0-10) e tipo de sensação
3. App captura localização (GPS) para buscar dados de clima
4. Registro salvo com: área, intensidade, sensação, clima, humor do dia, sono anterior
5. Heatmap gerado a partir dos registros

---

## Motor de Correlações (Pós-S3)

Usa o **coeficiente de Pearson** para encontrar correlações entre variáveis de saúde.

**Exemplos de correlações detectadas:**
- Dor nas costas ↑ quando horas de sono ↓
- Humor ↑ nos dias após treino
- Dor de cabeça ↑ com baixa ingestão de água
- Fadiga ↑ com temperatura >32°C

```typescript
// utils/pearson.ts
export function pearsonCorrelation(x: number[], y: number[]): number {
  const n = x.length;
  const sumX = x.reduce((a, b) => a + b, 0);
  const sumY = y.reduce((a, b) => a + b, 0);
  const sumXY = x.reduce((acc, xi, i) => acc + xi * y[i], 0);
  const sumX2 = x.reduce((acc, xi) => acc + xi * xi, 0);
  const sumY2 = y.reduce((acc, yi) => acc + yi * yi, 0);

  const num = n * sumXY - sumX * sumY;
  const den = Math.sqrt((n * sumX2 - sumX ** 2) * (n * sumY2 - sumY ** 2));

  return den === 0 ? 0 : num / den;
}
// Retorna: -1 (correlação negativa perfeita) a +1 (correlação positiva perfeita)
// Threshold para reportar ao usuário: |r| > 0.4
```

---

← [[Modulo FitTrack]] | [[Modulo HealthPact]] →

---
---

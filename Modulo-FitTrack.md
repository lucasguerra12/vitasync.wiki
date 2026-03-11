# Módulo FitTrack 💪

← [[Modulo NutriLens]] | [[Modulo MindZen]] →

---

**Cor:** Laranja `#F97316`  
**Requisitos:** RF4, RF5, RF6, RF12, RF14, RF15, RF18, RF23, RF26  
**Sprint:** 1 (passos) e 2 (GPS, FC, exercícios)

---

## Funcionalidades

| Feature | Sprint | RF | Sensor |
|---------|--------|----|--------|
| Contador de passos | 1 | RF4 | Acelerômetro |
| Mapa de corrida GPS | 2 | RF5 | GPS |
| Histórico de treinos | 2 | RF6 | Nenhum |
| Frequência cardíaca | 2 | RF12 | Câmera + Flash |
| Lembretes de exercícios | 2 | RF14 | Nenhum |
| Exercícios guiados | 2 | RF15 | Nenhum |
| Compartilhamento de conquistas | 3 | RF18 | Nenhum |
| Google Fit sync | 3 | RF23 | Nenhum |
| Mapa de parques | 3 | RF26 | GPS |

---

## Fluxo de Treino GPS

```
1. Usuário toca em "Iniciar Corrida"
2. App pede permissão de localização (se ainda não tem)
3. GPS ativado em alta precisão
4. Tela mostra: mapa em tempo real + distância + ritmo + calorias + tempo
5. Pontos GPS enviados para o backend em batch a cada 30 pontos
6. Usuário pausa → GPS desliga → dados conservados
7. Usuário retoma → GPS religar
8. Usuário encerra → GPS desliga → resumo do treino exibido
9. Usuário pode compartilhar o resumo (RF18)
```

---

## Algoritmo de Frequência Cardíaca

**Como medir BPM pela câmera:**

1. Flash ligado → ilumina o dedo
2. Câmera captura ~30 frames por segundo
3. Cada frame → calcula média do canal vermelho (R)
4. Fluxo sanguíneo causa variações periódicas no vermelho
5. Detectar picos nessas variações = detectar batimentos
6. Contar picos em 30 segundos = BPM

**Confiabilidade:**
- Nível de confiança calculado pela regularidade dos picos
- Abaixo de 70% de confiança → aviso ao usuário para repetir
- Movimento do dedo → detecção de artefato → descarte do frame

---

## Exercícios Guiados

**Arquivo:** `apps/mobile/assets/data/exercises.json`

```json
[
  {
    "id": "push_up",
    "name": "Flexão de Braço",
    "category": "strength",
    "muscle_groups": ["chest", "triceps", "shoulders"],
    "instructions": ["Deite de bruços...", "Posicione as mãos..."],
    "sets_default": 3,
    "reps_default": 12,
    "rest_seconds": 60,
    "video_url": null
  }
]
```

---

← [[Modulo NutriLens]] | [[Modulo MindZen]] →

---
---
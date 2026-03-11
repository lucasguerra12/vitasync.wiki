Módulo NutriLens 🥗

← [[Estrategia de Bateria]] | [[Modulo FitTrack]] →

---

**Cor:** Verde `#10B981`  
**Requisitos:** RF7, RF8, RF9, RF10, RF24, RF25  
**Sprint:** 1 (IMC + calorias) e 2 (câmera + TACO + água + receitas)

---

## Funcionalidades

| Feature | Sprint | RF | Sensor |
|---------|--------|----|--------|
| Meta de calorias (Harris-Benedict) | 1 | RF9 | Nenhum |
| Calculadora de IMC | 1 | RF25 | Nenhum |
| Diário alimentar com câmera | 2 | RF7 | Câmera |
| Banco TACO offline | 2 | RF8 | Nenhum |
| Acompanhamento de água | 2 | RF10 | Nenhum |
| Sugestão de receitas | 3 | RF24 | Nenhum |

---

## Harris-Benedict — Cálculo de TMB

A **Taxa Metabólica Basal (TMB)** é a quantidade de calorias que o corpo precisa em repouso.

```typescript
// utils/harrisBenedict.ts
export function calcTMB(
  sex: 'male' | 'female',
  weightKg: number,
  heightCm: number,
  ageYears: number
): number {
  if (sex === 'male') {
    return 88.362 + (13.397 * weightKg) + (4.799 * heightCm) - (5.677 * ageYears);
  } else {
    return 447.593 + (9.247 * weightKg) + (3.098 * heightCm) - (4.330 * ageYears);
  }
}

// Multiplicadores de nível de atividade
export const ACTIVITY_FACTORS = {
  sedentary: 1.2,      // Pouco ou nenhum exercício
  light: 1.375,        // Exercício 1-3x por semana
  moderate: 1.55,      // Exercício 3-5x por semana
  active: 1.725,       // Exercício 6-7x por semana
  very_active: 1.9,    // Exercício intenso diário
};

export function calcDailyCalories(
  tmb: number,
  activityLevel: keyof typeof ACTIVITY_FACTORS
): number {
  return Math.round(tmb * ACTIVITY_FACTORS[activityLevel]);
}
```

---

## IMC — Calculadora

```typescript
// utils/calcIMC.ts
export function calcIMC(weightKg: number, heightM: number): number {
  return weightKg / (heightM * heightM);
}

export function getIMCClassification(imc: number): {
  label: string;
  color: string;
  advice: string;
} {
  if (imc < 18.5) return { label: 'Abaixo do peso', color: '#3B82F6', advice: '...' };
  if (imc < 25)   return { label: 'Peso normal', color: '#10B981', advice: '...' };
  if (imc < 30)   return { label: 'Sobrepeso', color: '#F59E0B', advice: '...' };
  if (imc < 35)   return { label: 'Obesidade I', color: '#F97316', advice: '...' };
  if (imc < 40)   return { label: 'Obesidade II', color: '#EF4444', advice: '...' };
  return           { label: 'Obesidade III', color: '#7C3AED', advice: '...' };
}
```

---

## Banco TACO — Offline

O banco TACO (Tabela Brasileira de Composição de Alimentos) fica embutido no app como um arquivo JSON.

**Localização:** `apps/mobile/assets/data/taco.json`

```json
[
  {
    "id": 1,
    "name": "Arroz, branco, cozido",
    "category": "cereals",
    "per_100g": {
      "kcal": 128,
      "protein_g": 2.5,
      "carbs_g": 28.1,
      "fat_g": 0.2,
      "fiber_g": 1.6,
      "sodium_mg": 1.0
    }
  }
]
```

**Busca full-text** no WatermelonDB usando o índice `name` — sem precisar de internet.

---

## Fluxo do Diário Alimentar

```
1. Usuário toca em "Adicionar Refeição"
2. Seleciona tipo: Café, Almoço, Jantar, Lanche
3. Abre câmera → tira foto → câmera fecha
4. Foto exibida como preview (não salva no disco)
5. Campo de busca abre → digita nome do alimento
6. Busca no taco.json local → lista de resultados
7. Seleciona alimento → digita quantidade em gramas
8. Calorias e macros calculados automaticamente
9. Pode adicionar mais itens à mesma refeição
10. Salva no WatermelonDB → dashboard atualizado
```

---

← [[Estrategia de Bateria]] | [[Modulo FitTrack]] →

---
---
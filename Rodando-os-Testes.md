# Rodando os Testes

← [[Variaveis de Ambiente]] | [[Decisoes Tecnicas]] →

---

## Jest — Testes Unitários

```bash
cd apps/mobile

# Rodar todos os testes
npm test

# Rodar com watch mode (re-executa ao salvar)
npm run test:watch

# Gerar relatório de cobertura
npm run test:coverage

# Rodar um arquivo específico
npm test -- harrisBenedict.test.ts
```

---

## O que está testado

| Arquivo de teste | O que testa | Sprint |
|-----------------|-------------|--------|
| `harrisBenedict.test.ts` | Cálculo de TMB para homens e mulheres | S1 |
| `calcIMC.test.ts` | IMC e classificação correta | S1 |
| `profileValidation.test.ts` | Validação do formulário de perfil | S1 |
| `tacoSearch.test.ts` | Busca no banco TACO offline | S2 |
| `nutritionCalc.test.ts` | Cálculo de calorias de refeição | S2 |
| `gpsDistance.test.ts` | Cálculo de distância entre pontos GPS | S2 |
| `paceCalc.test.ts` | Cálculo de ritmo médio | S2 |
| `pearsonCorr.test.ts` | Coeficiente de correlação de Pearson | S3 |

---

## Exemplo de teste

```typescript
// __tests__/harrisBenedict.test.ts
import { calcTMB, calcDailyCalories } from '../src/utils/harrisBenedict';

describe('Harris-Benedict', () => {
  it('calcula TMB corretamente para homem', () => {
    // Homem, 25 anos, 75kg, 180cm
    const tmb = calcTMB('male', 75, 180, 25);
    expect(tmb).toBeCloseTo(1822.5, 0); // ±1 kcal
  });

  it('calcula TMB corretamente para mulher', () => {
    // Mulher, 30 anos, 60kg, 165cm
    const tmb = calcTMB('female', 60, 165, 30);
    expect(tmb).toBeCloseTo(1407.8, 0);
  });

  it('aplica fator de atividade corretamente', () => {
    const daily = calcDailyCalories(1800, 'moderate');
    expect(daily).toBe(2790); // 1800 * 1.55
  });
});
```

---

## Detox — Testes E2E

Os testes Detox simulam um usuário real interagindo com o app em um emulador.

```bash
cd apps/mobile

# Build do app para teste (necessário antes de rodar Detox)
npx detox build --configuration android.emu.debug

# Rodar todos os testes E2E
npx detox test --configuration android.emu.debug

# Rodar um fluxo específico
npx detox test --configuration android.emu.debug e2e/login.e2e.ts
```

---

## Fluxos E2E cobertos

| Arquivo | Fluxo | Sprint |
|---------|-------|--------|
| `login.e2e.ts` | Onboarding → cadastro → login → dashboard | S3 |
| `meal.e2e.ts` | Abrir NutriLens → buscar alimento → registrar → ver total | S3 |
| `workout.e2e.ts` | Iniciar treino → GPS ativo → pausar → encerrar → ver resumo | S3 |
| `meditation.e2e.ts` | Abrir MindZen → iniciar sessão → completar → ver histórico | S3 |

---

## Relatório de Cobertura

Após rodar `npm run test:coverage`, abrir:
```
apps/mobile/coverage/lcov-report/index.html
```

**Meta de cobertura:** 70% nas funções de cálculo crítico (utils/).

---

← [[Variaveis de Ambiente]] | [[Decisoes Tecnicas]] →
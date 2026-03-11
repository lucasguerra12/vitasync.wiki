# Sensores de Hardware

← [[Contrato de API]] | [[Estrategia de Bateria]] →

---

## Os 6 Sensores do VitaSync

O VitaSync usa 6 sensores de hardware do smartphone. Este é um critério acadêmico obrigatório do professor.

---

## 1. Acelerômetro

**Módulo:** FitTrack  
**Requisito:** RF4  
**Biblioteca:** `react-native-step-counter`

### O que faz
Conta passos diários de forma contínua, mesmo com o app fechado.

### Como funciona
O acelerômetro detecta o movimento do dispositivo. Quando o padrão de movimento corresponde a um passo (oscilação vertical rítmica), o contador incrementa.

### Implementação
```typescript
// sensors/useStepCounter.ts
import { startStepCounterUpdate, stopStepCounterUpdate } from 'react-native-step-counter';

export function useStepCounter() {
  const startCounting = () => {
    startStepCounterUpdate(new Date(), (data) => {
      // data.numberOfSteps — total acumulado
      dispatch(updateSteps(data.numberOfSteps));
    });
  };
}
```

### Headless JS (app fechado)
O Android permite que um serviço em background continue rodando mesmo com o app fechado. O Headless JS é o mecanismo do React Native para isso.

```typescript
// index.js
AppRegistry.registerHeadlessTask(
  'StepCounterTask',
  () => require('./src/sensors/StepCounterTask')
);
```

### Estratégia de bateria
- Sensor em modo **batch** — acumula leituras e processa a cada 30 segundos
- Não processa a cada passo individual
- Estimativa de consumo: ~2-3% da bateria por hora

---

## 2. GPS

**Módulo:** FitTrack + MindZen  
**Requisitos:** RF5, RF26  
**Biblioteca:** `expo-location`

### O que faz
- Rastreia rota de corrida/caminhada em tempo real
- Captura localização no momento do registro de sintoma (para buscar dados de clima)
- Busca parques próximos (Google Places)

### Como funciona
```typescript
// sensors/useGPS.ts
import * as Location from 'expo-location';

export async function startWorkoutTracking(onPoint: (point: LocationPoint) => void) {
  const { status } = await Location.requestForegroundPermissionsAsync();
  
  await Location.watchPositionAsync(
    {
      accuracy: Location.Accuracy.High,     // Alta precisão durante treino
      timeInterval: 3000,                   // A cada 3 segundos
      distanceInterval: 5,                  // Ou a cada 5 metros
    },
    onPoint
  );
}
```

### Estratégia de bateria
- **Alta precisão** (`Accuracy.High`) apenas durante treino ativo
- **Baixa precisão** (`Accuracy.Balanced`) fora do treino
- GPS completamente desligado quando treino é encerrado
- Ver [[Estrategia de Bateria]] para detalhes

---

## 3. Câmera

**Módulo:** NutriLens + FitTrack  
**Requisitos:** RF7, RF12  
**Biblioteca:** `expo-camera`

### Uso 1 — Diário Alimentar (RF7)
Captura foto da refeição para associar ao registro nutricional.

```typescript
// O frame é capturado e exibido como preview
// Nenhuma imagem é salva no disco — apenas referência temporária
const photo = await cameraRef.current.takePictureAsync({
  quality: 0.7,
  base64: false,
  skipProcessing: true,
});
```

### Uso 2 — Frequência Cardíaca (RF12)
Mede batimentos cardíacos pelo dedo sobre a câmera + flash.

**Como funciona o algoritmo:**
1. Flash ativo ilumina o dedo
2. A câmera captura frames continuamente
3. Para cada frame, extrai a **média do canal vermelho (R)** dos pixels
4. O fluxo sanguíneo causa variações periódicas nessa média
5. Detectar os picos = detectar batimentos

```typescript
// sensors/useHeartRate.ts
const processFrame = (frame: CameraFrame) => {
  const pixels = frame.data; // RGBA array
  let redSum = 0;
  
  for (let i = 0; i < pixels.length; i += 4) {
    redSum += pixels[i]; // canal R
  }
  
  const avgRed = redSum / (pixels.length / 4);
  redValues.current.push(avgRed);
  
  // Detectar picos nos últimos N valores = BPM
  const bpm = detectPeaks(redValues.current);
  setBpm(bpm);
};
```

> ⚠️ **Importante:** Nenhuma imagem ou frame é armazenado — apenas o valor `avgRed` numérico de cada frame. Isso atende ao RNF5 do professor.

---

## 4. Flash (Tocha)

**Módulo:** FitTrack  
**Requisito:** RF12  
**Biblioteca:** `expo-camera` (modo torch)

### O que faz
Ilumina o dedo sobre a câmera para tornar o fluxo sanguíneo detectável.

```typescript
<Camera
  ref={cameraRef}
  flashMode={CameraFlashMode.torch} // Flash ligado continuamente
  onCameraReady={() => setIsReady(true)}
/>
```

O flash cria uma iluminação constante que aumenta o contraste da variação de cor causada pelo fluxo sanguíneo.

---

## 5. Biometria

**Módulo:** Auth  
**Requisito:** RF2  
**Biblioteca:** `expo-local-authentication`

### O que faz
Permite login rápido com impressão digital ou Face ID.

### Fluxo de autenticação
```
App abre
   ↓
JWT válido no WatermelonDB?
   ↓ Sim
Tela de biometria → usuário usa impressão digital
   ↓ Sucesso
Dashboard
   ↓ Falha (3x)
Volta para login com email+senha
```

```typescript
// sensors/useBiometrics.ts
import * as LocalAuthentication from 'expo-local-authentication';

export async function authenticateWithBiometrics(): Promise {
  const hasHardware = await LocalAuthentication.hasHardwareAsync();
  const isEnrolled = await LocalAuthentication.isEnrolledAsync();
  
  if (!hasHardware || !isEnrolled) return false;
  
  const result = await LocalAuthentication.authenticateAsync({
    promptMessage: 'Entrar no VitaSync',
    fallbackLabel: 'Usar senha',
  });
  
  return result.success;
}
```

### Compatibilidade Android
O comportamento varia por fabricante. Testado em:
- Samsung (impressão digital no display e lateral)
- Xiaomi (impressão digital traseira)
- Motorola (impressão digital no botão power)

---

## 6. Sensor de Luz

**Módulo:** Global (tema do app)  
**Requisito:** RF21  
**Biblioteca:** `react-native-sensors`

### O que faz
Detecta a luminosidade ambiente e alterna automaticamente entre tema claro e escuro.

```typescript
// sensors/useLightSensor.ts
import { LightSensor } from 'react-native-sensors';

export function useLightSensor() {
  useEffect(() => {
    const subscription = LightSensor.subscribe(({ illuminance }) => {
      // illuminance em lux
      // < 50 lux = ambiente escuro → tema dark
      // > 200 lux = ambiente claro → tema light
      const theme = illuminance < 50 ? 'dark' : 'light';
      dispatch(setTheme(theme));
    });
    
    return () => subscription.unsubscribe();
  }, []);
}
```

### Debounce
O sensor não muda o tema a cada leitura — usa debounce de 500ms para evitar flickering quando a luz oscila.

### Configuração do usuário
O usuário pode substituir o automático nas configurações:
- **Auto** → usa o sensor de luz
- **Claro** → sempre claro
- **Escuro** → sempre escuro

---

← [[Contrato de API]] | [[Estrategia de Bateria]] →
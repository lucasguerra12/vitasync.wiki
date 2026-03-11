<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Arquitetura</h1>
<p>← [[Home]] | [[Stack Tecnologica]] →</p>
<hr>
<h2>Visão Geral</h2>
<p>O VitaSync segue uma arquitetura <strong>offline-first modular</strong> com sincronização eventual para o backend. O app funciona 100% sem internet para as funcionalidades principais — os dados são salvos localmente no WatermelonDB e sincronizados quando há conexão.</p>
<hr>
<h2>Diagrama de Camadas</h2>
<pre><code>┌─────────────────────────────────────────────┐
│              APRESENTAÇÃO                    │
│   Telas (screens/) + Componentes (ui/)       │
│   React Navigation + Design System           │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│              APLICAÇÃO                       │
│   Redux Toolkit (store/ + slices/)           │
│   RTK Query (services/)                      │
│   Custom Hooks (hooks/)                      │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│              DOMÍNIO                         │
│   utils/ — Harris-Benedict, IMC, cálculos    │
│   types/ — interfaces e types TypeScript     │
│   constants/ — cores, fontes, URLs           │
└─────────────────┬───────────────────────────┘
                  │
┌─────────────────▼───────────────────────────┐
│              INFRAESTRUTURA                  │
│   WatermelonDB (database/) — dados locais    │
│   sensors/ — wrappers de hardware            │
│   RTK Query → Fastify API → PostgreSQL       │
│                          → MongoDB (posts)   │
└─────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Fluxo de Dados</h2>
<h3>Dado local (offline-first)</h3>
<pre><code>Usuário age no app
      ↓
Redux slice atualiza o estado
      ↓
WatermelonDB salva no dispositivo (imediato)
      ↓
App exibe o dado (sem precisar de internet)
      ↓
Quando há internet → sync queue envia para o backend
      ↓
Backend salva no PostgreSQL
</code></pre>
<h3>Dado que requer internet</h3>
<pre><code>Usuário solicita (ex: busca de parques próximos)
      ↓
RTK Query verifica cache Redis
      ↓
Se cache válido → retorna imediatamente
Se não → chama a API externa (Google Places)
      ↓
Resultado armazenado no cache por X minutos
      ↓
Exibido na tela
</code></pre>
<hr>
<h2>Estrutura de Pastas</h2>
<pre><code>vitasync/
├── apps/
│   ├── mobile/                  ← App React Native
│   │   └── src/
│   │       ├── modules/         ← Um dir por módulo
│   │       │   ├── home/
│   │       │   ├── nutrilens/
│   │       │   ├── fittrack/
│   │       │   ├── mindzen/
│   │       │   └── healthpact/
│   │       ├── store/           ← Redux Toolkit
│   │       │   └── slices/
│   │       ├── navigation/      ← React Navigation
│   │       ├── components/      ← Design system global
│   │       │   ├── ui/
│   │       │   └── charts/
│   │       ├── services/        ← RTK Query + APIs externas
│   │       ├── database/        ← WatermelonDB
│   │       │   ├── models/
│   │       │   └── migrations/
│   │       ├── sensors/         ← Wrappers de hardware
│   │       ├── hooks/           ← Custom hooks globais
│   │       ├── utils/           ← Funções puras de cálculo
│   │       ├── constants/       ← Cores, fontes, URLs
│   │       └── types/           ← TypeScript global types
│   │
│   └── backend/                 ← Servidor Fastify
│       └── src/
│           ├── modules/         ← Um dir por domínio da API
│           ├── plugins/         ← Fastify plugins
│           ├── prisma/          ← Schema + migrations
│           └── types/
│
├── docs/                        ← Docs versionados em MD
└── .github/                     ← Actions + Templates
</code></pre>
<hr>
<h2>Sensores de Hardware</h2>

Sensor | Biblioteca | Módulo | Uso
-- | -- | -- | --
Acelerômetro | react-native-step-counter | FitTrack | Passos em background
GPS | expo-location | FitTrack + MindZen | Rota de corrida + clima
Câmera | expo-camera | NutriLens + FitTrack | Foto refeição + FC
Flash | expo-camera (torch) | FitTrack | Ilumina dedo para FC
Biometria | expo-local-authentication | Auth | Login rápido
Sensor de luz | react-native-sensors | Global | Tema claro/escuro auto


<hr>
<p>← [[Home]] | [[Stack Tecnologica]] →</p></body></html><!--EndFragment-->
</body>
</html>
 # Guia de Setup Local

← [[Modulo HealthPact]] | [[Variaveis de Ambiente]] →

---

## Pré-requisitos

| Ferramenta | Versão mínima | Download |
|-----------|--------------|---------|
| Node.js | 20 LTS | nodejs.org |
| npm | 10+ | vem com Node |
| Git | qualquer | git-scm.com |
| Android Studio | Hedgehog+ | developer.android.com |
| Java JDK | 17 | adoptium.net |
| Expo CLI | latest | `npm install -g expo-cli` |
| EAS CLI | latest | `npm install -g eas-cli` |

---

## 1. Clonar o repositório

```bash
git clone https://github.com/lucasguerra12/vitasync.git
cd vitasync
```

---

## 2. Instalar dependências — Mobile

```bash
cd apps/mobile
npm install
```

---

## 3. Instalar dependências — Backend

```bash
cd apps/backend
npm install
```

---

## 4. Configurar variáveis de ambiente

```bash
# Mobile
cd apps/mobile
cp .env.example .env
# Editar .env com os valores reais

# Backend
cd apps/backend
cp .env.example .env
# Editar .env com os valores reais
```

Ver [[Variaveis de Ambiente]] para a lista completa de variáveis.

---

## 5. Configurar o banco de dados

```bash
cd apps/backend

# Gerar o cliente Prisma
npx prisma generate

# Criar as tabelas no banco
npx prisma migrate dev --name init

# (Opcional) Popular com dados de teste
npx prisma db seed
```

---

## 6. Rodar o backend

```bash
cd apps/backend
npm run dev
# Servidor rodando em http://localhost:3000
```

---

## 7. Rodar o app mobile

```bash
cd apps/mobile

# Opção A — Expo Go (mais rápido para desenvolvimento)
npx expo start

# Opção B — Emulador Android (necessário para sensores)
npx expo run:android

# Opção C — Dispositivo físico via USB
npx expo run:android --device
```

---

## 8. Verificar se tudo está funcionando

```bash
# Listar dispositivos Android disponíveis
adb devices

# Checar se o backend responde
curl http://localhost:3000/api/v1/health

# Rodar os testes
cd apps/mobile && npm test
```

---

## Problemas comuns

### "SDK location not found"
```bash
# Criar o arquivo local.properties em apps/mobile/android/
echo "sdk.dir=$HOME/Library/Android/sdk" > android/local.properties
# No Windows:
echo "sdk.dir=C:\\Users\\SEU_USUARIO\\AppData\\Local\\Android\\Sdk" > android/local.properties
```

### "adb: command not found"
Adicionar ao PATH:
```bash
# Mac/Linux (~/.zshrc ou ~/.bashrc)
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools

# Windows — adicionar nas variáveis de ambiente do sistema:
# C:\Users\SEU_USUARIO\AppData\Local\Android\Sdk\platform-tools
```

### Metro bundler travado
```bash
cd apps/mobile
npx expo start --clear
```

### Prisma: "Can't reach database server"
Verificar se o `DATABASE_URL` no `.env` do backend está correto e se o banco está acessível.

---

← [[Modulo HealthPact]] | [[Variaveis de Ambiente]] →

---
---
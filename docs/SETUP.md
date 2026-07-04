# Setup Guide - Resume ATS Generator

## 📋 Pré-requisitos

- **Node.js:** v18 ou superior
- **npm/yarn:** Latest version
- **PostgreSQL:** v14 ou superior (ou Supabase)
- **OpenAI API Key:** [Obter em openai.com](https://openai.com/api/)
- **Git:** Para clonar o repositório

---

## 🚀 Instalação Rápida

### 1. Clone o repositório

```bash
git clone https://github.com/Whillfs/ATS-Friendly.git
cd ATS-Friendly
```

### 2. Instale dependências

```bash
# Frontend
cd frontend
npm install

# Backend
cd ../backend
npm install
```

### 3. Configure variáveis de ambiente

#### Frontend
```bash
cp frontend/.env.local.example frontend/.env.local
```

Edite `frontend/.env.local`:
```env
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_OPENAI_API_KEY=your_key_here
NEXTAUTH_SECRET=your_secret_here
```

#### Backend
```bash
cp backend/.env.example backend/.env
```

Edite `backend/.env`:
```env
DATABASE_URL=postgresql://user:password@localhost:5432/resume_ats
OPENAI_API_KEY=your_key_here
JWT_SECRET=your_secret_here
```

### 4. Configure o banco de dados

#### Opção A: PostgreSQL Local

```bash
# Inicie o PostgreSQL
# macOS (Homebrew)
brew services start postgresql

# Linux (Ubuntu/Debian)
sudo systemctl start postgresql
```

#### Opção B: Supabase (Recomendado)

1. Acesse [supabase.com](https://supabase.com)
2. Crie um novo projeto
3. Copie a connection string do PostgreSQL
4. Adicione em `backend/.env`:
```env
DATABASE_URL=postgresql://[user]:[password]@db.[ref].supabase.co:5432/postgres
```

### 5. Execute migrations

```bash
cd backend
npx prisma migrate dev --name init
```

---

## 🏃 Iniciar a Aplicação

### Desenvolvimento

**Terminal 1 - Frontend:**
```bash
cd frontend
npm run dev
```
Acesse: http://localhost:3000

**Terminal 2 - Backend:**
```bash
cd backend
npm run dev
```
API disponível em: http://localhost:3001

### Com Docker Compose

```bash
# Configure o .env na raiz
cp backend/.env.example .env

# Inicie todos os serviços
docker-compose up -d

# Veja os logs
docker-compose logs -f
```

---

## 🔐 Configuração de Autenticação

### Google OAuth

1. Acesse [Google Cloud Console](https://console.cloud.google.com/)
2. Crie um novo projeto
3. Ative Google+ API
4. Crie credenciais OAuth 2.0
5. Adicione URIs autorizadas:
   - `http://localhost:3000/api/auth/callback/google`
6. Copie Client ID e Secret para `.env.local`

### GitHub OAuth

1. Acesse [GitHub Settings > Developer settings](https://github.com/settings/apps)
2. Crie uma nova OAuth app
3. Adicione Authorization callback URL:
   - `http://localhost:3000/api/auth/callback/github`
4. Copie Client ID e Secret para `.env.local`

---

## 🛠️ Gerenciamento do Banco de Dados

### Prisma Studio (UI do Banco)

```bash
cd backend
npx prisma studio
```

Acesse: http://localhost:5555

### Resetar Banco de Dados

```bash
cd backend
npx prisma migrate reset
```

---

## 🏗️ Build para Produção

### Frontend

```bash
cd frontend
npm run build
npm run start
```

### Backend

```bash
cd backend
npm run build
npm run start
```

---

## 🚀 Deployment

### Vercel (Frontend)

```bash
npm install -g vercel
cd frontend
vercel
```

### Railway (Backend + Database)

1. Acesse [railway.app](https://railway.app/)
2. Crie um novo projeto
3. Conecte seu repositório GitHub
4. Configure variáveis de ambiente
5. Deploy automático ao fazer push

---

## 🧪 Testes

### Testes Unitários

```bash
cd frontend
npm run test
```

### Testes E2E

```bash
cd frontend
npm run test:e2e
```

---

## 🐛 Troubleshooting

### Porta já em uso

```bash
# Matar processo na porta 3000
lsof -ti:3000 | xargs kill -9

# Matar processo na porta 3001
lsof -ti:3001 | xargs kill -9
```

### Erro de conexão com banco de dados

```bash
# Verifique se PostgreSQL está rodando
pg_isready -h localhost -p 5432
```

---

## ✅ Próximos Passos

1. Configure as variáveis de ambiente
2. Execute as migrations
3. Inicie o servidor de desenvolvimento
4. Acesse http://localhost:3000
5. Comece a usar!

# 📄 Resume ATS Generator

[![GitHub License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node.js Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)](https://nodejs.org/)
[![Next.js](https://img.shields.io/badge/Next.js-14+-black)](https://nextjs.org/)

## 🎯 Descrição do Projeto

Um gerador inteligente de currículos **ATS Friendly** (Applicant Tracking System) que utiliza IA para criar currículos otimizados para sistemas de rastreamento automático. O projeto integra-se com OpenAI, oferece múltiplos formatos de exportação e garante compatibilidade com os principais portais de emprego.

## ✨ Funcionalidades Principais

- 🤖 **Geração Inteligente com IA** - Usa OpenAI para otimizar conteúdo
- 📋 **Templates ATS Friendly** - Currículos otimizados para ATS
- 📊 **Análise de Compatibilidade** - Score de adequação para ATS
- 📥 **Múltiplos Formatos** - Exportação em PDF, DOCX, TXT
- 🎨 **Temas Profissionais** - Vários designs disponíveis
- ☁️ **Salvar na Nuvem** - Sincronização de currículos
- 🔐 **Autenticação Segura** - Login com Google/GitHub
- 📱 **Responsivo** - Mobile-first design
- ⚡ **Performance** - SSR/SSG com Next.js

## 🛠️ Stack Tecnológico

### Frontend
```
Next.js 14+
React 18+
TypeScript
Tailwind CSS
Shadcn/UI
React Hook Form
Zustand
```

### Backend
```
Node.js
Express (ou Next.js API Routes)
Prisma ORM
PostgreSQL
TypeScript
```

### APIs & Integrações
```
OpenAI API - Geração de conteúdo
PDF-lib - Geração de PDFs
Docx - Exportação em Word
Multer - Upload de arquivos
```

### DevOps & Deployment
```
Vercel - Frontend hosting
Supabase - Banco de dados PostgreSQL
Docker - Containerização
Git - Versionamento
```

## 📂 Estrutura do Projeto

```
resume-ats-generator/
├── frontend/
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   └── callback/
│   │   ├── (dashboard)/
│   │   │   ├── dashboard/
│   │   │   ├── editor/
│   │   │   ├── templates/
│   │   │   └── preview/
│   │   ├── api/
│   │   │   ├── auth/
│   │   │   ├── resume/
│   │   │   └── export/
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   ├── lib/
│   ├── hooks/
│   ├── styles/
│   ├── public/
│   └── package.json
├── backend/
│   ├── src/
│   │   ├── api/
│   │   │   ├── routes/
│   │   │   ├── controllers/
│   │   │   └── middleware/
│   │   ├── services/
│   │   ├── db/
│   │   └── utils/
│   ├── prisma/
│   └── package.json
├── docs/
│   ├── API.md
│   ├── SETUP.md
│   ├── ARCHITECTURE.md
│   └── CONTRIBUTING.md
├── docker-compose.yml
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 Quick Start

### Pré-requisitos
- Node.js 18+
- npm ou yarn
- PostgreSQL (ou usar Supabase)
- Chave API do OpenAI

### Instalação

#### 1. Clone o repositório
```bash
git clone https://github.com/Whillfs/ATS-Friendly.git
cd ATS-Friendly
```

#### 2. Instale dependências
```bash
# Frontend
cd frontend
npm install

# Backend
cd ../backend
npm install
```

#### 3. Configure variáveis de ambiente
```bash
# Frontend
cp frontend/.env.local.example frontend/.env.local

# Backend
cp backend/.env.example backend/.env
```

#### 4. Configure o banco de dados
```bash
cd backend
npx prisma migrate dev --name init
```

#### 5. Inicie os servidores
```bash
# Terminal 1 - Frontend
cd frontend
npm run dev

# Terminal 2 - Backend
cd backend
npm run dev
```

Acesse http://localhost:3000

## 📖 Documentação

- [API Documentation](docs/API.md)
- [Setup Guide](docs/SETUP.md)
- [Architecture Overview](docs/ARCHITECTURE.md)
- [Contributing Guide](docs/CONTRIBUTING.md)

## 🔧 Integrações com APIs

### OpenAI Integration
```typescript
// Exemplo de uso
const improvedResume = await improveResumeWithAI({
  originalResume: userResume,
  jobDescription: targetJob,
  style: 'professional'
});
```

### Exportação em Múltiplos Formatos
```typescript
// PDF
const pdf = await exportToPDF(resume, template);

// DOCX
const docx = await exportToDOCX(resume, template);

// TXT (ATS Plain)
const txt = await exportToTXT(resume);
```

### Análise ATS
```typescript
// Score de compatibilidade
const atsScore = await analyzeATS({
  resume: userResume,
  jobDescription: targetJob
});
```

## 🧪 Testes

```bash
# Execute testes unitários
npm run test

# Execute testes com cobertura
npm run test:coverage

# Execute testes E2E
npm run test:e2e
```

## 📊 Estrutura do Banco de Dados

```prisma
model User {
  id        String    @id @default(cuid())
  email     String    @unique
  name      String
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
  resumes   Resume[]
}

model Resume {
  id          String    @id @default(cuid())
  userId      String
  title       String
  content     Json
  atsScore    Float?
  template    String    @default("professional")
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
  user        User      @relation(fields: [userId], references: [id])
}
```

## 🔐 Segurança

- ✅ Autenticação via NextAuth.js
- ✅ Validação de entrada com Zod
- ✅ Rate limiting
- ✅ CORS configurado
- ✅ Variáveis de ambiente protegidas
- ✅ SQL Injection prevention (Prisma)

## ⚡ Performance

- ⚡ Next.js Server Components
- 🎨 Code splitting automático
- 📦 Image optimization
- 📝 CSS minification
- 📊 Real-time analytics

## 🌐 Deployment

### Vercel (Frontend)
```bash
vercel deploy
```

### Supabase (Database)
```bash
supabase link
supabase push
```

## 📝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

Veja [CONTRIBUTING.md](docs/CONTRIBUTING.md) para detalhes.

## 📄 Licença

Este projeto está licenciado sob a MIT License - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🤝 Suporte

Precisa de ajuda? Abra uma [issue](https://github.com/Whillfs/ATS-Friendly/issues) ou entre em contato.

## 🙏 Agradecimentos

- [OpenAI](https://openai.com/) - IA generativa
- [Vercel](https://vercel.com/) - Hosting e deployment
- [Supabase](https://supabase.com/) - Backend as a Service
- [Shadcn/UI](https://ui.shadcn.com/) - Componentes UI

---

**⭐ Se gostou do projeto, deixe uma estrela!**

**Desenvolvido com ❤️ por [Whillfs](https://github.com/Whillfs)**

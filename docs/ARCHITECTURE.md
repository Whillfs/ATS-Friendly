# Architecture Overview

## 🏗️ Visão Geral da Arquitetura

```
┌────────────────────────────────────────────────────────┐
│                  CLIENT LAYER                          │
├────────────────────────────────────────────────────────┤
│                                                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  Landing     │  │  Dashboard   │  │  Editor      │ │
│  │  Page        │  │  & Profile   │  │  & Preview   │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│                                                        │
│      Next.js 14 + React 18 + TypeScript               │
└────────────────────────────────────────────────────────┘
                        ↓ HTTP/REST
┌────────────────────────────────────────────────────────┐
│              APPLICATION LAYER                         │
├────────────────────────────────────────────────────────┤
│                                                        │
│  ┌──────────────────────────────────────────────────┐ │
│  │   Next.js API Routes + Express                  │ │
│  │                                                  │ │
│  │  Auth          Resume         Export            │ │
│  │  ├─ Login      ├─ Create      ├─ PDF           │ │
│  │  ├─ Register   ├─ Read        ├─ DOCX          │ │
│  │  ├─ Logout     ├─ Update      ├─ TXT           │ │
│  │  └─ OAuth      └─ Delete      └─ JSON          │ │
│  │                                                  │ │
│  │  AI Integration      Analytics                  │ │
│  │  ├─ Improve Content  ├─ Usage Tracking         │ │
│  │  ├─ ATS Analysis     └─ Performance Metrics    │ │
│  │  └─ Job Matching                                │ │
│  └──────────────────────────────────────────────────┘ │
│                                                        │
│          TypeScript + Express.js                      │
└────────────────────────────────────────────────────────┘
                        ↓ ORM (Prisma)
┌────────────────────────────────────────────────────────┐
│               DATA LAYER                               │
├────────────────────────────────────────────────────────┤
│                                                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  Users       │  │  Resumes     │  │  Templates   │ │
│  │              │  │              │  │              │ │
│  │  • id        │  │  • id        │  │  • id        │ │
│  │  • email     │  │  • userId    │  │  • name      │ │
│  │  • name      │  │  • title     │  │  • styles    │ │
│  │  • pwd       │  │  • content   │  │  • layout    │ │
│  │  • dates     │  │  • score     │  │  • fields    │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│                                                        │
│         PostgreSQL Database                           │
└────────────────────────────────────────────────────────┘
                        ↓
┌────────────────────────────────────────────────────────┐
│          EXTERNAL INTEGRATIONS                         │
├────────────────────────────────────────────────────────┤
│                                                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  OpenAI API  │  │  S3/Storage  │  │  Analytics   │ │
│  │  (GPT-4)     │  │  (Optional)  │  │  (GA/Mix)    │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

## 📂 Estrutura de Diretórios

### Frontend Structure

```
frontend/
├── app/                    # Next.js 14 App Directory
│   ├── (auth)/            # Auth layout group
│   │   ├── login/
│   │   ├── register/
│   │   └── callback/
│   ├── (dashboard)/       # Protected layout group
│   │   ├── dashboard/
│   │   ├── editor/
│   │   ├── templates/
│   │   └── preview/
│   ├── api/               # API routes
│   │   ├── auth/
│   │   ├── resume/
│   │   └── export/
│   ├── layout.tsx
│   └── page.tsx          # Home page
├── components/            # Reusable components
│   ├── auth/
│   ├── editor/
│   ├── templates/
│   ├── preview/
│   └── ui/               # Shadcn components
├── lib/                  # Utilities
│   ├── api.ts
│   ├── auth.ts
│   └── utils.ts
├── hooks/                # Custom React hooks
├── styles/               # Global styles
├── public/               # Static assets
└── package.json
```

### Backend Structure

```
backend/
├── src/
│   ├── api/
│   │   ├── routes/           # Express routes
│   │   ├── controllers/      # Business logic
│   │   └── middleware/       # Express middleware
│   ├── services/             # Business logic
│   │   ├── authService.ts
│   │   ├── resumeService.ts
│   │   ├── aiService.ts
│   │   ├── exportService.ts
│   │   ├── atsAnalyzer.ts
│   │   └── fileService.ts
│   ├── db/
│   │   └── schema.prisma
│   ├── utils/
│   └── index.ts              # Entry point
├── prisma/
│   ├── schema.prisma
│   └── migrations/
└── package.json
```

---

## 🔄 Data Flow

### User Creation Flow
```
1. User fills form on frontend
2. Frontend validates with Zod
3. POST /api/auth/register
4. Backend validates input
5. Hash password
6. Create user in database
7. Generate JWT token
8. Return user data + token
9. Frontend stores token
10. Redirect to dashboard
```

### Resume Creation Flow
```
1. User starts editor
2. Fills resume information
3. Frontend sends to API
4. Backend validates data
5. Store in database
6. Generate ATS score
7. Return resume with metadata
8. Frontend shows preview
```

### AI Improvement Flow
```
1. User clicks "Improve with AI"
2. Send resume section + job description
3. Backend sends to OpenAI API
4. Generate improved text
5. Return suggestions
6. Frontend displays comparison
7. User accepts/rejects changes
8. Update resume in database
```

---

## 🔐 Security Architecture

✅ **Input Validation** - Zod schemas on all inputs
✅ **Authentication** - JWT tokens with expiration
✅ **Authorization** - Middleware for user verification
✅ **Rate Limiting** - 100 req/15min per IP
✅ **Encryption** - bcrypt for passwords, TLS/HTTPS
✅ **SQL Injection Prevention** - Prisma ORM parameterized
✅ **XSS Protection** - React auto-escaping

---

## 📊 Database Schema

```prisma
model User {
  id        String    @id @default(cuid())
  email     String    @unique
  name      String
  password  String
  avatar    String?
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
  resumes   Resume[]
}

model Resume {
  id        String    @id @default(cuid())
  userId    String
  user      User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  title     String
  content   Json
  template  String    @default("professional")
  atsScore  Float?
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
  
  @@index([userId])
}

model Template {
  id        String    @id @default(cuid())
  name      String    @unique
  styles    Json
  layout    Json
  fields    Json
  createdAt DateTime  @default(now())
}
```

---

## 🚀 Deployment Architecture

```
┌──────────────────────────────────────────────────────┐
│        PRODUCTION ENVIRONMENT                        │
├──────────────────────────────────────────────────────┤
│                                                      │
│  ┌──────────────────┐    ┌──────────────────┐       │
│  │  Vercel          │────│  CDN (Edge)      │       │
│  │  (Frontend)      │    └──────────────────┘       │
│  └──────────────────┘                               │
│         ↓                                            │
│  ┌──────────────────┐    ┌──────────────────┐       │
│  │  Railway         │────│  PostgreSQL      │       │
│  │  (Backend)       │    │  (Supabase)      │       │
│  └──────────────────┘    └──────────────────┘       │
│                                                      │
│  ┌──────────────────┐    ┌──────────────────┐       │
│  │  OpenAI API      │    │  S3 Storage      │       │
│  │                  │    │  (Optional)      │       │
│  └──────────────────┘    └──────────────────┘       │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## ⚡ Performance Considerations

1. **Frontend Optimization**
   - Image optimization com Next.js
   - Code splitting automático
   - SSR para landing page
   - SSG para templates

2. **Backend Optimization**
   - Database indexing
   - Query optimization
   - Caching de templates
   - Rate limiting

3. **API Optimization**
   - Pagination para listagens
   - Compression (gzip)
   - CDN para assets estáticos

---

## 🧪 Testing Strategy

```
        E2E Tests (Cypress/Playwright)
        • User flows
        • Full integration
        
    Integration Tests (Jest + Supertest)
    • API endpoints
    • Database operations
    
Unit Tests (Jest)
• Functions
• Components
• Services
```

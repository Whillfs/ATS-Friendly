# API Documentation

## 📋 Endpoints da API

### Authentication

#### POST /api/auth/register
Registra um novo usuário.

```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "name": "John Doe"
}
```

**Response:**
```json
{
  "id": "user_id",
  "email": "user@example.com",
  "name": "John Doe",
  "token": "jwt_token"
}
```

---

#### POST /api/auth/login
Realiza login do usuário.

```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response:**
```json
{
  "id": "user_id",
  "email": "user@example.com",
  "token": "jwt_token"
}
```

---

### Resume Management

#### GET /api/resume
Lista todos os currículos do usuário.

**Headers:**
```
Authorization: Bearer {token}
```

**Response:**
```json
[
  {
    "id": "resume_id",
    "title": "Meu Currículo",
    "template": "professional",
    "atsScore": 85,
    "createdAt": "2024-01-15T10:30:00Z",
    "updatedAt": "2024-01-15T10:30:00Z"
  }
]
```

---

#### POST /api/resume
Cria um novo currículo.

```json
{
  "title": "Meu Novo Currículo",
  "template": "professional",
  "content": {
    "personalInfo": {
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "+55 11 99999-9999"
    },
    "experience": [
      {
        "company": "Tech Company",
        "position": "Developer",
        "duration": "2020-2024",
        "description": "..."
      }
    ]
  }
}
```

---

#### GET /api/resume/:id
Obtém um currículo específico.

**Response:**
```json
{
  "id": "resume_id",
  "title": "Meu Currículo",
  "content": {...},
  "template": "professional",
  "atsScore": 85
}
```

---

#### PUT /api/resume/:id
Atualiza um currículo existente.

```json
{
  "title": "Título Atualizado",
  "content": {...}
}
```

---

#### DELETE /api/resume/:id
Deleta um currículo.

**Response:**
```json
{
  "message": "Currículo deletado com sucesso"
}
```

---

### AI Integration

#### POST /api/ai/improve
Melhor conteúdo do currículo usando IA.

```json
{
  "resumeContent": "...",
  "jobDescription": "...",
  "section": "professional_summary"
}
```

**Response:**
```json
{
  "originalText": "...",
  "improvedText": "...",
  "suggestions": ["..."],
  "aiModel": "gpt-4"
}
```

---

#### POST /api/ai/analyze-ats
Analisa a compatibilidade com ATS.

```json
{
  "resume": "...",
  "jobDescription": "..."
}
```

**Response:**
```json
{
  "score": 85,
  "analysis": {
    "formatting": 90,
    "keywords": 80,
    "structure": 85,
    "readability": 80
  },
  "recommendations": [
    "Adicione mais palavras-chave técnicas",
    "Melhore a formatação"
  ]
}
```

---

### Export

#### POST /api/export/pdf
Exporta o currículo em PDF.

```json
{
  "resumeId": "resume_id",
  "template": "professional"
}
```

**Response:** Binary PDF file

---

#### POST /api/export/docx
Exporta o currículo em DOCX.

```json
{
  "resumeId": "resume_id",
  "template": "professional"
}
```

**Response:** Binary DOCX file

---

#### POST /api/export/txt
Exporta o currículo em TXT (ATS Plain).

```json
{
  "resumeId": "resume_id"
}
```

**Response:** Plain text file

---

## 🔐 Autenticação

Todas as requisições (exceto login/register) requerem token JWT.

```
Authorization: Bearer {seu_token_jwt}
```

---

## ❌ Códigos de Erro

| Código | Descrição |
|--------|----------|
| 400 | Bad Request - Dados inválidos |
| 401 | Unauthorized - Token inválido/expirado |
| 403 | Forbidden - Sem permissão |
| 404 | Not Found - Recurso não encontrado |
| 429 | Too Many Requests - Rate limit excedido |
| 500 | Internal Server Error |

---

## 🔄 Rate Limiting

- **Limite padrão:** 100 requisições por 15 minutos por IP
- **Auth endpoints:** 5 requisições por minuto
- **AI endpoints:** 20 requisições por minuto

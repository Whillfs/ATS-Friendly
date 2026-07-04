# Contributing Guide

## 🤝 Como Contribuir

Obrigado por se interessar em contribuir para o Resume ATS Generator! Este documento fornece diretrizes e instruções.

## 📋 Código de Conduta

Seja respeitoso e inclusivo. Rejeitaremos qualquer forma de assédio, discriminação ou abuso.

## 🐛 Reportar Bugs

### Antes de Reportar

1. Verifique se o bug já foi reportado em [Issues](https://github.com/Whillfs/ATS-Friendly/issues)
2. Verifique na documentação
3. Teste na versão mais recente

### Como Reportar

1. Use um título claro e descritivo
2. Descreva os passos exatos para reproduzir
3. Descreva o comportamento observado
4. Descreva o comportamento esperado
5. Inclua seu ambiente (OS, Node version, etc)

## ✨ Sugerir Melhorias

1. Use um título claro
2. Descreva a melhoria em detalhes
3. Explique por que seria útil
4. Sugira possível implementação

## 🔀 Pull Requests

### Preparação

1. Fork o repositório
2. Clone seu fork: `git clone https://github.com/seu-usuario/ATS-Friendly.git`
3. Crie uma branch: `git checkout -b feature/sua-feature`

### Desenvolvimento

#### Padrões de Código

```typescript
// ✅ Bom
const getUserById = async (userId: string): Promise<User | null> => {
  const user = await db.user.findUnique({
    where: { id: userId }
  });
  return user;
};

// ❌ Ruim
const getUser = async (id) => {
  return db.user.findUnique({ where: { id } });
};
```

#### Naming Conventions

```typescript
// Components - PascalCase
const ResumeEditor = () => { ... }

// Functions - camelCase
const formatPhoneNumber = () => { ... }

// Constants - UPPER_SNAKE_CASE
const MAX_FILE_SIZE = 5242880

// Types - PascalCase
type User = {
  id: string;
  email: string;
}
```

### Commits

Use o formato [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `docs`: Mudanças na documentação
- `style`: Formatação, missing semicons, etc
- `refactor`: Refatoração de código
- `test`: Adição/modificação de testes
- `chore`: Build process, dependencies, etc

**Examples:**

```
feat(editor): add spell checker functionality

Implement spell checking in the resume editor using a third-party library.
Users can now see spelling suggestions while editing.

Closes #123
```

### Testing

```bash
# Execute testes
npm run test

# Testes com coverage
npm run test:coverage

# Testes E2E
npm run test:e2e
```

### Linting

```bash
# Verifica linting
npm run lint

# Fix linting issues automaticamente
npm run lint:fix
```

### Before Pushing

```bash
# Verifique tipos TypeScript
npm run type-check

# Execute testes
npm run test

# Cheque linting
npm run lint

# Build para checar erros
npm run build
```

### Submitting Pull Request

1. Push para sua fork
2. Abra um Pull Request
3. Descreva claramente as mudanças
4. Verifique que todos os testes passam

## 📚 Documentação

Ao adicionar uma nova funcionalidade:

1. Atualize o README.md se necessário
2. Documente novos endpoints em `docs/API.md`
3. Atualize arquitetura em `docs/ARCHITECTURE.md` se mudar a estrutura
4. Adicione exemplos de uso
5. Documente variáveis de ambiente necessárias

## 🏆 Reconhecimento

Todos os contribuidores serão reconhecidos no README.md e recebem um badge de contribuidor!

---

**Obrigado por contribuir! 🎉**

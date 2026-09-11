# 📅 Escala Igreja — Sistema de Escalas de Voluntários

Sistema completo para organizar escalas de voluntários em igrejas.

## ✅ O que já está implementado (MVP)

- **Roles**: Admin, Pastor, Desenvolvedor, Líder, Moderador, Voluntário
- Cadastro próprio (com aprovação do admin)
- Login
- Departamentos + Funções + Habilidades
- Cultos fixos (Domingo 10h, Domingo 19h, Terça 20h) com chegada 1h antes
- Motor de **sorteio inteligente** que respeita:
  - Disponibilidade (qualquer dia/horário, dia restrito, horário restrito)
  - Preferências (não gosta de manhã / noite / terça)
  - Restrições de data (compromissos, início do mês)
  - Aniversário
  - Habilidades obrigatórias
  - Quantidade mínima/máxima por função
- Geração de escala por período (7, 15, 30, 60, 90 dias)
- Estrutura pronta para eventos pontuais
- Modelo de dados completo para família (cônjuge/filhos) e cores por departamento
- Base para Google Agenda e notificações

## 🚀 Como rodar localmente

### 1. Pré-requisitos
- Node.js 18+ 
- npm

### 2. Instalar dependências
```bash
cd escala-igreja
npm install
```

### 3. Configurar banco
```bash
cp .env.example .env
# (já tem um .env de desenvolvimento)

npx prisma generate
npx prisma db push
npm run db:seed
```

### 4. Rodar
```bash
npm run dev
```

Acesse: http://localhost:3000

**Login padrão do admin:**
- E-mail: `admin@igreja.com`
- Senha: `admin123`

## 📁 Estrutura principal

```
src/
  app/                  → Páginas (App Router)
    page.tsx            → Landing
    cadastro/           → Auto-cadastro
    login/
    dashboard/          → Painel (com permissões por role)
    api/                → Rotas de API
  lib/
    prisma.ts           → Cliente do banco
    scheduler.ts        → Motor de sorteio inteligente
    utils.ts
prisma/
  schema.prisma         → Modelo completo de dados
  seed.ts               → Dados iniciais
```

## 🔮 Próximos passos (para evoluir)

1. **NextAuth completo** (substituir localStorage)
2. Tela de aprovação de usuários + gerenciamento de roles
3. Tela de perfil (habilidades, departamentos, família, disponibilidade)
4. Visualização de escala em calendário com cores por departamento
5. Integração Google Calendar (googleapis já está no package.json)
6. Notificações por e-mail / WhatsApp (24h e 4h antes)
7. Exportar escala em PDF / planilha
8. Rotatividade (evitar que a mesma pessoa fique sempre no mesmo culto)
9. Substituir SQLite por PostgreSQL em produção

## 📤 Como colocar no GitHub

Veja o arquivo **COMO-USAR-GITHUB.md** (instruções passo a passo).

## 🛠️ Stack

- Next.js 15 (App Router) + TypeScript
- Tailwind CSS
- Prisma + SQLite (fácil de migrar para Postgres)
- bcryptjs (senhas)
- date-fns

---

Feito com ❤️ para igrejas que servem juntas.

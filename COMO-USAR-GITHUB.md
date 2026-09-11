# 📤 Como baixar estes arquivos e colocar no GitHub

## Parte 1 — Baixar os arquivos deste ambiente

Os arquivos estão na pasta `escala-igreja`. Você tem duas opções:

### Opção A (mais fácil): Baixar o ZIP
1. Eu vou gerar um arquivo `.zip` para você.
2. Baixe o ZIP pelo link que aparecer na conversa.
3. Extraia no seu computador (ex: `Documents/escala-igreja`).

### Opção B: Clonar depois que estiver no GitHub
Depois de subir, você (e qualquer pessoa) pode clonar com:
```bash
git clone https://github.com/SEU-USUARIO/escala-igreja.git
```

---

## Parte 2 — Criar o repositório no GitHub

1. Acesse https://github.com e faça login
2. Clique no **+** (canto superior direito) → **New repository**
3. Preencha:
   - **Repository name**: `escala-igreja`
   - **Description**: Sistema de escala de voluntários para igrejas
   - Deixe **Public** (ou Private se preferir)
   - **NÃO** marque "Add a README" (já temos um)
4. Clique em **Create repository**

---

## Parte 3 — Enviar os arquivos para o GitHub

Abra o terminal (ou Git Bash no Windows) na pasta onde extraiu o projeto:

```bash
cd caminho/para/escala-igreja

# Inicializa o Git
git init

# Adiciona todos os arquivos
git add .

# Primeiro commit
git commit -m "Primeira versão do sistema de escala da igreja"

# Conecta com o repositório que você criou
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/escala-igreja.git

# Envia
git push -u origin main
```

Substitua `SEU-USUARIO` pelo seu nome de usuário do GitHub.

Se pedir login, use um **Personal Access Token** (não a senha):
- GitHub → Settings → Developer settings → Personal access tokens → Generate new token
- Marque a permissão `repo`
- Cole o token quando pedir a senha

---

## Parte 4 — Rodar no seu computador

```bash
cd escala-igreja
npm install
npx prisma generate
npx prisma db push
npm run db:seed
npm run dev
```

Acesse http://localhost:3000

Login: `admin@igreja.com` / `admin123`

---

## Dicas importantes

- Nunca faça commit do arquivo `.env` (já está no `.gitignore`)
- Para produção, mude a senha do admin e gere um `NEXTAUTH_SECRET` forte
- Depois que estiver no GitHub, você pode conectar com Vercel (gratuito) para colocar online

Qualquer dúvida, me pergunta!

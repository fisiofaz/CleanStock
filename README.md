# CleanStock 📦

**Sistema Full Stack de Gestão de Estoque de Materiais de Limpeza**

## 📸 Screenshots

### Dashboard

<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="Dashboard do CleanStock" width="100%">
</p>

### Produtos

<p align="center">
  <img src="docs/screenshots/products.png" alt="Gerenciamento de produtos" width="100%">
</p>

### Compras

<p align="center">
  <img src="docs/screenshots/purchases.png" alt="Gerenciamento de compras" width="100%">
</p>

### Movimentações

<p align="center">
  <img src="docs/screenshots/movements.png" alt="Histórico de movimentações de estoque" width="100%">
</p>

### Relatórios

<p align="center">
  <img src="docs/screenshots/reports.png" alt="Relatórios do CleanStock" width="100%">
</p>

O CleanStock é uma aplicação Full Stack desenvolvida para gerenciar o estoque de materiais de limpeza de uma instituição, permitindo controlar produtos, compras, entradas, saídas, perdas e acompanhar indicadores através de um dashboard.

O projeto foi desenvolvido com foco em organização, controle de estoque, segurança, integração entre frontend e backend e aplicação de boas práticas de desenvolvimento.

## 🌐 Demonstração

- **Aplicação online:** <https://clean-stock-fawn.vercel.app>
- **Backend/API:** <https://cleanstock-api.onrender.com>
- **Repositório:** <https://github.com/fisiofaz/CleanStock>

## ✨ Funcionalidades

- Autenticação de usuários com JWT.
- Controle de acesso por perfil de usuário.
- Cadastro, edição e gerenciamento de produtos.
- Gerenciamento de categorias.
- Cadastro e gerenciamento de fornecedores.
- Registro e gerenciamento de compras.
- Controle de entradas de estoque.
- Registro de saídas e consumo de materiais.
- Controle de perdas e deterioração.
- Ajustes de estoque.
- Histórico de movimentações.
- Dashboard com indicadores de estoque.
- Relatórios de estoque e movimentações.
- Pesquisa e filtros.
- Interface responsiva.

## 🖥️ Tecnologias utilizadas

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS 4
- shadcn/ui
- Radix UI
- React Router
- Recharts
- Lucide React

### Backend

- Node.js
- Express
- TypeScript
- Prisma ORM
- JWT
- bcryptjs

### Banco de dados

- PostgreSQL
- Neon

### Deploy

- Vercel — Frontend
- Render — Backend/API
- Neon — Banco de dados PostgreSQL

## 🏗️ Arquitetura

O projeto utiliza uma arquitetura separada entre frontend e backend, com comunicação através de uma API REST.

```text
CleanStock
│
├── frontend
│   └── React + TypeScript + Vite
│
├── backend
│   └── Node.js + Express + TypeScript
│
└── PostgreSQL
    └── Prisma ORM
```

## 📂 Estrutura do projeto

```text
CleanStock/
├── frontend/
│   ├── public/
│   └── src/
├── backend/
│   ├── prisma/
│   └── src/
├── docs/
├── .gitignore
└── README.md
```

## 🔐 Segurança

- Autenticação com JSON Web Token (JWT).
- Senhas armazenadas com hash utilizando bcrypt.
- Controle de acesso baseado em perfis.
- Rotas protegidas por autenticação e autorização.
- Variáveis de ambiente para configuração.
- Credenciais e arquivos `.env` não versionados no Git.

## 🚀 Executando localmente

### Pré-requisitos

- Node.js
- npm
- PostgreSQL

### 1. Clone o repositório

```bash
git clone https://github.com/fisiofaz/CleanStock.git
```

### 2. Acesse o projeto

```bash
cd CleanStock
```

### 3. Configure o Backend

```bash
cd backend
npm install
```

Configure as variáveis de ambiente em um arquivo .env dentro da pasta backend:

```bash
DATABASE_URL="sua_url_de_conexao_postgresql"
DIRECT_URL="sua_url_de_conexao_postgresql"
JWT_SECRET="sua_chave_secreta"
PORT=3000
```

Utilize as URLs e credenciais do seu próprio banco PostgreSQL. Nunca compartilhe ou versione o arquivo .env.

### 4. Prepare o banco de dados

Gere o Prisma Client:

```bash
npx prisma generate --config prisma7.config.ts
```

Aplique as migrations existentes:

```bash
npx prisma migrate deploy --config prisma7.config.ts
```

### 5. Crie o primeiro administrador

Configure também as variáveis abaixo no arquivo `.env` do backend:

```bash
ADMIN_NAME="Nome do administrador"
ADMIN_EMAIL="admin@exemplo.com"
ADMIN_PHONE="(00) 00000-0000"
ADMIN_PASSWORD="sua_senha_forte"
```

Execute o script:

```bash
npx tsx src/scripts/create-admin.ts
```

Esse procedimento cria o primeiro usuário com perfil ADMIN e só funciona quando o banco de dados ainda não possui usuários cadastrados. Utilize uma senha forte e não compartilhe o arquivo .env.

### 6. Inicie o Backend

```bash
npm run dev
```

### 7. Configure o Frontend

Abra outro terminal e acesse a pasta frontend:

```bash
cd frontend
npm install
```

Configure o arquivo .env na pasta frontend:

```bash
VITE_API_URL=http://localhost:3000/api
```

Inicie a aplicação:

```bash
npm rum dev
```

O Vite exibirá o endereço local para acessar o CleanStock pelo navegador.

### 8. Compilação para produção

Backend:

```bash
cd backend
npm run build
```

Frontend:

```bash
cd frontend
npm run build
```

## 📌 Status do projeto

**Concluído — aplicação desenvolvida, funcional, testada e publicada.**

Projeto desenvolvido para fins de portfólio e demonstração de conhecimentos em desenvolvimento Full Stack.

## 👨‍💻 Autor

**Fábio André Zatta**

- GitHub: [@fisiofaz](https://github.com/fisiofaz)

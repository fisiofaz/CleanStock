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

Configure as variáveis de ambiente conforme o arquivo de exemplo disponível no projeto.

Execute as migrations e inicie o backend seguindo os scripts definidos no `package.json`.

### 4. Configure o Frontend

Em outro terminal:

```bash
cd frontend
npm install
```

Configure a variável `VITE_API_URL` apontando para a API local e execute:

```bash
npm run dev
```

## 📌 Status do projeto

**Concluído — aplicação desenvolvida, funcional, testada e publicada.**

Projeto desenvolvido para fins de portfólio e demonstração de conhecimentos em desenvolvimento Full Stack.

## 👨‍💻 Autor

**Fábio André Zatta**

- GitHub: [@fisiofaz](https://github.com/fisiofaz)

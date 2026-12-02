# Dev Controle

Sistema web para gerenciamento de chamados de desenvolvimento, clientes e acompanhamento de solicitações, centralizando o fluxo de atendimento em uma única plataforma.

## 📋 Sobre o projeto

O **Dev Controle** é uma aplicação Full Stack desenvolvida para organizar e facilitar o gerenciamento de demandas relacionadas ao desenvolvimento de software.

A plataforma permite centralizar informações de clientes, registrar chamados, acompanhar solicitações e manter o histórico de atendimentos.

O sistema utiliza autenticação de usuários e armazenamento de dados em banco MongoDB, com uma arquitetura baseada em Next.js e Prisma ORM.

## ✨ Funcionalidades

- Autenticação e gerenciamento de usuários.
- Cadastro e gerenciamento de clientes.
- Registro de chamados.
- Associação de chamados aos respectivos clientes.
- Descrição e identificação de solicitações.
- Controle de status dos chamados.
- Histórico de criação e atualização de registros.
- Relacionamento entre usuários, clientes e chamados.
- Validação de dados nos formulários.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Next.js 16 | Framework para desenvolvimento Full Stack |
| React 19 | Construção da interface |
| TypeScript | Tipagem estática |
| Tailwind CSS 4 | Estilização |
| Prisma ORM 6 | Modelagem e acesso ao banco de dados |
| MongoDB | Banco de dados NoSQL |
| NextAuth.js | Autenticação de usuários |
| React Hook Form | Gerenciamento de formulários |
| Zod | Validação de dados |
| Axios | Requisições HTTP |
| React Icons | Ícones da interface |

## 🏗️ Arquitetura e modelagem de dados

O banco de dados utiliza MongoDB com Prisma ORM para organizar as principais entidades da aplicação.

### Entidades principais

**User**
- Identificação do usuário.
- Nome e e-mail.
- Relacionamento com clientes e chamados.
- Dados de autenticação e sessão.

**Customer**
- Nome do cliente.
- Telefone.
- E-mail.
- Endereço.
- Relacionamento com chamados.

**Ticket**
- Nome do chamado.
- Descrição da solicitação.
- Status.
- Data de criação e atualização.
- Associação com cliente e usuário responsável.

## 📂 Estrutura do projeto

```text
dev-controle/
├── prisma/
├── public/
├── src/
├── .gitignore
├── next.config.ts
├── package.json
├── prisma.config.ts
├── postcss.config.mjs
└── tsconfig.json
```

## ⚙️ Instalação e execução

### Pré-requisitos

- Node.js
- npm
- MongoDB ou MongoDB Atlas

### 1. Clone o repositório

```bash
git clone https://github.com/cleanthob/dev-controle.git
```

### 2. Entre na pasta do projeto

```bash
cd dev-controle
```

### 3. Instale as dependências

```bash
npm install
```

### 4. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto:

```env
DATABASE_URL="sua_url_de_conexao_mongodb"
NEXTAUTH_SECRET="sua_chave_secreta"
NEXTAUTH_URL="http://localhost:3000"
```

Configure também as credenciais adicionais exigidas pelo provedor de autenticação, caso aplicável.

### 5. Configure o banco de dados

Gere o Prisma Client:

```bash
npx prisma generate
```

Sincronize o modelo com o banco de dados MongoDB:

```bash
npx prisma db push
```

### 6. Execute a aplicação

```bash
npm run dev
```

A aplicação estará disponível em:

```text
http://localhost:3000
```

## 📦 Scripts disponíveis

| Comando | Descrição |
|---|---|
| `npm run dev` | Inicia o ambiente de desenvolvimento |
| `npm run build` | Gera a versão de produção |
| `npm run start` | Inicia a aplicação em produção |
| `npm run contract:emit` | Executa a geração de contratos do Prisma Next |

## 🎯 Objetivo

O projeto foi desenvolvido para aplicar conhecimentos de desenvolvimento Full Stack, modelagem de dados, autenticação, operações CRUD, integração com banco de dados e construção de aplicações web.

Também demonstra a utilização de tecnologias modernas para estruturar soluções de gerenciamento e organização de processos de desenvolvimento.

## 🌐 Demonstração

[Acessar aplicação](https://dev-controle-dusky.vercel.app/)

---

**Desenvolvido por Cleantho Beltrão**

[GitHub](https://github.com/cleanthob) · [LinkedIn](https://www.linkedin.com/in/cleantho-beltrao/)

# Agendamento de Salas

Aplicação full stack para agendamento de salas, desenvolvida como desafio técnico em um processo seletivo para uma empresa. O sistema permite que clientes solicitem reservas e acompanhem seu andamento, enquanto administradores gerenciam salas, clientes, permissões e registros de atividade.

## Contexto e objetivo

Este projeto foi criado para demonstrar, na prática, a construção de uma aplicação completa: interface web, API, autenticação, banco de dados relacional e regras de acesso por perfil. O objetivo é organizar o fluxo de reserva de salas de forma clara para quem solicita e para quem administra, deixando visível em que etapa cada reserva está.

## Perfis de usuário

- **Admin:** gerencia salas, visualiza clientes, altera permissões e consulta os logs de todos os clientes.
- **Cliente:** cadastra-se, faz login, solicita reservas, acompanha e cancela suas reservas e consulta apenas os próprios logs.

## Funcionalidades

- **Autenticação:** login para os perfis Admin e Cliente, com registro disponível para clientes.
- **Salas:** gerenciamento (CRUD) de salas pelo administrador, incluindo a criação de novas salas.
- **Agendamentos:** clientes podem agendar, visualizar e cancelar suas reservas.
- **Status das reservas:** cada reserva segue o fluxo `PENDENTE`, `CONFIRMADO` ou `RECUSADO`, para que o cliente saiba se o pedido ainda aguarda análise ou já foi aceito ou recusado.
- **Logs:** administradores visualizam os logs de todos os clientes; clientes veem apenas os próprios logs.
- **Gerenciamento de clientes:** administradores podem visualizar a lista de clientes e alterar suas permissões.
- **Consulta de CEP:** integração com API de CEP no registro e no perfil do cliente para preencher o endereço automaticamente a partir do CEP informado.

## Decisões pensando em quem usa

- **Separação de perfis:** Admin e Cliente acessam apenas as áreas e ações correspondentes ao seu papel, reduzindo confusão e exposição indevida de funções administrativas.
- **Status sempre visível:** mostrar `PENDENTE`, `CONFIRMADO` ou `RECUSADO` evita que o cliente fique em dúvida sobre o aceite da reserva.
- **CEP automático:** preencher o endereço a partir do CEP reduz digitação e erros no cadastro e no perfil.
- **Logs por permissão:** restringir os logs do cliente aos próprios registros protege a privacidade, enquanto o admin mantém a visão completa para acompanhamento.

## Arquitetura e stack

O repositório é dividido em `frontend/` (interface web) e `backend/` (API e regras de negócio), com o MySQL executado via Docker Compose a partir da raiz do projeto.

### Frontend

- [Next.js](https://nextjs.org/) — framework React
- [TypeScript](https://www.typescriptlang.org/) — tipagem estática
- [Tailwind CSS](https://tailwindcss.com/) — estilização
- [Axios](https://axios-http.com/) — requisições HTTP para a API
- [js-cookie](https://github.com/js-cookie/js-cookie) — manipulação de cookies no navegador
- [react-toastify](https://github.com/fkhadra/react-toastify) — notificações na interface

### Backend

- [Node.js](https://nodejs.org/) — ambiente de execução JavaScript
- [TypeScript](https://www.typescriptlang.org/) — tipagem estática
- [Express](https://expressjs.com/) — framework web para a API REST
- [Sequelize](https://sequelize.org/) — ORM para o banco de dados
- [MySQL](https://www.mysql.com/) — banco de dados relacional
- [JWT](https://jwt.io/) — autenticação e autorização
- [Docker](https://www.docker.com/) e Docker Compose — container do banco de dados

## Como rodar localmente

### Pré-requisitos

- Node.js 18 ou superior
- npm
- Docker e Docker Compose

### Passo a passo

1. Clone o repositório e entre na pasta do projeto:

   ```bash
   git clone https://github.com/rromulo/Agendamento-de-Salas.git
   cd Agendamento-de-Salas
   ```

2. Crie o arquivo `.env` na pasta `backend/` com as variáveis abaixo, usando valores próprios do seu ambiente local. Os dados de acesso ao banco devem coincidir com a configuração do MySQL no `docker-compose.yml`:

   ```env
   DB_NAME=agendamento_salas
   DB_USER=seu_usuario_local
   DB_PASSWORD=sua_senha_local
   DB_HOST=localhost
   DB_PORT=3306
   DB_DIALECT=mysql
   PORT=3001
   JWT_SECRET=gere_um_segredo_local_e_nao_compartilhe
   ```

   > Use apenas placeholders como os acima ao compartilhar exemplos. Nunca versione senhas ou segredos reais, e não reutilize credenciais de desenvolvimento local fora da sua máquina.

3. Crie o arquivo `.env` na pasta `frontend/` apontando para a API local:

   ```env
   NEXT_PUBLIC_API_URL=http://localhost:3001
   ```

4. Suba o banco de dados MySQL a partir da raiz do projeto:

   ```bash
   docker compose up -d
   ```

5. Instale as dependências do backend e do frontend:

   ```bash
   cd backend && npm install
   cd ../frontend && npm install
   cd ..
   ```

6. Crie manualmente, diretamente no banco de dados, um usuário com perfil de administrador para o primeiro acesso administrativo. Defina uma senha própria para esse usuário e use-a apenas no seu ambiente local de desenvolvimento.

7. Inicie o backend (em um terminal):

   ```bash
   cd backend
   npm run dev
   ```

   A API fica disponível em `http://localhost:3001`.

8. Inicie o frontend (em outro terminal):

   ```bash
   cd frontend
   npm run dev
   ```

9. Acesse a aplicação em `http://localhost:3000` e faça login com o administrador criado no passo 6, ou registre-se como cliente.

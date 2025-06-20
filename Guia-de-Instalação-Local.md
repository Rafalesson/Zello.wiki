# 1. Guia de Instalação Local

Siga estes passos para configurar e rodar o projeto Zello na sua máquina local.

### Pré-requisitos
* Node.js (versão 18 ou superior)
* NPM (geralmente vem com o Node.js)
* Docker e Docker Compose

### Passo a Passo

1.  **Clonar o Repositório**
    ```bash
    git clone [https://github.com/Rafalesson/ImNotMedical.git](https://github.com/Rafalesson/ImNotMedical.git)
    cd ImNotMedical
    ```

2.  **Instalar Dependências**
    O projeto está em uma estrutura com duas aplicações. Precisamos instalar as dependências de ambas.
    ```bash
    # Na raiz do projeto, instala as dependências do backend
    cd apps/backend
    npm install
    
    # Volta para a raiz e instala as dependências do frontend
    cd ../frontend
    npm install
    cd ../.. 
    ```

3.  **Configurar Variáveis de Ambiente**
    * **Backend:** Na pasta `apps/backend/`, renomeie o arquivo `.env.example` para `.env` e preencha as variáveis (`DATABASE_URL` para o Docker local, `JWT_SECRET`, e as chaves do Cloudinary).
    * **Frontend:** Na pasta `apps/frontend/`, crie um arquivo `.env.local` e adicione a linha `NEXT_PUBLIC_API_BASE_URL=http://127.0.0.1:3333`.

4.  **Iniciar o Banco de Dados (Docker)**
    Na **raiz do projeto**, rode:
    ```bash
    docker-compose up -d
    ```

5.  **Rodar as Migrações e o Seed do Banco**
    No terminal, dentro da pasta `apps/backend/`, rode:
    ```bash
    # Aplica a estrutura de tabelas
    npx prisma migrate dev
    
    # Popula a tabela de CIDs
    npm run prisma:seed
    ```

6.  **Iniciar os Servidores**
    * **Terminal 1 (Backend):**
        ```bash
        cd apps/backend
        npm run start:dev
        ```
        *O backend estará rodando em `http://localhost:3333`.*

    * **Terminal 2 (Frontend):**
        ```bash
        cd apps/frontend
        npm run dev
        ```
        *O frontend estará rodando em `http://localhost:3001`.*

Agora a aplicação está 100% funcional no seu ambiente local!
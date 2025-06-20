# 2. Arquitetura do Sistema

Zello é uma aplicação full-stack dividida em três camadas principais:

### 1. Frontend (A Interface)
* **Tecnologia:** Next.js (React)
* **Responsabilidade:** É a "vitrine" da nossa aplicação, tudo que o usuário vê e interage. Ele é responsável por renderizar as telas, capturar os inputs do usuário (formulários, cliques) e exibir os dados recebidos do Backend. Ele não contém regras de negócio críticas.

### 2. Backend (O Cérebro)
* **Tecnologia:** NestJS (Node.js)
* **Responsabilidade:** É o "cérebro" e o "motor" da aplicação. Ele contém todas as regras de negócio, gerencia a autenticação e autorização, se comunica com o banco de dados para ler e escrever informações, e gera os documentos (PDFs). Ele expõe uma API segura que o Frontend consome.

### 3. Banco de Dados (A Memória)
* **Tecnologia:** PostgreSQL (rodando em Docker)
* **Responsabilidade:** É a "memória permanente" do nosso sistema. Ele armazena todos os dados de forma estruturada e segura, como usuários, perfis, atestados e códigos CID. O Prisma ORM é a ferramenta que nosso Backend usa para "conversar" com o banco de dados.

### Fluxo de Comunicação
Um fluxo típico (ex: criar um atestado) funciona assim:
1.  O **Usuário** (médico) preenche o formulário no **Frontend**.
2.  O **Frontend** envia os dados para uma rota específica da **API do Backend**.
3.  O **Backend** recebe os dados, valida a permissão do usuário, executa a regra de negócio e pede ao **Prisma** para salvar as informações no **Banco de Dados**.
4.  O **Backend** então gera o PDF e o envia para o **Cloudinary** para armazenamento.
5.  O **Backend** responde ao **Frontend** com uma mensagem de sucesso e o link para o documento.
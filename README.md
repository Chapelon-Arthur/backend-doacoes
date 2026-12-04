Backend - Doações

Tem o objetivo de criar um sistema de doações para um instituto de caridade, que não tem a renda suficiente, com isso entregaremos nossas habilidades técnicas par fornecer um sistema para eles, esse é a parte do Frontend.

Tecnologia utilizadas no projeto principal

Node.js 24 TypeScript 5.9 Express 5.3 PostgreSQL 18 Prisma 7.10 OpenAPI 3.1 e Swagger UI 5.0 (documentação da API) Next.js e React (site externo)

📁 Arquitetura e Estrutura de Pastas

Visão geral de como o código está organizado:

├── src/
│   ├── config/         # Configurações de banco, autenticação, variáveis, etc.
│   ├── controllers/    # Controladores que recebem as requisições e retornam respostas
│   ├── middlewares/    # Interceptadores (autenticação, tratamento de erros, logs)
│   ├── models/         # Entidades e schemas do banco de dados
│   ├── repositories/   # Camada de acesso e manipulação de dados
│   ├── routes/         # Definição das rotas da API
│   ├── services/       # Regras de negócio da aplicação
│   ├── utils/          # Funções auxiliares e helpers
│   └── server.js       # Ponto de entrada da aplicação
├── tests/              # Testes unitários e de integração
├── .env.example        # Exemplo de variáveis de ambiente
├── docker-compose.yml  # Orquestração de containers
└── package.json        # Dependências e scripts do projeto

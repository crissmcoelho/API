#**API Bancária em Golang com Docker e PostgreSQL**

Autora: Cristina Martins Coelho
Curso: Engenharia de Computação
Instituição: UNIVESP – Universidade Virtual do Estado de São Paulo
Polo: Capão Redondo e Vila Rubi/SP
Ano: 2023

# Descrição

Esta API bancária foi desenvolvida como parte do Projeto Integrador II da UNIVESP, utilizando a linguagem Go (Golang) e banco de dados PostgreSQL, ambos executados em containers Docker. O objetivo é fornecer uma interface para operações bancárias básicas, como criação de contas, depósitos e saques.

# Funcionalidades

Cadastro de contas bancárias:
Permite a criação de novas contas com dados básicos.
Operações financeiras:
Realiza depósitos e saques nas contas cadastradas.
Consulta de saldo:
Permite verificar o saldo atual de uma conta.

# Tecnologias Utilizadas

* Golang (Go): Linguagem de programação principal para o desenvolvimento da API.
* PostgreSQL: Banco de dados relacional utilizado para armazenar as informações das contas.
* Docker: Plataforma para criação e gerenciamento de containers, facilitando a execução do PostgreSQL em ambiente isolado.
* Postman: Ferramenta para testes e consumo da API.

# Como Executar

git clone https://github.com/crisscoelho/API.git

# Construir e iniciar os containers

docker-compose up --build

# Acessar a API

Após a inicialização, a API estará disponível em http://localhost:8080

# Estrutura de Diretórios

API/
├── controllers/           # Lógica de controle das rotas
├── database/              # Configurações de banco de dados
├── db/migration/          # Scripts de migração do banco
├── models/                # Estruturas de dados
├── routes/                # Definição das rotas da API
├── main.go                # Arquivo principal para inicialização
├── docker-compose.yml     # Configuração do Docker Compose
├── go.mod                 # Módulos do Go
├── go.sum                 # Checksum dos módulos do Go
├── Bank.txt               # Informações adicionais sobre o banco
└── imagens.png            # Imagens relacionadas ao projeto


# Pré-Requisitos

Golang: https://go.dev/doc/install
Linguagem Golang: https://go.dev/doc/install
Postgresql: https://www.postgresql.org/download/
Docker:https://docs.docker.com/get-docker
Postman

# Licença

Este projeto está licenciado sob a Licença MIT – veja o arquivo LICENSE

   
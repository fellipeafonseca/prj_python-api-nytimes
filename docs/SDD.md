# SDD - Solution Design Document: NYTimes News API

## 1. Visão Geral e Contexto
Este documento detalha o desenho técnico do serviço de ingestão de dados do ecossistema de coleta de notícias. A API atua como camada intermediária entre o robô coletor e o banco relacional, garantindo tipagem estrita e integridade antes do armazenamento.

* **Regras de Negócio (PDD):** Documentadas no repositório do robô coletor ([prj_python-rpa-nytimes-scraper](https://github.com)).
* **Orquestração:** Gerenciada no repositório de infraestrutura ([nytimes-orchestration](https://github.com)).

## 2. Arquitetura e Stack Tecnológica
* **Linguagem e Framework:** Python 3.11 com FastAPI e servidor ASGI Uvicorn.
* **Validação e Serialização:** Pydantic para contratos de entrada e saída.
* **Persistência e ORM:** SQLAlchemy conectado a uma instância PostgreSQL.
* **Containerização:** Empacotamento isolado via Docker.

## 3. Organização em Camadas
A aplicação separa responsabilidades em módulos independentes dentro de `api/app/`:
* **Camada de Transporte (`routes.py` e `main.py`):** Inicializa o servidor, expõe a documentação interativa (Swagger) e gerencia as rotas HTTP.
* **Camada de Contrato (`schemas.py`):** Define os tipos obrigatórios e formatos esperados nas requisições.
* **Camada de Domínio e Dados (`crud.py`, `models.py`, `database.py`):** Mapeia as entidades relacionais, abre sessões transacionais e executa operações de leitura e escrita.

## 4. Contrato de Integração e Regras de Integridade
* **Ingestão de Registros (`POST /news`):** Recebe objetos JSON contendo título, categoria, link e data de publicação da matéria.
* **Prevenção de Duplicidade:** O campo de link (`url`) possui restrição de unicidade no banco de dados, impedindo que execuções recorrentes do robô gerem registros duplicados.
* **Provisionamento Automático:** A estrutura de tabelas é verificada e criada na inicialização do serviço.

## 5. Segurança e Evolução
* **Configuração Atual:** Conexão com o banco parametrizada via variável de ambiente (`DATABASE_URL`) ou injetada via *Docker Secrets* quando executada pelo orquestrador.
* **Roadmap Técnico:** Implementação prevista de autenticação via tokens JWT e controle de permissões por serviço consumidor.

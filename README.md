# Projeto de Engenharia de Dados e DataOps

Este projeto tem como objetivo demonstrar um pipeline de **Engenharia de Dados** e **DataOps**, utilizando ferramentas modernas para **orquestração, integração e transformação de dados**.  

A arquitetura implementada pode ser visualizada na imagem abaixo:

![Arquitetura da Solução](Arquitetura-Solucao.png)

---

## 🔹 Arquitetura da Solução

A solução foi desenvolvida em ambiente local utilizando **Docker** e integra diferentes etapas do ciclo de dados:  

### 1. Banco de Dados Transacional (PostgreSQL com Docker)
- Foi criado localmente, em container Docker, um banco transacional PostgreSQL.
- Os dados carregados neste banco são provenientes do dataset de exemplo disponibilizado pelo próprio PostgreSQL:
  👉 [PostgreSQL Sample Database](https://neon.com/postgresql/postgresql-getting-started/postgresql-sample-database)

### 2. Extração e Carga com Airbyte (EL)
- O **Airbyte** foi utilizado para realizar a extração dos dados do banco transacional e carregá-los na **área de Staging**.
- Execução feita localmente via Docker.
- Responsável pelo **EL (Extract & Load)** do pipeline.

### 3. Área de Staging (Snowflake)
- Os dados extraídos pelo Airbyte são armazenados na **área intermediária de Staging**, dentro do **Snowflake**.
- Essa camada serve como preparação inicial dos dados antes das transformações analíticas.

### 4. Transformação com dbt (T)
- O **dbt (data build tool)** foi utilizado para aplicar transformações SQL diretamente no Snowflake.
- As transformações seguem o conceito de **T (Transform)**, gerando tabelas dimensionais, fatos e camadas analíticas consolidadas.
- Também é possível versionar e aplicar testes de qualidade de dados no pipeline.

### 5. Data Warehouse (Snowflake)
- Os dados transformados são carregados em camadas finais do **Data Warehouse**, prontos para consumo analítico.
- Essa é a camada de **dados confiáveis e consolidados**, que podem ser explorados por ferramentas de BI.

---

## 📂 Estrutura do Projeto

O projeto foi organizado da seguinte forma:

- PROJETO_DATAOPS/
- ├── Parte1-AirbyteLocal/ # Configuração do Airbyte em ambiente local
- ├── Parte2-FontePostgreSQL/ # Banco transacional PostgreSQL (com Docker)
- ├── Parte3-DestinoSnowflake/ # Conexão com o Snowflake (Staging)
- ├── Parte4-AirbyteEL/ # Fluxos de extração e carga (Airbyte)
- ├── Parte5-dbt/ # Transformações, modelos e testes (dbt)
- │ ├── arquivos/ # Arquivos com linhagem de dados do DW
- │ ├── dsa/
- │ │ ├── logs/
- │ │ ├── projetodsa/
- │ │ │ ├── analyses/
- │ │ │ ├── macros/
- │ │ │ ├── models/
- │ │ │ ├── seeds/
- │ │ │ ├── sanpshots/
- │ │ │ ├── tests/
- │ │ └── dbt_project.yml
- │ ├── Dockerfile # Configuração Docker
- │ └── LEIAME.txt
- └── Arquitetura-Solucao.png # Arquitetura do projeto


---

## 🚀 Tecnologias Utilizadas
- **PostgreSQL** – Banco de dados transacional (Docker)
- **Airbyte** – Extração e carga de dados (EL)
- **Snowflake** – Área de Staging e Data Warehouse
- **dbt** – Transformação de dados (T) e governança
- **Docker** – Contêineres para execução local

---

## 📌 Objetivo
Demonstrar como construir um pipeline de dados moderno, aplicando **boas práticas de DataOps**, desde a ingestão de dados transacionais até a disponibilização em um Data Warehouse para análise.

---
# Projeto RASI — Docker e Docker Compose

## Introdução

Este projeto foi desenvolvido como atividade da disciplina de **Redes e Administração de Sistemas (RASI)**, do curso Técnico em Informática Integrado ao Ensino Médio do Instituto Federal de São Paulo — Campus Campos do Jordão.

O objetivo é demonstrar a utilização de containers com Docker e Docker Compose, por meio de uma aplicação web desenvolvida em Python com Flask, integrada a um banco de dados MySQL e a um servidor Apache.

**Repositório de referência:**  
https://github.com/CesarAugusto88/RAS-Docker

## Integrantes

- Arthur Campos
- [Nome completo da integrante, se houver]

**Instituição:** IFSP — Campus Campos do Jordão  
**Curso/Turma:** 2º Informática  
**Disciplina:** Redes e Administração de Sistemas (RASI)  
**Professor:** Cesar Augusto de Moraes Costa  
**Ano:** 2026

## Tecnologias utilizadas

- Ubuntu/Lubuntu
- Oracle VirtualBox
- SSH
- Docker
- Docker Compose
- Python 3.14
- Flask
- MySQL 8.0
- Apache HTTP Server 2.4
- HTML
- Git e GitHub

## Arquitetura do projeto

O projeto utiliza três serviços principais:

| Serviço | Função |
|---|---|
| db | Armazena os dados utilizando MySQL 8.0 |
| flask | Executa a aplicação desenvolvida em Python |
| server | Utiliza Apache como servidor web e proxy reverso |

O Apache recebe as requisições pela porta 80 e as encaminha para a aplicação Flask, que funciona internamente na porta 5000.

O Flask se comunica com o MySQL utilizando o nome do serviço `db` como endereço do banco de dados.

## Estrutura dos arquivos

```text
projeto-flask/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── compose.yaml
├── httpd.conf
├── .env
└── .gitignore
```

O arquivo `.env` contém as credenciais utilizadas pelos serviços. Ele não deve ser enviado ao GitHub.

## Funcionalidades

A aplicação possui quatro rotas:

- `/` — Página inicial do projeto.
- `/sobre` — Apresentação das tecnologias utilizadas.
- `/contato` — Informações sobre o projeto.
- `/alunos` — Consulta dinâmica dos alunos cadastrados no MySQL.

Na primeira consulta à rota `/alunos`, a aplicação cria a tabela caso ela ainda não exista e insere os registros iniciais se a tabela estiver vazia.

## Como executar o projeto

### 1. Instalar os requisitos

É necessário ter Docker e Docker Compose instalados na máquina.

### 2. Acessar o diretório

```bash
cd ~/projeto-flask
```

### 3. Configurar as variáveis de ambiente

Crie o arquivo `.env`:

```env
MYSQL_ROOT_PASSWORD=sua_senha_root
MYSQL_PASSWORD=sua_senha_flask
```

Utilize senhas próprias e mantenha esse arquivo fora do GitHub.

### 4. Construir e iniciar os serviços

```bash
sudo docker compose up -d --build
```

### 5. Verificar os containers

```bash
sudo docker compose ps
```

### 6. Acessar a aplicação

No navegador, acesse:

```text
http://IP_DA_MAQUINA_VIRTUAL
```

As páginas podem ser acessadas acrescentando `/sobre`, `/contato` ou `/alunos` ao endereço.

## Persistência dos dados

O projeto utiliza um volume Docker chamado `mysql_data`, responsável por armazenar os dados do MySQL.

Para encerrar os containers:

```bash
sudo docker compose down
```

Para iniciar novamente:

```bash
sudo docker compose up -d
```

Os dados permanecem armazenados porque o volume não é removido pelo comando `docker compose down`.

**Atenção:** não utilize `docker compose down -v` caso queira preservar os dados.

## Segurança

As credenciais do banco são armazenadas em variáveis de ambiente no arquivo `.env`.

O arquivo está incluído no `.gitignore`, evitando que as senhas sejam publicadas no repositório.

A porta 5000 da aplicação Flask não é publicada diretamente no host. O acesso externo ocorre pelo Apache na porta 80.

## Objetivo educacional

O projeto demonstra conceitos de virtualização, acesso remoto por SSH, criação de imagens Docker, execução de containers, integração entre serviços, comunicação entre containers, proxy reverso e persistência de dados.

## Referências

- Docker: https://docs.docker.com/
- Docker Compose: https://docs.docker.com/compose/
- Flask: https://flask.palletsprojects.com/
- MySQL: https://dev.mysql.com/doc/
- Apache HTTP Server: https://httpd.apache.org/docs/

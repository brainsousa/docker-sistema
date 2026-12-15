
# Meu sistema com Docker

## Sobre o projeto

Este projeto consiste em um sistema composto por três serviços:
banco de dados, API e frontend.

O sistema registra a quantidade de visitas realizadas pelos
usuários através de um botão na página inicial.

## Serviços

- Banco de dados: PostgreSQL 16.
- API: Python com Flask.
- Frontend: HTML e Nginx.

## Como executar

Execute:

    docker compose up -d --build

Acesse:

http://localhost:8080

## Como desligar

Execute:

    docker compose down

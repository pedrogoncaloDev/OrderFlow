# ADR 0001: Monorepo

**Status:** Aceita. A divisão em projetos foi substituída pelo [ADR 0006](0006-backend-em-projeto-unico.md): o Worker e os contratos compartilhados foram removidos até a mensageria ser implementada. A decisão de manter um único repositório continua valendo. Hoje o `docker compose up` local sobe só o PostgreSQL e o RabbitMQ.

## Contexto
API, Worker e Web fazem parte do mesmo sistema e compartilham contratos (eventos e DTOs).

## Decisão
Manter tudo em um único repositório.

## Consequências
- Um único `docker compose up` sobe o sistema inteiro.
- Contratos compartilhados sem necessidade de pacotes NuGet privados.
- Um só pipeline de CI e um só histórico.

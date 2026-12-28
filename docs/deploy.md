# Deploy na AWS

A API e o front-end Blazor rodam em containers numa **EC2**; o banco é um PostgreSQL no **RDS**.
A decisão está no [ADR 0007](adr/0007-deploy-na-aws.md).

```
Navegador ──HTTPS──▶ Caddy ──▶ Web ──▶ API ──▶ RDS PostgreSQL
                     └──────── EC2 (Docker Compose) ───────┘
```

Só o Caddy publica portas (80 e 443). A API é alcançada apenas pela rede interna do Compose.

## Arquivos
| Arquivo | Função |
|---|---|
| `src/*/Dockerfile` | Imagens da API e do Web (contexto de build = raiz do repositório) |
| `docker-compose.prod.yml` | Serviços `api`, `web` e `caddy` |
| `Caddyfile` | Domínio e proxy para o Web; o certificado HTTPS é emitido e renovado pelo Caddy |
| `.github/workflows/deploy.yml` | Pipeline de publicação |

## Publicação
A cada push na `main`, o `deploy.yml`:
1. roda o build e os testes (reaproveita o `ci.yml`);
2. entra na AWS por OIDC, sem chave guardada no GitHub;
3. monta as imagens e as envia ao ECR, com as tags do commit e `latest`;
4. pelo SSM, manda a EC2 atualizar o repositório, baixar as imagens e recriar os containers.

O repositório no GitHub precisa da variável (aba *Variables*) `EC2_INSTANCE_ID`.

## Variáveis de ambiente
Ficam no `.env` da pasta do projeto na EC2 (`chmod 600`), nunca no git.

| Variável | Valor |
|---|---|
| `ConnectionStrings__Default` | `Host=<endpoint-do-rds>;Database=<banco>;Username=<usuario>;Password=<senha>;SSL Mode=Require` |
| `Jwt__Key` | Chave com no mínimo 32 caracteres (`openssl rand -base64 48`) |

A API aplica as migrations ao iniciar (`Database:AutoMigrate`).

## Operação
O acesso à máquina é pelo **Session Manager** (não há SSH). Na pasta do projeto:

```bash
sudo docker compose -f docker-compose.prod.yml ps
```

```bash
sudo docker compose -f docker-compose.prod.yml logs --tail 50
```

`GET /health` na API e no Web só confirma que o processo está de pé; não consulta o banco.

Para economizar, pare a instância EC2 e interrompa o RDS (que religa sozinho depois de 7 dias).
Com eles parados, o deploy falha. O Elastic IP e os discos continuam sendo cobrados.

## Limitações conhecidas
- A sessão do Web cai a cada deploy: as chaves de criptografia ficam no container, que é recriado.
- Há um único servidor, e o site fica fora do ar por alguns instantes a cada deploy.
- Os testes ainda são placeholders: o pipeline só garante que o código compila.
- RabbitMQ e Worker ficam fora do deploy por enquanto (ainda não há publicação/consumo de eventos).

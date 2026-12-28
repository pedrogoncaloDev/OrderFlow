# ADR 0007: Deploy na AWS

**Status:** Aceita

## Contexto
O objetivo é conhecer melhor a AWS e colocar o OrderFlow em produção. O `OrderFlow.Web` é Blazor Server, então precisa de um processo sempre ligado, com conexão WebSocket por usuário. O orçamento é de <valor e tipo de crédito disponível>.

## Decisão
- **Região:** <região>.
- **Aplicação:** uma EC2 <tipo de instância>, <sistema operacional>, rodando API, Web e Caddy com Docker Compose.
- **Banco:** RDS PostgreSQL <versão>, instância <classe>, <armazenamento>, sem acesso público, backup de <retenção>.
- **Rede:** VPC <qual>. A EC2 aceita <portas e origens>; o RDS aceita <porta> apenas de <security group>.
- **Endereço e HTTPS:** Elastic IP, domínio <domínio> e certificado emitido pelo Caddy.
- **Imagens:** repositórios <nomes> no ECR.
- **Deploy:** GitHub Actions, com login por OIDC na role <nome da role> e comando na EC2 via SSM.
- **Acesso administrativo:** Session Manager, sem porta SSH, pela role <nome da role da EC2>.
- **Criação dos recursos:** <como foram criados>.

Alternativa não escolhida: ECS Fargate com load balancer, por <motivo>.

## Consequências
- Custo aproximado de <valor por mês>.
- Há um único servidor: se ele parar, o sistema para, e cada deploy causa uma queda curta.
- A máquina e o Docker são mantidos por nós (atualizações, disco); o RDS cuida do banco.
- Todo push na `main` publica em produção, e os testes ainda são placeholders.
- As sessões do Web caem a cada deploy.
- A infraestrutura foi criada à mão: recriá-la depende deste registro.

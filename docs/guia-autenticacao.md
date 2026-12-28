# Autenticação no OrderFlow

Este documento descreve como funcionam o cadastro, o login, a sessão e a troca de senha. A lógica fica no `AuthController`, sem camada de serviço ([ADR 0003](adr/0003-simplificar-autenticacao.md)); a escolha do JWT está no [ADR 0002](adr/0002-autenticacao-jwt.md).

## 1. Fluxo do login

```
Navegador ──▶ Login.razor ──▶ AuthApiClient ──HTTP──▶ AuthController ──▶ AppDbContext (Postgres)
                                                          │  ├─ IdentityPasswordHasher (PBKDF2)
                                                          │  └─ JwtTokenGenerator (JWT)
   localStorage (token criptografado) ◀── JwtAuthenticationStateProvider ◀── devolve { accessToken, expiresAtUtc, user }
```

1. O usuário preenche o formulário (`Login.razor`). O Blazor valida com DataAnnotations antes de enviar.
2. `AuthApiClient` faz `POST /api/auth/login` na API.
3. `AuthController` recebe o JSON em um `LoginRequest`; o `[ApiController]` devolve 400 se os dados forem inválidos.
4. A action `Login` busca o usuário pelo e-mail normalizado, confere a senha com o hash e gera um token.
5. `JwtAuthenticationStateProvider.SignInAsync` guarda o token criptografado no navegador e avisa o Blazor que o usuário mudou.
6. Em `/perfil`, o token vai em `Authorization: Bearer ...` para `GET /api/auth/me`. A API valida assinatura, emissor, audiência e validade antes de responder.

## 2. Endpoints

| Endpoint | Acesso | Sucesso | Erros |
|---|---|---|---|
| `POST /api/auth/register` | Público | 201 com token e usuário | 400 dados inválidos, 409 e-mail já cadastrado |
| `POST /api/auth/login` | Público | 200 com token e usuário | 400 dados inválidos, 401 credenciais inválidas |
| `GET /api/auth/me` | Autenticado | 200 com os dados do usuário | 401 |
| `POST /api/auth/change_password` | Autenticado | 204 | 400 dados inválidos, senha atual incorreta ou nova senha igual à atual, 401 |

A troca de senha existe só na API; o front-end ainda não tem tela para ela. Os tokens emitidos antes da troca continuam válidos até expirar.

## 3. Mapa dos arquivos

| Projeto | Arquivo | Papel |
|---|---|---|
| Api | `Features/Auth/AuthController.cs` | Endpoints `/api/auth/*` e a lógica de cada um |
| Api | `Features/Auth/RegisterRequest.cs`, `LoginRequest.cs`, `ChangePasswordRequest.cs`, `AuthResponse.cs`, `UserResponse.cs` | Corpos de entrada e de resposta dos endpoints |
| Api | `Features/Auth/AuthExtensions.cs` | Injeção de dependência e configuração do JwtBearer |
| Api | `Features/Auth/PasswordPolicy.cs` | Regras de senha: 8 a 100 caracteres, com letras e números |
| Api | `Features/Auth/EmailNormalizer.cs` | Normalização do e-mail antes de gravar ou buscar |
| Api | `Features/Auth/AuthClaimTypes.cs` | Nomes das claims do JWT (`sub`, `email`, `role`) |
| Api | `Features/Auth/IdentityPasswordHasher.cs` | Hash e verificação de senha |
| Api | `Features/Auth/JwtTokenGenerator.cs`, `JwtOptions.cs` | Criação do token e suas configurações |
| Api | `Infrastructure/Persistence/AppDbContext.cs` | Acesso ao banco (tabela `users`) |
| Web | `Features/Auth/JwtAuthenticationStateProvider.cs` | Guarda o token e informa ao Blazor quem está logado |
| Web | `Features/Auth/JwtClaimsParser.cs` | Lê as claims do token para exibição |
| Web | `Features/Auth/AuthApiClient.cs` | Chamadas à API de autenticação |
| Web | `Features/Auth/AuthorizedApiClient.cs` | Base dos clientes HTTP que enviam o token (produtos e clientes) |
| Web | `Features/Auth/Login.razor`, `Register.razor`, `Profile.razor` | Telas |
| Web | `Features/Auth/RequireAuth.razor` | Protege conteúdo: quem não está logado vai para o login |

## 4. Conceitos

- **Hash de senha**: o banco guarda só um hash com *salt* aleatório, nunca a senha. O PBKDF2 é lento de propósito, o que dificulta ataques de força bruta. Hash não é criptografia: não há como revertê-lo.
- **JWT**: três partes (cabeçalho, payload, assinatura) em Base64Url. O payload é **legível por qualquer um**, por isso não leva segredos; a assinatura garante que ninguém o alterou.
- **Claims**: afirmações sobre o usuário dentro do token (`sub` = id, `email`, `role`).
- **Autenticação e autorização**: autenticar é comprovar a identidade (login); autorizar é decidir o que essa identidade pode fazer (`[Authorize]`, papéis).
- **Tempo de vida (lifetime)**: o `AppDbContext` é `Scoped` (um por requisição); o hasher e o gerador de token são `Singleton`, porque não guardam estado.
- **ProblemDetails**: formato padrão (RFC 9457) das respostas de erro da API.

## 5. Comportamento e decisões

**Token sem estado no servidor.** O JWT carrega a identidade, então a API não guarda sessão e pode atender vários clientes. Em troca, um token não pode ser revogado antes de expirar (60 minutos por padrão). O logout apenas o apaga do navegador.

**Armazenamento no navegador.** O token fica no `localStorage`, criptografado pelo servidor com `ProtectedLocalStorage`: um script na página não consegue ler o JWT. Quem tiver acesso ao navegador do usuário ainda pode usar a sessão.

**Mesma resposta para e-mail inexistente e senha errada.** Isso evita revelar pela mensagem quais e-mails têm conta. O tempo de resposta não é igualado.

**E-mail único garantido pelo banco.** Se dois cadastros com o mesmo e-mail chegam juntos, o índice único recusa o segundo e o controller devolve 409.

**Papel definido no servidor.** O cadastro sempre cria um usuário `Customer`. O `RegisterRequest` não tem o campo `role`, então um valor enviado pelo cliente é ignorado.

**Validação só na API.** O front-end lê as claims para exibir o e-mail e o papel, mas não verifica a assinatura, pois não tem a chave. Quem protege os dados é a API.

**Chave de assinatura.** Vem de `Jwt__Key` e precisa de pelo menos 32 caracteres. Em Development, se estiver vazia, a API gera uma chave temporária e as sessões caem ao reiniciar. Fora dele, a API não sobe sem a chave.

## 6. Limitações

- Não há refresh token, limite de tentativas de login nem confirmação de e-mail.
- Não há testes automatizados da autenticação; o caminho previsto são testes de integração com Postgres.
- Em produção, as chaves do Data Protection do Web ficam no container, então as sessões caem a cada deploy.

## 7. Como testar localmente

Com a API e o Web rodando (veja [Como rodar](../README.md#como-rodar)), crie uma conta em http://localhost:5021/register. O cadastro já inicia a sessão, e os dados aparecem em `/perfil`.

Para testar só a API, use `src/OrderFlow.Api/OrderFlow.Api.http`.

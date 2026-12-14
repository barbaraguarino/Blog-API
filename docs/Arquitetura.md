# Documento de Arquitetura de Software

**Versão:** 18.0 · **Última modificação:** 14/12/2026

## 1. Introdução

### 1.1 Propósito
Este documento descreve a arquitetura do Blog-API: como o sistema é dividido, com quais tecnologias é construído, como as partes se comunicam, como os dados são organizados, como a segurança e os erros são tratados e quais princípios guiam a evolução do código. Ele serve para quem precisa entender, manter ou estender o sistema.

### 1.2 Escopo
Cobre a API REST como um todo: a estrutura do código, as tecnologias, os componentes transversais (segurança, exceções e internacionalização), os fluxos de execução, o modelo de dados, as integrações externas, as soluções técnicas das funcionalidades planejadas, o ambiente de execução e a integração contínua. É aqui que fica o como fazer, ou seja, os detalhes de implementação que os [Requisitos](Requisitos.md) e as [Regras de Negócio](Regras_de_Negócio.md) deixam de fora, porque dizem só o que o sistema deve fazer e quais regras obedece. A versão em que cada parte planejada é entregue segue o [Roadmap](Roadmap.md), e o motivo de cada escolha está em [Decisões.md](Decisões.md).

### 1.3 Convenções
Os diagramas usam **Mermaid**, que o GitHub desenha automaticamente. O que ainda não existe no código é marcado como *(planejado)*, com a versão do Roadmap em que entra, como em *(planejado, v0.1)*. Quando uma parte planejada é implementada, a marca sai no mesmo PR. Uma tecnologia planejada só entra no projeto depois de aprovada pela autora, como pede a regra 4 do `CLAUDE.md`.

---

## 2. Objetivos e restrições arquiteturais

### 2.1 Objetivos (atributos de qualidade)

| Atributo | O que significa aqui | Como a arquitetura atende |
|---|---|---|
| **Segurança** | Proteger contas, sessões e dados. | Spring Security stateless, JWT em cookie `HttpOnly`, BCrypt, rotas protegidas por padrão, limites de requisições e segredos fora do código. |
| **Privacidade** | Coletar e mostrar só o necessário, como pede a LGPD. | Estatísticas sempre agregadas, contagem de leituras sem guardar a identidade de quem leu, região estimada sem enviar o IP a terceiros e dados pessoais mascarados nos logs. |
| **Custo** | Ficar dentro do teto de US$ 15 por mês (D-022). | Serviços pagos atrás de gateways e com limites de uso, traduções e resumos gerados uma vez e reaproveitados, e recomendação calculada pela própria API (D-035). |
| **Manutenibilidade** | Mudar uma parte sem quebrar outras. | Código por funcionalidade, camadas com dependências em um único sentido, casos de uso pequenos. |
| **Testabilidade** | Testar cada parte isoladamente. | Injeção de dependências por construtor, gateways para serviços externos, simulados nos testes, DTOs simples e um teste por classe. |
| **Evolução** | Adicionar módulos sem reescrever a base. | Monólito modular: cada módulo novo replica a mesma estrutura de camadas. |
| **Padronização** | Respostas previsíveis para os clientes. | DTOs obrigatórios, formato único de erro e mensagens traduzidas. |

### 2.2 Restrições
- Java 25, Spring Boot 4, Maven, PostgreSQL e Flyway (RNF-037 e RNF-039).
- Sem contêineres até a v1.0: a aplicação e o banco rodam diretamente na máquina, e o Docker é a última tarefa do projeto (D-016, RNF-039 e RNF-044).
- Só API REST: o front-end, inclusive o editor de texto e as telas dos painéis, fica fora do escopo.
- Um único blog por instalação, com um banco próprio (D-017).
- Repositório público: nenhum segredo no código, e senhas, chaves e credenciais vêm só do `.env` (RNF-005).
- Teto de US$ 15 por mês somando todos os serviços pagos (D-022 e RNF-022).
- Testes que não chamam serviços externos de verdade nem dependem de segredos do repositório, para rodarem também na integração contínua (RNF-035 e D-038).
- Nenhuma dependência nova sem a aprovação da autora (regra 4 do `CLAUDE.md`).

---

## 3. Visão de contexto

```mermaid
flowchart LR
    C["Cliente<br/>(front-end web ou mobile, Cliente HTTP do IntelliJ)"]
    API["Blog-API<br/>Spring Boot"]
    DB[("PostgreSQL")]
    G["Google<br/>(validação do ID Token)"]
    SOC["GitHub e Apple<br/>(planejado, v0.2)"]
    SES["AWS SES<br/>(planejado, v0.1)"]
    S3["AWS S3<br/>(planejado, v0.5)"]
    AI["Anthropic<br/>Claude Haiku 5.5<br/>(planejado, v0.10)"]

    C -- "HTTPS / JSON<br/>cookie JWT" --> API
    API -. "avisos em tempo real (SSE, v0.8)" .-> C
    API -- "JDBC / JPA" --> DB
    API -- "chaves públicas do Google" --> G
    API -.-> SOC
    API -.-> SES
    API -.-> S3
    API -.-> AI
```

| Elemento | Papel |
|---|---|
| **Cliente** | Qualquer aplicação que consome a API. Envia JSON, guarda o cookie de autenticação e, a partir da v0.8, recebe os avisos em tempo real. |
| **Blog-API** | Recebe as requisições, aplica as regras de negócio e guarda os dados. |
| **PostgreSQL** | Guarda todos os dados da plataforma: hoje, os usuários; depois, sessões, artigos, comentários, avisos, denúncias e configurações. |
| **Google** | Fornece as chaves públicas usadas para validar a assinatura dos ID Tokens. |
| **GitHub e Apple** *(planejado, v0.2)* | Outros provedores de login social, ativados pelo dono. |
| **AWS SES** *(planejado, v0.1)* | Envia os e-mails: códigos, avisos, alertas de segurança e convites. |
| **AWS S3** *(planejado, v0.5)* | Guarda as imagens: fotos de perfil, capas e imagens do corpo dos artigos. |
| **Anthropic** *(planejado, v0.10)* | Executa as funcionalidades de IA com o Claude Haiku 5.5 (D-021): tradução, correção, sugestões, resumo, descrições e triagem. A recomendação não usa o modelo (D-035). |

A região aproximada de quem acessa vem de uma base de geolocalização instalada junto com a API, por isso não aparece como serviço externo. O IP nunca é enviado a terceiros (seção 12.3).

---

## 4. Estilo arquitetural

### 4.1 Monólito modular
O sistema é uma **única aplicação** (um único processo e um único banco), dividida internamente em **módulos de negócio** independentes. Essa abordagem tem a simplicidade de um monólito (um deploy, transações locais e nenhuma chamada de rede entre módulos) e organiza o código como se fossem serviços separados, o que facilitaria uma eventual divisão no futuro (RNF-031). Os módulos acompanham os temas do [Roadmap](Roadmap.md):

| Módulo | Assunto | Versões |
|---|---|---|
| `user` | Contas, login, sessões, verificação em duas etapas, provedores sociais, perfil, papéis e autoria. | v0.0 a v0.3 |
| `privacy` *(planejado)* | Termos e aceite, consulta, exportação, desativação e exclusão dos dados. | v0.4 |
| `article` *(planejado)* | Artigos, revisões, versões de idioma, coautoria, séries, tags, categorias, imagens, busca e listas de leitura. | v0.5 e v0.6 |
| `social` *(planejado)* | Comentários, reações, seguidores, feed e bloqueio. | v0.7 |
| `notification` *(planejado)* | Avisos, canais, resumo diário e anúncios. | v0.8 |
| `moderation` *(planejado)* | Denúncias, ações de moderação, suspensão, recursos e palavras bloqueadas. | v0.9 |
| `ai` *(planejado)* | Funcionalidades de IA, limites de uso, tags e histórico de interesses e recomendação. | v0.10 |
| `platform` *(planejado)* | Regras ajustáveis, registro das ações administrativas, identidade, páginas, convites, backup, manutenção, estatísticas, métricas e logs. | v0.3 e v0.11 |
| `dashboard` *(planejado)* | Painéis de cada perfil, montados a partir dos casos de uso dos outros módulos. | v0.12 |

### 4.2 Pragmatic Clean Architecture
Dentro de cada módulo, o código segue a **Clean Architecture**: as regras de negócio ficam no centro e não dependem de detalhes técnicos. Ela é aplicada de forma **pragmática**, ou seja, com concessões conscientes para evitar código cerimonial:

| Clean Architecture "pura" | Versão pragmática adotada | Motivo |
|---|---|---|
| Entidades de domínio sem anotações de framework. | As entidades de domínio **são** entidades JPA (`@Entity`). | Evita duplicar cada entidade (domínio + persistência) e os mapeamentos entre elas. |
| Interfaces (portas) para todo repositório. | Os repositórios Spring Data são usados diretamente pelos casos de uso. | O Spring Data já é uma interface; uma camada extra não traria ganho real. |
| Casos de uso sem framework. | Os casos de uso são `@Service`, com `@Transactional`. | Aproveita a injeção de dependências e o controle de transações do Spring. |
| Gateways para tudo que é externo. | **Mantido:** os serviços externos (Google, GitHub, Apple, e-mail, armazenamento de imagens e IA) ficam sempre atrás de um gateway (RNF-036). | São a parte mais instável e mais difícil de testar, e o gateway permite trocar de provedor. |

### 4.3 Camadas de um módulo

```mermaid
flowchart TB
    P["presentation<br/>Controllers REST"] --> A["application<br/>Casos de uso · DTOs · Mappers"]
    A --> D["domain<br/>Entidades · Enums"]
    A --> I["infrastructure<br/>Repositórios"]
    I --> D
    A --> GW["infrastructure/providers (global)<br/>Gateways externos"]
    P -. "usa" .-> CORE["core<br/>Exceções · Segurança · i18n"]
    A -. "lança" .-> CORE
```

| Camada | Responsabilidade | Pode depender de | Não pode |
|---|---|---|---|
| **presentation** | Receber a requisição HTTP, validar o DTO (`@Valid`), chamar **um** caso de uso e devolver a resposta (status, cabeçalhos, corpo). | application, core | Conter regra de negócio, acessar repositórios, montar respostas de erro. |
| **application** | Orquestrar a ação de negócio: buscar dados, aplicar regras, salvar e converter para DTO. | domain, infrastructure, gateways, core | Conhecer HTTP (status, cookies, cabeçalhos). |
| **domain** | Representar o negócio: entidades, estados válidos, fábricas e regras internas da entidade. | — (só JPA e Lombok, pela abordagem pragmática) | Depender de outras camadas. |
| **infrastructure** | Persistência (Spring Data) do módulo. | domain | Conter regra de negócio. |

**Regra entre módulos:** um módulo não acessa o repositório de outro. Se `article` precisar de um dado de `user`, ele chama um caso de uso de `user`. Quando um módulo só precisa avisar que algo aconteceu, como um novo comentário que gera um aviso, ele publica um evento do Spring (`ApplicationEventPublisher`), e o módulo interessado o trata com `@TransactionalEventListener`, depois de a transação ser confirmada. Assim, `social` não depende de `notification`, e um aviso nunca é enviado por uma ação que falhou (D-041).

---

## 5. Tecnologias

As versões exatas das bibliotecas ficam no `pom.xml`. As dependências de cada versão do Roadmap são aprovadas pela autora antes de a versão começar (regra 4 do `CLAUDE.md`), e a escolha de uma biblioteca marcada "a escolher" é registrada em [Decisões.md](Decisões.md).

### 5.1 Em uso

| Tecnologia | Para quê |
|---|---|
| Java 25 e Maven (com o Maven Wrapper) | Linguagem e build. |
| Spring Boot 4 (Web MVC, Data JPA com Hibernate, Validation e Security) | Base da API: controllers REST, persistência, Bean Validation nos DTOs e a cadeia de segurança. |
| PostgreSQL e Flyway | Banco de dados e versionamento do esquema por migrations (RNF-037). |
| Lombok | Reduz código repetitivo nas entidades e nos casos de uso (`@Getter`, `@RequiredArgsConstructor`). Só existe na compilação e não vai para o pacote final. |
| java-jwt (Auth0) | Gera e valida o JWT da API. |
| google-api-client | Valida o ID Token do Google (`GoogleIdTokenVerifier`). |
| JUnit 5, Mockito, AssertJ e spring-security-test | Testes unitários, de controllers e de segurança. |

### 5.2 Planejadas

| Tecnologia | Para quê | Versão |
|---|---|---|
| springdoc-openapi | Documentação interativa da API com Swagger (RNF-027). | v0.1 |
| AWS SDK for Java 2 | Envio de e-mails pelo SES (v0.1) e armazenamento de imagens no S3 (v0.5). | v0.1 |
| Bucket4j | Limites de tentativas e de requisições em toda a API (RNF-007 e RNF-015), guardados em memória, porque há um único processo. | v0.1 |
| GitHub Actions (`actions/checkout` e `actions/setup-java`) | Integração contínua com os testes em cada PR (D-038). | v0.1 |
| Biblioteca TOTP, a escolher | Códigos da verificação em duas etapas e QR Code para o aplicativo autenticador. | v0.2 |
| Suporte a passkeys, a escolher | Cadastro e uso de passkeys (WebAuthn). O Spring Security tem suporte próprio, que depende da biblioteca `webauthn4j`. | v0.2 |
| Validação do login da Apple, a escolher | Conferir o ID Token da Apple com as chaves públicas dela. O GitHub não precisa de biblioteca: a troca do código pelo token é uma chamada HTTP comum. | v0.2 |
| Leitor de User-Agent, a escolher | Navegador e sistema do dispositivo, no histórico de acessos e no alerta de dispositivo novo. | v0.2 |
| Base de geolocalização local, a escolher | Região aproximada a partir do IP, sem enviá-lo a terceiros. | v0.2 |
| OWASP Java HTML Sanitizer | Limpeza do HTML e do CSS dos artigos (RNF-009). | v0.5 |
| SDK Java da Anthropic | Chamadas ao Claude Haiku 5.5 (D-021). | v0.10 |
| Spring Boot Actuator e Micrometer | Saúde do sistema e métricas técnicas (RF-120, RF-125 e RNF-041). | v0.11 |
| Docker e Docker Compose | Execução da API e do banco em contêineres (D-016 e RNF-044). | v1.0 |

Algumas soluções usam só o que o Java e o Spring já trazem, sem dependência nova: os avisos em tempo real com Server-Sent Events (`SseEmitter`, do Spring MVC), os eventos entre módulos (D-041), a remoção dos metadados das imagens, feita ao regravá-las com o `ImageIO`, a criptografia dos backups com `javax.crypto` (AES-GCM) e as chamadas HTTP aos provedores com o `RestClient`.

---

## 6. Estrutura de pacotes

```text
br.com.blog
├── BlogApiApplication.java              # Ponto de entrada do Spring Boot
│
├── core/                                # Transversal a todos os módulos
│   ├── config/
│   │   └── I18nConfiguration            # Idioma pelo Accept-Language (padrão pt-BR)
│   ├── exceptions/
│   │   ├── GlobalExceptionHandler       # Converte exceções em respostas HTTP
│   │   ├── ErrorResponseDTO             # Formato único de erro
│   │   ├── domain/                      # Erros de regra de negócio
│   │   │   ├── DomainException          #   base abstrata (chave i18n + argumentos)
│   │   │   ├── BusinessRuleException    #   → 422
│   │   │   ├── ResourceNotFoundException      → 404
│   │   │   └── ResourceAlreadyExistsException → 409
│   │   └── infrastructure/              # Erros técnicos ou de terceiros
│   │       ├── InfrastructureException  #   base abstrata (chave i18n + causa)
│   │       ├── ExternalProviderAuthException  → 401
│   │       └── SecurityInfrastructureException → 500
│   └── security/
│       ├── config/SecurityConfig        # Cadeia de filtros, rotas públicas, BCrypt
│       ├── jwt/TokenService             # Gera e valida o JWT
│       ├── jwt/SecurityFilter           # Lê o cookie e autentica cada requisição
│       └── userdetails/                 # Ponte entre User e o Spring Security
│           ├── CustomUserDetails
│           └── CustomUserDetailsService # Busca por e-mail ou nickname
│
├── infrastructure/providers/            # Serviços externos (gateways)
│   └── google/
│       ├── GoogleAuthConfig             # Verificador de ID Token com o client-id
│       └── GoogleAuthGateway            # Valida o token e extrai id, e-mail e nome
│
└── modules/
    └── user/
        ├── domain/
        │   ├── models/User              # Entidade; createLocalUser e createGoogleUser são o único caminho para criar usuários
        │   └── enums/UserRole           # READER, AUTHOR, MODERATOR, ADMIN
        ├── application/
        │   ├── usecases/auth/           # AuthenticateLocalUserService, AuthenticateGoogleUserService
        │   ├── usecases/registration/   # RegisterLocalUserService, RegisterGoogleUserService
        │   ├── dtos/auth/               # LoginRequestDTO, GoogleAuthRequestDTO
        │   ├── dtos/auth/internal/      # AuthResultDTO, GoogleUserInfoDTO (nunca saem na resposta)
        │   ├── dtos/registration/       # RegisterUserRequestDTO
        │   ├── dtos/shared/             # UserProfileResponseDTO
        │   └── mappers/UserMapper       # User → UserProfileResponseDTO
        ├── infrastructure/persistence/
        │   └── UserRepository           # Spring Data JPA
        └── presentation/controllers/
            ├── auth/AuthController                      # /api/v1/auth
            └── registration/UserRegistrationController  # /api/v1/register
```

Os módulos planejados (seção 4.1) seguem exatamente a mesma estrutura. Os gateways novos ficam em `infrastructure/providers/<provedor>/`, como `email/`, `storage/`, `ai/`, `github/` e `apple/`, e o `core` recebe as partes transversais planejadas, como a documentação OpenAPI e o limite de requisições (v0.1) e o modo de manutenção (v0.11).

As entidades não têm construtor público. O `User`, por exemplo, só é criado pelas fábricas `createLocalUser` e `createGoogleUser`, o que impede que um caso de uso monte um usuário pela metade e mantém as regras de criação na própria entidade.

### 6.1 Recursos (`src/main/resources`)

| Caminho | Conteúdo |
|---|---|
| `application.properties` | Configuração comum a todos os ambientes. Valores sensíveis vêm do `.env`. |
| `application-<perfil>.properties` *(planejado, v0.1)* | Configuração de cada ambiente: `dev`, `test` e `prod` (seção 13.2). |
| `db/migration/` | Migrations do Flyway (`V1__create_table_users.sql`, …). |
| `i18n/messages*.properties` | Mensagens: padrão, `pt_BR` e `en`. |
| `templates/email/` *(planejado, v0.1)* | Modelos dos e-mails, com o texto vindo das mensagens traduzidas. |

---

## 7. Componentes transversais (`core`)

### 7.1 Segurança

```mermaid
flowchart LR
    R[Requisição] --> SF["SecurityFilter<br/>(OncePerRequestFilter)"]
    SF -->|"cookie com JWT?"| TS[TokenService.validateToken]
    TS -->|"e-mail (assunto)"| UDS[CustomUserDetailsService]
    UDS --> SC[SecurityContext<br/>usuário autenticado]
    SF -->|sem cookie| AUTHZ
    SC --> AUTHZ{"Rota pública?"}
    AUTHZ -->|sim| CT[Controller]
    AUTHZ -->|"não e autenticado"| CT
    AUTHZ -->|"não e anônimo"| X["403 hoje · 401 na v0.1"]
```

- **`SecurityConfig`:**
  - CSRF desativado (API stateless com cookie `SameSite=Strict`);
  - sessão `STATELESS`;
  - rotas públicas declaradas em `PUBLIC_ROUTES` (`/api/v1/register` e `/api/v1/auth/login`, com as sub-rotas de cada uma), todo o resto exige autenticação;
  - o `SecurityFilter` é registrado antes do filtro padrão de usuário e senha;
  - expõe o `AuthenticationManager` e o `PasswordEncoder` com BCrypt (RNF-001). O BCrypt é lento de propósito e mistura um *salt* aleatório a cada senha, o que encarece ataques de força bruta e faz duas senhas iguais terem hashes diferentes.
- **`TokenService`:**
  - gera o JWT com HMAC256, segredo de `api.security.token.secret`, emissor = `spring.application.name`, assunto = e-mail e validade = `api.security.token.expiration` (`JWT_EXPIRATION`), que passa a 15 minutos na v0.1 (RN-018);
  - na validação, devolve o assunto, ou uma string vazia se o token for inválido. Assim a requisição segue anônima e é barrada pela autorização, se a rota for protegida.
- **Cookie de autenticação:** o login envia o token no cabeçalho `Set-Cookie`, com `HttpOnly`, para o JavaScript do cliente não conseguir lê-lo, `SameSite=Strict`, para o navegador não enviá-lo em requisições vindas de outros sites, e `path=/`. Hoje o cookie tem validade fixa de 24 horas e `Secure=false` no código (D4). Na v0.1, a validade passa a ser a do token, e o `Secure` passa a depender do perfil (RNF-004).
- **`SecurityFilter`:** procura o cookie de nome `api.security.token.name`, valida o token, carrega o usuário e preenche o `SecurityContext`.
- **`CustomUserDetailsService`:** se o login contém `@`, busca por e-mail; senão, por nickname.
- **`CustomUserDetails`:** expõe ao Spring Security o papel (`ROLE_*`), a senha (hash), o e-mail como nome de usuário e os estados `enabled` e `locked`. Hoje o Spring confere esses estados antes da senha, e isso revela que uma conta inativa existe (D6). Na v0.1, a situação da conta passa a ser conferida só depois de a senha estar certa (RN-012).
- **`@EnableMethodSecurity`:** está habilitado para usar `@PreAuthorize("hasRole('ADMIN')")` nos casos que exigem papel.
- **CORS** *(planejado, v0.1)*: as origens permitidas vêm da configuração de cada perfil, com `allowCredentials` para os cookies irem junto, e nunca com `*`. Por causa do `SameSite=Strict`, o front-end precisa estar no mesmo site da API (por exemplo, `app.exemplo.com` e `api.exemplo.com`). Um front-end em outro domínio exigiria reavaliar os cookies e o CSRF (seção 16.2).

Hoje, um acesso sem login a uma rota protegida recebe `403` com o corpo vazio (seção 16.1). Na v0.1, um `authenticationEntryPoint` passa a responder `401` no formato único, e o `403` fica só para quem está logado e não tem o papel exigido.

As peças de segurança planejadas, como as sessões com token de renovação, os limites de requisições, a verificação em duas etapas, as passkeys e o alerta de dispositivo novo, estão descritas na seção 12.

### 7.2 Exceções e respostas de erro

Toda exceção de negócio ou técnica carrega uma **chave de mensagem** (e argumentos opcionais). O `GlobalExceptionHandler` (`@RestControllerAdvice`) traduz a chave para o idioma da requisição e monta o `ErrorResponseDTO`.

| Exceção | Origem | Status |
|---|---|---|
| `BusinessRuleException` | Regra de negócio violada | 422 Unprocessable Content |
| `ResourceAlreadyExistsException` | Conflito de unicidade | 409 Conflict |
| `ResourceNotFoundException` | Recurso inexistente | 404 Not Found |
| `ExternalProviderAuthException` | Token de provedor social inválido (Google e, a partir da v0.2, GitHub e Apple) | 401 Unauthorized |
| `InfrastructureException` (demais) | Falha técnica (ex. geração de token) | 500 Internal Server Error |
| `MethodArgumentNotValidException` | DTO inválido (`@Valid`) | 400 + `validationErrors` |
| `HttpMessageNotReadableException` | JSON ausente ou malformado | 400 |
| `BadCredentialsException` | Login incorreto | 401 |
| `DisabledException` / `LockedException` | Conta inativa ou bloqueada | 403 |
| `AccessDeniedException` | Papel insuficiente | 403 |
| `NoResourceFoundException` | Rota inexistente | 404 |
| `HttpRequestMethodNotSupportedException` | Método HTTP errado | 405 |
| Exceção de limite *(planejado, v0.1)* | Limite de tentativas ou de requisições atingido | 429 Too Many Requests, com o cabeçalho `Retry-After` |
| `Exception` (qualquer outra) | Erro inesperado | 500, com a mensagem genérica `error.server.internal` |

**Por que duas famílias:** as exceções de **domínio** representam situações previstas pelo negócio, e a mensagem pode ser mostrada ao usuário. As de **infraestrutura** representam falhas técnicas: elas preservam a **causa original** para o log, mas o cliente recebe só uma mensagem genérica.

Os filtros, como o de limite de requisições, rodam antes dos controllers, e o `@RestControllerAdvice` não alcança as exceções lançadas neles. Por isso, um filtro repassa a exceção ao `GlobalExceptionHandler` por meio do `HandlerExceptionResolver`, e assim todo erro sai no mesmo formato.

**Formato único de erro (RNF-026):** todo erro tem `timestamp`, `status`, `error` (o nome do status HTTP), `message` (a mensagem traduzida) e `path`. Os erros `400` de validação trazem também `validationErrors`, com uma mensagem por campo. Nos outros erros, esse campo não aparece.

```json
{
  "timestamp": "2026-12-14T10:15:30.123",
  "status": 404,
  "error": "Not Found",
  "message": "Conta não encontrada. Por favor, realize o cadastro antes de fazer login.",
  "path": "/api/v1/auth/login/google"
}
```

```json
{
  "timestamp": "2026-12-14T10:16:02.456",
  "status": 400,
  "error": "Bad Request",
  "message": "Erro de validação nos dados fornecidos.",
  "path": "/api/v1/register",
  "validationErrors": {
    "email": "Formato de e-mail inválido.",
    "password": "A senha deve ter no mínimo 8 caracteres."
  }
}
```

Hoje o `timestamp` sai sem fuso, como nos exemplos. A partir da v0.1, ele passa a sair com o fuso, como `2026-12-14T10:15:30.123Z` (D-042).

### 7.3 Internacionalização
- O `I18nConfiguration` define um `AcceptHeaderLocaleResolver`, com `pt-BR` como idioma padrão.
- As mensagens ficam em `i18n/messages.properties` (padrão), `messages_pt_BR.properties` e `messages_en.properties`.
- As chaves seguem o padrão `error.<area>.<motivo>`, e as de validação seguem `error.validation.<area>.<campo>.<regra>`.
- Se uma chave não existir, o handler devolve a própria chave, o que facilita encontrar mensagens faltando.
- Os idiomas seguem o padrão BCP 47: as mensagens da API existem em `pt-BR` e `en` (RNF-025), e as versões de idioma dos artigos (v0.6) e as traduções automáticas (v0.10) usam o mesmo padrão, como `es`.
- Quando o cabeçalho não indica um idioma disponível, vale o idioma padrão (RNF-025), que vem da configuração até a v0.11, quando passa a ser definido pelo dono (RF-110).

---

## 8. Fluxos principais

Os diagramas mostram o comportamento atual do código. As mudanças previstas para a v0.1, que corrigem as divergências D1 a D7 das [Regras de Negócio](Regras_de_Negócio.md#11-divergências-conhecidas), aparecem em uma nota abaixo de cada fluxo.

### 8.1 Cadastro local — `POST /api/v1/register`

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant RC as UserRegistrationController
    participant UC as RegisterLocalUserService
    participant R as UserRepository
    participant U as User
    participant M as UserMapper
    C->>RC: JSON (name, email, password)
    RC->>RC: @Valid RegisterUserRequestDTO
    alt dados inválidos
        RC-->>C: 400 + validationErrors
    end
    RC->>UC: execute(dto)
    UC->>R: existsByEmail(email)
    alt e-mail já existe
        UC-->>C: ResourceAlreadyExistsException → 409
    end
    UC->>U: createLocalUser(name, email, BCrypt(password))
    Note right of U: papel READER, ativo,<br/>nickname gerado
    UC->>R: save(user)
    UC->>M: toResponseDTO(user)
    RC-->>C: 201 + UserProfileResponseDTO
```

O e-mail único é conferido no caso de uso (`existsByEmail`) e garantido pela restrição `UNIQUE` da coluna `email`, que barra o segundo de dois cadastros simultâneos com o mesmo endereço. Hoje, nesse caso raro, a violação vira um erro 500. Os limites de tamanho do DTO acompanham as colunas `VARCHAR(150)` do nome e do e-mail, para que um texto longo vire um erro 400, e não um erro do banco. O nickname é o nome simplificado, com um sufixo de 4 dígitos sorteado com `SecureRandom`, que não é previsível.

Na v0.1, o cadastro passa a responder sempre `202` e a avisar o endereço que já tem conta (D7 e RN-002), e a violação da restrição passa a ser tratada como e-mail já cadastrado. O sorteio do nickname é repetido até 5 vezes quando há colisão, e um nome sem caracteres válidos usa a base `leitor` (D1 e RN-006).

### 8.2 Login local — `POST /api/v1/auth/login`

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant AC as AuthController
    participant UC as AuthenticateLocalUserService
    participant AM as AuthenticationManager
    participant UDS as CustomUserDetailsService
    participant TS as TokenService
    C->>AC: JSON (login, password)
    AC->>UC: execute(dto)
    UC->>AM: authenticate(login, password)
    AM->>UDS: loadUserByUsername(login)
    Note right of UDS: "@" → e-mail<br/>sem "@" → nickname
    AM->>AM: confere BCrypt, enabled e locked
    alt senha errada / usuário inexistente
        AM-->>C: 401 bad_credentials
    else conta inativa ou bloqueada
        AM-->>C: 403 account_inactive
    end
    UC->>TS: generateToken(email)
    UC-->>AC: AuthResultDTO (token + perfil)
    AC-->>C: 200 + Set-Cookie (HttpOnly, SameSite=Strict) + perfil
```

Na v0.1, a situação da conta passa a ser conferida só depois da senha (D6, seção 7.1), e o login passa a criar uma sessão, com o token de renovação em um cookie próprio (seção 12.1).

### 8.3 Cadastro e login com Google

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant G as Google
    participant API as Controller
    participant UC as Caso de uso
    participant GW as GoogleAuthGateway
    participant R as UserRepository
    C->>G: Login no Google (no cliente)
    G-->>C: ID Token
    C->>API: POST /register/google ou /auth/login/google {token}
    API->>UC: execute(dto)
    UC->>GW: extractUserInfo(token)
    GW->>GW: verifica assinatura, validade e client-id
    alt token inválido
        GW-->>C: ExternalProviderAuthException → 401
    end
    GW-->>UC: googleId, e-mail, nome
    alt cadastro
        UC->>R: existsByEmail / existsByGoogleId → 409 se existir
        UC->>R: save(User.createGoogleUser(...))
        API-->>C: 201 + perfil
    else login
        UC->>R: findByGoogleId → 404 se não existir
        API-->>C: 200 + Set-Cookie + perfil
    end
```

O gateway confere a assinatura do ID Token com as chaves públicas do Google, a validade e o destinatário, que precisa ser o `client-id` configurado. Na v0.1, ele passa a recusar também os tokens sem `email_verified` (D5), o cadastro passa a conferir o `googleId` antes do e-mail (D2), e o login passa a conferir a situação da conta, como o login local (D3).

### 8.4 Requisição autenticada (qualquer rota protegida)
1. O cliente envia a requisição com o cookie do JWT. O navegador faz isso sozinho; no Cliente HTTP do IntelliJ, o cookie é reaproveitado entre requisições.
2. O `SecurityFilter` valida o token e carrega o usuário.
3. O Spring Security confere se a rota exige autenticação e, quando houver `@PreAuthorize`, o papel.
4. O controller recebe a requisição. O usuário autenticado está disponível no `SecurityContext`.
5. A partir da v0.1, quando o token de acesso expira, o cliente chama a rota de renovação, que emite um novo par de tokens sem pedir o login de novo (seção 12.1).

---

## 9. Modelo de dados

### 9.1 Atual

```mermaid
erDiagram
    TB_USERS {
        UUID id PK
        VARCHAR_150 name "NOT NULL"
        VARCHAR_150 email "NOT NULL, UNIQUE"
        VARCHAR_50 nickname "NOT NULL, UNIQUE"
        VARCHAR_255 password "nulo em contas só Google"
        VARCHAR_255 google_id "UNIQUE"
        VARCHAR_50 role "NOT NULL, padrão READER"
        BOOLEAN is_enabled "NOT NULL, padrão TRUE"
        BOOLEAN is_locked "NOT NULL, padrão FALSE"
        TIMESTAMP created_at "NOT NULL"
        TIMESTAMP updated_at "NOT NULL"
    }
```

### 9.2 Planejado

As tabelas planejadas acompanham as versões do [Roadmap](Roadmap.md). Os nomes são provisórios e são definidos de vez na migration de cada uma.

| Versão | Tabelas novas ou alteradas |
|---|---|
| v0.1 | `tb_users` ganha a situação da conta (RN-009), no lugar de `is_enabled` e `is_locked`; `tb_sessions`; `tb_verification_codes`. |
| v0.2 | `tb_user_providers` (contas Google, GitHub e Apple vinculadas, no lugar de `google_id`); `tb_two_factor` e `tb_recovery_codes`; `tb_trusted_devices`; `tb_passkeys`; `tb_known_devices`. |
| v0.3 | `tb_author_requests` e `tb_promotions`, com as aprovações; `tb_platform_settings` e o histórico das mudanças; `tb_admin_actions`. |
| v0.4 | `tb_terms_versions` e `tb_terms_acceptances`; `tb_users` ganha a escolha do perfil público, a desativação e a exclusão agendada. |
| v0.5 | `tb_articles`, `tb_categories`, `tb_tags`, `tb_article_tags` e `tb_images`. |
| v0.6 | `tb_article_revisions`, `tb_article_versions` (idiomas), `tb_coauthors`, `tb_series`, `tb_preview_links` e `tb_reading_lists`. |
| v0.7 | `tb_comments`, `tb_reactions`, `tb_follows` e `tb_blocks`. |
| v0.8 | `tb_notifications`, `tb_notification_preferences`, `tb_announcements` e `tb_email_outbox` (fila e reenvio dos e-mails). |
| v0.9 | `tb_reports`, `tb_moderation_actions`, `tb_appeals` e `tb_blocked_words`. |
| v0.10 | `tb_user_interests`, `tb_interest_history`, `tb_ai_usage` e as traduções e os resumos gerados. |
| v0.11 | `tb_pages`, `tb_invites`, `tb_backups` e as estatísticas agregadas por dia. |
| v0.12 | Nenhuma: os painéis só consultam as tabelas anteriores. |

A sessão (v0.1) guarda o usuário, o hash do token de renovação, o IP, o User-Agent, a data de criação, o último uso, a expiração e a data de encerramento (RN-018 a RN-021).

```mermaid
erDiagram
    USERS ||--o{ SESSIONS : "possui (v0.1)"
    USERS ||--o{ VERIFICATION_CODES : "recebe (v0.1)"
    USERS ||--o{ USER_PROVIDERS : "vincula (v0.2)"
    USERS ||--o{ AUTHOR_REQUESTS : "solicita (v0.3)"
    USERS ||--o{ ARTICLES : "escreve (v0.5)"
    CATEGORIES ||--o{ CATEGORIES : "é pai de"
    CATEGORIES ||--o{ ARTICLES : "classifica"
    ARTICLES }o--o{ TAGS : "marcado com"
    ARTICLES ||--o{ ARTICLE_VERSIONS : "tem (v0.6)"
    ARTICLES ||--o{ COMMENTS : "recebe (v0.7)"
    COMMENTS ||--o{ COMMENTS : "respondido por"
    USERS ||--o{ REACTIONS : "reage (v0.7)"
    USERS ||--o{ FOLLOWS : "segue (v0.7)"
    USERS ||--o{ NOTIFICATIONS : "recebe (v0.8)"
    USERS ||--o{ REPORTS : "denuncia (v0.9)"
```

### 9.3 Convenções do banco
- **Tabelas** com o prefixo `tb_` e nome no plural, em inglês (`tb_users`).
- **Chave primária** `id` do tipo **UUID**, gerada pela aplicação. Não expõe a quantidade de registros, como faria um número sequencial.
- **Auditoria** com `created_at` e `updated_at` em toda tabela, preenchidos pelo Hibernate (`@CreationTimestamp` e `@UpdateTimestamp`).
- **Booleanos** com o prefixo `is_`, como `is_pinned`.
- **Enums** guardados como texto (`EnumType.STRING`), que é legível e não quebra se a ordem mudar.
- **Datas** em `TIMESTAMP WITH TIME ZONE`, gravadas em UTC e convertidas para o fuso da plataforma só na exibição (RN-125). A `tb_users` foi criada com `TIMESTAMP WITHOUT TIME ZONE` e é ajustada por uma migration nova na v0.1 (D-042).
- **Limites das colunas:** o tamanho de cada `VARCHAR` é repetido no `@Size` do DTO, como nas colunas de 150 caracteres do nome e do e-mail, para que um texto longo vire erro 400, e não erro 500 do banco.
- **Unicidade** garantida por restrições `UNIQUE` no banco, além da conferência no caso de uso, que só serve para dar a mensagem certa.
- **Segredos guardados:** senhas, tokens de renovação, códigos enviados por e-mail e códigos de recuperação ficam só como hash, nunca como texto (RNF-001 e RNF-006).
- **Migrations:**
  - só pelo Flyway, nomeadas `V<n>__descricao.sql`;
  - uma migration aplicada nunca é editada;
  - o Hibernate roda com `ddl-auto=validate`, ou seja, só confere se as entidades batem com as tabelas e a aplicação não sobe se houver divergência.

---

## 10. Desenho da API

| Aspecto | Convenção |
|---|---|
| **Prefixo e versão** | `/api/v1/...` (RNF-038). Uma mudança incompatível cria `/api/v2`. |
| **Formato** | JSON, com `Content-Type: application/json`. O envio de imagens (v0.5) usa `multipart/form-data`. |
| **Idioma** | Cabeçalho `Accept-Language`, no padrão BCP 47 (seção 7.3). |
| **Datas** | ISO 8601 com o fuso, como `2026-12-14T10:15:30Z` (D-042). |
| **Autenticação** | Cookie `HttpOnly` com o JWT, definido no login. A partir da v0.1, um segundo cookie leva o token de renovação (seção 12.1). |
| **Entrada e saída** | Sempre DTOs (`record`): `<Ação>RequestDTO` e `<Objeto>ResponseDTO`. Entidades nunca saem pela API (RNF-032). |
| **Validação** | Bean Validation no DTO, com `@Valid` no controller e mensagens como chaves de i18n. |
| **Códigos de sucesso** | `200` (consulta ou ação), `201` (criação), `202` (pedido aceito sem revelar o resultado, como o cadastro a partir da v0.1) e `204` (remoção ou ação sem corpo). |
| **Erros** | Formato único `ErrorResponseDTO` (seção 7.2). |
| **Paginação** *(planejado, v0.1)* | Parâmetros `page` (a partir de 0) e `size`, com padrão de 20 e máximo de 100 itens (RNF-029). A resposta é um `PageResponseDTO`, em `dtos/shared/`, com `content`, `page`, `size`, `totalElements` e `totalPages`. O `Page` do Spring Data nunca sai direto na resposta. |
| **Documentação** *(planejado, v0.1)* | Swagger em `/swagger-ui.html` e a especificação OpenAPI em `/v3/api-docs` (RNF-027), liberados sem login no perfil `dev` e desligados no `prod`. |
| **Tempo real** *(planejado, v0.8)* | `GET /api/v1/notifications/stream`, com `text/event-stream` (Server-Sent Events), autenticado pelo mesmo cookie (seção 12.5). |

### 10.1 Endpoints atuais

| Método | Rota | Corpo | Sucesso | Erros |
|---|---|---|---|---|
| POST | `/api/v1/register` | `RegisterUserRequestDTO` | 201 + perfil | 400, 409 |
| POST | `/api/v1/register/google` | `GoogleAuthRequestDTO` | 201 + perfil | 400, 401, 409 |
| POST | `/api/v1/auth/login` | `LoginRequestDTO` | 200 + cookie + perfil | 400, 401, 403 |
| POST | `/api/v1/auth/login/google` | `GoogleAuthRequestDTO` | 200 + cookie + perfil | 400, 401, 404 |

Na v0.1, o cadastro com e-mail e senha passa a responder `202`, sem o `409` (D7), e o login local deixa de devolver `403` para uma senha errada em conta inativa (D6).

---

## 11. Integrações externas

Todo serviço externo fica **atrás de um gateway** em `infrastructure/providers/<provedor>/` (RNF-036). Os casos de uso dependem só do gateway, que é simulado nos testes (RNF-035). Quando o provedor pode ser trocado, como no e-mail, nas imagens e na IA, o gateway é uma interface que descreve o que o sistema precisa (por exemplo, `EmailGateway`), e a implementação fala com o provedor (por exemplo, `SesEmailGateway`). Assim, trocar de provedor afeta só a implementação.

Valem para todos os gateways:
- as credenciais vêm do `.env` (RNF-005);
- cada chamada tem um tempo-limite, para que um provedor lento não prenda a API;
- uma falha vira uma `InfrastructureException` com a causa original, e o cliente recebe só a mensagem genérica (RNF-034);
- a partir da v0.4, cada provedor que recebe dados pessoais entra na lista mostrada ao usuário (RN-042);
- o uso dos serviços pagos é registrado, para os limites (RNF-023) e para a estimativa de custos (RF-123).

| Integração | Gateway | Situação | Detalhes |
|---|---|---|---|
| **Google Sign-In** | `GoogleAuthGateway` | Implementada | Usa o `GoogleIdTokenVerifier`, configurado com o `client-id` (`api.security.google.client-id`), para validar a assinatura, a validade e o destinatário. Devolve um `GoogleUserInfoDTO` (id, e-mail e nome). Falhas viram `ExternalProviderAuthException` (401). Na v0.1, passa a conferir o `email_verified` (D5). |
| **E-mail (AWS SES)** | `EmailGateway` *(planejado)* | v0.1 | Envia os e-mails com modelos traduzidos, depois de a transação ser confirmada (D-041). Os e-mails de ativação, de recuperação de senha e de segurança continuam saindo mesmo com o teto de custos atingido (RF-124). Na v0.8, uma fila no banco (`tb_email_outbox`) passa a guardar cada envio e a reenviar os que falharem (RNF-043). |
| **GitHub** | `GitHubAuthGateway` *(planejado)* | v0.2 | Troca o código do OAuth pelo token, com o `RestClient`, e usa só o e-mail principal marcado como verificado pelo GitHub. |
| **Apple** | `AppleAuthGateway` *(planejado)* | v0.2 | Valida o ID Token com as chaves públicas da Apple e confere o `email_verified`. Pode ficar desativado enquanto o custo não couber no teto (D-025). |
| **Geolocalização** | `GeoLocationGateway` *(planejado)* | v0.2 | Consulta a base local para estimar a região a partir do IP. Fica atrás de um gateway como os outros, para que a base possa ser trocada (seção 12). |
| **Armazenamento (AWS S3)** | `StorageGateway` *(planejado)* | v0.5 | Envia e remove as imagens, já sem metadados. O bucket é privado, e a API entrega as imagens por URLs pré-assinadas de curta duração. |
| **IA (Anthropic)** | `AiGateway` *(planejado)* | v0.10 | Chama o Claude Haiku 5.5 (D-021). As instruções ficam separadas do conteúdo, que vai como dado delimitado, e a resposta é validada antes de ser usada (RNF-012). Envia só o conteúdo necessário, sem dados das contas (RNF-017). Quando falha ou está pausada, a funcionalidade aparece como indisponível, e a plataforma segue com o conteúdo original (RNF-042). |

---

## 12. Soluções técnicas planejadas

Esta seção descreve como as funcionalidades planejadas serão feitas, na ordem das versões do [Roadmap](Roadmap.md). As regras que elas cumprem estão nas [Regras de Negócio](Regras_de_Negócio.md). Os valores ⚙️ citados são lidos das regras ajustáveis, nunca fixados no código. Até a v0.3, os valores ⚙️ vêm da configuração, com o padrão das Regras, e o fuso da plataforma vem dela até a v0.11. O código lê esses valores por um único componente, que na v0.3 passa a buscá-los no banco, para que as versões anteriores não precisem ser mudadas.

### 12.1 Sessões e token de renovação (v0.1)

O token de acesso continua sendo o JWT da seção 7.1, agora com 15 minutos de validade e com o identificador da sessão (`sid`). O token de renovação é um valor aleatório de 256 bits, gerado com `SecureRandom`, sem significado próprio. Ele vai em um cookie `HttpOnly` e `SameSite=Strict`, com o `path` restrito às rotas de renovação e de logout, para não ser enviado nas outras requisições. A sessão (`tb_sessions`) guarda só o hash SHA-256 dele (RNF-006). Um hash rápido basta aqui, porque o token é longo e aleatório e não pode ser adivinhado como uma senha.

Cada renovação gera um novo par de tokens e guarda o hash anterior como usado (RN-019). Se um token já usado aparecer de novo, todas as sessões do usuário são encerradas (RN-020). O último uso da sessão é atualizado na renovação, e não a cada requisição. Encerrar uma sessão impede a renovação, mas o token de acesso dela continua valendo até expirar, por no máximo 15 minutos: esse é o preço de não consultar o banco a cada requisição (RNF-002).

Os códigos enviados por e-mail (RN-022) também são sorteados com `SecureRandom` e guardados só como hash, com validade e número de tentativas.

### 12.2 Limites de tentativas e de requisições (v0.1)

Um filtro no `core`, antes do `SecurityFilter`, aplica os limites com o Bucket4j: por IP em toda a API (RN-136) e, no login e no envio de códigos, também por identificador, mesmo que ele não exista (RN-014 e RN-023). Os contadores ficam em memória, porque há um único processo, e recomeçam quando a API reinicia. Ao passar do limite, o filtro responde `429` com o cabeçalho `Retry-After`, no formato único de erro (seção 7.2). O IP do cliente só é lido do cabeçalho `X-Forwarded-For` quando a API está atrás de um proxy configurado, para que ninguém escape do limite inventando um IP.

### 12.3 Verificação em duas etapas, dispositivos e local aproximado (v0.2)

A verificação em duas etapas usa TOTP (RFC 6238). O segredo de cada usuário é entregue uma única vez, em um QR Code com o endereço `otpauth://`, e guardado criptografado com AES-GCM, com a chave no `.env`: ele não pode virar hash, porque é preciso lê-lo de volta para calcular os códigos. Os códigos de recuperação ficam só como hash (RNF-006). No login com a verificação ativa, a senha certa gera só um desafio de curta duração, e os tokens só são emitidos depois do código (RN-027).

O dispositivo é reconhecido por um identificador aleatório guardado em um cookie `HttpOnly` de longa duração, junto com o navegador e o sistema lidos do User-Agent. Um dispositivo que ainda não está em `tb_known_devices` dispara o alerta por e-mail (RN-040). O dispositivo confiável (RN-029) usa o mesmo identificador, com a validade ⚙️ guardada no banco.

A região aproximada vem de uma base de geolocalização instalada junto com a API, consultada pelo `GeoLocationGateway`. O IP nunca é enviado a terceiros. O histórico de acessos guarda a cidade ou o país, e não o IP, e é apagado depois de 6 meses (RN-021).

### 12.4 Limpeza do HTML e do CSS e tratamento das imagens (v0.5)

O OWASP Java HTML Sanitizer aplica uma lista do que é permitido, e não do que é proibido (RN-063). Ficam de fora os scripts, os atributos `on…` (como `onclick`), os `iframe`, os formulários e o `url()` no CSS. Os links externos ganham `rel="noopener noreferrer nofollow"`, para não passarem dados ao site de destino. O HTML dentro do Markdown passa pela mesma limpeza. O sanitizador informa cada item que removeu, e essa lista volta na resposta ao autor. Imagens com endereço fora do armazenamento da plataforma barram o salvamento com `422` (RN-064).

As imagens têm o formato conferido pelo conteúdo do arquivo, e não pela extensão, e são regravadas com o `ImageIO` antes de irem para o S3, o que descarta os metadados, como a localização (RNF-010).

### 12.5 Avisos em tempo real (v0.8)

Os avisos usam Server-Sent Events, com o `SseEmitter` do Spring MVC: o cliente abre uma conexão que fica aberta, e a API envia cada aviso por ela (RNF-030). Todo aviso é gravado em `tb_notifications` antes de ser enviado. Ao se reconectar, o cliente informa o último aviso recebido (`Last-Event-ID`) e recebe os pendentes (RN-106). As conexões abertas ficam em memória, e um comentário vazio enviado a cada 30 segundos impede que um proxy as feche por inatividade. Para que cada conexão aberta não prenda uma thread do sistema, a API usa as threads virtuais do Java (`spring.threads.virtual.enabled=true`).

### 12.6 Recomendação (v0.10)

A recomendação é calculada pela própria API, com uma consulta ao banco, sem enviar dados ao modelo de IA (D-035 e RN-090). Os candidatos são os artigos publicados nos últimos 30 dias, menos os do próprio leitor, os de quem ele bloqueou ou o bloqueou e, quando o histórico de interesses está ligado, os que ele já leu. Cada candidato recebe uma pontuação:

- 3 pontos se o leitor segue o autor;
- 2 pontos por tag em comum com as tags de interesse escolhidas;
- 1 ponto por tag em comum com o histórico de interesses dos últimos 90 dias, quando ele está ligado (RN-041).

Os artigos saem em ordem de pontuação, com o mais recente primeiro no empate, e a lista é paginada. Os pesos ficam no código e podem ser ajustados depois de observar o uso. Sem nenhum sinal, a lista mostra os artigos mais lidos do período.

### 12.7 Contagem anônima de leituras e visitantes (v0.11 e v0.12)

Cada leitura e cada visita são contadas com um identificador temporário: um hash HMAC-SHA256 do IP e do User-Agent, calculado com um segredo aleatório que é trocado todos os dias e nunca é gravado em disco. Durante o dia, os hashes só servem para contar cada visitante uma vez por artigo (RN-123). Na virada do dia, o segredo e os hashes são apagados, e ficam só os totais por dia, artigo, idioma, região e origem, guardados por 24 meses (RN-138). Como o segredo some, nem a própria API consegue ligar um total a uma pessoa. Nos painéis, um grupo com menos de 5 pessoas aparece como "menos de 5".

### 12.8 Backups, manutenção, métricas e logs (v0.4 e v0.11)

O backup (RN-132) é gerado em segundo plano com o `pg_dump`, que vem com o PostgreSQL, e criptografado com AES-GCM antes de ser gravado na pasta configurada. A chave fica só no `.env`, fora do banco e do código. Sem ela, nenhum backup pode ser restaurado, e por isso a autora guarda uma cópia da chave fora da máquina. A restauração usa o `pg_restore`, com a plataforma em manutenção (RN-133). Antes de restaurar, a API guarda à parte os identificadores das contas excluídas depois da data do backup. Ao terminar, ela apaga de novo essas contas, e assim a restauração nunca traz de volta os dados de quem pediu a exclusão (RN-043).

O modo de manutenção (RN-134) é um filtro no `core` que responde `503` a quem não é da moderação ou da administração. O estado dele fica em memória, para não consultar o banco a cada requisição.

A saúde do sistema e as métricas técnicas vêm do Actuator e do Micrometer (RF-120 e RF-125), com os endpoints `/actuator` liberados só para o superadministrador (RNF-041). Desde a v0.4, os logs mascaram e-mails e IPs com um conversor do Logback (RN-043), e uma tarefa agendada apaga os arquivos mais antigos que o prazo ⚙️.

---

## 13. Configuração, ambiente e integração contínua

### 13.1 Configuração
- O `application.properties` importa o arquivo `.env` da raiz (`spring.config.import=optional:file:.env[.properties]`). O `.env` fica fora do Git. Na v0.1, um `.env.example`, que o `.gitignore` já libera, passa a listar os nomes das variáveis com valores fictícios.
- Propriedades atuais:

  | Propriedade | Variável | Uso |
  |---|---|---|
  | `spring.datasource.*` | `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Conexão com o PostgreSQL. |
  | `api.security.token.secret` | `JWT_SECRET` | Segredo de assinatura do JWT. |
  | `api.security.token.expiration` | `JWT_EXPIRATION` | Validade do JWT, em milissegundos. |
  | `api.security.token.name` | `TOKEN_NAME` | Nome do cookie de autenticação. |
  | `api.security.google.client-id` | `GOOGLE_CLIENT_ID` | Client-id do OAuth do Google. |
  | `spring.jpa.hibernate.ddl-auto=validate` | — | O Hibernate só valida o esquema. |
  | `spring.flyway.enabled=true` | — | Aplica as migrations ao subir. |

- Variáveis planejadas: as credenciais da AWS (v0.1); a chave de criptografia do segredo TOTP e as credenciais do GitHub e da Apple (v0.2); o e-mail e o nome do dono, usados para criá-lo na primeira subida (v0.3, D-017); a chave da API da Anthropic (v0.10); a chave de criptografia e a pasta dos backups (v0.11).

### 13.2 Perfis (planejado, v0.1)

| Perfil | Uso | Diferenças |
|---|---|---|
| `dev` | Desenvolvimento na máquina. | SQL no log, Swagger liberado e cookies sem `Secure`. |
| `test` | Testes de integração, na máquina e na integração contínua. | Banco próprio de testes e valores ⚙️ abaixo do intervalo seguro permitidos, como o prazo de autoria (D-017 e D-031). |
| `prod` | Configuração de produção, pronta mas não publicada (RNF-040). | Cookies com `Secure`, sem SQL no log, Swagger desligado, as origens permitidas no CORS e `X-Forwarded-For` confiável só do proxy configurado. A API não sobe se faltar um segredo, se o segredo do JWT for curto ou se um valor ⚙️ estiver fora do intervalo seguro. |

### 13.3 Execução local

```mermaid
flowchart LR
    subgraph Máquina local
        IDE["IntelliJ IDEA<br/>(executa e testa)"] --> APP["Blog-API<br/>java -jar / spring-boot:run<br/>porta 8080"]
        APP --> PG[("PostgreSQL local<br/>banco da API e banco de testes")]
        ENV[".env"] -. "configuração" .-> APP
        HTTP["Cliente HTTP do IntelliJ<br/>(arquivos .http)"] --> APP
    end
    APP --> EXT["Serviços externos (internet)<br/>Google e os planejados da seção 3"]
```

A API e o PostgreSQL rodam diretamente na máquina, sem contêineres (RNF-039). Os testes de integração usam um banco separado no mesmo PostgreSQL, criado só para eles e limpo pelo Flyway a cada execução da suíte, com o `clean` do Flyway liberado só no perfil `test` (`spring.flyway.clean-disabled=false`), para que ele nunca apague o banco da API.

### 13.4 Integração contínua (planejado, v0.1)

Um workflow do GitHub Actions roda `./mvnw test` em cada PR para a `develop` e para a `main` (D-038). O Surefire é configurado para incluir as classes `*IT`, e assim o mesmo `./mvnw test` roda os testes unitários e os de integração, na máquina e no workflow:

- roda em um runner `ubuntu-24.04`, com a versão fixada, para não mudar sozinho de sistema;
- usa só actions oficiais (`actions/checkout` e `actions/setup-java`, com o Java 25), fixadas pelo hash do commit, e tem só a permissão `contents: read`;
- inicia o PostgreSQL que já vem instalado no runner e cria o banco de testes, sem contêineres, como na máquina da autora;
- usa só valores fictícios nas variáveis, sem nenhum segredo do repositório, porque os testes nunca chamam serviços externos de verdade (RNF-035).

### 13.5 Docker (planejado, v1.0)

Na última versão (D-016 e RNF-044), um `Dockerfile` em duas etapas compila a API com o Maven e a executa só com o ambiente de execução do Java 25, e um `docker-compose.yml` sobe a API e o PostgreSQL com o mesmo `.env`. A imagem inclui o `pg_dump` e o `pg_restore`, usados nos backups (seção 12.8). A execução direta na máquina continua funcionando (RNF-039).

---

## 14. Testes na arquitetura

A arquitetura foi pensada para que cada camada seja testada isoladamente:

| Camada | Tipo de teste |
|---|---|
| domain, DTOs, mappers, exceções | Unitário puro. |
| application (casos de uso) | Unitário com Mockito: repositórios e gateways simulados. |
| presentation (controllers) | `@WebMvcTest` com `MockMvc` e `SecurityConfig` real: sucesso, `400`, cada erro de negócio e acesso sem login. |
| core (segurança, filtros e handler) | Unitário e fatia web: tradução das chaves e formato único de erro, inclusive nos `401`, `403` e `429` gerados pelos filtros. |
| gateways | Unitário com o cliente do provedor simulado. Nenhum teste chama o serviço de verdade (RNF-035). |
| eventos entre módulos (D-041) | O caso de uso testa que publica o evento, e o ouvinte é testado separadamente. |
| infrastructure (repositórios com consulta própria e migrations) | Integração (`*IT`) com o banco de testes no PostgreSQL local *(planejado, v0.1)*, também na integração contínua (seção 13.4). |

As classes que dependem da data e da hora recebem um `Clock` injetado, em vez de chamar `LocalDateTime.now()` ou `Instant.now()` diretamente. Assim, os testes de expirações, prazos e da virada do dia controlam o relógio sem precisar esperar.

Os testes ficam no mesmo pacote da classe testada, e as fixtures ficam em `src/test/java/br/com/blog/support/`. A estratégia completa, com a cobertura e os relatórios, está no [Plano_de_Testes.md](Testes/Plano_de_Testes.md).

---

## 15. Evolução planejada

As mudanças de arquitetura de cada versão do [Roadmap](Roadmap.md). As funcionalidades, os requisitos e as regras de cada versão estão no próprio Roadmap.

| Versão | Mudança arquitetural |
|---|---|
| **v0.0** ✅ | Código por módulos e camadas, exceções com i18n, JWT em cookie e gateway do Google. |
| **v0.1** | Perfis `dev`, `test` e `prod`; springdoc-openapi; sessões e token de renovação; `EmailGateway` com o SES e modelos de e-mail; códigos por e-mail; situação da conta; filtro de limites com o Bucket4j; erros dos filtros no formato único; `PageResponseDTO`; datas com fuso (D-042) e `Clock` injetado; banco de testes, testes de integração e integração contínua (D-038); correção das divergências D1 a D7. |
| **v0.2** | TOTP com QR Code e códigos de recuperação; passkeys; gateways do GitHub e da Apple, com `tb_user_providers` no lugar de `google_id`; dispositivos conhecidos e confiáveis; `GeoLocationGateway` e leitura do User-Agent; reautenticação. |
| **v0.3** | Módulo `platform`, com as regras ⚙️ no banco, uma cópia em memória e o histórico das mudanças; registro das ações administrativas; criação do dono na primeira subida; autorização por papel com `@PreAuthorize`. |
| **v0.4** | Módulo `privacy`; termos versionados; exportação dos dados em segundo plano; tarefas agendadas com `@Scheduled`, começando pela exclusão ao fim da carência; logs com e-mails e IPs mascarados. |
| **v0.5** | Módulo `article`; `StorageGateway` com o S3 e imagens regravadas sem metadados; limpeza com o OWASP Java HTML Sanitizer; busca textual do PostgreSQL, com `tsvector` e índice GIN; publicação agendada. |
| **v0.6** | Revisões e versões de idioma; bloqueio otimista (`@Version`) para a edição simultânea dos coautores; links de prévia com token. |
| **v0.7** | Módulo `social` e feed; primeiros eventos entre módulos (D-041). |
| **v0.8** | Módulo `notification`; Server-Sent Events com threads virtuais; fila de e-mails com reenvio (`tb_email_outbox`); resumo diário. |
| **v0.9** | Módulo `moderation`, com a fila de denúncias e as palavras bloqueadas. |
| **v0.10** | Módulo `ai`; `AiGateway` com o SDK da Anthropic; registro do uso e dos custos; traduções e resumos gerados uma vez e reaproveitados; recomendação calculada por consulta (D-035). |
| **v0.11** | Actuator e Micrometer; backup com `pg_dump` e AES-GCM; filtro de manutenção; contagem anônima e estatísticas agregadas por dia; consulta dos logs. |
| **v0.12** | Módulo `dashboard`, só com consultas aos outros módulos. |
| **v1.0** | `Dockerfile` e `docker-compose.yml` (D-016). |

As tarefas agendadas rodam dentro da própria API, o que funciona porque há um único processo. Se um dia houver mais de uma instância, elas vão precisar de um bloqueio que impeça duas instâncias de rodar a mesma tarefa ao mesmo tempo.

---

## 16. Riscos e débitos técnicos

### 16.1 Débitos do código atual

Todos são resolvidos na v0.1. As divergências D1 a D7 estão descritas nas [Regras de Negócio](Regras_de_Negócio.md#11-divergências-conhecidas) e viram issues `type:bug`.

| Item | Descrição | Referência |
|---|---|---|
| Colisão de nickname | Pode gerar erro 500 no cadastro. | D1 · RN-006 |
| Ordem das conferências no cadastro com Google | O e-mail é conferido antes do `googleId`, e as mensagens ficam trocadas. | D2 · RN-008 |
| Login com Google sem conferir a situação da conta | Uma conta suspensa conseguiria entrar pelo Google. | D3 · RN-013 |
| Cookie com `Secure=false` e validade fixa | Inadequado para produção. | D4 · RNF-004 |
| `email_verified` não conferido | Um e-mail não verificado no Google ocuparia a conta. | D5 · RN-007 |
| Situação da conta conferida antes da senha | Revela que uma conta inativa existe. | D6 · RNF-013 |
| `409` no cadastro | Revela quais e-mails estão cadastrados. Um cadastro simultâneo com o mesmo e-mail ainda gera erro 500. | D7 · RN-002 |
| Erros fora do formato único | Um acesso sem login a uma rota protegida recebe `403` com o corpo vazio, porque não há `authenticationEntryPoint`. E uma falha no `SecurityFilter`, como o JWT válido de um usuário apagado, escapa do `GlobalExceptionHandler`. | RNF-026 · seção 7.2 |
| Datas sem fuso | A `tb_users` e o `ErrorResponseDTO` usam datas sem fuso. | D-042 |
| `baseline-on-migrate=true` | Em um banco que já tem tabelas e não tem o histórico do Flyway, as migrations são marcadas como aplicadas sem rodar. Fica só no perfil `dev`. | RNF-037 |
| Sem Swagger e sem perfis | A Definição de Pronto exige Swagger, e não há configuração de produção. | RNF-027 · RNF-040 |
| Cobertura de testes | 6 de 34 classes de produção têm teste, sem testes de integração e sem integração contínua. | RNF-033 · D-038 |

### 16.2 Riscos assumidos pela arquitetura

| Risco | Descrição | Como é tratado |
|---|---|---|
| Acesso depois de encerrar uma sessão | O token de acesso de uma sessão encerrada continua valendo por até 15 minutos (seção 12.1). | Aceito, para manter a API stateless (RNF-002). O token é curto, e a renovação já fica bloqueada. |
| Estado em memória | Os limites de requisições, as conexões de tempo real, a cópia das regras ⚙️ e as tarefas agendadas supõem um único processo. Os limites recomeçam quando a API reinicia. | Aceito enquanto houver uma única instância. Mais de uma exigiria um armazenamento compartilhado e um bloqueio para as tarefas. |
| Perda das chaves de criptografia | Sem a chave dos backups, nenhum backup é restaurado. Sem a chave do TOTP, a verificação em duas etapas de todos precisa ser refeita. | As chaves ficam só no `.env`, e a autora guarda uma cópia fora da máquina. |
| CSRF desativado | Mitigado pelo `SameSite=Strict` dos dois cookies e pelo `path` restrito do token de renovação. | Reavaliar se o front-end ficar em outro domínio e exigir `SameSite=None`. |
| Bibliotecas a escolher | TOTP, passkeys, Apple, leitor de User-Agent e base de geolocalização ainda não foram escolhidos (seção 5.2). | Escolha registrada em [Decisões.md](Decisões.md) e aprovada pela autora antes de a v0.2 começar. |
| Licença da base de geolocalização | As bases gratuitas costumam exigir cadastro, atribuição e atualização periódica. | Conferir a licença na escolha e prever a atualização da base. |
| Dependências com vulnerabilidades conhecidas | O Mend aponta alertas em dependências indiretas (jackson-databind, logback, commons-codec e guava). | Tratamento adiado pela autora e acompanhado nos alertas do Mend. |

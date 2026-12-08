# SmartIngest AI — Motor Resiliente e Orientado a Eventos para Estruturação de Dados com IA

> **Arquitetura de referência em .NET 8/9 demonstrando como orquestrar Modelos de Linguagem (LLMs) com segurança em produção usando Clean Architecture, Domain-Driven Design (DDD), Transactional Outbox, Idempotência, Pipelines de Resiliência e OpenTelemetry.**

---

## 1. Por Que Este Projeto Existe e Que Problemas Ele Resolve

Em sistemas corporativos reais (Fintechs, Seguradoras, Compliance Fiscal e Logística), dados críticos de negócio frequentemente chegam em **formatos não estruturados ou semiestruturados**: e-mails livres de clientes, payloads bagunçados de webhooks, comprovantes digitalizados ou notificações heterogêneas de parceiros.

Parsers tradicionais baseados em regras fixas (`Regex`, árvores gigantes de `if/else`) quebram sempre que o formato de entrada varia. Por outro lado, chamar uma LLM de forma ingênua dentro de um Controller HTTP traz riscos graves para produção:
* **Saídas Imprevisíveis:** LLMs são probabilísticas e podem retornar JSON malformado ou campos alucinados que corrompem o banco de dados.
* **Alta Latência e Timeouts:** A inferência de uma LLM leva segundos, prendendo threads do Kestrel e causando falhas em cascata sob carga.
* **Rate Limiting (`HTTP 429`) e Quedas Transitórias:** Provedores externos de IA limitam requisições por minuto e sofrem instabilidades pontuais.
* **Efeitos Colaterais Duplicados:** Retentativas de rede ou webhooks duplicados podem gerar custos repetidos de tokens e transações duplicadas no negócio.

### Como o SmartIngest AI Resolve Esses Problemas
O SmartIngest AI trata a LLM como uma **dependência externa não determinística e não confiável**, encapsulada dentro de um núcleo .NET determinístico e estritamente governado:
1. **Ingestão Assíncrona (`202 Accepted`):** Desacopla a entrada HTTP do processamento pesado de IA usando **Transactional Outbox** e filas de mensageria.
2. **Idempotência Estrita (`Idempotency-Key` + Máquina de Estados):** Garante que requisições duplicadas nunca disparem chamadas repetidas à IA nem gravem registros duplicados no banco.
3. **Structured Outputs e Tool Calling:** Impõe contratos rígidos de JSON Schema (`response_format`) nas respostas da LLM e utiliza ferramentas de domínio somente leitura para verificação factual.
4. **Blindagem no Domínio Rico:** Todo payload extraído pela IA precisa passar pelos **Value Objects e Aggregate Roots (DDD)** antes de ser persistido — estados inválidos são barrados na fronteira do domínio.
5. **Resiliência de Produção:** Protege chamadas externas à IA e parceiros usando **Polly** (Timeouts, Exponential Backoff + Jitter, Circuit Breaker) e **Dead-Letter Queues (DLQ)** para revisão humana (*Human-in-the-Loop*).

---

## 2. Caso de Uso de Negócio: Triagem Financeira e de Sinistros

O sistema recebe submissões textuais brutas (ex.: solicitações de antecipação de recebíveis/crédito, notificações de parceiros ou relatos de sinistros), extrai entidades estruturadas, avalia regras de risco/compliance por meio de ferramentas de domínio e persiste um registro auditável validado:

```text
[Cliente / Webhook]
       │  POST /api/v1/ingestions (Header: Idempotency-Key)
       ▼
[Minimal API + Guarda de Idempotência] ──► (Duplicado? Retorna estado/resultado salvo)
       │
       ▼  (Transação ACID Única)
[PostgreSQL: RawIngestion + OutboxMessage] ──► Retorna 202 Accepted
       │
       ▼  (Background Outbox Relay)
[Broker de Mensageria: RabbitMQ / Azure Service Bus]
       │
       ▼  (Worker Consumidor Assíncrono + Resiliência Polly)
[Orquestrador de IA (Claude / Azure OpenAI)]
   ├── Structured Outputs (JSON Schema)
   └── Tool Calling (ex.: ConsultarPerfilCliente, VerificarPoliticaRisco)
       │
       ▼  (Validação de Invariantes)
[Camada de Domínio Rico: Aggregate Root SolicitacaoEstruturada & Value Objects]
       │
       ▼
[PostgreSQL: Registro Final Estruturado + Idempotência = COMPLETED]
```

---

## 3. Tecnologias e Padrões Aplicados

| Camada / Responsabilidade | Tecnologias e Padrões |
| :--- | :--- |
| **Runtime e Linguagem** | .NET 8 / .NET 9, C# 12/13 |
| **Arquitetura** | Clean Architecture, Domain-Driven Design (DDD), CQRS, Result Pattern |
| **Borda HTTP (API)** | ASP.NET Core Minimal APIs, FluentValidation, Tratamento Global de Erros (`ProblemDetails`) |
| **Integração com IA** | Anthropic Claude Messages API / Azure OpenAI SDK, `Microsoft.Extensions.AI`, Structured Outputs (JSON Schema), Tool/Function Calling |
| **Persistência** | PostgreSQL, Entity Framework Core (Escrita), Dapper (Consultas Otimizadas de Leitura) |
| **Mensageria e Confiabilidade** | RabbitMQ (local) / Azure Service Bus (nuvem), Transactional Outbox Pattern, Dead-Letter Queue (DLQ) |
| **Resiliência** | `Microsoft.Extensions.Http.Resilience` / Polly v8 (Retry com Jitter, Circuit Breaker, Timeout) |
| **Observabilidade** | OpenTelemetry (Distributed Tracing, Métricas Customizadas de Tokens/Latência), Logs Estruturados com Serilog, Health Checks |
| **Testes e DevOps** | xUnit, FluentAssertions, NSubstitute, Testcontainers (PostgreSQL + RabbitMQ), Docker Compose |

---

## 4. Estrutura da Solução

```text
SmartIngest.AI/
├── src/
│   ├── SmartIngest.Domain/              # Zero dependências externas. Aggregate Roots, Value Objects, Domain Events, Interfaces de Repositório
│   ├── SmartIngest.Application/         # Casos de Uso (Commands/Queries), Result<T>, IAiStructuringService, Definições de Tools, Validators
│   ├── SmartIngest.Infrastructure/      # EF Core, PostgreSQL, Outbox Relay, RabbitMQ/Service Bus, Clientes LLM, Pipelines Polly
│   └── SmartIngest.Api/                 # Minimal APIs enxutas, Middleware de Idempotência, Configuração OpenTelemetry, Health Checks
├── tests/
│   ├── SmartIngest.UnitTests/           # Testes de invariantes do Domínio, Value Objects e Casos de Uso
│   └── SmartIngest.IntegrationTests/    # Testes ponta a ponta com Testcontainers e respostas HTTP simuladas da LLM
├── docker-compose.yml                   # PostgreSQL, RabbitMQ, Jaeger / OTel Collector
├── README.md
└── ROADMAP.md
```

---

## 5. Visão Geral dos Endpoints e Métodos Principais

### Endpoints da API HTTP (`SmartIngest.Api`)
| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `POST` | `/api/v1/ingestions` | Recebe texto/payload bruto não estruturado com `Idempotency-Key`. Persiste a entrada bruta + evento Outbox atomicamente e retorna `202 Accepted`. |
| `GET` | `/api/v1/ingestions/{id}` | Consulta o status atual do processamento (`Pendente`, `Processando`, `Concluido`, `Falhou`, `RequerRevisao`) e os dados estruturados. |
| `POST` | `/api/v1/ingestions/{id}/reprocess` | Reenfileira com segurança uma ingestão que falhou ou caiu na DLQ utilizando controle de idempotência. |
| `GET` | `/health/live` e `/health/ready` | Probes de *liveness* e *readiness* verificando PostgreSQL, Broker de Mensageria e conectividade com o provedor de IA. |

### Métodos da Camada de Domínio (`SmartIngest.Domain`)
* **`SolicitacaoEstruturada` (Aggregate Root):**
  * `SolicitacaoEstruturada.Criar(...)`: *Factory method* que garante as invariantes iniciais (origem não vazia, metadados de correlação e idempotência válidos).
  * `MarcarComoEstruturada(DocumentoCliente cpf, Dinheiro valor, NivelRisco risco, string resumo, MetadadosIa auditoria)`: Transiciona o estado para `Estruturada`, valida regras de negócio (ex.: valor acima do limite ou risco alto aciona sinalização de revisão manual) e dispara o evento `SolicitacaoEstruturadaDomainEvent`.
  * `MarcarComoFalha(string motivo)`: Encapsula a transição de estado de falha e incrementa o contador de tentativas.
  * `AprovarManualmente(string idRevisor)` / `RejeitarManualmente(string idRevisor, string motivo)`: Mutações controladas para fluxo de aprovação humana (*Human-in-the-Loop*).
* **Value Objects (Imutáveis):**
  * `DocumentoCliente` (Validação e normalização de CPF/CNPJ)
  * `Dinheiro` (Valor não negativo + código de moeda ISO)
  * `NivelRisco` (`Baixo`, `Medio`, `Alto`, `Critico` com regras de limiar no domínio)
  * `ChaveIdempotencia` (Wrapper fortemente tipado e não vazio)

### Serviços de Aplicação e Infraestrutura (`SmartIngest.Application` / `Infrastructure`)
* **`IngerirDadosBrutosCommandHandler.HandleAsync(...)`:** Coordena a reserva de idempotência (`PROCESSING`), criação da entidade bruta e gravação da mensagem Outbox na mesma transação.
* **`ProcessarIngestaoCommandHandler.HandleAsync(...)`:** Orquestra a extração via IA, valida a saída estruturada, instancia o Aggregate Root do domínio e confirma o estado final (`COMPLETED`).
* **`IServicoEstruturacaoIa.ExtrairAsync(string conteudoBruto, CancellationToken ct)`:** Abstrai o provedor de LLM, impondo saída em JSON Schema e executando loops agênticos limitados (`MaxIterations`).
* **`FerramentaVerificacaoCliente.ExecutarAsync(string numeroDocumento)`:** Ferramenta somente leitura exposta à LLM para consultar status cadastral e limite de crédito antes de fechar a classificação.
* **`OutboxRelayBackgroundService`:** Lê registros pendentes da tabela Outbox em lotes/chunks (`FOR UPDATE SKIP LOCKED`) e os publica no broker de mensageria.

---

## 6. Como Executar Localmente

```bash
# 1. Clonar o repositório
git clone https://github.com/<seu-usuario>/SmartIngest.AI.git
cd SmartIngest.AI

# 2. Subir dependências de infraestrutura (PostgreSQL, RabbitMQ, Jaeger)
docker-compose up -d

# 3. Configurar a chave de API do provedor de IA (User Secrets)
dotnet user-secrets set "AiProvider:ApiKey" "sua-chave-api-aqui" --project src/SmartIngest.Api

# 4. Aplicar migrations no banco e iniciar a API
dotnet ef database update --project src/SmartIngest.Infrastructure --startup-project src/SmartIngest.Api
dotnet run --project src/SmartIngest.Api
```

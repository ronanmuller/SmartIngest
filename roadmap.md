# Roadmap do Projeto — SmartIngest AI

Este roadmap divide o desenvolvimento do **SmartIngest AI** em **6 marcos (milestones) incrementais**. Cada etapa introduz padrões reais de Engenharia .NET Sênior e Integração com IA que podem ser construídos, testados e versionados de forma independente.

---

## Milestone 1: Estrutura da Solução e Domínio Rico (DDD)
**Objetivo:** Estabelecer as fronteiras da Clean Architecture e construir uma camada de Domínio 100% independente de frameworks.

* [ ] **1.1 Criação da Solução e Projetos**
  * Criar `SmartIngest.sln` com `Domain`, `Application`, `Infrastructure`, `Api`, `UnitTests` e `IntegrationTests`.
  * Garantir a regra de dependência (`Domain` com zero pacotes NuGet externos; `Application` dependendo apenas de `Domain`).
* [ ] **1.2 Blocos Base Compartilhados (Shared Kernel)**
  * Implementar o padrão `Result` e `Result<T>` (eliminando exceções para controle de fluxo esperado de negócio e validação).
  * Implementar as abstrações base `Entity`, `AggregateRoot`, `ValueObject` e `IDomainEvent`.
* [ ] **1.3 Value Objects e Aggregate Root**
  * Implementar `DocumentoCliente` (validação de CPF/CNPJ), `Dinheiro`, `NivelRisco` e `ChaveIdempotencia`.
  * Implementar o Aggregate Root `SolicitacaoEstruturada` com setters privados, *factory methods* e métodos controlados de transição de estado (`MarcarComoEstruturada`, `MarcarComoFalha`, `AprovarManualmente`).
* [ ] **1.4 Testes Unitários do Domínio**
  * Escrever testes com xUnit e FluentAssertions validando todas as invariantes, transições de estado inválidas e igualdade/validação dos Value Objects.

---

## Milestone 2: Persistência, Idempotência e Transactional Outbox
**Objetivo:** Garantir perda zero de dados, gravações atômicas e segurança sob requisições concorrentes ou duplicadas.

* [ ] **2.1 Infraestrutura Local via Docker Compose**
  * Configurar `docker-compose.yml` com **PostgreSQL** e **RabbitMQ** (com painel Management UI).
* [ ] **2.2 Mapeamento EF Core (Persistence Ignorance)**
  * Configurar mapeamentos via Fluent API (`IEntityTypeConfiguration`) para `SolicitacaoEstruturada` e Value Objects sem poluir o Domínio com anotações de banco.
* [ ] **2.3 Motor de Idempotência (`Idempotency-Key` + Máquina de Estados)**
  * Criar tabela `RegistrosIdempotencia` com constraint `UNIQUE` na chave.
  * Implementar reserva atômica (`PROCESSING` -> `COMPLETED` / `FAILED`) e validação de hash do payload para evitar *race conditions*.
* [ ] **2.4 Padrão Transactional Outbox**
  * Gravar registros `OutboxMessage` na mesma transação ACID da ingestão bruta.
  * Construir o `OutboxRelayBackgroundService` lendo mensagens em lotes/chunks (`FOR UPDATE SKIP LOCKED`) para publicar com confiabilidade no RabbitMQ.

---

## Milestone 3: Borda HTTP (Minimal APIs) e Worker Assíncrono
**Objetivo:** Expor endpoints enxutos e desacoplar o recebimento da requisição do processamento em segundo plano.

* [ ] **3.1 Minimal APIs Enxutas**
  * `POST /api/v1/ingestions` (valida `Idempotency-Key`, salva payload bruto + evento Outbox e retorna `202 Accepted`).
  * `GET /api/v1/ingestions/{id}` (consulta otimizada de leitura com Dapper retornando status atual e dados estruturados).
  * `POST /api/v1/ingestions/{id}/reprocess` (endpoint seguro para reprocessamento manual).
* [ ] **3.2 Validação de Entrada e Tratamento Global de Erros**
  * Adicionar filtros com FluentValidation e mapeamento padronizado de erros no formato RFC 7807 (`ProblemDetails`).
* [ ] **3.3 Worker Consumidor de Fila**
  * Implementar `BackgroundService` consumindo do RabbitMQ com confirmação manual (`ACK`/`NACK`) e roteamento para **Dead-Letter Queue (DLQ)** em caso de *poison messages*.

---

## Milestone 4: Orquestração de IA, Structured Outputs e Tool Calling
**Objetivo:** Integrar a LLM na camada de Infraestrutura mantendo contratos determinísticos e guardrails de segurança.

* [ ] **4.1 Abstração de IA na Camada de Aplicação**
  * Definir `IServicoEstruturacaoIa` e os DTOs de contrato (`ResultadoExtracaoIa`) em `SmartIngest.Application`.
* [ ] **4.2 Integração com Provedor LLM (Claude / Azure OpenAI)**
  * Implementar o cliente usando `Microsoft.Extensions.AI` / Anthropic Messages API / `Azure.AI.OpenAI`.
  * Configurar **Structured Outputs (JSON Schema)** para garantir que a resposta siga estritamente o contrato esperado.
* [ ] **4.3 Tool Calling Agêntico com Limites de Segurança**
  * Implementar `FerramentaVerificacaoCliente` e `FerramentaPoliticaCompliance` (consultas somente leitura no domínio).
  * Configurar o loop de execução de ferramentas com validação estrita de parâmetros (FluentValidation), limite máximo de iterações (`MaxIterations`) e teto de tokens.
* [ ] **4.4 Fallback e Revisão Humana (Human-in-the-Loop)**
  * Direcionar extrações de baixa confiança, valores de alto risco ou falhas de schema para o status `RequerRevisao` e DLQ para análise humana.

---

## Milestone 5: Resiliência de Produção e Processamento em Chunks
**Objetivo:** Proteger a aplicação contra *rate limits* (`HTTP 429`), timeouts de provedores externos e cargas volumosas.

* [ ] **5.1 Pipelines de Resiliência com Polly v8**
  * Configurar timeouts individuais por requisição, retentativas com **Exponential Backoff + Jitter** para erros `429`/`503` e **Circuit Breaker** para falhar rápido (*Fail Fast*) durante indisponibilidades.
* [ ] **5.2 Processamento em Lotes / Chunks**
  * Suportar ingestão em lote processada em chunks seguros para memória (`IAsyncEnumerable` / `Channel<T>`), evitando pressão no Garbage Collector (LOH) e locks longos no banco.
* [ ] **5.3 Health Checks**
  * Implementar endpoints `/health/live` e `/health/ready` monitorando PostgreSQL, RabbitMQ e conectividade com a API de IA.

---

## Milestone 6: Observabilidade, Testes de Integração e Documentação Arquitetural
**Objetivo:** Garantir visibilidade total em produção e validação automatizada ponta a ponta.

* [ ] **6.1 OpenTelemetry e Logs Estruturados**
  * Instrumentar *distributed tracing* (`TraceId` atravessando HTTP -> Outbox -> RabbitMQ -> LLM -> Banco).
  * Exportar métricas customizadas: `ia.tokens.entrada`, `ia.tokens.saida`, `ia.requisicao.duracao` e `ingestao.dlq.total`.
  * Adicionar Jaeger / OTel Collector ao `docker-compose.yml`.
* [ ] **6.2 Testes Automatizados de Integração**
  * Criar testes ponta a ponta com **Testcontainers** (PostgreSQL e RabbitMQ reais) e **WireMock** simulando respostas da LLM, erros `429`, JSON inválido e timeouts.
* [ ] **6.3 Registros de Decisão Arquitetural (ADRs)**
  * Documentar os principais trade-offs técnicos (Outbox vs. publicação direta, idempotência em SQL vs. Redis, Structured Outputs vs. Regex) em `/docs/adr/`.

---

## Acompanhamento de Progresso

| Milestone | Status | Observações |
| :--- | :--- | :--- |
| **Milestone 1:** Estrutura da Solução e Domínio Rico (DDD) | ⬜ Não Iniciado | Próximo passo |
| **Milestone 2:** Persistência, Idempotência e Outbox | ⬜ Não Iniciado | |
| **Milestone 3:** Minimal APIs e Worker Assíncrono | ⬜ Não Iniciado | |
| **Milestone 4:** Orquestração de IA e Tool Calling | ⬜ Não Iniciado | |
| **Milestone 5:** Resiliência de Produção e Chunks | ⬜ Não Iniciado | |
| **Milestone 6:** Observabilidade e Testes de Integração | ⬜ Não Iniciado | |

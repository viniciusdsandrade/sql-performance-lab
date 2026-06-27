# PostgreSQL Performance Lab

> This project is not a generic CRUD benchmark. It is a reproducible PostgreSQL
> performance investigation showing how query shape, indexes, pagination
> strategy and ORM access patterns affect latency on a synthetic financial
> reconciliation workload.

Este projeto e uma PoC backend focada em diagnostico e otimizacao de
performance em PostgreSQL. O dominio simula um cenario realista de conciliacao
financeira com alto volume de dados, onde uma aplicacao precisa localizar
transacoes internas candidatas a conciliacao a partir de arquivos de liquidacao.

A proposta nao e apenas fazer uma query ficar mais rapida. O objetivo e provar
metodo tecnico:

```text
observar o problema
medir o comportamento real
ler o plano de execucao
formular hipotese
alterar um fator por vez
medir novamente
comparar antes e depois
documentar trade-offs
```

## Status

Este repositorio esta em construcao. Este README consolida o backlog tecnico e
define o contrato publico da PoC. Os comandos e metricas abaixo representam a
interface esperada do laboratorio; numeros de performance devem ser preenchidos
somente depois de executar os scripts, salvar os planos reais e rodar os
benchmarks na maquina alvo.

## Performance Summary

Resultados reais ainda serao medidos. Nao use numeros sinteticos como evidencia
de performance.

| Item | Valor |
|---|---|
| Query principal | candidatos de conciliacao por arquivo de liquidacao |
| Dataset alvo | `small`, `medium` e `large` |
| Volume medium | 1.000.000 transacoes |
| Volume large | 5.000.000 transacoes |
| Baseline esperado | predicado com funcao + `NOT IN` + `OFFSET` + N+1 |
| Otimizacao esperada | range predicate + `NOT EXISTS` + indice parcial composto + keyset pagination + projection |
| Tempo antes | a medir com `EXPLAIN ANALYZE` |
| Tempo depois | a medir com `EXPLAIN ANALYZE` |
| SQL statements antes | a medir no teste de N+1 |
| SQL statements depois | a medir no teste de N+1 |

Tabela que devera ser preenchida com medicoes reais:

| Step | Main Change | Execution Time | SQL Statements | Improvement |
|---|---|---:|---:|---:|
| 1 | Baseline bad query | a medir | a medir | 1x |
| 2 | Timestamp range predicate | a medir | a medir | a medir |
| 3 | Composite index | a medir | a medir | a medir |
| 4 | Partial index + `NOT EXISTS` | a medir | a medir | a medir |
| 5 | Keyset pagination | a medir | a medir | a medir |
| 6 | DTO projection, no N+1 | a medir | a medir | a medir |

## Problema

Sistemas financeiros frequentemente conciliam registros internos com arquivos
recebidos de bandeiras, adquirentes ou outros participantes do fluxo de
pagamento. Em bases pequenas, uma query ruim pode parecer aceitavel. Em bases
com milhoes de linhas, pequenas decisoes de modelagem, filtro, indice,
ordenacao, paginacao e acesso ORM podem produzir grandes diferencas de
latencia.

O caso principal desta PoC e:

```text
Dado um arquivo de liquidacao, localizar transacoes internas candidatas a
conciliacao que ainda nao foram conciliadas com sucesso.
```

A consulta precisa considerar:

- bandeira do cartao;
- data de captura ou liquidacao;
- status da transacao;
- merchant ativo;
- ausencia de conciliacao `MATCHED` anterior para o mesmo arquivo;
- ordenacao estavel;
- paginacao.

## Hipotese

Uma consulta lenta em base grande raramente deve ser tratada primeiro com "mais
hardware". Muitas vezes, o principal ganho vem de corrigir:

- predicados que impedem bom uso de indices;
- indices desalinhados com o padrao real de acesso;
- cardinalidade e distribuicao dos dados;
- ordenacao e pagina profunda com `OFFSET`;
- subqueries ou antijoins mal expressos;
- N+1 na camada de aplicacao;
- excesso de entidades carregadas pelo ORM.

A PoC testa essa hipotese de forma incremental e reprodutivel.

## Stack

Stack alvo da implementacao:

- Java 21;
- Spring Boot;
- Spring Web;
- Spring Data JPA;
- PostgreSQL 16 ou superior;
- Flyway;
- Docker Compose;
- Testcontainers;
- JUnit 5;
- REST Assured;
- datasource-proxy ou p6spy para contagem de queries;
- Makefile;
- GitHub Actions.

Ferramentas de apoio:

- `psql`;
- `EXPLAIN (ANALYZE, BUFFERS, VERBOSE)`;
- `VACUUM ANALYZE`;
- `pg_stat_statements` opcional.

## Dominio

O laboratorio usa um dominio simplificado de conciliacao de transacoes de
cartao.

Tabelas principais:

- `card_brands`: bandeiras ou arranjos de pagamento, como VISA, MASTERCARD,
  ELO, AMEX e HIPERCARD;
- `merchants`: estabelecimentos comerciais, com status `ACTIVE`, `BLOCKED` ou
  `INACTIVE`;
- `settlement_files`: arquivos de liquidacao recebidos por bandeira e data de
  referencia;
- `transactions`: transacoes internas capturadas pela plataforma;
- `conciliation_attempts`: tentativas de conciliacao entre arquivo e transacao.

Fluxo conceitual:

```text
Settlement file e criado para uma bandeira e data de referencia
Sistema localiza transacoes elegiveis
Consulta ruim faz scan excessivo, ordena dados demais e usa OFFSET
Consulta otimizada reduz o conjunto candidato cedo
Indices adequados suportam filtro e ordenacao
Keyset pagination evita custo crescente em paginas profundas
Aplicacao elimina N+1 ao montar a resposta
```

## Modelo Fisico

Schema minimo esperado:

```sql
CREATE TABLE card_brands (
    id BIGSERIAL PRIMARY KEY,
    code VARCHAR(32) NOT NULL UNIQUE,
    name VARCHAR(128) NOT NULL,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE merchants (
    id BIGSERIAL PRIMARY KEY,
    document VARCHAR(32) NOT NULL UNIQUE,
    legal_name VARCHAR(255) NOT NULL,
    status VARCHAR(32) NOT NULL,
    risk_level VARCHAR(32) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE settlement_files (
    id BIGSERIAL PRIMARY KEY,
    card_brand_id BIGINT NOT NULL REFERENCES card_brands(id),
    reference_date DATE NOT NULL,
    file_name VARCHAR(255) NOT NULL,
    status VARCHAR(32) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at TIMESTAMPTZ
);

CREATE TABLE transactions (
    id BIGSERIAL PRIMARY KEY,
    merchant_id BIGINT NOT NULL REFERENCES merchants(id),
    card_brand_id BIGINT NOT NULL REFERENCES card_brands(id),
    external_reference VARCHAR(128) NOT NULL,
    authorization_code VARCHAR(64) NOT NULL,
    amount_cents BIGINT NOT NULL,
    currency CHAR(3) NOT NULL,
    status VARCHAR(32) NOT NULL,
    capture_status VARCHAR(32) NOT NULL,
    captured_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE conciliation_attempts (
    id BIGSERIAL PRIMARY KEY,
    settlement_file_id BIGINT NOT NULL REFERENCES settlement_files(id),
    transaction_id BIGINT NOT NULL REFERENCES transactions(id),
    status VARCHAR(32) NOT NULL,
    mismatch_reason VARCHAR(255),
    attempted_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Como Rodar

Interface esperada do projeto:

```bash
make up
```

Sobe PostgreSQL e aplicacao.

```bash
make db
```

Sobe apenas PostgreSQL.

```bash
make migrate
```

Executa migrations.

```bash
make seed-small
make seed-medium
make seed-large
```

Gera datasets com volumes diferentes.

```bash
make explain-before
```

Executa `EXPLAIN ANALYZE` da query ruim e salva o plano em
`plans/before-explain-analyze.txt`.

```bash
make indexes
```

Aplica indices otimizados.

```bash
make explain-after
```

Executa `EXPLAIN ANALYZE` da query otimizada e salva o plano em
`plans/after-explain-analyze.txt`.

```bash
make benchmark
```

Executa comparacao antes/depois.

```bash
make test
```

Executa testes automatizados.

```bash
make down
make reset
```

Derruba containers ou recria o ambiente do zero.

## Execucao Manual com psql

Exemplo de fluxo manual esperado:

```bash
psql "$DATABASE_URL" -f sql/001_schema.sql
psql "$DATABASE_URL" -f sql/002_seed_large_dataset.sql
psql "$DATABASE_URL" -f sql/003_bad_query.sql
psql "$DATABASE_URL" -f sql/005_indexes.sql
psql "$DATABASE_URL" -f sql/004_optimized_query.sql
```

Antes de medir, execute:

```sql
VACUUM ANALYZE;
```

## Dataset

Escalas recomendadas:

| Scale | Transactions | Uso |
|---|---:|---|
| `small` | 100.000 | desenvolvimento local rapido |
| `medium` | 1.000.000 | validacao principal da PoC |
| `large` | 5.000.000 | demonstracao forte para portfolio |

Distribuicao esperada:

- 5 a 8 bandeiras;
- 50.000 a 200.000 merchants;
- 300 a 1.000 settlement files;
- 10% a 40% do volume de transacoes em `conciliation_attempts`;
- 70% das transacoes concentradas em 20% dos merchants;
- algumas bandeiras com volume muito maior que outras;
- datas recentes com mais volume que datas antigas;
- maioria das transacoes com status `CAPTURED`;
- parte menor com `AUTHORIZED`, `CANCELLED`, `REFUNDED` ou `CHARGEBACK`;
- merchants ativos, inativos e bloqueados.

Essa assimetria e intencional. Cardinalidade e seletividade influenciam o plano
escolhido pelo otimizador.

## Query Ruim

A query baseline deve ser ruim, mas plausivel em sistemas reais:

```sql
SELECT
    t.id,
    t.external_reference,
    t.authorization_code,
    t.amount_cents,
    t.currency,
    t.status,
    t.captured_at,
    m.legal_name,
    cb.code AS card_brand_code
FROM transactions t
JOIN merchants m
    ON m.id = t.merchant_id
JOIN card_brands cb
    ON cb.id = t.card_brand_id
JOIN settlement_files sf
    ON sf.card_brand_id = cb.id
WHERE sf.id = :settlement_file_id
  AND DATE(t.captured_at) = sf.reference_date
  AND LOWER(t.status) = 'captured'
  AND t.currency = 'BRL'
  AND m.status = 'ACTIVE'
  AND t.id NOT IN (
      SELECT ca.transaction_id
      FROM conciliation_attempts ca
      WHERE ca.settlement_file_id = sf.id
        AND ca.status = 'MATCHED'
  )
ORDER BY t.captured_at DESC
OFFSET :offset_value
LIMIT :page_size;
```

Problemas intencionais:

- `DATE(t.captured_at)` aplica funcao sobre coluna filtrada;
- `LOWER(t.status)` aplica funcao desnecessaria;
- `NOT IN` pode ter semantica problematica com `NULL`;
- `OFFSET` degrada em paginas profundas;
- `ORDER BY` pode exigir ordenacao de grande volume candidato;
- indices simples podem nao suportar filtro e ordenacao juntos;
- a query reduz o conjunto candidato tarde demais.

O plano inicial deve ser salvo em:

```text
plans/before-explain-analyze.txt
```

Com:

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT ...
```

## Indices Iniciais

Os primeiros indices sao propositalmente obvios e insuficientes:

```sql
CREATE INDEX idx_transactions_merchant_id
    ON transactions (merchant_id);

CREATE INDEX idx_transactions_card_brand_id
    ON transactions (card_brand_id);

CREATE INDEX idx_transactions_captured_at
    ON transactions (captured_at);

CREATE INDEX idx_conciliation_attempts_settlement_file_id
    ON conciliation_attempts (settlement_file_id);

CREATE INDEX idx_conciliation_attempts_transaction_id
    ON conciliation_attempts (transaction_id);
```

Eles mostram que "ter indice" nao significa "ter o indice certo".

## Indices Otimizados

Depois de analisar o plano, a PoC deve introduzir indices alinhados ao padrao
real de acesso.

```sql
CREATE INDEX idx_transactions_reconciliation_candidates
    ON transactions (card_brand_id, captured_at DESC, id DESC)
    INCLUDE (merchant_id, amount_cents, currency, status, capture_status)
    WHERE status = 'CAPTURED'
      AND capture_status = 'CONFIRMED'
      AND currency = 'BRL';

COMMENT ON INDEX idx_transactions_reconciliation_candidates IS
'Supports reconciliation candidate lookup by brand, capture date and stable keyset ordering for captured BRL transactions.';

CREATE INDEX idx_conciliation_attempts_matched_by_file_transaction
    ON conciliation_attempts (settlement_file_id, transaction_id)
    WHERE status = 'MATCHED';

COMMENT ON INDEX idx_conciliation_attempts_matched_by_file_transaction IS
'Speeds up anti-join that excludes transactions already matched for a given settlement file.';

CREATE INDEX idx_merchants_active
    ON merchants (id)
    WHERE status = 'ACTIVE';

COMMENT ON INDEX idx_merchants_active IS
'Supports filtering reconciliation candidates to active merchants.';
```

Esses indices nao sao recomendacoes universais. Eles devem ser validados com
`EXPLAIN ANALYZE`, distribuicao real dos dados, frequencia de escrita e outras
queries do sistema.

## Query Otimizada

A query otimizada deve preservar a semantica da baseline:

```sql
SELECT
    t.id,
    t.external_reference,
    t.authorization_code,
    t.amount_cents,
    t.currency,
    t.status,
    t.captured_at,
    m.legal_name,
    cb.code AS card_brand_code
FROM settlement_files sf
JOIN transactions t
    ON t.card_brand_id = sf.card_brand_id
JOIN merchants m
    ON m.id = t.merchant_id
JOIN card_brands cb
    ON cb.id = t.card_brand_id
WHERE sf.id = :settlement_file_id
  AND t.captured_at >= sf.reference_date::timestamp
  AND t.captured_at < (sf.reference_date::timestamp + interval '1 day')
  AND t.status = 'CAPTURED'
  AND t.capture_status = 'CONFIRMED'
  AND t.currency = 'BRL'
  AND m.status = 'ACTIVE'
  AND NOT EXISTS (
      SELECT 1
      FROM conciliation_attempts ca
      WHERE ca.settlement_file_id = sf.id
        AND ca.transaction_id = t.id
        AND ca.status = 'MATCHED'
  )
  AND (
      :last_captured_at IS NULL
      OR (t.captured_at, t.id) < (:last_captured_at, :last_id)
  )
ORDER BY t.captured_at DESC, t.id DESC
LIMIT :page_size;
```

Melhorias aplicadas:

- `DATE(t.captured_at)` substituido por intervalo indexavel;
- `LOWER(t.status)` removido;
- `NOT IN` substituido por `NOT EXISTS`;
- filtro explicito por `capture_status`;
- ordenacao estavel com `captured_at` e `id`;
- keyset pagination no lugar de `OFFSET`;
- indices alinhados a filtro, antijoin e ordenacao.

## Keyset Pagination

Endpoint baseline esperado:

```text
GET /settlement-files/{id}/candidates/bad?offset=100000&limit=100
```

Endpoint otimizado esperado:

```text
GET /settlement-files/{id}/candidates?afterCapturedAt=2026-01-15T10:30:00Z&afterId=123456&limit=100
```

Condicao de cursor:

```sql
AND (
    :last_captured_at IS NULL
    OR (t.captured_at, t.id) < (:last_captured_at, :last_id)
)
ORDER BY t.captured_at DESC, t.id DESC
LIMIT :page_size;
```

Trade-off:

- `OFFSET` e simples e pode servir para paginas pequenas ou backoffice simples;
- `OFFSET` precisa descartar linhas anteriores antes de retornar a pagina;
- keyset usa o ultimo item visto como cursor;
- keyset tende a ter custo mais estavel em paginas profundas;
- keyset exige ordenacao deterministica;
- keyset nao permite saltar para a pagina N com a mesma facilidade.

## N+1

A PoC tambem deve demonstrar performance na camada de aplicacao.

Cenario ruim:

```java
List<Transaction> transactions = transactionRepository.findCandidatesBad(fileId, pageable);

return transactions.stream()
    .map(transaction -> new CandidateResponse(
        transaction.getId(),
        transaction.getAmountCents(),
        transaction.getMerchant().getLegalName(),
        transaction.getCardBrand().getCode()
    ))
    .toList();
```

Problema:

```text
1 query para buscar transacoes
N queries para merchants
N queries para card brands
latencia cresce com o tamanho da pagina
```

Solucao esperada:

```java
List<ReconciliationCandidateProjection> candidates =
    transactionRepository.findCandidatesOptimized(fileId, cursor, limit);

return candidates.stream()
    .map(CandidateResponse::from)
    .toList();
```

O teste deve comprovar reducao de SQL statements, por exemplo:

```text
Before: mais de 100 SQL statements para page size 100
After: 1 SQL statement para page size 100
```

## API Esperada

Executar consulta ruim:

```bash
curl "http://localhost:8080/settlement-files/1/candidates/bad?offset=100000&limit=100"
```

Executar consulta otimizada:

```bash
curl "http://localhost:8080/settlement-files/1/candidates?limit=100"
```

Resposta esperada:

```json
{
  "items": [
    {
      "transactionId": 123456,
      "externalReference": "EXT-123456",
      "authorizationCode": "AUTH-123456",
      "merchantName": "Merchant 100",
      "cardBrand": "VISA",
      "amountCents": 25000,
      "currency": "BRL",
      "capturedAt": "2026-01-15T10:30:00Z"
    }
  ],
  "nextCursor": {
    "afterCapturedAt": "2026-01-15T10:30:00Z",
    "afterId": 123456
  }
}
```

Proxima pagina:

```bash
curl "http://localhost:8080/settlement-files/1/candidates?afterCapturedAt=2026-01-15T10:30:00Z&afterId=123456&limit=100"
```

Planos salvos, caso a aplicacao exponha esse recurso:

```text
GET /performance/plans/before
GET /performance/plans/after
```

Benchmarks opcionais:

```text
POST /performance/scenarios/reconciliation/bad
POST /performance/scenarios/reconciliation/optimized
```

## Metodologia de Medicao

Antes de comparar resultados:

- garantir que o dataset foi carregado;
- executar `VACUUM ANALYZE`;
- registrar volume das tabelas;
- registrar versao do PostgreSQL;
- registrar configuracao basica do ambiente;
- executar warm-up quando medir pela aplicacao;
- salvar o `EXPLAIN ANALYZE` real;
- usar consultas semanticamente equivalentes;
- comparar volumes retornados equivalentes;
- alterar um fator por vez sempre que possivel.

Metricas minimas:

- tempo total da query;
- linhas retornadas;
- linhas examinadas ou removidas por filtro;
- buffers lidos;
- tipo de scan;
- tipo de join;
- tempo de sort, se houver;
- diferenca entre estimated rows e actual rows;
- quantidade de SQL statements no caso N+1.

## Performance Report

O documento tecnico principal deve ser `PERFORMANCE.md`.

Estrutura esperada:

```text
# Performance Report

## 1. Environment
## 2. Dataset
## 3. Baseline Query
## 4. Baseline Plan
## 5. Bottlenecks
## 6. Optimization Steps
## 7. Final Query
## 8. Final Plan
## 9. Before/After Comparison
## 10. Trade-offs
## 11. Conclusion
```

O relatorio deve explicar o plano, nao apenas colar o output. Exemplos de
evidencia a procurar:

- `Seq Scan` em tabela grande;
- `Bitmap Heap Scan` com muitos blocos lidos;
- `Rows Removed by Filter` alto;
- sort custoso;
- nested loop com muitas iteracoes;
- hash join com entrada muito grande;
- diferenca relevante entre estimativa e valor real;
- uso inadequado ou pouco seletivo de indice;
- leitura excessiva de buffers.

## Estrutura Esperada

```text
sql-performance-lab/
  README.md
  PERFORMANCE.md
  docker-compose.yml
  Makefile
  .github/
    workflows/
      ci.yml
  docs/
    data-model.md
    query-analysis.md
    indexing-strategy.md
    pagination.md
    n-plus-one.md
    trade-offs.md
  sql/
    001_schema.sql
    002_seed_large_dataset.sql
    003_bad_query.sql
    004_optimized_query.sql
    005_indexes.sql
    006_explain_bad_query.sql
    007_explain_optimized_query.sql
    008_count_dataset.sql
    009_drop_indexes.sql
  plans/
    01-before-any-optimization.txt
    02-after-composite-index.txt
    03-after-partial-index.txt
    04-after-query-rewrite.txt
    05-after-keyset-pagination.txt
    06-after-n-plus-one-removal.txt
  src/
    main/
      java/
        com/example/performance/
          PerformanceLabApplication.java
          reconciliation/
          settlement/
          merchant/
          transaction/
      resources/
        application.yml
        db/
          migration/
    test/
      java/
        com/example/performance/
```

## Testes Esperados

Testes de integracao com PostgreSQL real via Testcontainers:

- schema deve criar as cinco tabelas;
- seed pequeno deve carregar dados validos;
- query ruim e otimizada devem retornar o mesmo conjunto logico na primeira
  pagina;
- query otimizada deve excluir transacoes ja conciliadas com `MATCHED`;
- query otimizada deve excluir merchants inativos ou bloqueados;
- indice otimizado deve existir apos migration especifica;
- keyset pagination nao deve repetir registros entre paginas;
- ordenacao deve ser estavel por `captured_at` e `id`;
- endpoint ruim deve demonstrar N+1;
- endpoint otimizado deve evitar N+1.

Nomes sugeridos:

```text
SchemaMigrationShouldCreateAllReconciliationTablesTest
SeedScriptShouldGenerateValidReferenceDataTest
BadAndOptimizedQueriesShouldReturnSameCandidatesTest
OptimizedQueryShouldExcludeAlreadyMatchedTransactionsTest
OptimizedQueryShouldExcludeInactiveMerchantsTest
OptimizedQueryShouldFilterByCardBrandAndReferenceDateTest
KeysetPaginationShouldNotReturnDuplicatedRowsTest
KeysetPaginationShouldPreserveStableOrderingTest
OffsetPaginationShouldSupportBaselineScenarioTest
BadEndpointShouldTriggerNPlusOneQueriesTest
OptimizedEndpointShouldAvoidNPlusOneQueriesTest
ReconciliationIndexesShouldExistAfterMigrationTest
```

## Trade-offs

Otimizacao tem custo. Este projeto deve documentar os principais trade-offs.

### Indices

Indices aceleram leitura, mas podem aumentar:

- tempo de `INSERT`;
- tempo de `UPDATE` em colunas indexadas;
- tempo de `DELETE`;
- uso de disco;
- custo de manutencao;
- tempo de `VACUUM`;
- complexidade operacional.

Cada indice importante deve ter justificativa e comentario SQL.

### Indice parcial

Um indice parcial e util quando o predicado e estavel e recorrente:

```sql
WHERE status = 'CAPTURED'
  AND capture_status = 'CONFIRMED'
  AND currency = 'BRL'
```

Vantagens:

- indice menor;
- melhor localidade de cache;
- menos entradas irrelevantes;
- alinhamento com a query critica.

Riscos:

- nao ajuda queries fora do predicado;
- pode perder utilidade se a regra de negocio mudar;
- exige que a query use condicao compativel.

### Indice composto

A ordem das colunas deve refletir o padrao de acesso:

```text
card_brand_id primeiro porque reduz o escopo por bandeira
captured_at depois porque filtra por intervalo e participa da ordenacao
id por ultimo para estabilizar ordenacao e cursor
```

### Projection

DTO projection reduz N+1 e evita carregar entidades completas, mas pode criar
modelos de leitura mais especificos. Essa troca e aceitavel neste projeto
porque o foco e previsibilidade de performance em uma consulta critica.

## Roadmap

1. Estrutura base: Spring Boot, Docker Compose, Flyway, Makefile e health check.
2. Modelo e seed pequeno: tabelas, dados de referencia e teste de migration.
3. Seed medio e grande: 1M e 5M transacoes com distribuicao desigual.
4. Query ruim: SQL baseline, endpoint com `OFFSET` e plano inicial salvo.
5. Analise do plano: `PERFORMANCE.md` com gargalos e hipoteses.
6. Indices otimizados: indices compostos/parciais e planos intermediarios.
7. Query otimizada: range predicate, `NOT EXISTS` e ordenacao estavel.
8. Keyset pagination: cursor por `captured_at` e `id`.
9. N+1: endpoint ruim, projection otimizada e teste de contagem de queries.
10. Relatorio final: metricas reais, planos versionados, CI e conclusao.

## Escopo Minimo Aceitavel

Uma primeira versao publicavel deve conter:

- PostgreSQL em Docker;
- schema com as cinco tabelas;
- seed de 1M transacoes;
- query ruim;
- query otimizada;
- `EXPLAIN ANALYZE` antes e depois;
- indice composto;
- indice parcial;
- README com comparacao;
- `PERFORMANCE.md`.

Depois disso, a PoC evolui para API Spring Boot, N+1, keyset pagination por
endpoint, Testcontainers, CI e benchmark automatizado.

## Nao Objetivos

Este projeto nao pretende virar um sistema financeiro completo.

Fora do escopo obrigatorio:

- frontend;
- login de usuario;
- gateway de pagamento real;
- integracao com adquirente real;
- processamento real de arquivos CNAB;
- mensageria;
- Kafka;
- SQS;
- microsservicos;
- Kubernetes;
- Terraform;
- event sourcing;
- CQRS;
- engine contabil completa.

Tambem nao e objetivo provar que "PostgreSQL e sempre mais rapido", que "indice
sempre resolve", que "`OFFSET` sempre e proibido" ou que "ORM sempre e ruim".

A formulacao correta e:

```text
Para este padrao de consulta, neste volume sintetico, com esta distribuicao de
dados, esta combinacao de reescrita, indices, paginacao e acesso por projection
reduziu o custo observado e a latencia medida.
```

## Criterios de Aceite

A PoC so deve ser considerada completa quando:

- gerar pelo menos 1.000.000 de transacoes em modo `medium`;
- gerar opcionalmente 5.000.000 de transacoes em modo `large`;
- gerar merchants ativos, inativos e bloqueados;
- gerar multiplas bandeiras;
- gerar settlement files para diferentes datas;
- gerar conciliation attempts com status variados;
- executar `VACUUM ANALYZE` apos seed;
- ter query ruim documentada;
- ter query otimizada documentada;
- provar equivalencia semantica entre as queries;
- salvar `EXPLAIN ANALYZE` antes e depois;
- analisar os planos no `PERFORMANCE.md`;
- demonstrar indice simples insuficiente;
- criar indice composto alinhado a query;
- criar indice parcial quando fizer sentido;
- demonstrar `OFFSET`;
- demonstrar keyset pagination;
- expor endpoint ruim;
- expor endpoint otimizado;
- demonstrar e eliminar N+1;
- versionar scripts SQL;
- versionar planos de execucao;
- documentar limitacoes e trade-offs.

## Licenca

MIT. Veja [LICENSE](LICENSE).

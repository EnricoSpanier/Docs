---
sidebar_label: "Índice das etapas"
sidebar_position: 20
---

# Resultados de carga

Uma pasta por etapa da arquitetura. O `README.md` de cada uma diz o que estava implementado.

| Etapa | O que estava implementado | Período |
|---|---|---|
| [`01-sem-pool/`](/testes/pre-serie/sem-pool) | Monólito sem pool: uma conexão nova por operação (`DriverManager`), PG 16 direto. Números invalidados (#96) | 2026-10-04, manhã |
| [`02-hikari/`](/testes/pre-serie/hikari) | Monólito + HikariCP (pool de 1000), PG 16 direto, sem pooler | 2026-10-04 (tarde) a 2026-10-16 |
| [`03-supabase-pooler/`](/testes/ponto-1/supabase-pooler) | `supabase/postgres` 17.6 + Supavisor em transaction mode | a partir de 2026-10-16 |
| [`04-fase6-es/`](/testes/ponto-2/fase6-es) | Monólito modular com `catalog` e `reservation` (lado wallet) em CQRS + Event Sourcing, Redpanda, relay e consumer no processo. Rodada 2, Wi-Fi | 2026-10-19 |
| [`04b-fase6-es-cabo/`](/testes/ponto-2/04b-fase6-es-cabo) | O mesmo código do 04 refeito no cabo, com Docker em SSD (controle da Rodada 3) | 2026-10-24 |
| [`05-distribuido/`](/testes/ponto-3/distribuido) | Fase 7: `reservation` e `notification` como serviços; `gateway` chama o `reservation` por HTTP. Rodada 3, cabo, SSD | 2026-10-24 |
| [`06-batch1-final/`](/testes/ponto-3/batch1-final) | Batch 1 (`b072346`): `notification`, `reservation`, `catalog` e `identity` como serviços, `gateway` só roteia e valida o JWT pelo JWKS; harness da #38 (escada `sequencial` e `intercalado`). Rodada R, cabo, SSD | 2026-10-28 |
| [`07-rodada4-admission/`](/testes/rodada-4/rodada4-admission) | Batch 2 (`35955ef`): `admission` (#41–#43: contador no Redis, fila RabbitMQ, gatilho 80/70, 202) e autoescala (#111/#112: override + HAProxy + scaler), imagens slim (#177), kit da #178. Rodada 4: sem autoescala estável até 98k (0 5xx, fila drenando), braço C parado em 32k/38k pelo health check do `lb` (#207); CAS 0 | 2026-10-29 |
| [`08-rodada5-saga/`](/testes/rodada-5/rodada5-saga) | Batch 2 (`850d38e`): a configuração da 07 mais a saga `stock` + `wallet` (#47: serviço `stock` com hold + CAS, `reservation` orquestrador, compensação inline e reaper) e o kit da #204. Rodada 5: sem autoescala estável até 98k (0 5xx, 0 órfãs, 0 compensações, lag de devolução p95 448 ms), braço C parado em 44k (R4: 38k) pelo health check do `lb` (#207); CAS 0 | 2026-10-29 e 2026-10-30 |
| [`09-r5-db-remoto/`](/testes/r5-db-remoto/r5-db-remoto) | O código e as imagens da 08 (`850d38e`), com o Postgres num Dell dedicado (#227, opção A: só o `db` sai, pooler e serviços no host; RTT p50 0,45 ms). Braço base da R5: estável até 98k (0 5xx, 0 órfãs, 0 compensações, CAS 0), 1º degrau degradado em 32k (R5: 38k), p95 de janela de 0,27–0,47 s de 50k a 98k (R5: 0,27–0,87 s), lag de devolução p95 640 ms (R5: 448 ms); Dell sem saturar (CPU ≤ 43% de média), host no teto de CPU | 2026-11-01 |
| [`10-k8s-db-remoto/`](/testes/k8s/k8s-db-remoto) | Branch `K8s` (#197/#205) no kind, com a escada da #227 (#228). K0: db no cluster, 1º degrau degradado em 26k. K1: db no Dell, 32k, até 98k com 0 5xx. K2: Istio (b1) e autoescala 1..3, db no Dell, parado por p95 já no 20k; o K2-repetição e o K2-pos-231 (#237, com o `stock` fixo da #231) pararam no 32k. 5xx: 0 no K0, K1, K2 e K2-pos-231, 67/1 no K2-repetição (no 26k); CAS 0 em todos | 2026-11-01 e 2026-11-03 |
| [`11-soak/`](/testes/soak/soak) | Teste longo (#232): blocos de 2 h com os 5 tipos de carga no kind (b1, overlay `soak`, db no Dell, Mailpit no cluster), S1 com X = 56k e S2 com X = 4k e fila. S1b APROVADO (0 5xx, overselling 0, e-mail 37.253/37.253); S2b REPROVADO só no critério 3 (12×503 na consulta da fila; causa provável, não provada: timeout do Redis no admission no pico); S2 REPROVADO (1 e 3) e S1-tentativa1 inválido, antes das correções | 2026-11-02 e 2026-11-03 |
| [`12-consumo-subida/`](/testes/consumo-subida/consumo-subida) | Sem carga: custo de subir cada container, o bloco inicial e cada réplica, na stack de microsserviços (imagens slim da `main`, `c09abf0`) contra o monólito pré-#32 (`2980675`), no Docker Desktop do host. Bloco em repouso: 2.966 × 774 MB anon (3,8×), 103 × 29 CPU-s de boot (3,5×). +1 réplica: 7–15 % do bloco nos microsserviços, 57 % no monólito. A CPU ociosa dos microsserviços (61 % de núcleo) vem quase toda do healthcheck do RabbitMQ | 2026-11-22 |
| [`13-subida-paralela/`](/testes/consumo-subida/subida-paralela) | Sem carga: o bloco da 12 subindo de uma vez (`up -d --wait`) e +1 réplica de cada Java ao mesmo tempo. Com `start_interval` 1 s e sem os 5 `depends_on` que não são de boot: microsserviços prontos em 18,9 s (base 28,9 s; sequencial 62,6 s), monólito em 11,2 s (base 16,2 s), razão 1,69×. Gargalo restante: CPU (as JVMs sobem 2,4–3× mais lentas juntas; ~5× a CPU-s do monólito, +46 % de CPU-s contra a subida sequencial) | 2026-11-30 e 2026-12-01 |

A comparação lado a lado das 3 configurações (tabela e gráficos) está na subseção "Comparação das 3 configurações (issue #39)" de [`docs/artigo/experimento-monolito.md`](/testes/artigo/experimento-monolito).

A análise das rodadas de 2026-10-04 (antes e depois do pool) está em [`02-hikari/ANALISE.md`](/testes/pre-serie/analise).

## Regra

- **A rodada corrente grava aqui na raiz.** Os scripts de `Projeto/carga` usam `results/` fixo: `matriz.csv`,
  `degraus-<id>.csv`, `summary-*.json`, `resultados*.csv`, `verificacoes.log` e `baseline-*.txt`.
- **Ao fechar uma etapa, mova os arquivos dela para a pasta da etapa** com `git mv` e atualize o README da etapa.
  Ajuste também as citações em `docs/` que apontam para o arquivo.
- Mova só resultados (CSV, `summary-*.json`, `perfil-*.json`, logs, `baseline-*.txt`). **Nunca mova
  `users-*.json` nem `events-*.json`**: eles têm credenciais de teste, e mesmo com o `.gitignore` cobrindo `results/**`, não os mova de propósito.

# Etapa 13: subida em paralelo, microsserviços × monólito

Continuação da [etapa 12](/testes/consumo-subida/consumo-subida), que sobe um container por vez. Medido em 2026-11-30 e
2026-12-01, sem carga. O mesmo bloco da etapa 12 sobe de uma vez (`up -d --wait`), e depois sobe +1 réplica de cada serviço Java ao mesmo tempo.

- **Configuração:** `start_interval` de 1 s nos healthchecks e sem os `depends_on` backend → reservation/catalog/identity, reservation → stock e admission → reservation. São 5 reps por fase. O monólito histórico (`2980675`) recebeu só o `start_interval`.

Números: mediana (mín–máx), sem a rep 0 de aquecimento.

O README da etapa fica em [`Projeto/carga/results/13-subida-paralela/`](https://github.com/endydragonn/GerenciadorEventos/tree/subida-paralela/Projeto/carga/results/13-subida-paralela/)
(branch `subida-paralela` do GerenciadorEventos, até o merge).

## T_pronto (s)

| Fase | Sequencial (etapa 12) | Paralelo |
|---|---|---|
| Bloco, microsserviços | 62,6 | 18,9 (18,0–19,5) |
| Bloco, monólito | 24,5 | 11,2 (11,0–11,3) |
| Bloco, razão | 2,56× | 1,69× |
| +1 de cada, microsserviços | 26,1 | 11,4 (10,5–11,9) |
| +1 de cada, monólito | 4,7 | 4,5 |
| +1 de cada, razão | 5,55× | 2,56× |

O `--wait` do compose: 21,2 s nos microsserviços e 7,8 s no monólito.

## CPU-s até pronto

| Fase | Etapa 12 | Paralelo | Pico (núcleos) |
|---|---|---|---|
| Bloco, microsserviços | 103,3 | 150,4 | 14,9 |
| Bloco, monólito | 29,1 | 29,8 | 5,2 |
| +1, microsserviços | 74,4 | 113,5 | 14,2 |
| +1, monólito | 16,8 | 17,8 | 5,3 |

Os microsserviços gastam ~5× a CPU do monólito no bloco e 6,4× no +1. O tempo encurtou, mas o trabalho não diminuiu: em paralelo custa +46% de CPU-s que em sequência, porque as JVMs disputam os núcleos.

## Por que ainda leva ~19 s

1. **Infra até ~8 s.** O `db`, o `redpanda`, o `redis` e o `rabbitmq` ficam healthy em 2–4,5 s. O `supabase-pooler` espera o `db` e fica healthy em 8,3 s.
2. **JVMs sob disputa de CPU, ~9 s.** Os 6 Java sobem juntos (8,7–9,5 s), com pico de ~15 núcleos. O JVM start fica 2,4–3,0× mais lento que sozinho: backend 3,5 → 8,4 s, catalog 2,1 → 6,2 s. No monólito o fator é 1,0×.

O gargalo é CPU. Para encurtar mais: menos JVMs, JVM mais leve (CDS/AppCDS, CRaC, native image) ou mais núcleos.

## Comparação: um único serviço extra (dados da etapa 12)

Com a stack de pé e em repouso, a [etapa 12](/testes/consumo-subida/consumo-subida) subiu +1 réplica de um serviço por vez. Sem as outras JVMs disputando a CPU, um serviço sozinho sobe tão rápido quanto o monólito ou mais:

| +1 réplica (sozinha) | Pronto (s) | JVM start (s) | CPU de boot (CPU-s) |
|---|---:|---:|---:|
| notification | 3,4 | 1,63 | 6,6 |
| catalog | 3,4 | 2,35 | 12,2 |
| identity | 4,8 | 2,62 | 12,7 |
| reservation | 4,8 | 2,66 | 12,3 |
| admission | 4,8 | 2,81 | 13,3 |
| backend (gateway) | 4,9 | 3,60 | 17,3 |
| **monólito (backend)** | **4,7** | **3,69** | **16,8** |

- **JVM start:** todos ficam abaixo do monólito (de 1,63 a 3,60 s, contra 3,69 s).
- **CPU de boot:** igual ou menor (de 6,6 a 17,3 CPU-s, contra 16,8).
- **Pronto:** igual ou menor. O pronto é quantizado em degraus de ~1,5 s; o JVM start é a medida fina.

A lentidão da subida em paralelo vem da disputa de CPU entre as JVMs que sobem juntas, não de cada serviço ser mais lento. Num deploy normal, que atualiza ou escala um serviço por vez, os microsserviços sobem tão rápido quanto o monólito ou mais.

## Sanidade

- `RestartCount` 0.
- Memória anon em repouso dentro de ±10% da etapa 12 (microsserviços −7,1%, monólito +0,7%).
- Nenhuma rep do otimizado descartada.

## Ressalvas

- O "sequencial (etapa 12)" é a soma dos prontos de cada container subido sozinho: referência, não controle.
- O `notification-seek` do compose falha numa stack nova sem o tópico `identity.notification` (#240). O kit da etapa contorna isso num override.

## Mudança no compose

Entra no GerenciadorEventos junto com a etapa 13:


- `start_interval` de 1 s em todos os healthchecks (rabbitmq, 2 s);
- o backend não espera mais reservation/catalog/identity no boot;
- o reservation não espera o stock;
- o admission não espera o reservation.

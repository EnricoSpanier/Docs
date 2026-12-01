# Etapa 13: subida em paralelo, microsserviços × monólito

Continuação da [etapa 12](/testes/consumo-subida/consumo-subida), que sobe um container por vez. Medido em 2026-11-30 e
2026-12-01, sem carga. O mesmo bloco da etapa 12 sobe de uma vez (`up -d --wait`), e depois sobe +1 réplica de cada serviço Java ao mesmo tempo.

- **Braço base:** o compose como estava. São 2 reps válidas por fase; a série foi interrompida para aplicar a otimização.
- **Braço otimizado:** `start_interval` de 1 s nos healthchecks e sem os `depends_on` backend → reservation/catalog/identity, reservation → stock e admission → reservation. São 5 reps por fase. O monólito histórico (`2980675`) recebeu só o `start_interval`.

Números: mediana (mín–máx), sem a rep 0 de aquecimento.

O README da etapa fica em [`Projeto/carga/results/13-subida-paralela/`](https://github.com/endydragonn/GerenciadorEventos/tree/subida-paralela/Projeto/carga/results/13-subida-paralela/)
(branch `subida-paralela` do GerenciadorEventos, até o merge).

## T_pronto (s)

| Fase | Sequencial (etapa 12) | Paralelo base | Paralelo otimizado | Ganho |
|---|---|---|---|---|
| Bloco, microsserviços | 62,6 | 28,9 | 18,9 (18,0–19,5) | −35% |
| Bloco, monólito | 24,5 | 16,2 | 11,2 (11,0–11,3) | −31% |
| Bloco, razão | 2,56× | 1,79× | 1,69× | |
| +1 de cada, microsserviços | 26,1 | 17,0 | 11,4 (10,5–11,9) | −33% |
| +1 de cada, monólito | 4,7 | 4,5 | 4,5 | 0% |
| +1 de cada, razão | 5,55× | 3,79× | 2,56× | |

O `--wait` do compose no braço otimizado: 21,2 s nos microsserviços e 7,8 s no monólito (no base, 34,6 e 12,8).

## CPU-s até pronto

| Fase | Etapa 12 | Base | Otimizado | Pico otimizado (núcleos) |
|---|---|---|---|---|
| Bloco, microsserviços | 103,3 | 136,3 | 150,4 | 14,9 |
| Bloco, monólito | 29,1 | 30,5 | 29,8 | 5,2 |
| +1, microsserviços | 74,4 | 99,6 | 113,5 | 14,2 |
| +1, monólito | 16,8 | 18,1 | 17,8 | 5,3 |

Os microsserviços gastam ~5× a CPU do monólito no bloco e 6,4× no +1. O tempo encurtou, mas o trabalho não diminuiu: em paralelo custa +46% de CPU-s que em sequência, porque as JVMs disputam os núcleos.

## Por que ainda leva ~19 s

1. **Infra até ~8 s.** O `db`, o `redpanda`, o `redis` e o `rabbitmq` ficam healthy em 2–4,5 s. O `supabase-pooler` espera o `db` e fica healthy em 8,3 s.
2. **JVMs sob disputa de CPU, ~9 s.** Os 6 Java sobem juntos (8,7–9,5 s), com pico de ~15 núcleos. O JVM start fica 2,4–3,0× mais lento que sozinho: backend 3,5 → 8,4 s, catalog 2,1 → 6,2 s. No monólito o fator é 1,0×.

No base, o gargalo era a cadeia de 5 degraus de `depends_on` com healthcheck quantizado em ~5 s. Agora é CPU. Para encurtar mais: menos JVMs, JVM mais leve (CDS/AppCDS, CRaC, native image) ou mais núcleos.

## Sanidade

- `RestartCount` 0.
- Memória anon em repouso dentro de ±10% da etapa 12 (microsserviços −7,1%, monólito +0,7%).
- Nenhuma rep do otimizado descartada.

## Ressalvas

- O base tem só 2 reps por fase.
- O "sequencial (etapa 12)" é a soma dos prontos de cada container subido sozinho: referência, não controle.
- O `notification-seek` do compose falha numa stack nova sem o tópico `identity.notification` (#240). O kit da etapa contorna isso num override.

## Mudança no compose

Entra no GerenciadorEventos junto com a etapa 13:


- `start_interval` de 1 s em todos os healthchecks (rabbitmq, 2 s);
- o backend não espera mais reservation/catalog/identity no boot;
- o reservation não espera o stock;
- o admission não espera o reservation.

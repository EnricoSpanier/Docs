# Etapa 12: consumo de subida, microsserviços × monólito

Quanto custa subir cada container, o bloco inicial inteiro e cada instância a mais, na stack atual de
microsserviços e no monólito pré-#32 (commit `2980675`). Medido em 2026-11-22. Mediana de 3 repetições por
fase, sem carga (só subida e repouso).

Os dados brutos ficam em [`Projeto/carga/results/12-consumo-subida/`](https://github.com/endydragonn/GerenciadorEventos/tree/main/Projeto/carga/results/12-consumo-subida/)
(CSVs, logs, `resumo.md` e `manifesto.txt`). O kit fica em `Projeto/carga/consumo/`.

## Resultado

| | microsserviços (12 containers) | monólito (4 containers) | razão |
|---|---:|---:|---:|
| Memória privada (anon), bloco em repouso | 2.966 MB | 774 MB | 3,8× |
| Memória total do cgroup (mem), bloco | 4.511 MB | 1.012 MB | 4,5× |
| CPU gasta para subir o bloco | 103 CPU-s | 29 CPU-s | 3,5× |
| CPU ociosa do bloco | 61 % de 1 núcleo (15 % sem o RabbitMQ) | 6 % | 10× (2,5× sem o RabbitMQ) |
| Subida sequencial (soma dos "pronto"; ≈ nº de containers × intervalo do healthcheck) | 63 s | 24,5 s | 2,6× |

**+1 instância de um serviço:**

| | microsserviços | monólito |
|---|---|---|
| Memória (anon própria) | 220–429 MB, ou 7–15 % do bloco | 438 MB, ou 57 % do bloco |
| CPU de boot | 6,6–17 CPU-s, ou 6–17 % do bloco | 16,8 CPU-s, ou 58 % do bloco |
| CPU ociosa | 0,7–2,5 % de núcleo | 2 % de núcleo |
| Todas as 6 réplicas juntas | +2.087 MB anon (+70 % do bloco); pelo Δ do total de anon, +2.336 MB (+79 %) | — |

O custo absoluto de uma instância é parecido nos dois lados: uma JVM Spring de 330 a 440 MB, que gasta de
12 a 17 CPU-s para subir. O `notification`, que só consome, fica em 220 MB e 6,6 CPU-s. O percentual muda
porque o bloco de microsserviços já começa 3,8× maior. No monólito, uma instância a mais repete o app inteiro,
a 57 % do bloco. Nos microsserviços, a réplica é de um serviço só, de 7 a 15 % do bloco. A soma das 6 réplicas
fica perto do custo de uma réplica do monólito × 5.

Na infra, Redis + RabbitMQ (a camada de admissão, #41/#42) somam só 68 MB anon. O RabbitMQ, porém, aparece com
45 a 55 % de um núcleo parado, e **quem gasta é o healthcheck do compose, não o broker**: o
`rabbitmq-diagnostics -q ping` a cada 5 s sobe uma VM Erlang inteira dentro do cgroup do container. Num teste à
parte (mesma imagem, 30 s de janela), deu 46 % de núcleo com esse healthcheck e 0,3 % sem ele. Isso é custo real
da stack como está configurada, mas barato de cortar: basta um healthcheck por TCP na 5672, como os Java fazem na
porta HTTP. Por isso a CPU ociosa aparece também sem o RabbitMQ.

Quanto pesa cada container do bloco inicial, em % do bloco: coluna "% do bloco" em [Tabelas completas](#tabelas-completas).
Os Java ficam entre 7 % (`notification`) e 15 % (`reservation`), o `supabase-pooler` em 7 %, e o resto da infra
abaixo de 4 %.

## Método

- **Script.** O `carga/consumo/medir-consumo.sh` roda num project compose isolado (`gerenciador-consumo*`, sem
  porta no host, volumes novos, `down -v` no começo e no fim). Ele sobe **um container por vez**, na ordem das
  dependências:
  - **microsserviços:** db → supabase-pooler → redpanda → redis → rabbitmq → mailpit → identity → catalog → stock →
    reservation → admission → notification → backend (gateway) → frontend → +1 de identity, catalog, reservation,
    admission, notification e backend (o `stock` é 1 réplica fixa, #231);
  - **monólito:** db → supabase-pooler → redpanda → backend → +1 backend.
- **Medidas de cada passo.**
  - O container novo: tempo até pronto; `JVM start` (o "Started … in N s" do Spring); CPU-s gastos até pronto.
  - Depois de 60 s de assentamento, numa janela de 30 s (amostra a cada 2 s, mediana), todos os containers do
    project: CPU ociosa (Δ`usage_usec`) e memória.
  - As leituras vêm do cgroup v2 de cada container (`cpu.stat`, `memory.current`, `anon` de `memory.stat`), por um
    container amostrador com `/sys/fs/cgroup` só-leitura.
- **Bloco.** É a infra mais os serviços com 1 instância cada, medido no passo do último Java (`backend`). O mailpit
  (captador de e-mail, só de teste) e o frontend (estático, igual nos dois lados) ficam fora de todo total. Os dois
  aparecem só na tabela por container.
- **Imagens.**
  - Os serviços usam as `*.slim:consumo`, geradas pelo `slim/gerar-imagens-slim.sh` da `main` (`c09abf0`).
  - O monólito usa a imagem completa do `2980675`.
  - Por isso o tamanho de imagem não é comparável e não entra na tabela. Memória e CPU são comparáveis.
- **Host.** PC host, Windows 11, Docker Desktop 29.8.2 (WSL2, 16 vCPU, 31 GB para a VM). Medido sem nada mais
  rodando no Docker.
- **Rastreabilidade.** IDs das imagens, commits e sha256 do script estão no `manifesto.txt` da pasta de resultados.

## Ressalvas

- **`anon` × `mem`.**
  - `anon` é a memória privada (heap e nativa) e é a base dos percentuais.
  - `mem` (`memory.current`) inclui o cache de arquivo e a memória compartilhada. Nos microsserviços, a réplica
    tem `mem ≈ anon` e o original tem `mem` maior, coerente com o cache das páginas da imagem cobrado no 1º
    container que as leu. No monólito, ao contrário, a réplica tem `mem` maior que o original (560 × 472 MB).
    Por isso os percentuais usam `anon`.
  - O Postgres guarda o `shared_buffers` em memória compartilhada, então o db aparece com ~7 MB de anon e
    136–190 MB de mem.
- **"Repouso" = 60–90 s depois de pronto, não regime.** As JVMs crescem com o tempo. O `identity`, por exemplo,
  vai de ~359 MB anon no próprio passo para ~515 MB 13 passos depois. O Δtotal de cada réplica inclui essa
  deriva dos vizinhos durante ~95 s, por isso fica um pouco acima do anon próprio.
- **Variação entre repetições.** As tabelas mostram a mediana. Uma JVM pode variar bastante de uma rep para outra:
  o `identity`, no próprio passo, deu 351, 429 e 359 MB anon. Os valores por rep estão nos CSVs.
- **CPU ociosa inclui os healthchecks.** O caso do RabbitMQ está descrito acima. Nos outros containers, os
  healthchecks são baratos: TCP via bash nos Java, `pg_isready` e afins na infra.
- **Primeira subida × réplica.** A primeira subida paga trabalho que a réplica não paga: init do banco e a
  chave RSA do identity no volume.
- **Tempo até pronto.**
  - O "pronto" da infra é o 1º healthcheck `healthy`, quantizado pelo intervalo do healthcheck (~6,5 s).
  - Nos Java, o polling no Windows dá degraus de ~1,5 s. Para o boot de um Java, o `JVM start` é a medida fina.
- **Slim do `admission`.** Foi gerada com a sonda incompleta (#210: o worker AMQP não foi exercitado). Ela sobe e
  fica pronta sem erro de classe, o que basta para esta medição. Não está validada sob uso.
- **Bug corrigido durante a série.** O prazo de espera do script arredondava o epoch (awk `%.6g`) e abortava
  algumas repetições na hora. A correção mudou só o prazo, não a medição. As duas tentativas abortadas estão em
  `brutos/descartados/`, e o histórico está no manifesto.

## Tabelas completas

Geradas por `carga/consumo/analisar-consumo.py` (o `resumo.md` da pasta de resultados). Mediana de 3 reps em cada fase.

### Microsserviços: custo de subir cada container (na ordem das dependências)

| passo | container novo | pronto (s) | JVM start (s) | CPU boot (CPU-s) | CPU ociosa (% núcleo) | anon (MB) | mem (MB) | Δtotal anon (MB) | % do bloco (anon) |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | db | 6,6 | – | 1,6 | 0,26 | 7 | 136 | 7 | 0,2% |
| 2 | supabase-pooler | 6,6 | – | 11,0 | 0,94 | 219 | 356 | 229 | 7,4% |
| 3 | redpanda | 6,4 | – | 0,2 | 0,63 | 102 | 118 | 103 | 3,4% |
| 4 | redis | 6,4 | – | 0,1 | 0,63 | 3 | 6 | 4 | 0,1% |
| 5 | rabbitmq | 6,4 | – | 7,2 | 46,87 | 65 | 147 | 65 | 2,2% |
| 6 | mailpit | 1,6 | – | 0,1 | 0,43 | 7 | 35 | 1 | 0,2% |
| 7 | identity | 4,9 | 3,00 | 13,7 | 2,31 | 359 | 530 | 366 | 12,1% |
| 8 | catalog | 3,4 | 2,08 | 10,6 | 2,18 | 310 | 474 | 328 | 10,4% |
| 9 | stock | 3,5 | 2,20 | 10,9 | 0,97 | 313 | 476 | 342 | 10,6% |
| 10 | reservation | 4,9 | 2,68 | 13,5 | 2,55 | 436 | 607 | 459 | 14,7% |
| 11 | admission | 5,0 | 2,73 | 12,2 | 0,68 | 338 | 499 | 380 | 11,4% |
| 12 | notification | 3,5 | 1,86 | 6,4 | 0,86 | 208 | 364 | 250 | 7,0% |
| 13 | backend | 5,0 | 3,54 | 15,9 | 0,70 | 391 | 588 | 445 | 13,2% |
| 14 | frontend | 6,5 | – | 0,1 | 0,37 | 11 | 24 | 17 | 0,4% |
| 15 | identity+1 | 4,8 | 2,62 | 12,7 | 2,13 | 340 | 345 | 368 | 11,5% |
| 16 | catalog+1 | 3,4 | 2,35 | 12,2 | 2,03 | 329 | 333 | 357 | 11,1% |
| 17 | reservation+1 | 4,8 | 2,66 | 12,3 | 2,54 | 419 | 424 | 452 | 14,1% |
| 18 | admission+1 | 4,8 | 2,81 | 13,3 | 0,67 | 350 | 355 | 424 | 11,8% |
| 19 | notification+1 | 3,4 | 1,63 | 6,6 | 0,93 | 220 | 223 | 272 | 7,4% |
| 20 | backend+1 | 4,9 | 3,60 | 17,3 | 0,72 | 429 | 433 | 464 | 14,5% |

### Monólito pré-#32: custo de subir cada container

| passo | container novo | pronto (s) | JVM start (s) | CPU boot (CPU-s) | CPU ociosa (% núcleo) | anon (MB) | mem (MB) | Δtotal anon (MB) | % do bloco (anon) |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | db | 6,6 | – | 1,6 | 0,26 | 7 | 190 | 7 | 0,9% |
| 2 | supabase-pooler | 6,6 | – | 11,0 | 0,97 | 217 | 384 | 228 | 28,1% |
| 3 | redpanda | 6,4 | – | 0,2 | 0,63 | 102 | 220 | 102 | 13,1% |
| 4 | backend | 4,9 | 3,83 | 16,3 | 2,01 | 439 | 472 | 446 | 56,8% |
| 5 | backend+1 | 4,7 | 3,69 | 16,8 | 2,05 | 438 | 560 | 442 | 56,6% |

### Bloco inicial (1 instância de cada; sem mailpit e frontend)

| bloco | containers | subida sequencial (s) | CPU boot (CPU-s) | CPU ociosa (% núcleo) | anon (MB) | dos quais infra (MB) | mem (MB) | VM usada (MB) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| microsserviços | 12 | 62,6 | 103,3 | 60,9 | 2.966 | 396 | 4.511 | 5.004 |
| monólito | 4 | 24,5 | 29,1 | 6,0 | 774 | 326 | 1.012 | 2.235 |

Razão microsserviços ÷ monólito: anon 3,83×, CPU de boot 3,55×, CPU ociosa 10,11×, subida sequencial 2,56×.

### Microsserviços: +1 instância de cada serviço, em % do bloco

| +1 instância | anon próprio (MB) | % do bloco (anon) | Δtotal anon (MB) | % do bloco (Δtotal) | CPU boot (CPU-s) | % do boot do bloco | CPU ociosa (% núcleo) | % da CPU ociosa do bloco | mem própria (MB) | % do bloco (mem) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| identity+1 | 340 | 11,5% | 368 | 12,4% | 12,7 | 12,3% | 2,13 | 3,5% | 345 | 7,7% |
| catalog+1 | 329 | 11,1% | 357 | 12,0% | 12,2 | 11,8% | 2,03 | 3,3% | 333 | 7,4% |
| reservation+1 | 419 | 14,1% | 452 | 15,2% | 12,3 | 11,9% | 2,54 | 4,2% | 424 | 9,4% |
| admission+1 | 350 | 11,8% | 424 | 14,3% | 13,3 | 12,9% | 0,67 | 1,1% | 355 | 7,9% |
| notification+1 | 220 | 7,4% | 272 | 9,2% | 6,6 | 6,4% | 0,93 | 1,5% | 223 | 4,9% |
| backend+1 | 429 | 14,5% | 464 | 15,6% | 17,3 | 16,7% | 0,72 | 1,2% | 433 | 9,6% |

### Monólito: +1 instância, em % do bloco

| +1 instância | anon próprio (MB) | % do bloco (anon) | Δtotal anon (MB) | % do bloco (Δtotal) | CPU boot (CPU-s) | % do boot do bloco | CPU ociosa (% núcleo) | % da CPU ociosa do bloco | mem própria (MB) | % do bloco (mem) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| backend+1 | 438 | 56,6% | 442 | 57,1% | 16,8 | 57,7% | 2,05 | 34,1% | 560 | 55,3% |

## Reproduzir

Em `Projeto/`, com as imagens do manifesto já construídas:

```
for r in 1 2 3; do ./carga/consumo/medir-consumo.sh servicos $r carga/results/12-consumo-subida/brutos; sleep 60; done
MONO_DIR=<worktree em 2980675, formato C:/…>/Projeto; export MONO_DIR
for r in 1 2 3; do ./carga/consumo/medir-consumo.sh monolito $r carga/results/12-consumo-subida/brutos; sleep 60; done
python carga/consumo/analisar-consumo.py carga/results/12-consumo-subida/brutos > carga/results/12-consumo-subida/resumo.md
```

Cada repetição de `servicos` leva ~36 min, e cada uma de `monolito`, ~10 min.

## Arquivos (no repositório do projeto)

Em `Projeto/carga/results/12-consumo-subida/`:

- `brutos/servicos-rep{1,2,3}.csv` e `brutos/monolito-rep{1,2,3}.csv`: formato longo, uma linha por container por
  passo. A linha `VM` é a memória usada pela VM do Docker.
- `brutos/*.log`: logs das execuções.
- `brutos/descartados/`: as tentativas abortadas pelo bug do prazo.
- `resumo.md`: as tabelas, geradas pelo script.
- `manifesto.txt`: imagens, commits e hashes.

## Somatória: comparativo direto

Os quatro cenários lado a lado. "+1" quer dizer uma instância a mais **de cada serviço que escala**. No monólito,
isso é 1 réplica do `backend`. Nos microsserviços, são 6 réplicas: `identity`, `catalog`, `reservation`,
`admission`, `notification` e `backend` (o `stock` fica fixo em 1, #231). Os blocos são os das tabelas acima, sem
o mailpit e o frontend.

| | Monólito | Microsserviços | MS ÷ Mono | Monólito +1 | Microsserviços +1 | MS+1 ÷ Mono+1 |
|---|---:|---:|---:|---:|---:|---:|
| Containers | 4 | 12 | 3,0× | 5 | 18 | 3,6× |
| Memória privada (anon) | 774 MB | 2.966 MB | 3,8× | 1.216 MB | 5.303 MB | 4,4× |
| Memória total (mem) | 1.012 MB | 4.511 MB | 4,5× | 1.572 MB | 6.624 MB | 4,2× |
| CPU de boot | 29,1 CPU-s | 103,3 CPU-s | 3,5× | 45,9 CPU-s | 177,7 CPU-s | 3,9× |
| CPU ociosa (% de 1 núcleo) | 6,0 % | 60,9 % | 10,2× | 8,1 % | 69,9 % | 8,7× |
| Subida sequencial | 24,5 s | 62,6 s | 2,6× | 29,2 s | 88,7 s | 3,0× |

**Quanto o +1 acrescenta a cada bloco:**

| | Monólito → Monólito +1 | Microsserviços → Microsserviços +1 |
|---|---:|---:|
| Containers | +1 | +6 |
| Memória privada (anon) | +442 MB (+57 %) | +2.337 MB (+79 %) |
| Memória total (mem) | +560 MB (+55 %) | +2.113 MB (+47 %) |
| CPU de boot | +16,8 CPU-s (+58 %) | +74,4 CPU-s (+72 %) |
| CPU ociosa | +2,1 pontos (+34 %) | +9,0 pontos (+15 %) |
| Subida sequencial | +4,7 s (+19 %) | +26,1 s (+42 %) |

Como os valores do +1 foram somados:

- **anon:** o bloco mais o Δtotal de anon de cada réplica, ou seja, quanto o project inteiro cresceu em cada
  passo. Isso inclui a deriva dos vizinhos (ver Ressalvas). Só pelo anon próprio das réplicas, daria 1.212 MB e
  5.053 MB (4,2×).
- **mem, CPU de boot, CPU ociosa e subida:** o bloco mais o valor próprio de cada réplica nova. O CSV não tem um
  Δtotal de `mem`.
- **CPU ociosa:** soma só a CPU das réplicas. A CPU que os vizinhos passam a gastar a mais (no monólito, o
  `supabase-pooler` sobe de ~2,1 % para ~2,7–3,0 % com a 2ª réplica) não entra. Por isso, os dois "+1" estão um
  pouco subestimados nessa linha.
- **Subida sequencial:** soma os "pronto", supondo que um container sobe depois do outro, como o script faz. Uma
  subida em paralelo seria mais curta.

Na leitura direta, os microsserviços custam cerca de 4× a memória e 3,5–4× a CPU de boot do monólito, com ou sem
o +1. Escalar tudo em +1 pesa mais em valor absoluto nos microsserviços (+2,3 GB contra +0,4 GB), porque são 6
JVMs contra 1. Para crescer só o gargalo, porém, basta replicar um serviço, a 220–430 MB cada (7–15 % do bloco),
enquanto o monólito sempre replica o app inteiro (57 % do bloco).

## Continuação

A [etapa 13](/testes/consumo-subida/subida-paralela) sobe o mesmo bloco de uma vez, em vez de um container por vez,
e mede o tempo até a stack ficar pronta e a disputa de CPU entre as JVMs.

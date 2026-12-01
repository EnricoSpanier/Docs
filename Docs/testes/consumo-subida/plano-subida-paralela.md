# Plano da etapa 13: subida em paralelo, microsserviços × monólito

**Situação:** plano executado; os resultados estão na [etapa 13](/testes/consumo-subida/subida-paralela). Complementa a [etapa 12](/testes/consumo-subida/consumo-subida), que sobe
um container por vez.

## Pergunta

A etapa 12 mediu o custo de cada container isolado. Num deploy real, a stack sobe de uma vez
(`docker compose up -d --wait`), e as JVMs disputam a CPU. Este teste responde:

1. **Quanto tempo leva para a stack inteira ficar pronta**, nos microsserviços e no monólito?
2. **Quanto a disputa por CPU atrasa cada JVM**, comparando o `JVM start` de cada uma com o da etapa 12?
3. **Qual é o pico de CPU da subida** e quantos CPU-s ela gasta no total?
4. **Quanto tempo leva para subir +1 de cada serviço ao mesmo tempo** (escala), e quanto isso atrasa?

## Hipóteses (para conferir, não para confirmar)

- **H1: o tempo total cai muito em relação à subida sequencial (62,6 s), mas não chega à soma dos boots.** O
  limite é a cadeia de dependências: `db` healthy → `supabase-pooler` healthy → serviços → `backend` →
  `frontend`. Cada elo espera o healthcheck do anterior (~5–6,5 s de intervalo na infra). Esperado nos
  microsserviços: ~25–40 s. No monólito, a cadeia é quase a mesma, então: ~20–25 s.
- **H2: as JVMs dos microsserviços sobem mais devagar em paralelo.** Na etapa 12, os 7 Java gastam ~85 CPU-s para
  subir, cada um usando ~4 núcleos por ~3 s. Juntos, isso pede ~28 núcleos, e a VM tem 16 vCPU. Na melhor
  hipótese, ~85 CPU-s ÷ 16 ≈ 5,3 s. Esperado: `JVM start` de 2–3,5 s (etapa 12) para ~5–8 s. No monólito, com 1
  JVM, quase sem mudança.
- **H3: os CPU-s totais de boot ficam iguais ou um pouco acima da etapa 12**, por causa da disputa (mais troca de
  contexto e JIT competindo). Uma queda grande indicaria erro de medição.
- **H4: o repouso não muda.** Depois do assentamento, memória e CPU ociosa do bloco devem bater com a etapa 12
  (±10 %). Isso serve de checagem de sanidade.

## Desenho

**Fases** (num project compose isolado, como na etapa 12):

| Fase | O que sobe junto | Depois |
|---|---|---|
| `servicos-paralelo` | o bloco inteiro de uma vez: infra + 7 Java (+ mailpit e frontend, que ficam fora dos totais) | +1 de `identity`, `catalog`, `reservation`, `admission`, `notification` e `backend`, **todos ao mesmo tempo** |
| `monolito-paralelo` | `db`, `supabase-pooler`, `redpanda` e `backend` de uma vez | +1 `backend` (é igual ao sequencial; serve de controle) |

**Cada repetição** (fresca, `down -v` no começo e no fim):

1. `t0` e `up -d --wait` do bloco. O `depends_on` do compose segue valendo; "paralelo" quer dizer que o compose
   decide a ordem, e não o script.
2. Assentar 60 s e medir 30 s (igual à etapa 12) → repouso do bloco.
3. `t1` e `up -d --wait --scale` com +1 de cada serviço, de uma vez.
4. Assentar 60 s e medir 30 s → repouso do bloco +1.

**Repetições:** 1 de aquecimento (descartada) + 5 válidas por fase, **alternando as fases** (S, M, S, M…) para
espalhar a deriva do host. Serão 5 em vez das 3 da etapa 12, porque o paralelo varia mais (agendador da CPU).

**Mesmas condições da etapa 12:** as mesmas imagens (IDs do `manifesto.txt` da etapa 12), o mesmo host, Docker
Desktop sem mais nada rodando, e o mesmo amostrador de cgroup. Rode a medição do vazio só no começo de cada fase.

## Medidas

| Medida | Como | Nota |
|---|---|---|
| Tempo até tudo pronto (`T_bloco`, `T_+1`) | relógio de parede em volta do `up -d --wait` | quantizado pelo healthcheck; ver a linha abaixo |
| Pronto de cada container (relativo a `t0`) | `docker events --filter type=container --format '{{.TimeNano}} {{.Actor.Attributes.name}} {{.Status}}'` em segundo plano, pegando `start` e `health_status: healthy` | timestamp do daemon, em ns; evita o polling de ~1,5 s do Windows |
| `JVM start` de cada Java | o "Started … in N s" do log, como na etapa 12 | a medida fina da H2 |
| Caminho crítico | a ordem e os tempos de `start` e `healthy`, por container | mostra onde a cadeia espera healthcheck |
| CPU durante a subida | o amostrador lê o `usage_usec` de todos os cgroups do project **a cada 0,5 s**, de `t0` até tudo pronto + 10 s | série temporal → pico (núcleos), média e CPU-s totais |
| CPU de toda a VM | `cpu.stat` do cgroup raiz, na mesma série | pega o `dockerd` e o resto, fora dos containers |
| CPU de boot de cada container | `usage_usec` no instante do `healthy` | compara com o `cpu_boot` da etapa 12 |
| Repouso (CPU ociosa, `mem`, `anon`) | igual à etapa 12: 60 s de assentamento, 30 s de janela, amostra a cada 2 s, mediana | checagem da H4 |
| Reinícios | `RestartCount` de cada container no fim | tem que ser 0 |

## Mudanças no kit (`Projeto/carga/consumo/`)

1. **`medir-consumo.sh`:** um modo novo `paralelo`, ou um script irmão `medir-subida-paralela.sh` que reaproveita
   as funções do amostrador. Esboço:

   ```bash
   docker events --since "$(date +%s)" --filter "label=com.docker.compose.project=$P" \
     --format '{{.TimeNano}},{{.Actor.Attributes.name}},{{.Status}}' > "$OUT/eventos-rep$R.csv" &
   EV=$!
   amostrar_serie 0.5 > "$OUT/serie-cpu-rep$R.csv" &   # usage_usec de cada cgroup + cgroup raiz
   SER=$!
   t0=$(date +%s.%N)
   docker compose -p "$P" up -d --wait $SERVICOS_DO_BLOCO
   t_bloco=$(echo "$(date +%s.%N) - $t0" | bc)
   sleep 10; kill $SER
   assentar_e_medir 60 30 bloco               # igual à etapa 12
   # +1 de cada serviço, de uma vez
   amostrar_serie 0.5 > "$OUT/serie-cpu-mais1-rep$R.csv" & SER=$!
   t1=$(date +%s.%N)
   docker compose -p "$P" up -d --wait --no-recreate \
     --scale identity=2 --scale catalog=2 --scale reservation=2 \
     --scale admission=2 --scale notification=2 --scale backend=2
   t_mais1=$(echo "$(date +%s.%N) - $t1" | bc)
   sleep 10; kill $SER
   assentar_e_medir 60 30 mais1
   kill $EV
   ```

   Os containers `stock-seek` e `notification-seek` (one-shot) entram no `up` como na etapa 12. Registre o
   tempo deles, mas deixe-os fora dos totais.
2. **Saída:** `paralelo-<fase>-rep<N>.csv` no mesmo formato longo da etapa 12, mais `eventos-*.csv` e
   `serie-cpu-*.csv`.
3. **`analisar-paralelo.py`:** gera o `resumo.md` com as tabelas abaixo (mediana de 5 reps, e mín–máx).

## Tabelas do resultado

1. **Bloco:** `T_bloco`, pico de CPU (núcleos), CPU-s até pronto, e o repouso, para MS e Mono, com a razão. Ao
   lado, os valores sequenciais da etapa 12.
2. **+1:** o mesmo, para `T_+1`.
3. **Por Java:** `JVM start` no sequencial (etapa 12) × no paralelo, e o fator de atraso.
4. **Caminho crítico:** a linha do tempo de `start` → `healthy` de cada container, numa rep típica (gráfico de
   barras horizontais).
5. **Curva de CPU:** núcleos × tempo durante a subida, uma curva por fase (mediana das reps).

## Critérios de validade

- **Rep válida:** todos os containers ficam `healthy` em até 300 s, com `RestartCount` = 0 e sem erro de
  classe ou de conexão nos logs. Se algo falhar, a rep vai para `brutos/descartados/` com o motivo, e é feita
  outra.
- **Sanidade (H4):** o repouso do bloco fica a ±10 % da etapa 12 (`anon` 2.966 / 774 MB). Se ficar fora, investigue
  antes de seguir.
- **Host:** sem nenhum outro container, e sem build ou atualização do Windows durante a série.

## Ressalvas já conhecidas

- **Healthcheck do RabbitMQ:** o mesmo da etapa 12 (sobe uma VM Erlang a cada 5 s). Ele pesa na CPU da subida
  também, então mantenha-o como está, para comparar com a etapa 12, e registre-o como ressalva.
- **`--wait` mede até o último healthcheck,** não até a última JVM pronta. A diferença (até um intervalo de
  healthcheck) aparece no caminho crítico pelos eventos.
- **Slim do `admission`:** a mesma ressalva da etapa 12 (#210).

## Tempo estimado

| Fase | Por rep | Reps (1 + 5) | Total |
|---|---:|---:|---:|
| `servicos-paralelo` | ~5 min (down, up ~40–70 s, 90 s de repouso, +1 ~15 s, 90 s de repouso, down) | 6 | ~30 min |
| `monolito-paralelo` | ~4 min | 6 | ~24 min |
| vazio (uma vez por fase) | 1,5 min | 2 | ~3 min |
| **Total de máquina** | | | **~1 h** |

A estimativa anterior de 45–50 min não contava com as 5 reps válidas, a de aquecimento e o vazio. Escrever o modo
`paralelo` e a análise é trabalho à parte.

## Entregáveis

- `Projeto/carga/results/13-subida-paralela/`: `brutos/` (CSVs, eventos, séries, logs), `resumo.md` e
  `manifesto.txt`.
- Nas docs: `Docs/testes/consumo-subida/13-subida-paralela.md`, linhas novas em `etapas.md` e `index.md`, e a
  somatória da etapa 12 ganhando as colunas do paralelo.

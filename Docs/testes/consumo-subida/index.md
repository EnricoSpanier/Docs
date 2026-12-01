# Consumo de subida: microsserviços × monólito

**Configuração:** Stack de microsserviços atual (imagens slim da `main`, `c09abf0`) contra o monólito pré-#32 (`2980675`), no Docker Desktop do PC host, sem carga.

Quanto custa subir cada container, o bloco inicial inteiro e cada instância a mais. Mediana de 3 repetições por fase, medida em 2026-11-22. Em repouso, o bloco de microsserviços (12 containers) usa 2.966 MB de memória privada, contra 774 MB do monólito (4 containers), uma razão de 3,8×. Subir o bloco gasta 103 CPU-s contra 29 (3,5×). Uma instância a mais custa parecido nos dois lados, uma JVM Spring de 330 a 440 MB. A diferença está no percentual: a réplica do monólito equivale a 57 % do bloco, e a de um microsserviço fica entre 7 e 15 %. A CPU ociosa dos microsserviços (61 % de um núcleo) vem quase toda do healthcheck do RabbitMQ.

## Páginas

- [12-consumo-subida — microsserviços × monólito](/testes/consumo-subida/consumo-subida)
- [Plano: subida em paralelo (etapa 13, não executado)](/testes/consumo-subida/plano-subida-paralela)

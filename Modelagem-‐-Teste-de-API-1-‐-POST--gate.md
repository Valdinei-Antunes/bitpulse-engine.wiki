Modelagem de Teste de API — Particionamento de Equivalência


PARTIÇÕES DE EQUIVALÊNCIA

P1 — Porta válida e entradas válidas
Descrição: Gate dentro do conjunto AND, OR, NOT ou XOR e entradas A e B iguais a 0 ou 1.
Resultado esperado: 200 OK com saída calculada.

P2 — Porta inválida
Descrição: Gate fora do conjunto permitido, como NAND.
Resultado esperado: 400 — Porta lógica inválida.

P3 — Entrada A inválida
Descrição: Valor de A diferente de 0 ou 1, como 5.
Resultado esperado: 400 — Entrada A inválida.

P4 — Entrada B inválida
Descrição: Valor de B diferente de 0 ou 1, como 5.
Resultado esperado: 400 — Entrada B inválida.

CASOS DE TESTE

CT01 — Partição P1: Porta válida com saída 1

Entrada:
gate = AND
a = 1
b = 1

Resultado esperado:
200 OK — saída: 1

CT02 — Partição P1: Porta válida com saída 0

Entrada:
gate = AND
a = 1
b = 0

Resultado esperado:
200 OK — saída: 0

CT03 — Partição P2: Porta inválida

Entrada:
gate = NAND
a = 1
b = 1

Resultado esperado:
400 — Porta lógica inválida

CT04 — Partição P3: Entrada A inválida

Entrada:
gate = AND
a = 5
b = 1

Resultado esperado:
400 — Entrada A inválida. Use 0 ou 1.

CT05 — Partição P4: Entrada B inválida

Entrada:
gate = AND
a = 1
b = 5

Resultado esperado:
400 — Entrada B inválida. Use 0 ou 1.
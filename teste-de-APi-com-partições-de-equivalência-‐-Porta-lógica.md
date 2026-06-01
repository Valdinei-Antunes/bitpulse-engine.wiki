Endpoint - POST /gate

Partições:

P1 - Porta válida e entradas válidas
Descrição: Gate dentro do conjunto AND, OR, NOT ou XOR e entradas A e B iguais a 0 ou 1.
Resultado: 200 OK com a saída calculada

P2 — Porta inválida
Descrição: Gate fora do conjunto permitido, como NAND.
Resultado esperado: 400 — Porta lógica inválida.

P3 — Entrada A inválida
Descrição: Valor de A diferente de 0 ou 1, como 5.
Resultado esperado: 400 — Entrada A inválida.

P4 — Entrada B inválida
Descrição: Valor de B diferente de 0 ou 1, como 5.
Resultado esperado: 400 — Entrada B inválida.


Casos de Teste


CT1 - Porta válida com saída 1

{
gate: "AND"
entrada: "a": 1, "b": 1
saída: 1
}

CT2 - Porta válida com saída 0

{
gate: "AND"
entrada: "a": 1, "b": 0
saída: 0
}

CT3 - Porta inválida

{
gate: "NAND"
entrada: "a": 1, "b": 1
resultado esperado: 400 - Porta lógica inválida
}

CT4 - Entrada A inválida

{
gate: "AND"
entrada: "a": 5, "b": 1
resultado esperado: 400 - Entrada A inválida. Use 0 ou 1.
}

CT5 - Entrada B inválida

{
gate: "AND"
entrada: "a": 1, "b": 5
resultado esperado: 400 - Entrada B inválida. Use 0 ou 1.
}
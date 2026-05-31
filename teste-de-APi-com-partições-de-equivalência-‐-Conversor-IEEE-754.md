# Endpoint - POST /IEEE754

# Partições

P1 — Valor decimal positivo válido
Descrição: Número decimal positivo informado corretamente.
Resultado esperado: 200 OK com representação IEEE 754.


P2 — Valor decimal negativo válido
Descrição: Número decimal negativo informado corretamente.
Resultado esperado: 200 OK com sinal igual a 1 na representação IEEE 754.


P3 — Valor ausente
Descrição: Campo valor não informado na requisição.
Resultado esperado: 400 — Campo valor é obrigatório.


P4 — Valor não numérico
Descrição: Campo valor preenchido com texto ou valor não numérico.
Resultado esperado: 400 — Valor inválido.


CASOS DE TESTE

CT1 — Decimal positivo válido

{
"valor": 0.5
}

Resultado esperado: Conversão válida


CT2 — Decimal negativo válido

{
"valor": -0.5
}

Resultado esperado: Conversão válida 


CT3 — Valor ausente

{
"valor": null
}

Resultado esperado: conversão invalida, precisa de um valor


CT4 — Valor não numérico

{
"valor": "abc"
}

Resultado esperado: Conversão invalida, precisa de um valor numérico.





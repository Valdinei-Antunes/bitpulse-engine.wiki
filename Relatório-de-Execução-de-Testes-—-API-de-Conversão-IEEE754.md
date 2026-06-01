# Endpoint testado

POST /IEEE754

## Ambiente de Testes

Ferramenta: Postman
Ambiente: Local (localhost)
Base URL: http://localhost:3000
Data de execução: 31/05/2026


## Casos de Teste e Evidências

CT01 — Conversão com número decimal positivo válido
Resultado esperado: 200 OK — Sucesso
Resultado obtido: 200 OK — Sucesso
Status: Aprovado

Evidência (Response Body - Postman):

{
    "status": "sucesso",
    "valor": 0.5,
    "ieee754": {
        "sinal": "0",
        "expoente": "01111110",
        "mantissa": "00000000000000000000000",
        "binario32": "00111111000000000000000000000000"
    },
    "timestamp": "2026-05-31T18:10:53.058Z"
}


CT02 - Conversão com número decimal negativo válido
Resultado esperado: 200 OK — Sucesso
Resultado obtido: 200 OK — Sucesso
Status: Aprovado


Evidência (Response Body - Postman):

{
    "status": "sucesso",
    "valor": -0.5,
    "ieee754": {
        "sinal": "1",
        "expoente": "01111110",
        "mantissa": "00000000000000000000000",
        "binario32": "10111111000000000000000000000000"
    },
    "timestamp": "2026-05-31T18:13:04.862Z"
}


CT03 - Conversão com valor nulo
Resultado esperado: 400 BAD REQUEST — Erro
Resultado obtido: 400 BAD REQUEST - Erro
Status: Aprovado


Evidência (Response Body - Postman):

{
    "status": "erro",
    "mensagem": "Campo valor é obrigatório",
    "codigoErro": "VALOR_AUSENTE",
    "timestamp": "2026-05-31T18:14:24.301Z"
}


CT04 - Conversão com algum valor que não é decimal
Resultado esperado: 400 BAD REQUEST — Erro
Resultado obtido: 400 BAD REQUEST - Erro
Status: Aprovado


Evidência (Response Body - Postman):

{
    "status": "erro",
    "mensagem": "Valor inválido. Informe um número decimal.",
    "codigoErro": "VALOR_INVALIDO",
    "timestamp": "2026-05-31T18:15:16.582Z"
}


## Resultados

Total de testes: 4
Aprovados: 4
Reprovados: 0
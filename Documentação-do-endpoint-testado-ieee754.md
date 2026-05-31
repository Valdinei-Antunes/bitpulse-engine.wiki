# Endpoint: POST /ieee754

Descrição: Endpoint que recebe um valor decimal, faz sua coversão para o padrão ieee754 de 32 bits e retorna a sua representação completa com sinal, expoente, mantissa e valor binario.

Headers: Content-Type: application/json

# Body

{
 "valor": decimal
}


# Respostas

200 OK - Sucesso

{
    "status": "sucesso",
    "valor": 0.5,
    "ieee754": {
        "sinal": "0",
        "expoente": "01111110",
        "mantissa": "00000000000000000000000",
        "binario32": "00111111000000000000000000000000"
    },
    "timestamp": "2026-05-31T16:42:17.216Z"


 200 OK - Sucesso

{
    "status": "sucesso",
    "valor": -0.5,
    "ieee754": {
        "sinal": "1",
        "expoente": "01111110",
        "mantissa": "00000000000000000000000",
        "binario32": "10111111000000000000000000000000"
    },
    "timestamp": "2026-05-31T16:43:23.853Z"


400 BAD REQUEST - Erro, campo valor é obrigatório

{
    "status": "erro",
    "mensagem": "Campo valor é obrigatório",
    "codigoErro": "VALOR_AUSENTE",
    "timestamp": "2026-05-31T16:46:15.847Z"
}

400 BAD REQUEST - Erro, valor inválido. Informe um número decimal

{
    "status": "erro",
    "mensagem": "Valor inválido. Informe um número decimal.",
    "codigoErro": "VALOR_INVALIDO",
    "timestamp": "2026-05-31T16:48:44.272Z"
}
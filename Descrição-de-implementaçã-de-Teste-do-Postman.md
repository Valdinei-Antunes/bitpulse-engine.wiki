Documentação da API - Porta Lógica Digital

Endpoint: POST /gate

Descrição: Simula o comportamento uma porta lógica digital


# Requisição

Headers:

Content-Type: application/json


# Body

{ 
"gate": "AND", 
"a": 1, 
"b": 0 
}


# Respostas

200 OK - SUCESSO

{
    "status": "sucesso",
    "gate": "AND",
    "entradas": {
        "a": 1,
        "b": 0
    },
    "saida": 0,
    "timestamp": "2026-05-31T15:34:32.238Z"
}


400 BAD REQUEST - Porta invalida

{
    "status": "erro",
    "mensagem": "Porta lógica inválida",
    "codigoErro": "GATE_INVALIDA",
    "timestamp": "2026-05-31T15:47:14.775Z"
}


400 BAD REQUEST - Entrada A invalida

{
    "status": "erro",
    "mensagem": "Entrada A inválida. Use 0 ou 1.",
    "codigoErro": "ENTRADA_A_INVALIDA",
    "timestamp": "2026-05-31T15:48:13.486Z"
}


400 BAD REQUEST - Entrada B invalida

{
    "status": "erro",
    "mensagem": "Entrada B inválida. Use 0 ou 1.",
    "codigoErro": "ENTRADA_B_INVALIDA",
    "timestamp": "2026-05-31T15:49:19.146Z"
}
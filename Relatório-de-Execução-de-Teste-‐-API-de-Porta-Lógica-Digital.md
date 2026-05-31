# Endpoint testado

POST /gate

# Ambiente de testes

Ferramenta: Postman
Ambiente: Local (localhost)
Base URL: http://localhost:3000/
Data de execução: 31/05/2026


## Casos de Teste e Evidências

## CT01 - Porta válida e entradas válidas

Resultado esperado: 200 OK — Sucesso
Resultado obtido: 200 OK — Sucesso
Status: Aprovado

Evidência (Response Body - Postman)

{
    "status": "sucesso",
    "gate": "AND",
    "entradas": {
        "a": 0,
        "b": 1
    },
    "saida": 0,
    "timestamp": "2026-05-31T15:57:18.760Z"
}


## CT02 - Porta invalida

Resultado esperado: 400 BAD REQUEST — Erro
Resultado obtido: 400 BAD REQUEST - Erro
Status: Aprovado

{
    "status": "erro",
    "mensagem": "Porta lógica inválida",
    "codigoErro": "GATE_INVALIDA",
    "timestamp": "2026-05-31T15:59:49.716Z"
}


## CT03 - Entrada A invalida

Resultado esperado: 400 BAD REQUEST - Erro
Resultado obtido: 400 BAD REQUEST - Erro
status: Aprovado


{
    "status": "erro",
    "mensagem": "Entrada A inválida. Use 0 ou 1.",
    "codigoErro": "ENTRADA_A_INVALIDA",
    "timestamp": "2026-05-31T16:01:14.519Z"
}


## CT04 - Entrada B invalida


Resultado esperado: 400 BAD REQUEST - Erro
Resultado obtido: 400 BAD REQUEST - Erro
status: Aprovado

{
    "status": "erro",
    "mensagem": "Entrada B inválida. Use 0 ou 1.",
    "codigoErro": "ENTRADA_B_INVALIDA",
    "timestamp": "2026-05-31T16:02:47.630Z"
}


# Resultados

Total de testes: 4
Aprovados: 4
Reprovados: 0
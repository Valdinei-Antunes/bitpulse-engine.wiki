# Endpoint: POST /gate

Descrição: Endpoint responsável por simular o comportamento de uma porta lógica. O usuário informa a porta desejada e os valores das entradas, e o sistema retorna a saída correspondente.

Headers: Content-Type: application/json

# Body

{ 
"gate": "String", 
"a": INT, 
"b": INT
}



# Respostas:

200 OK — Sucesso

{
  "status": "sucesso",
  "gate": "AND",
  "entradas": { "a": 1, "b": 1 },
  "saida": 1,
  "timestamp": "2026-05-31T03:20:36.564Z"
}


400 BAD REQUEST — Porta lógica inválida

{
  "status": "erro",
  "mensagem": "Porta lógica inválida",
  "codigoErro": "GATE_INVALIDA",
  "timestamp": "2026-05-31T03:20:36.564Z"
}


400 BAD REQUEST — Entrada A inválida

json{
  "status": "erro",
  "mensagem": "Entrada A inválida. Use 0 ou 1.",
  "codigoErro": "ENTRADA_A_INVALIDA",
  "timestamp": "2026-05-31T03:20:36.564Z"
}


400 BAD REQUEST — Entrada B inválida

{
  "status": "erro",
  "mensagem": "Entrada B inválida. Use 0 ou 1.",
  "codigoErro": "ENTRADA_B_INVALIDA",
  "timestamp": "2026-05-31T03:20:36.564Z"
}
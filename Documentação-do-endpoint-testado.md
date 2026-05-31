Endpoint: POST /gate

Descrição: Endpoint responsável por simular o comportamento de uma porta lógica. O usuário informa a porta desejada e os valores das entradas, e o sistema retorna a saída correspondente.


Exemplo de requisição:

json{
  "gate": "AND",
  "a": 1,
  "b": 1
}

Parâmetros:

Gate: AND,NOT,OR ou XOR
Entrada A: 0 ou 1
Entrada B: 0 ou 1

Respostas:

200 — Saída calculada com sucesso

json{
  "status": "sucesso",
  "gate": "AND",
  "entradas": { "a": 1, "b": 1 },
  "saida": 1,
  "timestamp": "2026-05-31T03:20:36.564Z"
}

400 — Porta lógica inválida

json{
  "status": "erro",
  "mensagem": "Porta lógica inválida",
  "codigoErro": "GATE_INVALIDA",
  "timestamp": "2026-05-31T03:20:36.564Z"
}

400 — Entrada A inválida

json{
  "status": "erro",
  "mensagem": "Entrada A inválida. Use 0 ou 1.",
  "codigoErro": "ENTRADA_A_INVALIDA",
  "timestamp": "2026-05-31T03:20:36.564Z"
}

400 — Entrada B inválida

json{
  "status": "erro",
  "mensagem": "Entrada B inválida. Use 0 ou 1.",
  "codigoErro": "ENTRADA_B_INVALIDA",
  "timestamp": "2026-05-31T03:20:36.564Z"
}
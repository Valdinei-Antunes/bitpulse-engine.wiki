# Implementação no Postman

Post http://localhost:3000/gate


# Configuração padrão da requisição

Headers:

Key: Content-type
Value: application/json

Autenticação: Não aplicavel


## Caso de teste 01 - Sucesso

Body (request):

{ 
"gate": "AND", 
"a": 1, 
"b": 0
}

Testes (Postman - Tests):

pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Saída deve ser 0", function () {
    var json = pm.response.json();
    pm.expect(json.saida).to.eql(0);
});

pm.test("Status deve ser sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
});


## Caso de teste 02 - Erro


Body (request):

{ 
"gate": "E", 
"a": 1, 
"b": 0
}


Testes (Postman - tests):

pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de porta inválida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Porta lógica inválida");
});


## Caso de teste 03 - Erro

Body (Request):

{ 
"gate": "AND", 
"a": 2, 
"b": 0
}

Testes (Postman - tests):

pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de entrada A inválida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Entrada A inválida. Use 0 ou 1.");
});


## Caso de teste 04 - Erro

{ 
"gate": "AND", 
"a": 1, 
"b": 2
}


Testes (Postman - tests):

pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de entrada B inválida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Entrada B inválida. Use 0 ou 1.");
});
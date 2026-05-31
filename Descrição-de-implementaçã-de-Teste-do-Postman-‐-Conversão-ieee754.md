# Implementação no Postman

Post http://localhost:3000/ieee754


# Configuração padrão da requisição

Headers:

Key: Content-type
Value: application/json

Autenticação: Não aplicavel


## Caso de teste 01 - Sucesso

Body (request):

{
"valor": 0.5
}

Testes (Postman - Tests):

pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Sinal deve ser 0 (positivo)", function () {
    var json = pm.response.json();
    pm.expect(json.ieee754.sinal).to.eql("0");
});

pm.test("Status deve ser sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
});

## Caso de teste 02 - Sucesso


Body (request):

{
"valor": -0.5
}


Testes (Postman - tests):


pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Sinal deve ser 1 (negativo)", function () {
    var json = pm.response.json();
    pm.expect(json.ieee754.sinal).to.eql("1");
});

## Caso de teste 03 - Erro

Body (Request):

{ 
"valor": null 
}

Testes (Postman - tests):

pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de valor ausente", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Campo valor é obrigatório");
});


## Caso de teste 04 - Erro

Body (Request):

{
"valor": "abc"
}


Testes (Postman - tests):


pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de valor inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Valor inválido. Informe um número decimal.");
});
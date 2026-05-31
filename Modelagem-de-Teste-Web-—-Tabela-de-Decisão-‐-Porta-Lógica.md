# Interface

## Tabela de decisão

<html>
<body>
<!--StartFragment-->
Condição / Regra | CT01 | CT02 | CT03 | CT04
-- | -- | -- | -- | --
R1 — Porta válida | S | N | S | S
R2 — Entrada A válida | S | S | N | S
R3 — Entrada B válida | S | S | S | N
Resultado esperado | Simulação Funcionando | Porta lógica com erro | Entrada A inválida | Entrada B inválida

<!--EndFragment-->
</body>
</html>

<img width="914" height="312" alt="image" src="https://github.com/user-attachments/assets/062ef04c-a4eb-4b23-8c57-632b026aa3c3" />



# Casos de Teste Derivados da Tabela de Decisão

## CT01 — Validação da Regra R1

Porta Lógica: AND
Entrada A: 1
Entrada B: 0

Resultado esperado: Porta lógica funcionando.

## CT02 — Validação da Regra R1

Porta Lógica: E
Entrada A: 1
Entrada B: 0

Resultado esperado: Erro na porta lógica.

## CT03 — Validação da Regra R2

Porta Lógica: AND
Entrada A: 2
Entrada B: 0

Resultado esperado: Entrada A inválida.

## CT04 — Validação da Regra R3

Porta Lógica: AND
Entrada A: 1
Entrada B: 2

Resultado esperado: Entrada B inválida.
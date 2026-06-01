# Relatório de Execução — Teste de Interface 1 - Simulador de Porta Lógica

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000 |
| Data de execução | 31/05/2026 |

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 — Porta lógica válida | Porta funcionando | Porta funcionando | Aprovado |
| CT02 — Porta lógica inválida | Porta com erro | Porta com erro | Aprovado |
| CT03 — Entrada A inválida | Entrada A inválida | Entrada A inválida | Aprovado |
| CT04 — Entrada B inválida | Entrada B inválida | Entrada B inválida | Aprovado |

---

## Arquivos de Evidência

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo | https://github.com/Valdinei-Antunes/bitpulse-engine/blob/master/report.html |
| log.html | Log detalhado | https://github.com/Valdinei-Antunes/bitpulse-engine/blob/master/log.html |
| output.xml | Resultado bruto | https://github.com/Valdinei-Antunes/bitpulse-engine/blob/master/output.xml |

---

## Comando de execução utilizado

robot testes/gate.robot

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

---


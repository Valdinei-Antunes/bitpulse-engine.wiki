# Relatório de Execução — Teste de Interface 1 - Simulador de Porta Lógica

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/gate |
| Data de execução | 31/05/2026 |

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 — Porta AND com entradas 1 e 1 | "saida": 1 | "saida": 1 | Aprovado |
| CT02 — Porta OR com entradas 0 e 0 | "saida": 0 | "saida": 0 | Aprovado |
| CT03 — Porta NOT com entrada 1 | "saida": 0 | "saida": 0 | Aprovado |
| CT04 — Porta XOR com entradas 1 e 1 | "saida": 0 | "saida": 0 | Aprovado |

---

## Arquivos de Evidência

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo | https://github.com/Valdinei-Antunes/bitpulse-engine/blob/master/testes/resultados/gate/report.html |
| log.html | Log detalhado | https://github.com/Valdinei-Antunes/bitpulse-engine/blob/master/testes/resultados/gate/log.html |
| output.xml | Resultado bruto | https://github.com/Valdinei-Antunes/bitpulse-engine/blob/master/testes/resultados/gate/output.xml |

---

## Comando de execução utilizado

robot --outputdir testes/resultados/gate testes/gate.robot

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |


# Relatório de Execução — Teste de Interface 2 - Conversor IEEE 754

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/IEEE754 |
| Data de execução | 31/05/2026 |

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 — Número positivo (0.5) | "sinal": "0" | "sinal": "0" | Aprovado |
| CT02 — Número negativo (-3.14) | "sinal": "1" | "sinal": "1" | Aprovado |
| CT03 — Valor zero (0) | "binario32": "00000000000000000000000000000000" | "binario32": "00000000000000000000000000000000" | Aprovado |

---

## Arquivos de Evidência

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo | [Abrir report.html](https://github.com/Valdinei-Antunes/bitpulse-engine/blob/master/testes/resultados/ieee754/report.html) |
| log.html | Log detalhado | [Abrir log.html](https://github.com/Valdinei-Antunes/bitpulse-engine/blob/master/testes/resultados/ieee754/log.html) |
| output.xml | Resultado bruto | [Abrir output.xml](https://github.com/Valdinei-Antunes/bitpulse-engine/blob/master/testes/resultados/ieee754/output.xml) |

---

## Comando de execução utilizado

robot --outputdir testes/resultados/ieee754 testes/ieee754.robot

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |


# Plano de Qualidade
## BitPulse Engine · ISO/IEC 25010

## 1. Introdução
O BitPulse Engine é uma plataforma para simulação de lógica digital e ensino de arquitetura de computadores. O sistema possui um sistema web para realizar as duas funções (simular porta digital e conversão de numeros decimais para o padrão IEEE754).

Este plano identifica os atributos de qualidade relevantes com base na ISO/IEC 25010, define metas mensuráveis para cada um e descreve como serão validados, incluindo métodos aplicáveis apenas em contexto profissional.

## 2. Atributos de qualidade relevantes
### 2.1 Identificação e justificativa
**Correção funcional**:
O sistema precisa produzir resultados corretos para todas as portas lógicas e conversões IEEE 754. Erros de cálculo comprometem diretamente o objetivo educacional da plataforma.

<br>

**Meta**: 100% dos casos de teste aprovados, sem divergência entre resultado esperado e obtido.

<br>

**Comportamento em termos de tempo**: A regra RdN1 exige propagação reativa imediata. O usuário não pode perceber atraso entre alterar uma entrada e ver a saída atualizada.

<br>

**Meta**: latência visual ≤ 30 ms (RF3); resposta da API ≤ 200 ms em localhost.

<br>

**Tolerância a falhas (confiabilidade)**: Entradas inválidas — portas inexistentes, valores fora de 0 ou 1, campos ausentes — não devem causar comportamento indeterminado. A regra RdN3 proíbe estados flutuantes.

<br>

**Meta**: 100% dos cenários de erro retornam HTTP 400 com código de erro padronizado.

<br>

**Adequação ao reconhecimento (usabilidade)**: O público-alvo inclui estudantes e professores (HdU1, HdU2). A interface deve ser compreensível sem necessidade de documentação prévia.

<br>

Meta: tarefa básica (simular porta AND) concluída em até 2 minutos sem suporte; feedbacks visuais de erro presentes para todas as entradas inválidas.

<br>

**Modularidade (manutenibilidade)**: O objetivo específico prevê um motor modular em Node.js. Adicionar uma nova porta ou funcionalidade não deve exigir alteração nos módulos existentes.

<br>

Meta: nova porta implementável sem modificar endpoints existentes; cobertura de testes ≥ 80% nos módulos de processamento lógico.

<br>

## 3. Metodologia de validação

### 3.1 Métricas utilizadas
**Taxa de aprovação de testes**: razão entre casos aprovados e total executado. Coletada nos relatórios do Postman e do Robot Framework. Atributos relacionados: correção funcional e tolerância a falhas.

<br>

**Tempo de resposta da API**: medido pelo campo "Time" do Postman e pelos logs do Robot Framework durante execução automatizada. Atributo relacionado: comportamento em termos de tempo.

<br>

**Cobertura de partições de equivalência**: verificação de que todas as partições (P1–P4 em ambos os endpoints) possuem ao menos um caso de teste associado e executado. Atributos relacionados: correção funcional e tolerância a falhas.

<br>

**Cobertura de tabela de decisão**: verificação de que cada regra da tabela de decisão (CT01–CT04 para /gate; CT01–CT03 para /ieee754) foi executada com resultado registrado. Atributo relacionado: correção funcional.

### 3.2 Ferramentas e procedimentos
**Postman**: utilizado para testes de API com scripts na aba Tests, validando status HTTP e campos do corpo da resposta, como json.ieee754.sinal e json.saida. Os resultados são registrados como evidência nos relatórios de execução.

<br>

Robot Framework + SeleniumLibrary: utilizado para testes de interface automatizados via Google Chrome em localhost. Comando de execução: robot --outputdir testes/resultados/[endpoint] testes/[endpoint].robot. Gera os artefatos report.html, log.html e output.xml.

## 4. Métodos aplicáveis apenas em cenário real
Os métodos a seguir são recomendáveis em um contexto profissional, mas não são viáveis de serem executados no âmbito desta disciplina.
Teste de carga e estresse: em produção, uma ferramenta como k6 ou Apache JMeter seria utilizada para simular múltiplos usuários simultâneos nos endpoints da API, validando o requisito RF3 (≤ 30 ms) sob carga real. No projeto da disciplina, o ambiente é exclusivamente localhost com usuário único, tornando esse tipo de teste desnecessário.

<br>

**Teste de usabilidade com usuários reais**: em um cenário real, sessões de observação com estudantes e professores sem orientação prévia seriam realizadas, coletando métricas como tempo de conclusão da primeira simulação e nível de satisfação pela escala SUS (System Usability Scale). No projeto, a usabilidade é verificada apenas pela presença dos feedbacks visuais de erro exigidos pela RdN3.

<br>

**Análise estática de código**: uma ferramenta como SonarQube integrada a um pipeline de CI/CD (ex.: GitHub Actions) monitoraria continuamente métricas de qualidade do código — cobertura de testes, complexidade ciclomática e duplicidade — a cada pull request. No projeto, a modularidade é avaliada apenas de forma estrutural e manual.

<br>

**Teste de segurança (DAST)**: com uma ferramenta como OWASP ZAP, os endpoints seriam escaneados em busca de vulnerabilidades como injeção de dados, ausência de rate limiting e exposição de informações internas em mensagens de erro. No escopo da disciplina, os testes cobrem apenas as entradas inválidas previstas, sem simulação de ataques.

## 5. Referências
ISO/IEC 25010:2011 — Systems and software quality models. Disponível em: https://iso25000.com/index.php/en/iso-25000-standards/iso-25010
Robot Framework Foundation — Robot Framework User Guide. Disponível em: https://robotframework.org/
Postman Inc. — Writing tests in Postman. Disponível em: https://learning.postman.com/docs/writing-scripts/test-scripts/
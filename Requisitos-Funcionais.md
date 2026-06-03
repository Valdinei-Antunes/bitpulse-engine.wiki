# Requisitos Funcionais (RF)

| ID | Classificação | Descrição (Foco no Sistema) | Ref. |
| :--- | :--- | :--- | :--- |
| **RF1** | Funcional | O sistema deve processar a saída lógica de portas básicas em tempo real. | RdN1 / HdU1 |
| **RF2** | Funcional | O sistema deve decompor números decimais para o formato binário IEEE 754. | HdU2 |
| **RF3** | Não Funcional | A latência visual da simulação não deve ultrapassar 30ms. | RdN1 |

---
## Critérios de Aceitação (Gherkin)

### RF1 - Processamento de Porta AND
**Cenário:** Validar porta com todas entradas em nível alto
  **Dado** que o sistema possui uma porta AND com duas entradas
  **Quando** o usuário define a Entrada A como "1" e a Entrada B como "1"
  **Então** o sistema deve atualizar a saída para "1".

### RF2 - Conversão IEEE 754
**Cenário:** Converter decimal simples
  **Dado** que o usuário insere o valor "0.5"
  **Quando** acionar a conversão
  **Então** o sistema deve exibir o sinal "0", expoente "01111110" e mantissa "000...".



<br>

<div align="center">

  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:111827,25:1F2937,50:0F4C81,75:2563EB,100:60A5FA&height=140&section=footer&text=BITPULSE%20ENGINE&fontSize=34&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Low-Level%20Logic%20Simulation%20Documentation&descAlignY=60&descSize=14"
    width="100%"
  />

  <br><br>

  <img src="https://img.shields.io/badge/PROJECT-BITPULSE_ENGINE-0A66C2?style=for-the-badge&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/STATUS-ONLINE-2EA043?style=for-the-badge&logo=dependabot&logoColor=white" />
  <img src="https://img.shields.io/badge/WIKI-STRUCTURED-6F42C1?style=for-the-badge&logo=bookstack&logoColor=white" />
  <img src="https://img.shields.io/badge/DOCS-TRACEABLE-F59E0B?style=for-the-badge&logo=readthedocs&logoColor=white" />

  <br><br>

  <table width="92%">
    <tr>
      <td align="center" width="20%">
        <a href="Home">
          <img src="https://img.shields.io/badge/⌂%20HOME-111827?style=for-the-badge&logoColor=white" />
        </a>
      </td>
      <td align="center" width="20%">
        <a href="Objetivos-Especificos">
          <img src="https://img.shields.io/badge/◎%20OBJETIVOS-111827?style=for-the-badge&logoColor=white" />
        </a>
      </td>
      <td align="center" width="20%">
        <a href="Regras-de-Negocio">
          <img src="https://img.shields.io/badge/▣%20REGRAS-111827?style=for-the-badge&logoColor=white" />
        </a>
      </td>
      <td align="center" width="20%">
        <a href="Historias-de-Usuario">
          <img src="https://img.shields.io/badge/◈%20HISTORIAS-111827?style=for-the-badge&logoColor=white" />
        </a>
      </td>
      <td align="center" width="20%">
        <a href="Requisitos-Funcionais">
          <img src="https://img.shields.io/badge/✓%20REQUISITOS-111827?style=for-the-badge&logoColor=white" />
        </a>
      </td>
    </tr>
  </table>

  <br>

  <img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%" />

  <br><br>

  <table width="90%">
    <tr>
      <td align="center" width="33%">
        <img src="https://img.shields.io/badge/FOCO-ATIVIDADE%20APOIADA-1F2937?style=flat-square&logoColor=white" />
        <br><sub>O software é descrito a partir da atividade que auxilia.</sub>
      </td>
      <td align="center" width="33%">
        <img src="https://img.shields.io/badge/ESTRUTURA-RDN%20•%20HDU%20•%20RF%20•%20RNF-1F2937?style=flat-square&logoColor=white" />
        <br><sub>Organização orientada à rastreabilidade documental.</sub>
      </td>
      <td align="center" width="33%">
        <img src="https://img.shields.io/badge/VALIDACAO-GHERKIN-1F2937?style=flat-square&logoColor=white" />
        <br><sub>Critérios de aceitação claros e verificáveis.</sub>
      </td>
    </tr>
  </table>

  <br><br>

  <table width="82%">
    <tr>
      <td align="center">
        <h3>BITPULSE ENGINE</h3>
        <sub>
          Plataforma conceitual voltada à documentação, modelagem lógica e
          especificação funcional de processos computacionais de baixo nível.
        </sub>
      </td>
    </tr>
  </table>

  <br>

  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight&quote=Modelar%20bem%20um%20sistema%20é%20tornar%20explícita%20a%20lógica%20que%20sustenta%20a%20solução.&author=BitPulse%20Engine" width="95%" />

  <br><br>

  <img src="https://img.shields.io/badge/MADE%20WITH-Markdown-0D1117?style=flat-square&logo=markdown&logoColor=white" />
  <img src="https://img.shields.io/badge/POWERED%20BY-GitHub%20Wiki-0D1117?style=flat-square&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/YEAR-2026-0D1117?style=flat-square&logo=clockify&logoColor=white" />

  <br><br>

  <sub>
    <b>Digital Pulse Technology</b><br>
    Arquitetura documental • Regras de negócio • Histórias de usuário • Requisitos rastreáveis
  </sub>

  <br><br>

  <img
    src="https://capsule-render.vercel.app/api?type=rect&color=0:111827,25:1F2937,50:0F4C81,75:2563EB,100:60A5FA&height=4&section=footer"
    width="100%"
  />

</div>
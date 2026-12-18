<h1 align="center">BodyAnalytics<br>Composição corporal e avaliação antropométrica no navegador<br>Body composition and anthropometric assessment in the browser</h1>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black">
  <img alt="jsPDF" src="https://img.shields.io/badge/jsPDF-2.5.1-red?style=flat">
  <img alt="Chart.js" src="https://img.shields.io/badge/Chart.js-4.4.1-FF6384?style=flat&logo=chartdotjs&logoColor=white">
  <img alt="Vercel" src="https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white">
  <img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white">
</p>

<p align="center"><a href="#português-pt-br">Português</a> | <a href="#english">English</a></p>

<p align="center">
  <img src="docs/images/resultados_pt.png" width="95%" alt="BodyAnalytics em números: 6 protocolos de dobras, 19 índices clínicos, 3 equações de TMB, nenhum envio de dados, relatórios em PDF e Word, interface em português e inglês">
</p>

---

## Português (PT-BR)

O **BodyAnalytics** é uma aplicação web de arquivo único para **avaliação antropométrica e de composição corporal**, pensada para nutricionistas, educadores físicos e equipes de saúde. Ela calcula densidade corporal e percentual de gordura a partir de dobras cutâneas, classifica índices clínicos por percentil, estima o gasto energético e gera um relatório em PDF. Tudo roda no navegador, em HTML, CSS e JavaScript puros, sem backend e sem etapa de build.

> **Aviso.** Ferramenta de apoio ao profissional de saúde, sem registro como dispositivo médico. Os resultados não substituem o julgamento clínico. Antes de usar em atendimento, leia a seção [Limitações](#limitações), que lista problemas conhecidos em alguns cálculos. Os dados das capturas de tela e do PDF de exemplo são fictícios.

### Sumário

- [Visão geral](#visão-geral)
- [Telas e relatório](#telas-e-relatório)
- [Protocolos](#protocolos)
- [Índices clínicos](#índices-clínicos)
- [Avaliação energética](#avaliação-energética)
- [Arquitetura](#arquitetura)
- [Privacidade](#privacidade)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como executar](#como-executar)
- [Deploy no Vercel](#deploy-no-vercel)
- [Verificação realizada](#verificação-realizada)
- [Limitações](#limitações)
- [Roadmap](#roadmap)
- [Referências](#referências)
- [Autor](#autor)
- [Contato](#contato)

### Visão geral

| Item | Descrição |
|---|---|
| Tipo | Aplicação web estática (landing page em `index.html` e aplicativo em `app/index.html`) |
| Tecnologias | HTML5, CSS3 e JavaScript puro |
| Bibliotecas | jsPDF 2.5.1 (PDF) e Chart.js 4.4.1 (gráfico), carregadas por CDN |
| Protocolos de dobras | 6 (Pollock e Jackson com 3 e 7 dobras, Faulkner, Durnin e Womersley, Guedes, Katch e McArdle, Petroski) |
| Índices clínicos | 19, com percentis de Frisancho (1990) para os índices de braço e dobras |
| Energia | TMB (Mifflin-St Jeor, Harris-Benedict, FAO/OMS), GET, EER e meta calórica |
| Relatórios | PDF (simples ou completo) e Word |
| Idiomas | Interface em português e inglês, com 8 temas de cor |
| Back-end | Nenhum |

<p align="center">
  <img src="docs/images/fluxo_pt.png" width="95%" alt="Fluxo de cálculo: identificação, dobras e protocolo, composição corporal, índices e energia, relatório">
</p>

### Telas e relatório

Capturas feitas com um **caso fictício de demonstração** (homem, 36 anos, 78 kg, 178 cm).

**Identificação e protocolo**

<p align="center">
  <img src="docs/images/app_paciente_pt.png" width="80%" alt="Formulário de identificação do paciente com IMC, classificação e seleção de protocolo">
</p>

**Dobras cutâneas, com campos obrigatórios destacados conforme o protocolo**

<p align="center">
  <img src="docs/images/app_dobras_pt.png" width="80%" alt="Grade de 11 dobras cutâneas com as obrigatórias do protocolo Pollock e Jackson de 7 dobras em destaque">
</p>

**Índices clínicos (primeiras linhas da tabela)**

<p align="center">
  <img src="docs/images/app_indices_pt.png" width="80%" alt="Tabela de índices clínicos com relação cintura-quadril, cintura-altura, conicidade, BAI, circunferências e percentis de Frisancho">
</p>

**Relatório PDF simples (exemplo)**

<p align="center">
  <img src="docs/images/relatorio_pdf.png" width="55%" alt="Relatório PDF de uma página com estado nutricional, composição corporal e laudo, para um paciente fictício">
</p>

### Protocolos

| Protocolo | Variante | Dobras exigidas (masculino / feminino) |
|---|---|---|
| Pollock e Jackson (1978/1980) | 7 dobras | Peitoral, axilar média, tríceps, subescapular, abdominal, suprailíaca, coxa / tríceps, suprailíaca, peitoral, axilar média, abdominal, subescapular, coxa |
| Pollock e Jackson (1978/1980) | 3 dobras | Peitoral, abdominal, coxa / tríceps, suprailíaca, coxa |
| Faulkner (1968) | 4 dobras | Tríceps, subescapular, suprailíaca, abdominal |
| Durnin e Womersley (1974) | 4 dobras | Bíceps, tríceps, subescapular, suprailíaca (coeficientes por sexo e faixa etária) |
| Guedes (1985) | 3 dobras | Peitoral, abdominal, coxa / subescapular, suprailíaca, coxa |
| Katch e McArdle (1973) | 3 dobras | Peitoral, abdominal, coxa / tríceps, suprailíaca, abdominal |
| Petroski (1995) | 4 dobras | Tríceps, subescapular, suprailíaca, panturrilha medial |

O percentual de gordura é obtido por Siri (1961) e Brozek (1963) quando o protocolo fornece densidade corporal. Compleição óssea, massa óssea, massa residual (Würch, 1974) e massa muscular completam a composição absoluta. A estimativa de peso (Chumlea et al., 1988) e de estatura pela altura do joelho (Chumlea, Roche e Mukherjee, 1987) atende pacientes que não podem ser pesados ou medidos em pé; elas não são protocolos de dobras.

<p align="center">
  <img src="docs/images/protocolos_pt.png" width="75%" alt="Percentual de gordura estimado por seis protocolos para o mesmo caso fictício, de 12,5 por cento (Guedes) a 21,1 por cento (Durnin e Womersley)">
</p>

O gráfico mostra que protocolos diferentes dão resultados diferentes para as mesmas medidas, o que é esperado e deve ser considerado na interpretação.

### Índices clínicos

São 19 índices calculados automaticamente, com seleção individual para o relatório:

- **Risco e adiposidade:** relação cintura-quadril, relação cintura-altura, índice de conicidade, índice de adiposidade corporal (BAI), circunferências da cintura, do pescoço e da panturrilha.
- **Composição ajustada à estatura:** índice de massa livre de gordura (FFMI) e índice de massa de gordura (FMI).
- **Braço e dobras (percentis de Frisancho, 1990):** circunferência do braço, circunferência muscular do braço, área muscular do braço corrigida, área de gordura do braço, prega tricipital e prega subescapular.
- **Funcionalidade e triagem:** força de preensão palmar (direita e esquerda) e espessura do músculo adutor do polegar (EMAP, direita e esquerda).

As tabelas de Frisancho estão embutidas no JavaScript, por sexo e faixa etária. O IMC com classificação (OMS para adultos e Lipschitz para idosos) aparece na etapa de identificação.

### Avaliação energética

TMB por Mifflin-St Jeor, Harris-Benedict e FAO/OMS; GET (TMB de Mifflin-St Jeor vezes o fator de atividade); EER (IOM); meta calórica com objetivo de manutenção, perda ou ganho; distribuição de macronutrientes fixa em 25% proteína, 50% carboidrato e 25% lipídio. O profissional escolhe quais itens entram no relatório.

### Arquitetura

```text
app/index.html                (arquivo único)
├── <style>     CSS com variáveis (8 temas), Grid e Flexbox, layout responsivo
├── <body>      Stepper de 5 etapas: identificação, dobras, perímetros e força,
│               energia, laudo e exportação
└── <script>    Estado global (S), definições de dobras e protocolos,
                tabelas de Frisancho, CLINICAL_INDICES[], funções de cálculo,
                exportPDF() (jsPDF), exportWord() (blob HTML) e gráfico (Chart.js)
```

### Privacidade

- Nenhum dado de paciente é enviado a servidor: o código não usa `fetch`, `XMLHttpRequest` nem `sendBeacon`, e não há analytics.
- Dados do paciente não são gravados em `localStorage`, cookies nem em `sessionStorage`.
- O nome, o conselho, o título e a especialidade do **profissional** são mantidos em `sessionStorage` até o fim da sessão da aba.
- Fontes do Google e as bibliotecas jsPDF e Chart.js são carregadas de servidores de terceiros, que recebem o endereço IP do navegador.

Este projeto descreve o tratamento local dos dados; ele não constitui, por si só, certificação de conformidade com a LGPD.

### Estrutura do repositório

```text
bodyanalytics/
├── index.html          # landing page
├── app/
│   └── index.html      # aplicação
├── docs/images/        # figuras deste README
├── vercel.json         # rota /app
└── README.md
```

### Como executar

```bash
git clone <URL-deste-repositorio>
cd <pasta-do-repositorio>
python3 -m http.server 8000
# abra http://localhost:8000/app/
```

Também é possível abrir `app/index.html` diretamente no navegador. Não há dependências para instalar. Sem internet, o aplicativo perde as fontes e o gráfico, e o PDF fica indisponível porque jsPDF vem de CDN.

### Deploy no Vercel

Projeto estático: importe o repositório no Vercel, deixe as configurações de build em branco e publique. O `vercel.json` encaminha `/app` para `app/index.html`. Os arquivos precisam se chamar exatamente `index.html` (na raiz e em `app/`).

### Verificação realizada

O aplicativo foi aberto em um navegador automatizado (Chromium) e um caso fictício foi calculado, com os resultados comparados a uma implementação independente.

| Cálculo | Resultado do app | Conferência independente |
|---|---|---|
| Pollock e Jackson 7 dobras (densidade; % gordura) | 1,0646; 15,0% | Confere |
| Faulkner, Durnin e Womersley, Petroski (masculino) | 15,3%; 21,1%; 18,9% | Confere com as fórmulas implementadas |
| Relação cintura-quadril, cintura-altura, conicidade, BAI | 0,87; 0,483; 1,192; 23,7 | Confere |
| TMB Mifflin-St Jeor, Harris-Benedict, FAO/OMS; GET | 1718; 1783; 1784; 2662 kcal | Confere |
| Requisições de rede com dados | Nenhuma (apenas fontes e CDN) | Confirmado em execução |

"Confere" significa que o resultado coincide com o cálculo feito a partir das fórmulas como estão no código; não é validação das equações contra as publicações originais.

### Limitações

Problemas encontrados na versão atual, ainda sem correção. Eles não impedem o uso do app para demonstração, mas devem ser resolvidos antes de uso clínico.

- **Katch e McArdle.** Com o caso de demonstração, a equação estima massa magra de cerca de 96,7 kg para um paciente de 78 kg, o que resulta em 0% de gordura. A equação precisa ser revista.
- **Massa óssea e muscular.** A equação de Rocha espera diâmetros em metros, mas o formulário coleta centímetros. Ao preencher os diâmetros de joelho e cotovelo, a massa óssea passa de 9 mil kg e a massa muscular é truncada em zero. Sem diâmetros, a massa óssea é um valor fixo (17,7% do peso para homens e 15,4% para mulheres). A massa muscular é obtida por subtração (peso menos gordura, osso e residual), não pela equação de Matiegka.
- **Equações não confirmadas.** Não foi possível confirmar nas publicações originais os coeficientes de Guedes (dobras e termo de idade no masculino), de Petroski feminino (o aplicativo não usa termo de idade) e de Katch e McArdle.
- **EER.** O fator de atividade do GET (1,2 a 1,9) é usado como coeficiente de atividade da equação do IOM, que usa outra escala. No caso de demonstração o EER resulta em 3731 kcal, contra 2662 kcal de GET.
- **EMAP.** Os pontos de corte (17 a 29 mm) parecem altos para a espessura do adutor do polegar; confira com Gonzalez et al. (2010).
- **Força de preensão.** Há dois classificadores: um resumo com corte do EWGSOP2 (27 kg masculino, 16 kg feminino) e a tabela de 5 níveis nos índices. O mesmo valor (42 kgf, homem) aparece como normal em um e "muito fraco" no outro.
- **Idade padrão.** Sem data de nascimento, o cálculo usa 35 anos silenciosamente.
- **Erro de script.** A função `calcEMAP` referencia elementos que não existem e gera um erro no console a cada digitação de dobra. Os resultados principais não são afetados.
- **PDF.** Os rótulos do PDF ficam em português mesmo com a interface em inglês, e símbolos como m² e cm³ perdem o expoente.
- **Divergências de documentação.** A landing page cita 10 protocolos e 21 índices; o código implementa 6 protocolos de dobras e 19 índices. Weltman e Yuhasz não estão implementados.
- **Sem testes automatizados e sem arquivo de licença no repositório.**

### Roadmap

- Corrigir os itens da seção Limitações e cobrir os cálculos com testes automatizados.
- Alertas de risco nutricional cruzado (sarcopenia, desnutrição, risco cardiometabólico) e triagem SARC-F.
- Histórico de avaliações seriadas e comparação evolutiva (exige armazenamento e autenticação).
- Protocolos de triagem nutricional (MAN, NRS-2002, ASG) e escalas de funcionalidade.

### Referências

Siri (1961); Brozek et al. (1963); Pollock e Jackson (1978/1980); Durnin e Womersley (1974); Faulkner (1968); Guedes (1985); Katch e McArdle (1973); Petroski (1995); Frisancho (1990); Heymsfield et al. (1982); Valdez (1991); Bergman et al. (2011); VanItallie et al. (1990); Ashwell e Hsieh (2005); WHO (2008); Gonzalez et al. (2010); Chumlea et al. (1987; 1988); Mifflin et al. (1990); Harris e Benedict (1919); FAO/WHO/UNU (1985); IOM (2005).

### Autor

Marco Aurélio Costa da Silva, nutricionista clínico e cientista de dados.

### Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/marco-costadasilva)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:marco.dev.data@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/MarcoCostaSilva)
[![Lattes](https://img.shields.io/badge/Lattes-CNPq-blue?style=flat)](https://lattes.cnpq.br/8887305754672433)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-050D1A?style=flat&logo=githubpages&logoColor=00C8FF)](https://marcocostasilva.github.io)

<p align="right"><a href="#português-pt-br">↑ Voltar ao topo</a></p>

---

## English

**BodyAnalytics** is a single-file web application for **anthropometric and body composition assessment**, built for dietitians, exercise professionals and healthcare teams. It computes body density and body fat percentage from skinfolds, classifies clinical indices by percentile, estimates energy expenditure and generates a PDF report. Everything runs in the browser in plain HTML, CSS and JavaScript, with no backend and no build step.

> **Notice.** A support tool for health professionals, not registered as a medical device. Results do not replace clinical judgment. Before using it in practice, read the [Limitations](#limitations) section, which lists known problems in some calculations. The data in the screenshots and the sample PDF are fictional.

### Table of contents

- [Overview](#overview)
- [Screens and report](#screens-and-report)
- [Protocols](#protocols)
- [Clinical indices](#clinical-indices)
- [Energy assessment](#energy-assessment)
- [Architecture](#architecture)
- [Privacy](#privacy)
- [Repository structure](#repository-structure)
- [Running locally](#running-locally)
- [Deploying to Vercel](#deploying-to-vercel)
- [Verification performed](#verification-performed)
- [Limitations](#limitations)
- [Roadmap](#roadmap-1)
- [References](#references)
- [Author](#author)
- [Contact](#contact)

### Overview

| Item | Description |
|---|---|
| Type | Static web application (landing page in `index.html`, app in `app/index.html`) |
| Technologies | HTML5, CSS3 and vanilla JavaScript |
| Libraries | jsPDF 2.5.1 (PDF) and Chart.js 4.4.1 (chart), loaded via CDN |
| Skinfold protocols | 6 (Pollock and Jackson 3 and 7 sites, Faulkner, Durnin and Womersley, Guedes, Katch and McArdle, Petroski) |
| Clinical indices | 19, with Frisancho (1990) percentiles for arm and skinfold indices |
| Energy | BMR (Mifflin-St Jeor, Harris-Benedict, FAO/WHO), TEE, EER and calorie target |
| Reports | PDF (simple or full) and Word |
| Languages | Portuguese and English interface, with 8 color themes |
| Backend | None |

<p align="center">
  <img src="docs/images/resultados_en.png" width="95%" alt="BodyAnalytics at a glance: 6 skinfold protocols, 19 clinical indices, 3 BMR equations, no data uploads, PDF and Word reports, Portuguese and English interface">
</p>

<p align="center">
  <img src="docs/images/fluxo_en.png" width="95%" alt="Calculation flow: identification, skinfolds and protocol, body composition, indices and energy, report">
</p>

### Screens and report

Screenshots use a **fictional demo case** (male, 36 years, 78 kg, 178 cm).

**Identification and protocol**

<p align="center">
  <img src="docs/images/app_paciente_en.png" width="80%" alt="Patient identification form with BMI, classification and protocol selection">
</p>

**Skinfolds, with required fields highlighted by protocol**

<p align="center">
  <img src="docs/images/app_dobras_en.png" width="80%" alt="Grid of 11 skinfold sites with the required sites of the 7-site Pollock and Jackson protocol highlighted">
</p>

**Clinical indices (first rows of the table)**

<p align="center">
  <img src="docs/images/app_indices_en.png" width="80%" alt="Clinical indices table with waist-hip ratio, waist-height ratio, conicity, BAI, circumferences and Frisancho percentiles">
</p>

**Simple PDF report (sample)**

<p align="center">
  <img src="docs/images/relatorio_pdf.png" width="55%" alt="One-page PDF report with nutritional status, body composition and findings for a fictional patient">
</p>

The PDF labels are in Portuguese, even when the interface is set to English (see [Limitations](#limitations)).

### Protocols

| Protocol | Variant | Required skinfolds (male / female) |
|---|---|---|
| Pollock and Jackson (1978/1980) | 7 sites | Chest, midaxillary, triceps, subscapular, abdominal, suprailiac, thigh / triceps, suprailiac, chest, midaxillary, abdominal, subscapular, thigh |
| Pollock and Jackson (1978/1980) | 3 sites | Chest, abdominal, thigh / triceps, suprailiac, thigh |
| Faulkner (1968) | 4 sites | Triceps, subscapular, suprailiac, abdominal |
| Durnin and Womersley (1974) | 4 sites | Biceps, triceps, subscapular, suprailiac (coefficients by sex and age group) |
| Guedes (1985) | 3 sites | Chest, abdominal, thigh / subscapular, suprailiac, thigh |
| Katch and McArdle (1973) | 3 sites | Chest, abdominal, thigh / triceps, suprailiac, abdominal |
| Petroski (1995) | 4 sites | Triceps, subscapular, suprailiac, medial calf |

Body fat percentage is obtained with Siri (1961) and Brozek (1963) when the protocol provides body density. Frame size, bone mass, residual mass (Würch, 1974) and muscle mass complete the absolute composition. Weight estimation (Chumlea et al., 1988) and height estimation from knee height (Chumlea, Roche and Mukherjee, 1987) serve patients who cannot be weighed or measured standing; they are not skinfold protocols.

<p align="center">
  <img src="docs/images/protocolos_en.png" width="75%" alt="Body fat percentage estimated by six protocols for the same fictional case, from 12.5 percent (Guedes) to 21.1 percent (Durnin and Womersley)">
</p>

The chart shows that different protocols give different results for the same measurements. This is expected and should be taken into account when interpreting results.

### Clinical indices

19 indices are calculated automatically, with individual selection for the report:

- **Risk and adiposity:** waist-hip ratio, waist-height ratio, conicity index, body adiposity index (BAI), waist, neck and calf circumferences.
- **Height-adjusted composition:** fat-free mass index (FFMI) and fat mass index (FMI).
- **Arm and skinfolds (Frisancho, 1990 percentiles):** arm circumference, arm muscle circumference, corrected arm muscle area, arm fat area, triceps skinfold and subscapular skinfold.
- **Function and screening:** handgrip strength (right and left) and adductor pollicis muscle thickness (APMT, right and left).

The Frisancho tables are embedded in the JavaScript, by sex and age group. BMI with classification (WHO for adults, Lipschitz for older adults) appears in the identification step.

### Energy assessment

BMR by Mifflin-St Jeor, Harris-Benedict and FAO/WHO; TEE (Mifflin-St Jeor BMR times the activity factor); EER (IOM); calorie target with a maintenance, loss or gain goal; macronutrient split fixed at 25% protein, 50% carbohydrate and 25% fat. The professional chooses which items go into the report.

### Architecture

```text
app/index.html                (single file)
├── <style>     CSS with variables (8 themes), Grid and Flexbox, responsive layout
├── <body>      5-step stepper: identification, skinfolds, circumferences and strength,
│               energy, findings and export
└── <script>    Global state (S), skinfold and protocol definitions,
                Frisancho tables, CLINICAL_INDICES[], calculation functions,
                exportPDF() (jsPDF), exportWord() (HTML blob) and chart (Chart.js)
```

### Privacy

- No patient data is sent to a server: the code uses no `fetch`, `XMLHttpRequest` or `sendBeacon`, and there is no analytics.
- Patient data is not written to `localStorage`, cookies or `sessionStorage`.
- The **professional's** name, council number, title and specialty are kept in `sessionStorage` until the tab session ends.
- Google Fonts and the jsPDF and Chart.js libraries are loaded from third-party servers, which receive the browser's IP address.

This project describes local data handling; it is not, by itself, a certification of compliance with Brazil's LGPD.

### Repository structure

```text
bodyanalytics/
├── index.html          # landing page
├── app/
│   └── index.html      # application
├── docs/images/        # figures for this README
├── vercel.json         # /app route
└── README.md
```

### Running locally

```bash
git clone <URL-of-this-repository>
cd <repository-folder>
python3 -m http.server 8000
# open http://localhost:8000/app/
```

You can also open `app/index.html` directly in the browser. There is nothing to install. Offline, the app loses the fonts and the chart, and PDF export is unavailable because jsPDF comes from a CDN.

### Deploying to Vercel

Static project: import the repository into Vercel, leave the build settings empty and deploy. `vercel.json` routes `/app` to `app/index.html`. The files must be named exactly `index.html` (at the root and in `app/`).

### Verification performed

The app was opened in an automated browser (Chromium) and a fictional case was calculated, with the results compared against an independent implementation.

| Calculation | App result | Independent check |
|---|---|---|
| Pollock and Jackson 7 sites (density; body fat %) | 1.0646; 15.0% | Matches |
| Faulkner, Durnin and Womersley, Petroski (male) | 15.3%; 21.1%; 18.9% | Matches the implemented formulas |
| Waist-hip ratio, waist-height ratio, conicity, BAI | 0.87; 0.483; 1.192; 23.7 | Matches |
| BMR Mifflin-St Jeor, Harris-Benedict, FAO/WHO; TEE | 1718; 1783; 1784; 2662 kcal | Matches |
| Network requests carrying data | None (only fonts and CDN) | Confirmed at runtime |

"Matches" means the result agrees with the calculation made from the formulas as written in the code; it is not a validation of the equations against the original publications.

### Limitations

Problems found in the current version, not yet fixed. They do not prevent using the app for demonstration, but should be resolved before clinical use.

- **Katch and McArdle.** With the demo case, the equation estimates lean mass of about 96.7 kg for a 78 kg patient, which results in 0% body fat. The equation needs review.
- **Bone and muscle mass.** The Rocha equation expects diameters in meters, but the form collects centimeters. When knee and elbow diameters are filled in, bone mass exceeds 9,000 kg and muscle mass is clamped to zero. Without diameters, bone mass is a fixed value (17.7% of weight for men and 15.4% for women). Muscle mass is obtained by subtraction (weight minus fat, bone and residual), not by the Matiegka equation.
- **Unconfirmed equations.** The coefficients of Guedes (sites and age term for men), female Petroski (the app uses no age term) and Katch and McArdle could not be confirmed against the original publications.
- **EER.** The TEE activity factor (1.2 to 1.9) is used as the activity coefficient of the IOM equation, which uses a different scale. In the demo case EER comes out at 3731 kcal, against 2662 kcal of TEE.
- **APMT.** The cutoffs (17 to 29 mm) look high for adductor pollicis thickness; check them against Gonzalez et al. (2010).
- **Handgrip strength.** There are two classifiers: a summary with the EWGSOP2 cutoff (27 kg male, 16 kg female) and the 5-level table in the indices. The same value (42 kgf, male) appears as normal in one and "very weak" in the other.
- **Default age.** Without a date of birth, the calculation silently uses 35 years.
- **Script error.** The `calcEMAP` function references elements that do not exist and raises a console error on every skinfold keystroke. The main results are not affected.
- **PDF.** PDF labels stay in Portuguese even with the interface in English, and symbols such as m² and cm³ lose their superscript.
- **Documentation mismatches.** The landing page mentions 10 protocols and 21 indices; the code implements 6 skinfold protocols and 19 indices. Weltman and Yuhasz are not implemented.
- **No automated tests and no license file in the repository.**

### Roadmap

- Fix the items in the Limitations section and cover the calculations with automated tests.
- Cross-referenced nutritional risk alerts (sarcopenia, malnutrition, cardiometabolic risk) and SARC-F screening.
- Serial assessment history and progress comparison (requires storage and authentication).
- Nutritional screening protocols (MNA, NRS-2002, SGA) and functionality scales.

### References

Siri (1961); Brozek et al. (1963); Pollock and Jackson (1978/1980); Durnin and Womersley (1974); Faulkner (1968); Guedes (1985); Katch and McArdle (1973); Petroski (1995); Frisancho (1990); Heymsfield et al. (1982); Valdez (1991); Bergman et al. (2011); VanItallie et al. (1990); Ashwell and Hsieh (2005); WHO (2008); Gonzalez et al. (2010); Chumlea et al. (1987; 1988); Mifflin et al. (1990); Harris and Benedict (1919); FAO/WHO/UNU (1985); IOM (2005).

### Author

Marco Aurélio Costa da Silva, clinical dietitian and data scientist.

### Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/marco-costadasilva)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:marco.dev.data@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/MarcoCostaSilva)
[![Lattes](https://img.shields.io/badge/Lattes-CNPq-blue?style=flat)](https://lattes.cnpq.br/8887305754672433)
[![Portfolio](https://img.shields.io/badge/Portfolio-050D1A?style=flat&logo=githubpages&logoColor=00C8FF)](https://marcocostasilva.github.io)

<p align="right"><a href="#english">↑ Back to top</a></p>

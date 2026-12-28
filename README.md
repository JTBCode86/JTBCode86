# Olá, eu sou o Jean! 👋

**Engenheiro de Software com mais de 15 anos em TI, com foco em sistemas distribuídos, Python, Java, .NET e AWS. Desenvolvo soluções orientadas a eventos com testes e observabilidade.**

[LinkedIn](https://www.linkedin.com/in/jeanbarbosa) · [Projetos em destaque](#-projetos-em-destaque-no-portfólio)

---

### 👨‍💻 Sobre mim

Engenheiro de Software pós-graduado em **Produtos Financeiros e Gestão de Riscos** pela **FIA Business School**. Atuei em ambientes de alta complexidade nos setores **financeiro, químico e farmacêutico**.

Combino desenvolvimento de software com experiência em **administração de bancos de dados relacionais/NoSQL e infraestrutura**. Minha atuação é focada em:

* 🏛️ **Arquitetura de Microsserviços & Clean Architecture:** **.NET / C#** e **Java / Spring Boot**, com projetos públicos em ambos.
* ⚡ **Sistemas Distribuídos & Resiliência:** Orquestração de workflows com **Temporal.io (Padrão SAGA)**, mensageria com **Apache Kafka / AWS SQS**, e garantia de consistência com **Transactional Outbox**.
* ☁️ **Cloud & Data Engineering:** Soluções Serverless na **AWS (Lambda, DynamoDB)** com testes automatizados via **LocalStack**.
* 🧪 **Testes & Observabilidade:** testes automatizados e cobertura no CI, testes de carga com **k6** e instrumentação distribuída com **OpenTelemetry** (traces no Jaeger, métricas no Prometheus e Grafana).

🌱 Gosto de aprender fazendo: todos os projetos abaixo são públicos e documentados nos próprios repositórios.

---

### 🚀 Projetos em Destaque no Portfólio

#### ⭐ [market-risk-engine](https://github.com/JTBCode86/market-risk-engine) — Python, Java e risco de mercado

Motor de risco para carteiras com ações, FIIs, renda fixa, crédito privado e opções. Calcula VaR, CVaR, stress, backtesting e custo de liquidez, além do patrimônio com aportes e da renda de FIIs e ações. O cálculo fica em **Python / FastAPI**, as regras e a persistência em **Java 21 / Spring Boot**, e a interface em Streamlit, com PostgreSQL e S3 e SQS simulados no **LocalStack**.

O CI exige cobertura mínima de **95%** no motor, na API e na interface. A [release v1.4.0](https://github.com/JTBCode86/market-risk-engine/releases/tag/v1.4.0) publica três imagens Docker no GHCR. Projeto educacional, desenvolvido com apoio de IA; não é recomendação de investimento.

<p align="center">
  <a href="https://github.com/JTBCode86/market-risk-engine">
    <img src="https://raw.githubusercontent.com/JTBCode86/market-risk-engine/v1.4.0/docs/img/analisar-risco.gif" alt="Análise de risco de uma carteira fictícia: VaR, custo de liquidez, stress, backtesting, patrimônio, renda e limites" width="720" />
  </a>
</p>

#### ⭐ [meli-core-engine](https://github.com/JTBCode86/meli-core-engine) — Java e checkout distribuído

Protótipo didático independente criado no contexto do bootcamp **Desenvolva+ Semi Senior** do Mercado Livre. Usa **Java 21**, Spring Boot, Temporal, Kafka e PostgreSQL para demonstrar SAGA, outbox transacional e recuperação de falhas.

Inclui dashboard com gráficos de saúde e métricas, observabilidade com Prometheus e Grafana, testes de carga e CI com cobertura mínima de **95% das linhas medidas**. A [release v1.2.0](https://github.com/JTBCode86/meli-core-engine/releases/tag/v1.2.0) publica o JAR, o relatório de cobertura e a imagem Docker no GHCR; não realiza deploy automático.

<p align="center">
  <a href="https://github.com/JTBCode86/meli-core-engine">
    <img src="https://raw.githubusercontent.com/JTBCode86/meli-core-engine/v1.2.0/docs/demo-saude-servicos.gif" alt="Capturas ilustrativas do dashboard de saúde e métricas" width="720" />
  </a>
</p>

*O GIF reúne capturas ilustrativas com dados simulados; não demonstra o funcionamento real do backend.*

#### ⭐ [antifraude-simplificado](https://github.com/JTBCode86/antifraude-simplificado) — Java e microsserviços orientados a eventos

Projeto didático de análise antifraude assíncrona, com um portal BFF e dois microsserviços em **Java / Spring Boot**. Demonstra processamento com **RabbitMQ** e **Kafka**, idempotência, fila de mensagens não processadas (DLQ), cache **Redis**, revisão manual e observabilidade. Inclui testes automatizados com meta mínima de **95% de cobertura de linhas por módulo**; a regra de análise é fictícia e não deve ser usada em decisões financeiras reais. A [release v0.3.0](https://github.com/JTBCode86/antifraude-simplificado/releases/tag/v0.3.0) aciona a publicação automatizada das imagens Docker no GHCR.

<p align="center">
  <a href="https://github.com/JTBCode86/antifraude-simplificado">
    <img src="https://raw.githubusercontent.com/JTBCode86/antifraude-simplificado/main/docs/assets/aprovacao-automatica.gif" alt="Fluxo de aprovação automática de uma transação na aplicação de demonstração" width="720" />
  </a>
</p>

#### ⭐ [developer-metrics-pipeline](https://github.com/JTBCode86/developer-metrics-pipeline) — .NET e eventos

Pipeline event-driven em **.NET 10 LTS** que recebe, valida, agrega e expõe métricas de desenvolvedores. Usa SQS, DynamoDB e S3 com **LocalStack**, além de idempotência, DLQ com redrive, portal React, Terraform e observabilidade. Inclui testes automatizados, cobertura no CI e teste de integração. A [release v1.0.3](https://github.com/JTBCode86/developer-metrics-pipeline/releases/tag/v1.0.3) publica quatro imagens Docker no GHCR.

<p align="center">
  <a href="https://github.com/JTBCode86/developer-metrics-pipeline">
    <img src="https://raw.githubusercontent.com/JTBCode86/developer-metrics-pipeline/main/docs/images/flow-demo.gif" alt="Fluxo de um evento pelo pipeline" width="720" />
  </a>
</p>

#### Outros projetos

| Projeto | Stack Principal | Foco Arquitetural |
| :--- | :--- | :--- |
| **[fii-analytics-engine](https://github.com/JTBCode86/fii-analytics-engine)** | React, TypeScript, .NET, Python, LocalStack | Análise de carteiras de FIIs orientada a eventos |
| **[taskpilot-api](https://github.com/JTBCode86/taskpilot-api)** | .NET, React, TypeScript, SQL Server | Gerenciamento de tarefas, JWT e testes automatizados |
| **[data-lake-localstack-demo](https://github.com/JTBCode86/data-lake-localstack-demo)** | Python, FastAPI, LocalStack, SQLite, DuckDB | Pipeline com S3, SQS e Lambda simulados; Parquet, qualidade de dados e painel analítico |

---

### 📊 Atividade no GitHub

<p align="left">
  <img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=JTBCode86&amp;theme=github-compact&amp;bg_color=0d1117&amp;color=c9d1d9&amp;line=58a6ff&amp;point=58a6ff&amp;area=true&amp;area_color=1f6feb&amp;border_color=30363d&amp;radius=8&amp;height=420&amp;days=31&amp;hide_title=true" alt="Gráfico de contribuições no GitHub nos últimos 31 dias" width="520" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=JTBCode86&amp;theme=github_dark&amp;text_color=c9d1d9&amp;title_color=58a6ff&amp;border_color=30363d&amp;hide_logo=true" alt="Estatísticas do GitHub: commits, pull requests, issues e estrelas" width="230" />
</p>

*O gráfico mostra os últimos 31 dias. [Veja também as contribuições no GitHub](https://github.com/JTBCode86). Os cartões usam serviços externos e podem apresentar atraso ou não incluir toda a atividade privada.*

---

<details>
<summary>🛠 Tecnologias &amp; Ecossistema</summary>

**Linguagens & Frameworks Principais**
<p align="left">
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
</p>

**Sistemas Distribuídos, Mensageria & Nuvem**
<p align="left">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Kafka" />
  <img src="https://img.shields.io/badge/Temporal.io-000000?style=for-the-badge" alt="Temporal.io" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/LocalStack-000000?style=for-the-badge" alt="LocalStack" />
</p>

**Bancos de Dados & Storage**
<p align="left">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Amazon_DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white" alt="DynamoDB" />
  <img src="https://img.shields.io/badge/Microsoft_SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white" alt="SQL Server" />
</p>

**Front-end, Observabilidade & Infraestrutura como Código**
<p align="left">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform" />
  <img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana" />
  <img src="https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white" alt="k6" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

</details>

---

<details>
<summary>🏆 Certificações &amp; Reconhecimentos (Credly)</summary>

**Certificações e reconhecimentos AWS e Microsoft**
<p align="left">
  
  <!-- MTA: Database Fundamentals -->
  <a href="https://www.credly.com/badges/b9329a92-afec-4fd4-bbfc-2be6c4d2627d/public_url" target="_blank">
    <img src="https://images.credly.com/size/340x340/images/af27ef78-6967-4082-b6ce-8111b1af47e1/MTA_Database_Fundamentals-01.png" height="80" alt="MTA: Database Fundamentals">
  </a>

  <!-- Querying Microsoft SQL Server -->
  <a href="https://www.credly.com/badges/f84ab05c-90c6-4a5d-a703-2b967f837ffb/public_url" target="_blank">
    <img src="https://images.credly.com/size/110x110/images/868cddfc-28ba-4671-82b3-0a893807a77e/Querying_Microsoft_SQL_Server_2012.2014-01.png" height="80" alt="Querying Microsoft SQL Server 2012/2014">
  </a>

  <!-- AWS Certified Cloud Practitioner -->
  <a href="https://www.credly.com/badges/2b4ab25b-cd33-4350-a3fa-16848e118ab0/public_url" target="_blank">
    <img src="https://images.credly.com/size/110x110/images/00634f82-b07f-4bbd-a6bb-53de397fc3a6/image.png" height="80" alt="AWS Certified Cloud Practitioner">
  </a>
</p>

**Treinamentos AWS Cloud Quest**
<p align="left">
  <!-- AWS Cloud Quest: Cloud Practitioner -->
  <a href="https://www.credly.com/badges/b0c294fc-c8af-4271-bc6a-392d06d1437f/public_url" target="_blank">
    <img src="https://images.credly.com/size/110x110/images/30816e43-2550-4e1c-be22-3f03c5573bb9/blob" height="80" alt="AWS Cloud Quest: Cloud Practitioner">
  </a>

  <!-- AWS Cloud Quest: Data Analytics -->
  <a href="https://www.credly.com/badges/1f592f98-dea2-407e-a2b1-fa8161b8a638/public_url" target="_blank">
    <img src="https://images.credly.com/size/340x340/images/530be67d-1ce0-46d4-8a36-3f277d5687bc/blob" height="80" alt="AWS Cloud Quest: Data Analytics">
  </a>

  <!-- AWS Cloud Quest: Serverless Developer -->
  <a href="https://www.credly.com/badges/244699cc-86b5-4ca3-9603-94f1cb1f8cce/public_url" target="_blank">
    <img src="https://images.credly.com/size/110x110/images/9246c572-2b5e-4b3a-9fae-e87b3c1bf681/blob" height="80" alt="AWS Cloud Quest: Serverless Developer">
  </a>

  <!-- AWS Cloud Quest: Machine Learning -->
  <a href="https://www.credly.com/badges/efc637bd-1a45-4d5e-bac4-d76c0a06068d/public_url" target="_blank">
    <img src="https://images.credly.com/size/340x340/images/0bbd6fa0-937a-4933-9581-d25dd860bb33/blob" height="80" alt="AWS Cloud Quest: Machine Learning">
  </a>

  <!-- AWS Cloud Quest: Generative AI Practitioner -->
  <a href="https://www.credly.com/badges/4591dd24-834b-4b89-b5e7-5e34854d8774/public_url" target="_blank">
    <img src="https://images.credly.com/size/340x340/images/15fa08e6-ca73-4fa3-94ed-c36f7f157313/blob" height="80" alt="AWS Cloud Quest: Generative AI Practitioner">
  </a>

  <!-- AWS Cloud Quest: Generative AI Architect -->
  <a href="https://www.credly.com/badges/08386f9a-8cb2-4fb9-81b4-91b060db415d/public_url" target="_blank">
    <img src="https://images.credly.com/size/340x340/images/e3f85edd-57d4-4585-9311-7b99b3bc7a75/blob" height="80" alt="AWS Cloud Quest: Generative AI Architect">
  </a>

  <!-- AWS Cloud Quest: Solutions Architect - Training Badge -->
  <a href="https://www.credly.com/badges/b35df395-425c-42f9-a7ea-0934d7dbbc55/public_url" target="_blank">
    <img src="https://images.credly.com/size/340x340/images/320bfb8f-e722-41b9-a70a-c3fb07402981/blob" height="80" alt="AWS Cloud Quest: Solutions Architect">
  </a>

  <!-- AWS Cloud Quest: Networking - Training Badge -->
  <a href="https://www.credly.com/badges/08cfac91-efce-4cfa-98e6-4a2918e4c285/public_url" target="_blank">
    <img src="https://images.credly.com/images/6bf3f80e-4cba-4b4c-bf45-85aec42233ff/blob" height="80" alt="AWS Cloud Quest: Networking">
  </a>
</p>

</details>

*“Em busca constante de desenvolvimento e crescimento profissional.”*

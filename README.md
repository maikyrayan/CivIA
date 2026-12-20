<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/civia-logo-dark-256.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/civia-logo-light-256.png">
    <img src="assets/civia-logo-light-256.png" width="88" height="88" alt="CivIA Logo">
  </picture>

# CivIA — AI Applied to Civil Engineering

> **Independent research and software development initiative exploring multi-agent AI systems for technical auditing, contract governance, and construction workflows.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Maiky_Rayan-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maiky-rayan)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-In_Development-0E7660.svg)](#project-status)

🌐 **Language:** [English](#english) | [Português (Brasil)](#portugues-brasil)

</div>

---

<a id="english"></a>
## English

### 1. About the Initiative

**CivIA** is an independent research and software development initiative exploring the application of artificial intelligence in Civil Engineering.

Combining civil engineering domain knowledge with modern software engineering, CivIA investigates how multi-agent AI workflows can assist engineers in auditing contracts, amendments, project scope, and measurement spreadsheets—with strict source traceability by document and page and mandatory human oversight on high-risk decisions.

This repository provides an institutional overview of CivIA and selected demonstrations of its current capabilities.

---

### 2. Core Capabilities

- **Multi-Agent Orchestration & Specialized Auditors:** Task decomposition across contracts, amendments, technical specifications (`.pdf`), measurement sheets (`.xlsx`), and authoritative public legal references—delegating complex analyses on demand to specialized legal and measurement auditors.
- **Human-in-the-Loop (HITL) Governance:** Automated risk triage pauses execution on high-impact scenarios (contract amendments, scope reintroductions, and measurement disallowances), allowing the responsible engineer to approve, edit, or redirect the analysis before issuance.
- **Hybrid Inference (Cloud & Local GPU):** Seamless switching between frontier cloud providers and **on-device local execution (`CivIA Local`)**, enabling confidential document analysis using local hardware resources.
- **Deterministic Financial Verification & Memory:** Tool-assisted mathematical validation of contractual balances, statutory amendment caps, and cumulative measurements to mitigate arithmetic hallucinations, paired with persistent session history.

---

### 3. Demonstration

In construction and contract administration, critical figures, clauses, and scope changes are fragmented across contracts, addenda, and spreadsheets—creating financial and compliance risks when evaluated in isolation.

🎥 **[Watch the demonstration on LinkedIn](https://lnkd.in/p/dcjHDN_s)**

#### Multi-Agent Audit & Human-in-the-Loop Workflow

*Scenario: A contractor submits a R$ 450,000 amendment request to build a new covered sports court (after court roofing had already been suppressed in a prior addendum) alongside Measurement Proposal 03 (R$ 260,000).*

![CivIA — Multi-Agent Subagents Running Live](assets/01-subagentes-em-execucao.png)
*1. Real-time orchestration: two specialized auditors executing in parallel while inspecting project clauses and measurement spreadsheets.*

![CivIA — Full Traceability Across 8 Steps and Technical Opinion](assets/02-rastreabilidade-etapas-parecer.png)
*2. Traceability & evidence: 8 cross-document and public web verification steps, deterministic comparison, active specialized auditors (`Auditor Jurídico` and `Auditor de Medições`), and grounded legal-technical opinion.*

| High-Risk Alert (HITL) | Engineer Intervention |
| :---: | :---: |
| ![CivIA — High-Risk Human Review Gate](assets/03-governanca-alerta-risco-hitl.png) | ![CivIA — Engineer Rejecting with Technical Direction](assets/04-intervencao-humana-feedback.png) |

*3–4. Human governance in action: automatic high-risk alert flagging the reintroduced scope (+581.82% vs. suppressed reference) and R$ 121,000 in disallowances—followed by the engineer instructing the agent to strip irregular items and draft a concise notice to the contractor.*

![CivIA — Final Disallowance Table and Contractor Notice](assets/05-auditoria-glosas-minuta-final.png)
*5. Final executive deliverable: audited disallowance table (items `02.01`, `04.02`, and `09.01` totaling R$ 121,000.00; R$ 139,000.00 eligible for approval) and a formal notice ready to send to the contractor.*

#### On-Device Execution & Adaptive Interface (`CivIA Local`)

| Local Execution — Light Theme | Local Execution — Dark Theme |
| :---: | :---: |
| ![CivIA Local — Light Theme](assets/civia-modo-local-claro.png) | ![CivIA Local — Dark Theme](assets/civia-modo-local-escuro.png) |

*`CivIA Local` mode running directly on device hardware, with contextual status feedback and adaptive light/dark visual themes.*

---

### 4. Technologies & Areas

- **Programming:** Python
- **Artificial Intelligence:** Multi-Agent Workflows, Retrieval-Augmented Generation (RAG), Human-in-the-Loop Governance (HITL), Hybrid Cloud & Local LLM Inference
- **Software Development:** Web Applications, Real-Time Streaming, Persistent Session Memory & Computational Tool Calling
- **Application Domain:** Civil Engineering, Public & Private Construction Contracts, and Measurement Auditing

---

<a id="project-status"></a>
### 5. Project Status

> **Status:** Ongoing independent research and development initiative.

This repository serves exclusively as an institutional showcase and professional portfolio. The complete implementation and internal development assets remain private.

---

### 6. Professional Profile

Developed by **Maiky Rayan**, Civil Engineer focused on the intersection of engineering expertise, software development, and applied artificial intelligence.

💼 **[Connect on LinkedIn](https://www.linkedin.com/in/maiky-rayan)**  
📍 Brazil

---

<a id="portugues-brasil"></a><a id="portugues"></a>
## Português (Brasil)

### 1. Sobre a Iniciativa

O **CivIA** é uma iniciativa independente de pesquisa e desenvolvimento de software voltada à aplicação de inteligência artificial na Engenharia Civil.

Integrando domínio técnico de engenharia civil e práticas modernas de engenharia de software, o CivIA investiga o uso de sistemas multiagentes para apoiar a auditoria de contratos, termos aditivos, escopo de projeto e boletins de medição de obras — com rastreabilidade rigorosa por documento e página e supervisão humana em decisões críticas.

Este repositório apresenta uma visão institucional do CivIA e demonstrações selecionadas de sua evolução atual.

---

### 2. Competências e Capacidades Principais

- **Orquestração Multiagente e Auditores Especializados:** Decomposição de consultas entre contratos, termos aditivos, memoriais descritivos (`.pdf`), planilhas de medição (`.xlsx`) e fontes públicas oficiais — acionando sob demanda auditores especializados em análise jurídica e conferência de medições.
- **Governança Human-in-the-Loop (HITL):** Triagem automática de risco que pausa o fluxo em cenários sensíveis (aditivos, reintrodução de escopo suprimido e glosas de medição), permitindo ao engenheiro responsável aprovar, editar ou redirecionar o parecer antes da emissão.
- **Inferência Híbrida (Nuvem e GPU Local):** Alternância direta entre provedores em nuvem e **execução local no próprio dispositivo (`CivIA Local`)**, viabilizando análises sobre acervos confidenciais com processamento local.
- **Verificação Matemática Determinística e Memória:** Conferência algorítmica assistida por ferramentas para apuração de saldos contratuais, limites legais de aditivos e acumulados medidos, mitigando erros aritméticos, integrada ao histórico persistente de sessões.

---

### 3. Demonstração

Na gestão de obras e contratos, valores, cláusulas e alterações de escopo ficam distribuídos entre múltiplos documentos e planilhas — cenário em que leituras isoladas geram riscos financeiros e de conformidade.

🎥 **[Assistir à demonstração no LinkedIn](https://lnkd.in/p/dcjHDN_s)**

#### Fluxo Multiagente e Revisão Humana (HITL)

*Cenário: A construtora protocola pedido de aditivo de R$ 450 mil para construir uma nova quadra coberta (após a cobertura original ter sido suprimida em aditivo anterior) junto à Proposta de Medição 03 (R$ 260 mil).*

![CivIA — Subagentes Especializados em Execução](assets/01-subagentes-em-execucao.png)
*1. Orquestração em tempo real: dois auditores especializados executando em paralelo durante a inspeção das cláusulas e planilhas da obra.*

![CivIA — Rastreabilidade de 8 Etapas e Parecer Técnico](assets/02-rastreabilidade-etapas-parecer.png)
*2. Rastreabilidade e evidências: 8 etapas de busca documental e web, cálculo determinístico, acionamento dos auditores especializados (`Auditor Jurídico` e `Auditor de Medições`) e parecer fundamentado.*

| Alerta de Risco Alto (HITL) | Intervenção do Engenheiro |
| :---: | :---: |
| ![CivIA — Trava de Revisão Humana em Risco Alto](assets/03-governanca-alerta-risco-hitl.png) | ![CivIA — Engenheiro Rejeitando com Orientação Técnica](assets/04-intervencao-humana-feedback.png) |

*3–4. Governança humana na prática: alerta automático destacando reintrodução de escopo suprimido (+581,82% sobre a referência original) e glosas de R$ 121 mil — seguido pela orientação direta do engenheiro para expurgar os itens irregulares e redigir resposta formal à construtora.*

![CivIA — Tabela Final de Glosas e Minuta à Construtora](assets/05-auditoria-glosas-minuta-final.png)
*5. Entrega executiva final: tabela auditada de glosas (itens `02.01`, `04.02` e `09.01`, totalizando R$ 121.000,00; R$ 139.000,00 elegíveis para atesto) e minuta sucinta pronta para envio à contratada.*

#### Execução Local e Interface Adaptativa (`CivIA Local`)

| Modo Local — Tema Claro | Modo Local — Tema Escuro |
| :---: | :---: |
| ![CivIA Local — Tema Claro](assets/civia-modo-local-claro.png) | ![CivIA Local — Tema Escuro](assets/civia-modo-local-escuro.png) |

*Modo `CivIA Local` em execução direta nos recursos do dispositivo, com indicação contextual de operação local e temas claro/escuro.*

---

### 4. Tecnologias e Áreas

- **Programação:** Python
- **Inteligência Artificial:** Fluxos Multiagentes, RAG (Retrieval-Augmented Generation), Governança Human-in-the-Loop (HITL) e Inferência Híbrida de LLMs (Nuvem e Local)
- **Desenvolvimento de Software:** Aplicações Web, Streaming em Tempo Real, Memória Persistente de Sessões e Integração de Ferramentas Computacionais
- **Domínio de Aplicação:** Engenharia Civil, Gestão Contratual de Obras e Auditoria de Medições

---

<a id="status-do-projeto"></a>
### 5. Status do Projeto

> **Status:** Iniciativa independente de pesquisa e desenvolvimento em andamento.

Este repositório possui finalidade estritamente institucional e demonstrativa. A implementação integral e os materiais internos de desenvolvimento permanecem privados.

---

### 6. Perfil Profissional

Desenvolvido por **Maiky Rayan**, engenheiro civil com foco na integração entre engenharia, desenvolvimento de software e inteligência artificial aplicada.

💼 **[Conectar no LinkedIn](https://www.linkedin.com/in/maiky-rayan)**  
📍 Brasil

---

&copy; 2026 CivIA · Pesquisa e Desenvolvimento Independente.

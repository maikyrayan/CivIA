<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/civia-logo-dark-256.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/civia-logo-light-256.png">
    <img src="assets/civia-logo-light-256.png" width="88" height="88" alt="CivIA Logo">
  </picture>

# CivIA — AI Applied to Civil Engineering

> **Independent research and software development initiative exploring agentic AI systems for technical auditing, contract management, and construction workflows.**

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

Combining civil engineering domain knowledge with modern software engineering, CivIA investigates how agentic AI workflows can assist engineers in consulting project scope, contracts, amendments, and measurement spreadsheets with strict source traceability by document and page.

This repository provides an institutional overview of CivIA and selected demonstrations of its current capabilities.

---

### 2. Core Capabilities

- **Agentic Cross-Document Analysis:** Multi-step orchestration across contracts, contract amendments, technical specifications (`.pdf`), measurement sheets (`.xlsx`), and external economic indices, with explicit citations.
- **Hybrid Inference (Cloud & Local GPU):** Seamless switching between frontier cloud providers and **on-device local execution (`CivIA Local`)**, enabling confidential document analysis using local hardware resources.
- **Deterministic Financial Verification:** Tool-assisted mathematical validation of contractual balances, statutory amendment caps, and cumulative measurements to prevent arithmetic hallucinations.
- **Python Architecture & Technical UX:** Modular, typed Python backend paired with persistent session history and a high-contrast web interface featuring adaptive light and dark themes.

---

### 3. Demonstration

In construction and contract administration, critical figures and clauses are often fragmented across contracts, addenda, and spreadsheets—creating financial and compliance risks when evaluated in isolation.

Explore how CivIA addresses this challenge:

🎥 **[Watch the demonstration on LinkedIn](https://lnkd.in/p/dcjHDN_s)**

#### Interface & Hybrid Execution Overview

![CivIA — Initial Interface](assets/civia-interface-inicial.png)
*Initial workspace connected to the project document base, featuring session history and unified cloud/local provider selection.*

| Local Execution — Light Theme | Local Execution — Dark Theme |
| :---: | :---: |
| ![CivIA Local — Light Theme](assets/civia-modo-local-claro.png) | ![CivIA Local — Dark Theme](assets/civia-modo-local-escuro.png) |

*`CivIA Local` mode running directly on device hardware, with contextual status feedback and adaptive light/dark visual themes.*

![CivIA — Cross-Document Audit in Local Mode](assets/civia-auditoria-modo-local.png)
*On-device contractual balance audit cross-referencing the base contract, two amendments (`.pdf`), and two measurement bulletins (`.xlsx`) to detect a R$ 246,000 discrepancy with explicit source citations.*

---

### 4. Technologies & Areas

- **Programming:** Python
- **Artificial Intelligence:** Agentic Workflows, Retrieval-Augmented Generation (RAG), Cloud & Local LLM Inference
- **Software Development:** Web Applications, Persistent Session Memory & Computational Tool Calling
- **Application Domain:** Civil Engineering, Construction Contracts & Cost Control

---

<a id="project-status"></a>
### 5. Project Status

> **Status:** Ongoing independent research and development initiative.

This repository serves exclusively as an institutional showcase and professional portfolio. The complete implementation and internal development assets remain private.

---

### 6. Professional Profile

Developed by **Maiky Rayan**, Civil Engineer focused on the intersection of engineering expertise, software development, and artificial intelligence.

💼 **[Connect on LinkedIn](https://www.linkedin.com/in/maiky-rayan)**  
📍 Brazil

---

<a id="portugues-brasil"></a><a id="portugues"></a>
## Português (Brasil)

### 1. Sobre a Iniciativa

O **CivIA** é uma iniciativa independente de pesquisa e desenvolvimento de software voltada à aplicação de inteligência artificial na Engenharia Civil.

Integrando domínio técnico de engenharia civil e práticas modernas de engenharia de software, o CivIA investiga o uso de fluxos agênticos para apoiar a consulta de escopo, contratos, termos aditivos e boletins de medição de obras, com referência direta ao documento e à página.

Este repositório apresenta uma visão institucional do CivIA e demonstrações selecionadas de sua evolução atual.

---

### 2. Competências e Capacidades Principais

- **Orquestração Agêntica e Cruzamento Documental:** Decomposição de consultas técnicas cruzando contratos, termos aditivos, memoriais descritivos (`.pdf`), planilhas de medição (`.xlsx`) e índices econômicos oficiais, com citação explícita das fontes.
- **Inferência Híbrida (Nuvem e GPU Local):** Alternância direta entre provedores em nuvem e **execução local no próprio dispositivo (`CivIA Local`)**, viabilizando análises sobre acervos sensíveis com processamento local.
- **Verificação Matemática Determinística:** Conferência algorítmica assistida por ferramentas para apuração de saldos contratuais, limites legais de aditivos e acumulados medidos, mitigando erros aritméticos.
- **Arquitetura em Python e UX Técnica:** Backend modular e tipado com persistência de sessões, integrado a uma interface web responsiva de alto contraste nos temas claro e escuro.

---

### 3. Demonstração

Na gestão de obras e contratos, valores, prazos e alterações de escopo ficam distribuídos entre múltiplos documentos e planilhas — cenário em que leituras isoladas podem gerar aprovações indevidas ou divergências financeiras.

Conheça uma demonstração prática de como o CivIA atua nesse contexto:

🎥 **[Assistir à demonstração no LinkedIn](https://lnkd.in/p/dcjHDN_s)**

#### Visão da Interface e Execução Híbrida

![CivIA — Interface Inicial](assets/civia-interface-inicial.png)
*Tela inicial conectada ao acervo documental da obra, com histórico de sessões e seletor unificado entre provedores em nuvem e execução local.*

| Modo Local — Tema Claro | Modo Local — Tema Escuro |
| :---: | :---: |
| ![CivIA Local — Tema Claro](assets/civia-modo-local-claro.png) | ![CivIA Local — Tema Escuro](assets/civia-modo-local-escuro.png) |

*Modo `CivIA Local` em execução direta nos recursos do dispositivo, com indicação contextual de operação local e temas claro/escuro.*

![CivIA — Auditoria Documental em Modo Local](assets/civia-auditoria-modo-local.png)
*Auditoria de saldo contratual executada localmente, cruzando contrato base, dois termos aditivos (`.pdf`) e dois boletins de medição (`.xlsx`) para identificar uma divergência de R$ 246 mil com referência direta às fontes.*

---

### 4. Tecnologias e Áreas

- **Programação:** Python
- **Inteligência Artificial:** Fluxos Agênticos, RAG (Retrieval-Augmented Generation) e Inferência Híbrida de LLMs (Nuvem e Local)
- **Desenvolvimento de Software:** Aplicações Web, Memória Persistente de Sessões e Integração de Ferramentas Computacionais
- **Domínio de Aplicação:** Engenharia Civil, Gestão Contratual de Obras e Controle de Medições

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

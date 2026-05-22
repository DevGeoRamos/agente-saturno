# 🪐 Agente Saturno — Consultor de Vendas com IA Generativa

> **Projeto acadêmico (TCC)** desenvolvido no Bootcamp IA & LLM da **SoulCode Academy**, pelo **Grupo Saturno**, tendo a **NEOOH** como caso real de negócio.
> Tema 1 — *Gestão de Fluxo e Logística de Massa*.

![Status](https://img.shields.io/badge/status-projeto%20acad%C3%AAmico-blueviolet)
![IA](https://img.shields.io/badge/IA-Vertex%20AI%20Agent%20Builder-1A73E8)
![RAG](https://img.shields.io/badge/t%C3%A9cnica-RAG-00C896)
![Metodologia](https://img.shields.io/badge/vendas-SPIN%20Selling-E91E8C)

---

## 📌 Visão geral

O **Agente Saturno** é um **consultor de vendas com IA generativa** que atua como um **SDR (Sales Development Representative)** para o mercado de **Mídia Out-of-Home (DOOH)**. Em vez de um chatbot genérico, é uma ferramenta comercial que **conduz conversas consultivas, identifica necessidades, apresenta soluções de mídia e qualifica leads** para o time comercial da NEOOH.

> ⚠️ **Sobre o acesso:** por se tratar de um projeto acadêmico com custo de API associado, o agente **não é mantido publicamente no ar**. Este repositório documenta a solução, a arquitetura e os resultados como estudo de caso.

---

## 🎯 O problema

A **NEOOH** é uma das principais operações brasileiras de mídia Out-of-Home, líder em mídia aeroportuária e em terminais rodoviários:

- **46 mil+** telas digitais
- **+900 milhões** de impactos por ano
- **180+** terminais de passageiros
- **700+** municípios atendidos
- 1ª empresa OOH do mundo a neutralizar **100% da pegada de carbono**

O desafio: qualificar o grande volume de prospects de forma consultiva e padronizada, liberando o time comercial para focar em leads de alto potencial.

---

## 💡 A solução

Um agente que aplica a metodologia **SPIN Selling** (Situação → Problema → Implicação → Necessidade) de forma autônoma para conduzir o prospect até o próximo passo comercial.

**O que o agente faz:**
- 🎯 Conduz conversas consultivas com SPIN Selling
- ✈️ Apresenta o portfólio da NEOOH (aeroportos — público A/B; rodoviárias — público C/D/E)
- 📊 Explica métricas reais: OTS, Audiência Real, Dwell Time e campanhas via GEOOH
- 🌿 Comunica o diferencial sustentável (OOH Carbon Free)
- 📋 Qualifica e captura leads com dados de contato para o time comercial
- 🛡️ Mantém **blindagem de escopo** (guardrails) para evitar desvios de assunto

---

## 🏗️ Arquitetura & Stack

| Camada | Tecnologia |
|---|---|
| **Motor de IA** | Google Cloud **Vertex AI Agent Builder** |
| **Base de conhecimento** | **RAG** (Retrieval-Augmented Generation) com dados reais da NEOOH |
| **Interface conversacional** | **DF-Messenger** |
| **Front-end** | HTML5, CSS3, JavaScript |
| **Hospedagem** | Google Cloud Run |
| **Metodologia de vendas** | SPIN Selling |

O **RAG** garante que as respostas sejam precisas e baseadas em dados reais da empresa, em vez de respostas genéricas do modelo de linguagem.

---

## 🖼️ Capturas de tela

### A solução em ação — Site & Agente

![Site e agente](site-agente-1.png)
![Site e agente 2](site-agente-2.png)
![Site](site-1.png)
![Site 2](site-2.png)
![Site 3](site-3.png)

### Apresentação do projeto

![Apresentação](apresentacao-1.png)
![Apresentação 2](apresentacao-2.png)
![Apresentação 3](apresentacao-3.png)
![Apresentação 4](apresentacao-4.png)
![Apresentação 5](apresentacao-5.png)

> As imagens aparecem assim que você subir os arquivos **em PNG**, com estes nomes exatos, na raiz do repositório.
---

## 👥 Grupo Saturno

- Geovane Ramos
- Aline Pessôa
- Sara Borges Lopes de Sousa
- Edlaine de Souza Ozetto
- Maria Clara Fagundes

**Orientação:** Profª. Alanis Urquisa Dias Moreira

---

## 🙏 Créditos

Projeto desenvolvido no **Bootcamp IA & LLM da SoulCode Academy**, em parceria com a **NEOOH** (Martech & IA).

---

*Estudo de caso — desenvolvimento acadêmico. Marcas e dados pertencem aos seus respectivos detentores.*

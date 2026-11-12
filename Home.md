# 👋 Bem-vindo à Wiki do WikiLaw

Esta wiki é o centro de documentação colaborativa do projeto **WikiLaw**, desenvolvido pela equipe **Forge** na FATEC. Aqui você encontra a arquitetura do sistema, os padrões da equipe, a documentação das sprints e os guias de ambiente, CI, deploy e QA.

## ⚖️ Sobre o projeto

O WikiLaw é uma plataforma de pesquisa jurídica que reúne, em um único acervo, **jurisprudência**, **precedentes** e **doutrina** coletados de fontes públicas (DataJud/CNJ, TJDFT, STJ, Pangea/BNP, BDJur, BDTD e SciELO). Sobre esse acervo, o usuário pode:

- 🔎 pesquisar por **palavras-chave** ou por **similaridade** com a descrição do caso;
- 📎 anexar um documento do caso (PDF ou DOCX) para enriquecer a pesquisa;
- 📊 acompanhar indicadores e gráficos da pesquisa no **dashboard**;
- 🤖 gerar uma **análise jurídica com IA** (Google Gemini), com citações ligadas às fontes utilizadas;
- 📄 exportar os resultados em **PDF**.

**Stack:** Spring Boot 4 (Java 25) · React 19 + TypeScript + Vite · PostgreSQL 16 com pgvector · serviço de embeddings em Python · Docker Compose.

🔗 Repositório principal: [Forge-Fatec/wikilaw](https://github.com/Forge-Fatec/wikilaw)

## 📚 Índice

| # | Página | Conteúdo |
|---|---|---|
| 1 | [Documentação Básica de Sistema](1.-Documentação-Básica-de-Sistema) | Fluxo de dados, módulos do frontend, ingestão e dependências do backend |
| 2 | [Padrões de Desenvolvimento](2.-Padrões-de-Desenvolvimento) | Convenções de código, branches e commits |
| 3 | [Documentação de Produto](3.-Documentação-de-Produto) | Visão do produto, requisitos e backlog |
| 4 | [Documentação das Sprints](4.-Documentação-das-Sprints) | Planejamento, entregas e retrospectivas |
| 5 | [Funções da equipe](5.-Funções-da-equipe) | Papéis Scrum e responsabilidades |
| 6 | [Acordos da equipe](6.-Acordos-da-equipe) | Regras de convivência, carga horária e comunicação |
| 7 | [Histórico de penalidades](7.-Histórico-de-penalidades) | Registro de strikes |
| 8 | [Ambiente de desenvolvimento](8.-Ambiente-de-desenvolvimento) | Como subir o projeto localmente |
| 9 | [CI](9.-CI) | Pipeline de integração contínua |
| 10 | [Busca e Inteligência Artificial](10.-Busca-e-Inteligência-Artificial) | Embeddings, busca vetorial, busca de documentos e análise com IA |
| 11 | [Histórico de Conversa com Cliente](11.-Histórico-de-Conversa-com-Cliente) | Registro das reuniões com o cliente |
| 12 | [DevOps](12.-DevOps) | Containers, observabilidade e qualidade |
| 13 | [Instruções de setup do deploy](13.-Instruções-de-setup-do-deploy) | Passo a passo do deploy |
| 14 | [QA](14.-QA) | Estratégia de testes e qualidade |

👉 Navegue também pelo menu lateral para explorar todo o conteúdo!

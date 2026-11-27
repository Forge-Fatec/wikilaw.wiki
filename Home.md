# 👋 Bem-vindo à Wiki do WikiLaw

Esta wiki é o centro de documentação colaborativa do projeto **WikiLaw**, desenvolvido pela equipe **Forge** na FATEC. Aqui você encontra a arquitetura do sistema, os padrões da equipe, a documentação das sprints e os guias de ambiente e o fluxo DevOps (CI, testes, QA, deploy e monitoramento).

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
| 9 | [Busca e Inteligência Artificial](9.-Busca-e-Inteligência-Artificial) | Embeddings, busca vetorial, busca de documentos e análise com IA |
| 10 | [Histórico de Conversa com Cliente](10.-Histórico-de-Conversa-com-Cliente) | Registro das reuniões com o cliente |
| 11 | [DevOps](11.-DevOps) | Fluxo DevOps por etapa: Req Track, versionamento, CI, BD, testes, [QA](11.-DevOps#6%EF%B8%8F%E2%83%A3-qa), docs, [deploy](11.-DevOps#8%EF%B8%8F%E2%83%A3-deploy-autom%C3%A1tico) e monitoramento |
| 12 | [Visão do Projeto](12.-Visão-do-Projeto) | Estrutura, ferramentas e o porquê de cada uma, coleta e tratamento de dados, gargalos, escalabilidade e continuidade |
| 13 | [Contrato e Operação](13.-Contrato-e-Operação) | Responsabilidades antes e depois da entrega, processo para lidar com problemas e contrato com o cliente final |
| 14 | [Rastreabilidade de Requisitos](14.-Rastreabilidade-de-Requisitos) | Relação entre RF01–RF13, user stories do README e tasks no Jira |
| 15 | [Infraestrutura e Testes em VMs](15.-Infraestrutura-e-Testes-em-VMs) | Configurações medidas, carga com 30 sessões, prints reais, relatório Word e orçamento |

👉 Navegue também pelo menu lateral para explorar todo o conteúdo!

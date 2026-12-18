---
title: "Manter-se informado: medição da supervisão humana da pesquisa em IA mediada por agentes"
date: 2026-12-18
categoria: "agents"
fonte: "OpenAI"
fonteUrl: "https://openai.com/index/human-oversight-of-ai-research"
resumo: "A OpenAI mede a supervisão humana na pesquisa de IA, monitorando as decisões que o Codex toma ao projetar experimentos e com que frequência os pesquisadores conseguem identificá-las."
destaque: false
---

Acreditamos que as pessoas devem permanecer no controle do futuro ⁠ — inclusive do futuro do desenvolvimento da IA. Se continuarmos a expandir as capacidades dos modelos sem aumentar nossa capacidade de compreensão, corremos o risco de delegar ⁠ (abre em uma nova janela) as principais decisões que moldam a IA à própria IA. Tomar decisões baseadas em evidências, especialmente no que diz respeito à segurança e ao alinhamento, é importante para reduzir a p erda de Controlar os riscos

Recentemente, publicamos relatórios sobre a rápida ⁠ adoção ⁠ de agentes de IA para realizar pesquisas na OpenAI e um artigo sobre a importância de preservar a compreensão humana ⁠. Hoje, damos continuidade a esse trabalho compartilhando investigações sobre as decisões mais impactantes que os agentes tomam durante o processo de pesquisa, como os pesquisadores humanos os supervisionam e o quão bem os pesquisadores entendem os sistemas que usam.

Na OpenAI, os agentes são amplamente usados ⁠ para escrever código, realizar experimentos e fazer análises de dados. Ao fazer isso, os agentes tomam muitas decisões de implementação para concluir a tarefa do pesquisador. Ao longo do processo, os agentes também podem tomar decisões que alteram o que um experimento está testando e, como resultado, como os resultados devem ser interpretados. Compreender as decisões de design de pesquisa que os agentes tomam é especialmente importante para os pesquisadores tirarem conclusões sólidas de seus experimentos.

Para medir a frequência das decisões de design orientadas por agentes, aplicamos um classificador com prompts a mais de 150 mil janelas de contexto internas 1, abrangendo o período de 1º de abril a 30 de novembro 2. Devido ao aumento da adoção de agentes, o Codex tomou 16 vezes mais decisões de design em novembro do que em abril. Entre a equipe de pesquisa, 20% de todas as conversas continham pelo menos uma decisão de design orientada por agentes.

Temos especial interesse em entender o quão importantes são essas decisões. Para isso, categorizamos cada decisão de design em um dos cinco níveis.

Julgamento individual (L1): um único grau de liberdade de pesquisa. Por exemplo, definir um hiperparâmetro para um experimento.

Julgamento metodológico (L2): um número reduzido de graus de liberdade de pesquisa. Por exemplo, alterar uma função de perda quando solicitado com base nos resultados ou aplicar um ou mais critérios a uma população de amostras.

Delineamento experimental (N3): decidir qual experimento realizar para responder a uma pergunta de pesquisa específica. Por exemplo, sequenciar ablações para identificar a causa de um comportamento emergente.

---

**Fonte original:** [OpenAI](https://openai.com/index/human-oversight-of-ai-research)

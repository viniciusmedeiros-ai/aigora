---
title: "Reconstrução de estruturas moleculares com IA"
date: 2026-12-10
categoria: "atualizacoes"
fonte: "OpenAI"
fonteUrl: "https://openai.com/index/reconstructing-molecular-structures-with-ai"
resumo: "A OpenAI e a Ligo Biosciences criaram o CryoAnalysisBench para testar a IA em 100 tarefas de criomicroscopia eletrônica (crio-ME). O GPT-6.2 Astra obteve resultados iguais aos de especialistas em algumas estruturas moleculares mais simples."
destaque: false
---

A aceleração de avanços nas ciências da vida será um impacto marcante da AGI. Se desenvolvida e implementada de forma eficaz, a IA tem o potencial de ampliar o trabalho dos cientistas e ajudar a levar novos medicamentos aos pacientes com mais rapidez.

Os benchmarks são essenciais para entender onde a IA pode contribuir e onde são necessárias melhorias adicionais.

Estamos apresentando o CryoAnalysisBench, focado em entender como o GPT‑6.2 Astra pode contribuir para o estudo de estruturas moleculares, um trabalho que sustenta o trabalho de descoberta de medicamentos em todo o setor. A pesquisa analisa especificamente onde os agentes de IA desenvolvidos com base nesses modelos de ponta têm utilidade prática.

Compreender os processos biológicos e as doenças depende do conhecimento das estruturas das moléculas que os sustentam. Os cientistas usam a microscopia crioeletrônica (crio-ME) para visualizar grandes estruturas moleculares de complexos biológicos em condições quase nativas. Transformar os dados do microscópio em uma estrutura requer uma computação substancial e o parecer de especialistas. A análise de dados de criomicroscopia eletrônica pode levar semanas, limitando a rapidez com que os cientistas podem transformar dados experimentais em conhecimento biológico.

Neste blog, estamos demonstrando a capacidade dos agentes de IA de realizar de forma independente grande parte da análise de criomicroscopia eletrônica (crio-ME). O GPT‑6.2 Astra pode reconstruir mapas de densidade a partir de vídeos brutos de microscópio e criar modelos atômicos a partir de mapas fornecidos e sequências de proteínas. O GPT‑6.2 Astra se aproximou ou igualou o desempenho de especialistas sem depender de softwares especializados, como o RELION ou o Coot, sugerindo que A família de modelos GPT‑6.2 tem capacidades intrínsecas de raciocínio sobre dados brutos de criomicroscopia eletrônica.

Em vez de depender de softwares de criomicroscopia eletrônica consagrados, o Astra desenvolveu seus próprios métodos computacionais, escrevendo códigos e usando resultados intermediários para orientar sua análise. Ele processou milhares de vídeos brutos, realizou a correção de movimento, selecionou e classificou partículas e refinou densidades e modelos atômicos. Em alguns conjuntos de dados, ele concluiu as análises em apenas algumas horas.

Para avaliar essas capacidades de forma sistemática, criamos o CryoAnalysisBench em parceria com a Ligo Biosciences: um benchmark de 100 tarefas que abrangem a reconstrução de mapas, a construção de modelos atômicos e a melhoria da resolução local. O CryoAnalysisBench avalia os resultados dos agentes em comparação com estruturas produzidas por especialistas em um conjunto diversificado de complexos moleculares.

A criomicroscopia eletrônica (crio-ME) permite que os cientistas determinem estruturas moleculares por meio da geração de imagens de partículas em uma fina camada de gelo. O microscópio registra imagens bidimensionais com ruído de partículas em diferentes orientações. Para reconstruir um mapa de densidade, os cientistas devem recuperar a estrutura da molécula a partir de terabytes de imagens com ruído. Eles inspecionam repetidamente os resultados intermediários e ajustam a análise, decidindo quais quais partículas reter, quais simetrias aplicar e se um refinamento adicional melhora o mapa. Quando o mapa está suficientemente detalhado, os cientistas podem construir um modelo atômico que se ajuste à densidade, descrevendo as posições dos átomos individuais dentro do complexo molecular. Essas etapas exigem uma quantidade considerável de cálculos e o parecer de especialistas, podendo levar semanas de trabalho.

---

**Fonte original:** [OpenAI](https://openai.com/index/reconstructing-molecular-structures-with-ai)

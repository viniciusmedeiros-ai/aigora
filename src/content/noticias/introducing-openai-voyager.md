---
title: "Apresentamos o OpenAI Voyager"
date: 2026-12-21
categoria: "atualizacoes"
fonte: "OpenAI"
fonteUrl: "https://openai.com/index/voyager"
resumo: "O OpenAI Voyager é um novo programa que oferece às empresas e aos pesquisadores acesso aos próximos grandes avanços nas capacidades de IA para resolver problemas de longa data e alcançar resultados antes impossíveis."
destaque: false
---

A capacidade de design de chips é um dos maiores fatores para tornar os sistemas de IA mais rápidos e eficientes. Já mostramos anteriormente como nossos modelos ajudaram a aprimorar o Jalapeño, nosso primeiro chip de inferência personalizado, bem como os principais projetos de GPU e CPU da AMD. Nossos resultados mais recentes com o GPT-Ada sugerem que chegamos a um ponto de inflexão na capacidade da IA de projetar chips cada vez mais complexos do zero.

No nosso trabalho com projetos complexos de chips proprietários, o GPT-Ada resolveu problemas que estavam além das capacidades dos nossos modelos anteriores. Para ilustrar esse progresso, aprofundamos nossa avaliação anterior, em que pedimos aos modelos que projetassem núcleos RISC-V de 32 bits relativamente simples. Desta vez, fornecemos ao GPT-Ada uma especificação por escrito e pedimos que ele projetasse um núcleo 64 bits significativamente mais complexo e de alto desempenho. Núcleo de CPU RISC-V do zero. O objetivo era superar um núcleo de referência RISC-V fora de ordem, mantendo-se dentro de um limite fixo na área do chip. O núcleo tinha que executar corretamente o conjunto de instruções padrão RISC-V RV64GC e seguir as regras que regem a forma como os dados são compartilhados em todo o sistema. Deixamos a microarquitetura a cargo do modelo, que então escreveu o código de nível de transferência de registros (RTL) para implementá-lo.

Usamos ferramentas de automação de projeto eletrônico (EDA) durante todo o processo para verificar os projetos e estimar seu desempenho. Para verificar se cada núcleo funcionava conforme o esperado, comparamos o comportamento na simulação com o Spike, um simulador de referência RISC-V. Com o máximo esforço de raciocínio, 90% dos projetos do nosso modelo atenderam a todos os três critérios, superando o núcleo de referência em todas as cargas de trabalho reservadas.

Na simulação, o núcleo RISC-V projetado pelo GPT-Ada inicializa o Linux e passa em um teste de memória.

Para estimar a taxa de transferência, medida em instruções por segundo, multiplicamos o número de instruções que cada projeto concluiu por ciclo de clock na simulação pela sua velocidade máxima de clock estimada. Os projetos aprovados do nosso modelo alcançaram uma taxa de transferência média estimada 5,0 vezes maior do que a do núcleo de referência. Em comparação, os projetos aprovados do GPT-6.3 Astra tiveram uma média de 2,1×, enquanto os do GPT-6.2 Astra tiveram uma média de 1,6×.

Calculamos a média do rendimento estimado entre os projetos aprovados e ponderamos as contagens de tokens em todas as tentativas com os dados de uso disponíveis.

Também avaliamos nosso modelo na parte de design de chips do GDPx ⁠ (abre em uma nova janela), um benchmark desenvolvido pela SemiAnalysis que mede se a IA consegue identificar falhas de design, melhorar o desempenho dentro de limites rígidos de consumo de energia e área do chip e otimizar o layout físico de um chip.

O GPT-Ada alcança 37,1 pontos no modo persistente, mais do que o dobro da pontuação do Claude Fable 5.2, que é de 15,6 pontos. Esses resultados sugerem que a IA pode assumir tarefas cada vez mais complexas em todo o processo de desenvolvimento de chips, desde o projeto de circuitos até a verificação de que eles funcionam conforme o esperado.

---

**Fonte original:** [OpenAI](https://openai.com/index/voyager)

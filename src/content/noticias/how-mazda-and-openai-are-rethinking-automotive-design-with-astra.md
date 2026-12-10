---
title: "Como a Mazda e a OpenAI estão repensando o design automotivo com o Astra"
date: 2026-12-09
categoria: "agents"
fonte: "OpenAI"
fonteUrl: "https://openai.com/index/mazda-openai-automotive-design-astra"
resumo: "A Mazda e a OpenAI exploram agentes de IA para o design automotivo, usando simulações para testar componentes de colisão, melhorar a aerodinâmica e embasar pesquisas futuras."
destaque: false
---

Recentemente, compartilhamos avanços nos recursos dos modelos que estão acelerando o uso da IA na engenharia física. Agora, estamos trabalhando com parceiros para aplicar esses recursos a problemas do mundo real. Hoje, estamos compartilhando o que aprendemos com nossa colaboração com a Mazda.

Nossos engenheiros de implantação avançada trabalharam em conjunto com as equipes de aerodinâmica e segurança em acidentes da Mazda para entender seus desafios de engenharia e explorar como a IA poderia funcionar dentro de suas ferramentas, fluxos de trabalho e restrições de design existentes.

Junto com a equipe de segurança contra colisões da Mazda, começamos a projetar um absorvedor de impacto, um componente que fica atrás do para-choque e se deforma para absorver energia durante uma colisão. Começamos com um simples blank retangular e pedimos à Astra para encontrar uma forma que absorvesse o máximo de energia possível, mantendo a força de pico que ela transmite ao restante do veículo abaixo de um limite especificado.

Primeiro, incorporamos as diretrizes de design e simulação da Mazda às habilidades do Codex. Em seguida, a Astra usou essas habilidades para explorar autonomamente diferentes formatos de absorvedores de impacto no Siemens NX, prepará-los para simulação usando o HyperMesh para dividir os modelos digitais em elementos menores (um processo chamado malhagem) e executar simulações complexas de colisões. Ao analisar como a peça se dobrou durante a simulação, a Astra pôde decidir onde e como alterar a forma tridimensional da estrutura de absorção de impacto para a próxima iteração. Depois de dezenas de iterações, a Astra encontrou um design que, na simulação, absorvia quase o dobro de energia que o blank retangular, pesando menos e transmitindo a mesma força de pico.

A Astra projeta e malha de forma autônoma um absorvedor de impacto e, em seguida, simula uma colisão. Ela analisa como a peça se deforma e usa o que aprende para iterar no design a fim de absorver mais energia.

Aplicamos uma abordagem semelhante com a equipe de aerodinâmica da Mazda para reduzir o arrasto do veículo. Começamos com a parte superior da dianteira, um painel que conecta a grade e o capô. À medida que o ar flui para cima e sobre a dianteira do carro, ele pode se afastar da superfície, causando turbulência, perda de energia e, por fim, aumento do arrasto no veículo.

Trabalhamos com a Astra para explorar formas da parte superior da carenagem que ajudariam o fluxo de ar a permanecer aderido à superfície. Para comparar os projetos, usamos o déficit de pressão total local como um indicador de quanta energia era perdida à medida que o ar passava pelo nariz.

A Astra remodelou o painel de forma autônoma, realizou simulações OpenFOAM da parte dianteira do carro e analisou o fluxo de ar para orientar a próxima iteração. Em cerca de 24 horas, ela testou dezenas de projetos e encontrou um com um déficit de pressão local 12,8% menor do que o painel de produção. Ao longo do processo, a Astra gerou visualizações e relatórios para ajudar engenheiros e designers a entender por que alguns formatos tiveram um desempenho melhor do que outros. melhor do que outras.

---

**Fonte original:** [OpenAI](https://openai.com/index/mazda-openai-automotive-design-astra)

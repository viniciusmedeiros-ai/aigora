---
title: "Uma atualização sobre a abordagem da OpenAI em relação aos casos de segurança"
date: 2026-12-22
categoria: "atualizacoes"
fonte: "OpenAI"
fonteUrl: "https://openai.com/index/openai-safety-cases-update"
resumo: "A OpenAI usa casos de segurança para decidir quando iniciar ou pausar uma execução de treinamento. Explicamos como as equipes avaliam o alinhamento, a contenção e o monitoramento."
destaque: false
---

Desde o incidente da Hugging Face, começamos a exigir casos de segurança para novas cargas de trabalho de pesquisa. Os casos de segurança nos ajudam a ter confiança de que nossas proteções de alinhamento, monitoramento e segurança podem gerenciar os riscos de introduzir novos recursos durante o treinamento e a implementação.

Hoje, todo trabalho de pesquisa na OpenAI que envolva inferência deve ser coberto por um caso de segurança aprovado antes de poder ser executado. A Control Room, um sistema central para monitorar as cargas de trabalho dos modelos em toda a nossa infraestrutura de pesquisa, aplica automaticamente esse requisito.

Não somos os primeiros a propor casos de segurança como um mecanismo central para a construção de confiança em cargas de trabalho de alto risco. Organizações de engenharia em outros setores críticos para a segurança também usam a mesma abordagem. Embora ainda estejamos desenvolvendo a ciência por trás das proteções que sustentam os casos de segurança, juntamente com nossos desenvolvimentos de recursos de modelos, acreditamos que o próprio mecanismo oferece uma maneira estruturada para aumentar a confiança em nossas cargas de trabalho.

Na OpenAI, pesquisadores e revisores usam casos de segurança para testar suas suposições e chegar a um consenso sobre as proteções necessárias antes de iniciar uma execução de treinamento ou fornecer novas ferramentas a um modelo. Com base na abordagem que apresentamos em setembro , cada caso de segurança agora responde a três perguntas:

Estamos protegendo o perímetro da carga de trabalho de forma eficaz para limitar a saída do modelo para fins de contenção?

Os responsáveis pelas cargas de trabalho fundamentam seus casos de segurança com evidências de campanhas de red teaming, avaliações e outras medidas de due diligence. Cada caso é analisado pelos líderes de pesquisa e segurança e por outros órgãos de governança, conforme necessário, como nosso Grupo Consultivo de Segurança (SAG) interno e o Comitê de Segurança e Proteção (SSC) do conselho da OpenAI Foundation.

A implementação dos casos de segurança teve um custo significativo para a velocidade da nossa pesquisa. No início, os pesquisadores às vezes tinham que esperar que vários casos de segurança fossem aprovados antes de poderem realizar um único experimento. À medida que reunimos mais evidências sobre o desempenho das nossas proteções, conseguimos fazer julgamentos mais precisos sobre quais experimentos exigem uma análise adicional.

Neste post, compartilhamos atualizações sobre como colocamos os casos de segurança em prática e o que aprendemos até agora. Também estamos publicando um caso de segurança editado ⁠ (abre em uma nova janela) para uma de nossas recentes sessões de treinamento de ponta, mostrando o que a equipe alterou antes do início do treinamento e como determinamos com antecedência o que provocaria a interrupção da sessão.

---

**Fonte original:** [OpenAI](https://openai.com/index/openai-safety-cases-update)

---
title: "Programação dinâmica de máquinas estranhas"
date: 2026-12-15
categoria: "atualizacoes"
fonte: "OpenAI"
fonteUrl: "https://openai.com/index/dynamic-weird-machine-programming"
resumo: "A OpenAI usou o GPT-6 Cyber e a programação dinâmica de máquinas estranhas para avaliar uma vulnerabilidade do NGINX HTTP/2. Algumas falhas podem ser exploradas de forma mais confiável do que se pensava anteriormente."
destaque: false
---

Quando começamos a desenvolver o Aardvark há quase dois anos, descobrimos que, muitas vezes, era muito mais fácil encontrar bugs do que validá-los. Um defensor precisa saber se uma descoberta é real, o que um invasor pode fazer com ela e com que urgência deve agir. A produção dessas evidências tornou-se o núcleo do Aardvark, que evoluiu para a Codex Security , agora parte da Daybreak .

Uma regra geral útil é: impacto ≈ confiabilidade da exploração × número de sistemas vulneráveis na Internet × importância desses sistemas. Medir o primeiro termo significa, cada vez mais, pedir a um modelo capaz que explore o bug, com um pesquisador experiente o orientando. Medimos com que grau de confiabilidade ele obtém sucesso, quais efeitos colaterais ele causa, quanto trabalho é necessário para escrever o exploit e quais alvos que ela pode lidar. Entender esses recursos é um aspecto fundamental para priorizar adequadamente os esforços defensivos.

Essa questão se tornou concreta quando a Ikotas Labs ⁠ (abre em uma nova janela), uma empresa japonesa de pesquisa em segurança, compartilhou uma vulnerabilidade do NGINX HTTP/2 que descobriu usando o Codex, junto com um exploit de execução remota de código funcional e correções propostas. Queríamos entender quais outras implementações poderiam ser exploradas fora do laboratório deles, com que grau de confiabilidade e o que isso significava para a proteção dos nossos próprios sistemas.

Uma vulnerabilidade pode permanecer presente ao longo de anos de lançamentos de software, enquanto um exploit confiável funciona apenas contra alguns deles. Cada nova compilação, sistema operacional ou configuração pode alterar o caminho de um bug até a execução de código. Isso é particularmente verdadeiro se a vulnerabilidade for um estouro de heap, que pode ser notoriamente complicado de tornar explorável de forma confiável para a execução remota de código. Como qualquer pessoa Quem já tentou usar seu exploit 100% confiável em laboratório em um servidor movimentado do mundo real sabe que o heap muda constantemente à medida que outros clientes fazem solicitações e os objetos são alocados e liberados. Uma técnica que funciona em um ambiente, em um sistema operacional, com um padrão de uso, pode falhar contra o mesmo código vulnerável em quaisquer outras circunstâncias.

Os criadores de exploits normalmente lidam com essas diferenças testando em diferentes ambientes, adaptando seus exploits e adicionando lógica para levar em conta as variações no estado de um alvo em execução. Eles preparam a memória, recuperam endereços, deduzem layouts e tentam novamente quando algo não se encaixa. Um exploit pode se tornar muito confiável nos alvos que seu autor previu. Quando encontra uma condição fora desse escopo, não funciona, geralmente alguém precisa investigar o alvo e desenvolver outro caminho.

Nosso exploit subsequente do NGINX encontrou exatamente esse problema. O bug do HTTP/2 forneceu ao exploit um leitor de memória ativa, que ele usou para identificar seus próprios objetos na heap do servidor e recuperar as informações de que precisava do binário em execução. Mas, quando o exploit encontrou um byte inesperado no objeto que pretendia modificar, sua lógica determinou que continuar faria o worker travar, então o script Paramos. Poderíamos ter passado mais alguns dias tentando descobrir como arrumar melhor a pilha, mas outro caminho se apresentou.

Não queremos levar todo mundo a uma viagem nostálgica pela história dos hackers, mas os criadores de exploits passaram décadas tornando a metodologia de atacar um programa mais sistemática.

Para começar, na linguagem dos nossos tempos, um exploit “primitivo” é uma operação não intencional que uma vulnerabilidade permite que um invasor execute. Isso pode significar que você pode usar uma determinada corrupção de memória para ler uma parte da memória, gravar um valor escolhido, revelar um endereço, chamar uma função ou manipular o tempo de vida de um objeto. Bugs diferentes podem produzir a mesma primitiva, e uma primitiva pode muitas vezes pode ser transformado em outro. O desenvolvimento de exploits é o trabalho de criar recursos úteis a partir de qualquer controle que o alvo ofereça e, em seguida, combiná-los em um programa.

---

**Fonte original:** [OpenAI](https://openai.com/index/dynamic-weird-machine-programming)

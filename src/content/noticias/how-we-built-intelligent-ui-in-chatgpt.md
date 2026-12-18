---
title: "Como criamos a interface do usuário inteligente no ChatGPT"
date: 2026-12-18
categoria: "atualizacoes"
fonte: "OpenAI"
fonteUrl: "https://openai.com/index/how-we-built-intelligent-ui"
resumo: "Saiba como a OpenAI criou a interface de usuário inteligente no ChatGPT usando um novo formato de resposta, um compilador do lado do servidor, um runtime do lado do cliente e renderizadores nativos da plataforma."
destaque: false
---

Quase não há limite para os tipos de perguntas e tarefas que as pessoas levam ao ChatGPT. Nos quatro anos desde o lançamento, nossos modelos se tornaram muito mais capazes de responder a perguntas e realizar tarefas, principalmente em texto. Com o tempo, o próprio formato da resposta se tornou uma limitação para aproveitar a utilidade dos nossos modelos. Um modelo que entende uma ideia difícil, por exemplo, deve ser capaz de desenhar um diagrama para fazer com que funcione. Um modelo que entende o que você está tentando fazer deve ser capaz de criar uma ferramenta para ajudar você a agir.

Para dar ao ChatGPT liberdade de expressão, mantendo a velocidade e a sensação nativa do chat, criamos a Intelligent UI, um sistema que permite ao ChatGPT responder a perguntas com uma interface de usuário projetada especificamente para essa resposta. Neste post, explicaremos como criamos a Intelligent UI ao introduzir um novo formato de resposta mais expressivo que determina tanto o que o usuário vê quanto como ele pode interagir com isso. Para oferecer suporte a esse formato, nossa equipe precisou criar um novo compilador do lado do servidor, um runtime do cliente e renderizadores nativos da plataforma na pilha de respostas do ChatGPT. Essas alterações constituem algumas das maiores atualizações no sistema de respostas do ChatGPT desde seu lançamento original.

Nos primeiros anos do ChatGPT, o Markdown funcionou bem como formato de resposta padrão. Ele ofereceu ao modelo uma maneira compacta e eficiente em termos de tokens de formatar texto, e sua simplicidade sintática nos permitiu renderizar uma resposta progressivamente à medida que ela era transmitida. O Markdown também estava bem representado em nossos dados de pré-treinamento, então nossos modelos já sabiam como escrevê-lo. No entanto, o Markdown está limitado a respostas somente em texto e formatação básica, como tabelas e títulos. Já sabíamos há algum tempo que queríamos tornar as respostas mais visuais e interativas porque, mesmo quando o modelo tinha uma boa resposta, o texto por si só às vezes dificultava a compreensão das informações ou seu uso. Para ir além das respostas em texto, começamos com duas abordagens conhecidas para aprimorar o Markdown: 1) permitir que o modelo escrevesse HTML diretamente e 2) deixando-o configurar e colocar um cartão de resposta que havíamos projetado com antecedência.

O HTML inline foi o primeiro passo óbvio. Nossos modelos já sabiam como escrevê-lo, e era fácil exibi-lo em um navegador ou em uma WebView móvel — não precisávamos reescrever o código do nosso produto em torno dele. Lançamos uma versão que permitia ao modelo escrever HTML inline diretamente dentro de uma resposta do ChatGPT, dando a ele considerável liberdade para criar uma visualização ou interação para uma solicitação específica. No entanto, o HTML tinha duas limitações importantes que nos impediam de usá-lo amplamente como o formato padrão para as respostas do ChatGPT:

O HTML é lento para ser gerado. Mesmo uma pequena experiência embutida pode exigir um número considerável de tokens apenas para descrever seu layout, estilo e comportamento. Reservamos o HTML para solicitações em que alguém pudesse iniciar o trabalho, se afastar e voltar para ver o resultado.

No celular, temos que renderizar o HTML em uma WebView. Isso criava limitações de desempenho — nossos aplicativos às vezes travavam quando várias WebViews estavam abertas — e, mesmo quando a resposta parecia correta, ela dava a impressão de ser uma página da Web incorporada à conversa. A junção entre o HTML e o restante do ChatGPT era evidente.

O HTML se mostrou excelente para miniaplicativos pontuais, criação de sites e até mesmo alguns diagramas inline. Mas não conseguíamos justificar colocá-lo no caminho de todas as respostas que fornecíamos. Era muito lento e muito complicado.

Os cartões de resposta pré-criados nos ofereceram um trade-off diferente. Nossas equipes projetaram e criaram cada cartão com antecedência, escolhendo o que ele poderia mostrar e como seria sua aparência. Para solicitações comuns com formatos previsíveis, como verificar o tempo ou exibir o histórico de preços de uma ação, os cartões de resposta eram rápidos e bonitos. O modelo conseguia especificar os parâmetros em apenas alguns tokens, e nossos clientes conseguiam renderizar uma interface nativa e refinada.

---

**Fonte original:** [OpenAI](https://openai.com/index/how-we-built-intelligent-ui)

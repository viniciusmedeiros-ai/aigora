---
title: "Execução de LLMs locais como o Qwen dentro do Datasette para analisar dados e criar aplicativos personalizados (9º dia do Advento)"
date: 2026-12-09
categoria: "novas-ias"
fonte: "Simon Willison"
fonteUrl: "https://simonwillison.net/2026/Dec/9/running-local-llms/"
resumo: "Execução de LLMs locais, como o Qwen, dentro do Datasette para analisar dados e criar aplicativos personalizados (9º dia do Advento). O datasette-llama-server é um novo plugin para o Datasette que usa um subprocesso do llama-server (do llama.cpp) para disponibilizar modelos locais que podem então ser acionados por meio do Datasette Agent."
destaque: false
---

Execução de LLMs locais, como o Qwen, dentro do Datasette para analisar dados e criar aplicativos personalizados (9º dia do Advento). O datasette-llama-server é um novo plugin para o Datasette que usa um subprocesso do llama-server (do llama.cpp) para disponibilizar modelos locais que podem então ser acionados por meio do Datasette Agent.

Neste vídeo, demonstro o novo plugin executando o Qwen 3.5 4B (2,7 GB) e o Qwen 4 35B-A3B (58,8 GB) para explorar dados no Datasette, responder a perguntas e até mesmo criar um painel personalizado usando os Datasette Apps.

Como são modelos locais, tudo isso pode ser executado totalmente offline após a instalação dos próprios modelos.

Aqui está o comando que executei no meu Mac para iniciar o Datasette com os plugins necessários (e a cópia incluída do llama-server):

uvx --with datasette-apps \ --with datasette-llama-server-mac \ --with datasette-agent \ datasette content.db --root --internal internal.db Você pode obter o banco de dados content.db que usei com:

---

**Fonte original:** [Simon Willison](https://simonwillison.net/2026/Dec/9/running-local-llms/)

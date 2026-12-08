---
title: "A ferramenta LLM CLI com raciocínio, endpoints da OpenAI e integração com o Datasette (Datasette Advent Day 7)"
date: 2026-12-07
categoria: "atualizacoes"
fonte: "Simon Willison"
fonteUrl: "https://simonwillison.net/2026/Dec/7/llm/"
resumo: "A ferramenta LLM CLI com raciocínio, endpoints da OpenAI e integração com o Datasette (Datasette Advent Day 7). Ampliei o escopo da minha série do calendário do advento para incluir outros projetos no ecossistema mais amplo do Datasette, então o vídeo de hoje é sobre LLM."
destaque: false
---

A ferramenta LLM CLI com raciocínio, endpoints da OpenAI e integração com o Datasette (Datasette Advent Day 7). Ampliei o escopo da minha série do calendário do advento para incluir outros projetos no ecossistema mais amplo do Datasette, então o vídeo de hoje é sobre LLM.

Eu demonstro os dois maiores recursos que chegarão ao LLM este ano, ambos do LLM 0.32 em agosto.

O primeiro é o suporte ao raciocínio: agora, o LLM pode exibir tokens de raciocínio de modelos como texto cinza no erro padrão, e eles também são registrados e disponibilizados por meio da API do Python.

O segundo é o comando llm openai endpoint, que pode ser usado para executar prompts em qualquer endpoint de API compatível com a OpenAI em um único comando. Graças ao uvx, você nem precisa instalar o LLM primeiro. Aqui está o comando que uso no vídeo para fazer com que o Qwen 4 35B-A3B, executado localmente por meio do llama-server, descreva uma fotografia que tirei de alguns pelicanos:

uvx llm openai endpoint http://localhost:8080/v1 \ --model Qwen4-35B-A3B \ 'describe this photo' -a pelicans.jpg --responses O vídeo também inclui uma demonstração de um recurso que adicionei ao datasette-llm hoje: uma interface para gerenciar os modelos disponíveis no LLM e para quais finalidades.

---

**Fonte original:** [Simon Willison](https://simonwillison.net/2026/Dec/7/llm/)

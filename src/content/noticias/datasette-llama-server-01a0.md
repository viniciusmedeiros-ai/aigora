---
title: "datasette-llama-server 0.1a0"
date: 2026-12-09
categoria: "novas-ias"
fonte: "Simon Willison"
fonteUrl: "https://simonwillison.net/2026/Dec/9/datasette-llama-server/"
resumo: "O binário llama-server do projeto llama.cpp é uma joia: ele pode atender a qualquer modelo GGUF do Hugging Face com uma API compatível com a OpenAI (tanto para conclusão de chats quanto para variações de respostas) e também com uma interface de usuário elegante em JavaScript."
destaque: false
---

O binário llama-server do projeto llama.cpp é uma joia: ele pode atender a qualquer modelo GGUF do Hugging Face com uma API compatível com a OpenAI (tanto para conclusão de chats quanto para variações de respostas) e também com uma interface de usuário elegante em JavaScript.

O servidor também fornece endpoints de API HTTP para carregar novos modelos e verificar o status do servidor... o que possibilitou este novo plugin do Datasette.

Instale o datasette-llama-server e o Datasette ganhará uma nova página para gerenciar um subprocesso do llama-server, incluindo a seleção de quais modelos estão sendo carregados e até mesmo a instalação de novos modelos do Hugging Face:

Há uma demonstração completa do plugin no vídeo mais recente do calendário do Advento do Datasette.

---

**Fonte original:** [Simon Willison](https://simonwillison.net/2026/Dec/9/datasette-llama-server/)

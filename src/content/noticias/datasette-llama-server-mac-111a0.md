---
title: "datasette-llama-server-mac 1.1.1a0"
date: 2026-12-09
categoria: "novas-ias"
fonte: "Simon Willison"
fonteUrl: "https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac/"
resumo: "Um pluginzinho atrevido que reúne o binário mais recente do macOS compilado do llama-server do llama.cpp. Eu o criei para poder incluir esta linha única do uvx no meu vídeo de demonstração e fazer com que ele inicie uma combinação funcional de Datasette + Datasette Agent + llama-server com um único comando:"
destaque: false
---

Um pluginzinho atrevido que reúne o binário mais recente do macOS compilado do llama-server do llama.cpp. Eu o criei para poder incluir esta linha única do uvx no meu vídeo de demonstração e fazer com que ele inicie uma combinação funcional de Datasette + Datasette Agent + llama-server com um único comando:

uvx --with datasette-llama-server-mac \ --with datasette-apps --with datasette-agent \ datasette --root --internal internal.db Executar esse comando em um Mac deve abrir um servidor Datasette que executa o binário llama-server incluído e fornece uma interface do usuário para instalar e executar modelos locais.

---

**Fonte original:** [Simon Willison](https://simonwillison.net/2026/Dec/9/datasette-llama-server-mac/)

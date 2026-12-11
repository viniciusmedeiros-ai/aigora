---
title: "Vulnerabilidades críticas não corrigidas no orjson"
date: 2026-12-11
categoria: "atualizacoes"
fonte: "Simon Willison"
fonteUrl: "https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/"
resumo: "Vulnerabilidades críticas não corrigidas no orjson. A Trail of Bits encontrou vulnerabilidades críticas na biblioteca de análise JSON Python/C do orjson e não conseguiu fazer com que o mantenedor lançasse uma versão corrigida."
destaque: false
---

Vulnerabilidades críticas não corrigidas no orjson. A Trail of Bits encontrou vulnerabilidades críticas na biblioteca de análise JSON orjson Python/C e não conseguiu fazer com que o mantenedor lançasse uma versão corrigida.

Se você a usa para processar JSON de fontes não confiáveis (um caso de uso muito comum para essa biblioteca), deve agir agora. Removê-la completamente ou mudar para o novo fork do meteorjson são duas boas opções.

Você também deve verificar se nenhum dos softwares ou bibliotecas que você usa depende do orjson. De acordo com o gitranks, é o 155º pacote mais popular no PyPI, com 227 milhões de downloads mensais. Os dependentes incluem vLLM, AutoGPT, Streamlit, DSPy e muitos outros.

---

**Fonte original:** [Simon Willison](https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/)

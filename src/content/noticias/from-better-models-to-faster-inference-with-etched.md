---
title: "De modelos melhores a inferências mais rápidas com a Etched"
date: 2026-12-18
categoria: "atualizacoes"
fonte: "OpenAI"
fonteUrl: "https://openai.com/index/faster-inference-with-etched"
resumo: "Os modelos da OpenAI aceleraram a inferência em chips da Etched. Em 28 horas, eles criaram e otimizaram um kernel Kimi-K3 para atingir 97% do seu limite de desempenho estimado."
destaque: false
---

O desenvolvimento e a otimização de kernels para novos chips tradicionalmente exigem um profundo conhecimento do hardware alvo e uma engenharia de kernel meticulosa.

A OpenAI e a Etched colaboraram para demonstrar como nossos modelos podem acelerar drasticamente esse processo, desenvolvendo e otimizando automaticamente softwares de inferência para uma arquitetura ausente dos dados de treinamento dos modelos em questão de horas.

Com base na documentação fornecida para o modelo de programação e a arquitetura da Etched, nossos modelos criaram um kernel Kimi-K3 Gated MLA numericamente preciso e o otimizaram para 97% do roofline em 28 horas.

Os modelos da OpenAI também conseguiram melhorar o desempenho de inferência de modelos já otimizados, como o Kimi-K3-2.8T e o DeepSeek-V3.1, no hardware da Etched, tanto no preenchimento prévio quanto na decodificação.

Esses primeiros resultados demonstram o potencial dos nossos modelos de se generalizarem em plataformas de computação heterogêneas.

Nossos modelos podem desenvolver softwares para modelos recém-suportados muito mais rápido do que os engenheiros conseguem sozinhos.

Com base na documentação do modelo de programação e da arquitetura da Etched, nossos modelos criaram um kernel de MLA com gating numericamente preciso e o otimizaram para 97% do roofline em 28 horas. O roofline estima o limite máximo de desempenho para uma carga de trabalho, considerando os limites de computação e de largura de banda da memória do hardware.

97% da linha do teto no kernel Kimi K3 MLA para Etched, com similaridade de cosseno &gt;0,999.

---

**Fonte original:** [OpenAI](https://openai.com/index/faster-inference-with-etched)

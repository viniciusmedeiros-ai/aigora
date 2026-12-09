---
title: "Ampliação de uma resposta coordenada a vulnerabilidades críticas"
date: 2026-12-08
categoria: "atualizacoes"
fonte: "OpenAI"
fonteUrl: "https://openai.com/index/vulnerability-response-with-ai"
resumo: "Saiba como a OpenAI usa o Codex para coordenar a resposta a vulnerabilidades, avaliar riscos em produtos de software e testar defesas antes que os patches estejam disponíveis."
destaque: false
---

A IA está ajudando os pesquisadores de segurança a descobrir vulnerabilidades em softwares que estão em uso há décadas. À medida que o ritmo das descobertas se acelera, também aumenta a pressão sobre as pessoas responsáveis por proteger os clientes.

Queremos que o Codex seja tão útil para o engenheiro que recebe um relatório de vulnerabilidade quanto para o pesquisador que o enviou.

Algumas das tarefas mais demoradas da cibersegurança começam quando esse relatório chega. Uma única falha em um software amplamente utilizado pode afetar muitos produtos diferentes, e até mesmo pequenas diferenças na forma como esses produtos são desenvolvidos ou configurados podem mudar quem está em risco e o que é necessário para protegê-los.

Continuamos coordenando ⁠ a resposta a algumas das vulnerabilidades mais graves em softwares dos quais grande parte da Internet depende. Reunimos pesquisadores de segurança, desenvolvedores de software e provedores de segurança para compartilhar descobertas e preparar correções antes da divulgação pública. Juntos, usamos o Codex e nossos modelos de ponta para rastrear vulnerabilidades em todos os produtos, determinar onde os clientes ficam expostos e testam maneiras de protegê-los antes que um patch esteja pronto.

Recentemente, Adam Kues, da equipe de pesquisa da Searchlight Cyber ⁠ (abre em uma nova janela), descobriu uma vulnerabilidade grave no .NET do Windows usando os modelos Codex e Daybreak ⁠ da OpenAI. Quando a Searchlight Cyber compartilhou sua descoberta conosco, começamos a trabalhar juntos para entender até onde a vulnerabilidade ia e o que poderíamos fazer para proteger os clientes.

A vulnerabilidade, conhecida como NemesIIS, envolvia uma cadeia de falhas lógicas em softwares compartilhados pelo Microsoft Exchange Server e pelo SharePoint Server. Como os dois produtos usam esse software de forma diferente, confirmar que um deles estava vulnerável nos informou relativamente pouco sobre o risco para o outro.

É nesse ponto que a IA pode assumir algumas das tarefas que exigem mais mão de obra em uma investigação de segurança. Os pesquisadores geralmente precisam instalar e configurar várias versões do mesmo software, comparar como elas se comportam e verificar quais versões e configurações são afetadas.

Usamos o Codex para analisar os binários de ambos os produtos e verificamos de forma independente nossas descobertas em ambientes de pesquisa controlados em sistemas de nossa propriedade.

---

**Fonte original:** [OpenAI](https://openai.com/index/vulnerability-response-with-ai)

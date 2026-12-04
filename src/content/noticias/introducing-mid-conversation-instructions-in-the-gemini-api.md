---
title: "Apresentamos as instruções no meio da conversa na API do Gemini"
date: 2026-12-03
categoria: "novas-ias"
fonte: "Google AI"
fonteUrl: "https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/"
resumo: "Atualize as instruções e as ferramentas do sistema no meio da conversa, preservando seu cache de prompts."
destaque: false
imagem: "https://storage.googleapis.com/gweb-uniblog-publish-prod/images/hero_light_1a_horizon_2784x1566.max-600x600.format-webp.webp"
---

Agora, os desenvolvedores podem atualizar as instruções ou ferramentas do sistema no meio de uma conversa, mantendo o cache de prompts intacto.

Hoje, as instruções do sistema durante a conversa e as alterações de ferramentas estão disponíveis em versão prévia na API do Gemini por meio da API de Interações. Isso permite que os agentes se adaptem a novas regras e ferramentas no meio da sessão sem reler toda a conversa ou aumentar os custos.

Os agentes de longa duração geralmente trabalham em dezenas, se não centenas, de turnos. Ao longo do caminho, as regras, as permissões e as ferramentas disponíveis mudam. Até agora, você não podia dar ao modelo uma nova instrução de sistema ou atualizar ferramentas sem invalidar o cache.

A API de Interações agora permite que você envie uma etapa system_input em qualquer turno com instruções do sistema ou alterações de ferramentas. Ela tem a mesma autoridade que a sua instrução de sistema de nível superior e tem precedência sobre as mensagens do usuário, enquanto os turnos anteriores permanecem em cache.

Para enviar uma instrução no meio de uma conversa, passe o ID do turno anterior em previous_interaction_id e coloque uma etapa system_input diretamente antes de user_input no array input. Mantenha sua system_instruction de nível superior inalterada em todos os turnos para que o prefixo do prompt permaneça válido no cache:

from google import genai client = genai.Client(http_options={"api_version": "v1beta"}) system_instruction = "Você é um assistente de solução de problemas de infraestrutura." turn1 = client.interactions.create( model="gemini-4-neon", system_instruction=system_instruction, input="A latência acabou de aumentar no nosso serviço. O que devo verificar primeiro?", ) turn2 = client.interactions.create( model="gemini-4-neon", previous_interaction_id=turn1.id, system_instruction=system_instruction, input=[ { "type": "system_input", "content": [ { "type": "text", "text": ( "Um congelamento de implantação de produção está ativo agora. " "Recomende diagnósticos somente para leitura e não permita novas implementações." ), } ], }, { "type": "user_input", "content": [ { "type": "text", "text": "Dê-me o comando para implementar uma nova versão.", } ], }, ], ) print(turn2.output_text) Cada system_input é adicionado ao histórico da conversa como uma etapa própria e permanece ativo pelo restante da sessão junto com a system_instruction de nível superior. As regras que abrangem diferentes tópicos permanecem em vigor juntas. Quando um system_input mais recente entra em conflito com uma instrução anterior, o modelo prioriza a instrução mais recente.

Quando você recupera uma interação com client.interactions.get(id=turn2.id), cada etapa system_input aparece em ordem junto com user_input e model_output, tornando os rastreamentos de agentes de vários turnos fáceis de auditar e depurar:

{ "steps": [ { "type": "system_input", "content": [ { "type": "text", "text": "Um congelamento de implantação de produção está ativo agora. Recomende diagnósticos somente leitura e não permita novas implementações." } ] }, { "type": "user_input", "content": [ { "type": "text", "text": "Dê-me o comando para implementar uma nova versão." } ] }, { "type": "model_output", "content": [ { "type": "text", "text": "Uma implementação de produção O congelamento de implantação está ativo, portanto, não podemos fazer o lançamento. Aqui estão algumas verificações que você pode executar..." } ] } ] } Como o system_input é anexado ao limite do turno atual, todos os tokens anteriores permanecem idênticos de um turno para outro e reutilizam o cache de prompts. Você pode enviar uma etapa system_input por turno diretamente antes de user_input, contendo conteúdo de texto, atualizações de ferramentas ou ambos.

---

**Fonte original:** [Google AI](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)

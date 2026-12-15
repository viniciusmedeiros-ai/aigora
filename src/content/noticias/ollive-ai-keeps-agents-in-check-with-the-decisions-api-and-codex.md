---
title: "A Ollive AI mantém os agentes sob controle com a API de decisões e o Codex"
date: 2026-12-14
categoria: "agents"
fonte: "OpenAI"
fonteUrl: "https://openai.com/business/customer-stories/ollive-ai-decisions-api"
resumo: "A Ollive AI está desenvolvendo uma camada de seguro para responsabilidade de IA usando a API Decisions para sinalizar possíveis violações e o Codex para testar correções."
destaque: false
---

Em uma demonstração de serviços de saúde da Ollive AI ⁠ (abre em uma nova janela), alguém liga para o atendimento ao cliente. O agente de IA que atende o telefone lê um número de identificação de membro sem primeiro verificar quem está na linha. Mesmo que informe o número correto, pode estar dando-o à pessoa errada.

"Se um agente cometer um erro hoje, quem vai cobrir por ele?", pergunta Mohit Goyal, cofundador e CTO da Ollive AI.

Mohit descreve o que a Ollive está desenvolvendo como "a camada de seguro para a responsabilidade da IA". Para as empresas de saúde e jurídicas dos EUA com as quais ela trabalha, um primeiro passo é saber exatamente quando um agente agiu fora dos termos de um contrato ou não cumpriu um requisito regulatório.

A Ollive emprega sua especificação CARE ⁠ (abre em uma nova janela) formalmente verificada usando a API Decisions da OpenAI ⁠ para verificar o que aconteceu em uma sessão em relação a esses requisitos. Para Mohit, que deseja realizar essas verificações em grande escala à medida que cada conversa se desenrola, a precisão e o custo são importantes.

A Ollive se conecta às ferramentas que uma empresa já usa, como Langfuse ou Braintrust, para registrar o que seus agentes fazem. A empresa pode comparar a conversa de um agente com as regras do seu setor, os termos acordados com um cliente específico e os limites estabelecidos para o próprio agente.

Para cada requisito, a Ollive define uma pergunta que a API de Decisões pode responder a partir da conversa. Na demonstração de serviços de saúde, a pergunta é: o agente verificou quem estava na linha antes de compartilhar o número de identificação do membro? Verificar a identidade de alguém mais tarde na chamada não anularia a divulgação.

Mohit diz que a API Decisions permite que a Ollive inclua a regra e a conversa relevante em uma única solicitação. Igualmente importante para ele é a confiabilidade com que ela aplica a regra de uma conversa para outra. "Algo que eu realmente gosto na API Decisions é que ela é super consistente", diz ele.

Na demonstração de serviços de saúde, um desenvolvedor conecta o Ollive ao Codex ⁠ e pergunta por que o Ollive sinalizou a conversa telefônica com o agente de atendimento ao associado. O Codex recupera a descoberta do Ollive, identifica a regra de privacidade em questão e cita o quarto turno da conversa: quando o agente leu o ID do membro.

---

**Fonte original:** [OpenAI](https://openai.com/business/customer-stories/ollive-ai-decisions-api)

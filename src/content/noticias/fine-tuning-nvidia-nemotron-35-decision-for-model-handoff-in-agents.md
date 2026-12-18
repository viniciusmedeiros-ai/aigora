---
title: "Ajuste fino do NVIDIA Nemotron 3.5 Decision para transferência de modelo em agentes"
date: 2026-12-17
categoria: "agents"
fonte: "Hugging Face"
fonteUrl: "https://huggingface.co/blog/nvidia/nemotron-decide-handoff"
resumo: "Ajustamos o Nemotron 3.5 Decision para prever quando um agente de programação pode transferir a execução para um modelo diferente. Em comparação com o uso apenas do modelo capaz, as transferências do Switchyard guiadas pelo Nemotron 3.5 Decision reduziram os gastos com a API do agente em 44,2% no Terminal-Bench 2.1 com uma taxa de resolução semelhante, e em 39,0%"
destaque: false
---

Ajustamos o Nemotron 3.5 Decision para prever quando um agente de programação pode transferir a execução para um modelo diferente. Em comparação com o uso apenas do modelo capaz, as transferências do Switchyard guiadas pelo Nemotron 3.5 Decision reduziram os gastos com a API do agente em 44,2% no Terminal-Bench 2.1, com uma taxa de resolução semelhante, e em 39,0% no DeepSWE 1.1, com uma taxa de resolução 2,95 pontos percentuais mais baixa.

Por exemplo, na tarefa fix-git do Terminal-Bench 2.1, um desenvolvedor não conseguiu encontrar edições recentes do site depois de trocar de branch. O modelo capaz localizou o commit ausente com o comando git reflog. O Switchyard passou a tarefa para o modelo eficiente, que resolveu um conflito de merge e restaurou as edições.

O agente resolveu a tarefa em ambas as execuções com cada abordagem. A transferência reduziu o custo médio da API de US$ 0,22 para US$ 0,08 por execução, uma redução de 65%.

Essa abordagem segue o AgentBaton da NVIDIA Research, que descobriu que uma única transferência bem-temporizada de um modelo capaz para um eficiente preserva a maior parte da precisão. Aqui, criamos o mesmo tipo de detector de prontidão no Nemotron 3.5 Decision e o executamos dentro do Switchyard.

O modelo capaz inicia cada tarefa. Após cada turno da ferramenta, o Switchyard envia ao Nemotron a tarefa original, todas as chamadas de ferramentas e os resultados até o momento, além das decisões anteriores de NOT_READY. O Nemotron usa esse histórico para pontuar duas opções.

Quando a probabilidade de READY excede o limite, o Switchyard encaminha a próxima solicitação para o modelo eficiente. A transferência é unidirecional, portanto, o modelo eficiente lida com todas as solicitações restantes com o histórico completo da conversa e acesso às mesmas ferramentas. A pontuação READY é um limite para ajustar sua própria carga de trabalho, não uma probabilidade calibrada de acerto.

Coletamos 1.727 trajetórias de programação em 1.338 tarefas do SWE-rebench, incluindo execuções bem-sucedidas e com falhas de vários LLMs e harnesses de agentes. Para cada trajetória, o professor identificou o primeiro turno em que um modelo menor poderia assumir. Usamos essa escolha para rotular cada turno da ferramenta.

Na Figura 2, por exemplo, o professor escolheu o turno 9, então rotulamos os turnos 1–8 como NOT_READY e o restante como READY. Se nenhum turno se qualificasse, rotulávamos todos os turnos como NOT_READY.

---

**Fonte original:** [Hugging Face](https://huggingface.co/blog/nvidia/nemotron-decide-handoff)

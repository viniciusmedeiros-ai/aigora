---
title: "Os melhores adaptadores de harness do Qwen4: um único adaptador LoRA para uma codificação agentica eficiente em todos os níveis de raciocínio"
date: 2026-12-18
categoria: "agents"
fonte: "Hugging Face"
fonteUrl: "https://huggingface.co/blog/qwen4-harness-adapters"
resumo: "Pense como high , gaste como low . No SWE-bench Pro Hard, nosso adaptador de harness Qwen4-35B-A3B com alto esforço de raciocínio usa 21% menos tokens de saída por tentativa resolvida do que o modelo base com baixo esforço. Em alto , ambos os modelos alcançam uma taxa de resolução de 69,3% (média@3, a taxa média de resolução em três tentativas por tarefa)."
destaque: false
---

Pense como alto , gaste como baixo . No SWE-bench Pro Hard, nosso adaptador de harness Qwen4-35B-A3B com alto esforço de raciocínio usa 21% menos tokens de saída por tentativa resolvida do que o modelo base com baixo esforço. Em alto , ambos os modelos alcançam uma taxa de resolução de 69,3% (média@3, a taxa média de resolução em três tentativas por tarefa).

A Figura 1 mostra como a precisão e o uso de tokens mudam à medida que você alterna entre low , high e xhigh . O cartão do modelo compara o adaptador com o modelo base. O gráfico usa um conjunto diferente de tarefas para as contagens de tokens porque inclui apenas aquelas resolvidas por todos os modelos mostrados.

Figura 1. Cada linha conecta os três níveis de raciocínio de um modelo. Alterne os benchmarks para comparar as execuções.

Os adaptadores de harness são pequenos conjuntos de pesos treinados com aprendizado por reforço (RL) dentro de um harness de agente, o software que fornece ao modelo seus prompts e ferramentas. Usamos a adaptação de baixa classificação (LoRA) para treinar esses pesos enquanto mantemos o modelo base congelado. Um adaptador pode reduzir o número de tokens de saída e chamadas de ferramentas por tarefa resolvida. Ele também pode melhorar as pontuações em benchmarks como Terminal-Bench 2.1 e SWE-bench Pro.

Desde o lançamento dos nossos primeiros adaptadores de harness, adicionamos suporte para mais harnesses, esforços de raciocínio mais avançados e modelos mais recentes que você pode executar localmente.

Nosso objetivo com o Qwen4-35B-A3B-pi-adapted era treinar um adaptador para todos os três níveis de raciocínio no agente de codificação Pi . Também estamos compartilhando a receita de treinamento. Usamos o AsyncGRPOTrainer da TRL para treinar em engenharia de software e tarefas de terminal do nosso conjunto de dados UltraTerminal .

A comunidade também criou adaptadores para outros chicotes e modelos. Você pode procurá-los no Hub com a tag harness-adapter .

Nossas receitas anteriores usaram a Otimização de Política Relativa a Grupos (GRPO) em um único nível de raciocínio. Treinamos o primeiro adaptador Pi para o Qwen3.8-27B com o raciocínio desativado. As execuções posteriores usaram o nível de raciocínio padrão no modelo de chat e os adaptadores de visualização do Qwen4 treinados em xhigh.

---

**Fonte original:** [Hugging Face](https://huggingface.co/blog/qwen4-harness-adapters)

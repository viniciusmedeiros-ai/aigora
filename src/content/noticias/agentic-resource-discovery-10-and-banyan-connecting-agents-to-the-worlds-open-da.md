---
title: "Agentic Resource Discovery 1.0 e Banyan: conectando agentes aos dados abertos do mundo"
date: 2026-12-30
categoria: "agents"
fonte: "Hugging Face"
fonteUrl: "https://huggingface.co/blog/agentic-resource-discovery"
resumo: "Resumo: A Descoberta de Recursos Agênticos (ARD) 1.0 e o Formato de Conhecimento Aberto (OKF) oferecem aos agentes uma maneira padronizada de encontrar e usar dados. O Banyan, um serviço de descoberta baseado em ambos, abrange mais de 125 mil variáveis públicas de fontes como a SEC, o Banco Mundial, o Eurostat e o Censo dos EUA. Ele descreve da"
destaque: false
---

Resumo: A Descoberta de Recursos Agênticos (ARD) 1.0 e o Formato de Conhecimento Aberto (OKF) oferecem aos agentes uma maneira padronizada de encontrar e usar dados. O Banyan, um serviço de descoberta baseado em ambos, abrange mais de 125 mil variáveis públicas de fontes como a SEC, o Banco Mundial, o Eurostat e o Censo dos EUA. Ele descreve as fontes de dados no OKF, em vez de copiar as tabelas subjacentes, para que os agentes possam encontrar a variável exata. de que precisam e obter números em tempo real diretamente do editor. O mesmo protocolo funciona em catálogos públicos e privados.

Experimente agora: direcione seu cliente MCP para https://huggingface-banyan-search.hf.space/mcp para pesquisar o catálogo hospedado pela Hugging Face. Nenhuma chave de API necessária.

Em junho, apresentamos a Descoberta de Recursos de Agentes junto com o hf discover, oferecendo aos agentes uma forma padronizada de buscar servidores MCP, habilidades de agentes e espaços em tempo de execução, em vez de codificar manualmente cada recurso em um arquivo de configuração ou sobrecarregar a janela de contexto com milhares de descrições de ferramentas.

Como os envelopes ARD são indexados por tipo de mídia, a mesma camada de descoberta que exibe um servidor MCP ou uma habilidade de agente também pode exibir um conjunto de dados. É aí que entra o OKF (Open Knowledge Format): se o MCP descreve ferramentas e as Habilidades descrevem instruções, o OKF descreve dados —o que uma variável mede, suas unidades e ressalvas, de onde ela vem e como consultá-la — em Markdown simples e matéria preliminar que os modelos de linguagem leem naturalmente.

Para fazer com que o ARD 1.0 e o OKF funcionem juntos, estamos criando o Banyan, que foi publicado pela primeira vez em banyan.neuralweb.dev e está disponível no Hugging Face, e estamos federando o endpoint Discover existente do Hugging Face com ele para que os agentes possam pesquisar ferramentas, habilidades e dados abertos em um só lugar.

Com o Banyan conectado, faça uma pergunta ao seu agente, sem fornecer a ele nenhum conector da SEC ou do Banco Mundial, prompts personalizados ou documentos de API pré-configurados:

Usando a ferramenta search_datasets da Banyan (com o suporte da pesquisa ARD 1.0), o agente consulta as despesas de pesquisa e desenvolvimento da Apple, as despesas de P&amp;D como parcela do PIB e o PIB em dólares americanos atuais. Em vez de retornar uma página da Web extraída ou um trecho pré-dividido em blocos, o Banyan retorna os registros de dados OKF correspondentes — cartões de variáveis concisos combinados com modelos de acesso no nível da fonte e ressalvas:

--- type: Financial Statement Concept title: Despesa com pesquisa e desenvolvimento — SEC EDGAR description: Valor da despesa com pesquisa e desenvolvimento. Inclui o custo do produto de software de computador a ser vendido, alugado ou comercializado de outra forma... source: ./ _access.md taxonomy: us-gaap concept: ResearchAndDevelopmentExpense periodType: duration unit: currency representativeQueries: - Qual é o total Despesa com pesquisa e desenvolvimento? - Você pode me dizer o valor gasto em pesquisa e desenvolvimento neste período? --- Relata `us-gaap:ResearchAndDevelopmentExpense` (duração) por empresa, por período fiscal, a partir dos registros XBRL da SEC: GET https://data.sec.gov/api/xbrl/companyconcept/CIK{cik:0&gt;10}/us-gaap/{concept}.json Observações (de sec-edgar/_ access.md): - Preencha `cik` com zeros à esquerda até 10 dígitos ( `{cik:0&gt;10}` ) após resolver o ticker por meio do arquivo company _tickers.json. - Não confie em `frame` (`CY &lt; year &gt; `) para exercícios fiscais não calendários; selecione os documentos `10-K` / `20-F` (duração de ~350–380 dias) e leia o exercício fiscal em `end[:4]`. Com o nome exato do conceito, o modelo de URL e as ressalvas de arquivamento em mãos — além dos cartões OKF correspondentes para o GB.XPD.RSDV.GD.ZS do Banco Mundial e Indicadores NY.GDP.MKTP.CD — o agente liga diretamente para os editores originais:

---

**Fonte original:** [Hugging Face](https://huggingface.co/blog/agentic-resource-discovery)

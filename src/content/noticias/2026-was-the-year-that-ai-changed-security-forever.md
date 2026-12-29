---
title: "2026 foi o ano em que a IA mudou a segurança para sempre"
date: 2026-12-28
categoria: "agents"
fonte: "Ars Technica"
fonteUrl: "https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/"
resumo: "Os aspectos positivos, os negativos e o hype em torno do papel da IA nos sistemas de segurança atuais."
destaque: false
imagem: "https://cdn.arstechnica.net/wp-content/uploads/2023/04/getty-security-illustration-1152x648.jpg"
---

As principais notícias de segurança de 2026 foram dominadas pela IA. Em alguns casos, a IA estava sendo hackeada. Em outros, os sistemas de IA ajudaram a descobrir vulnerabilidades que, de outra forma, não teriam sido encontradas. Em outros casos, ela ajudou a desencadear ataques com uma velocidade sem precedentes. E, claro, o papel da IA na segurança foi supervalorizado a níveis vergonhosos e nunca antes vistos.

O Muse, o assistente agente extraordinariamente privilegiado da Meta, foi o exemplo perfeito de falhas de segurança de IA tão graves que representam um perigo claro e iminente não apenas para os usuários, mas também, potencialmente, para os usuários que não usam IA e interagem com eles. Poucos dias depois de o CEO e fundador Mark Zuckerberg declarar que o Muse foi "desenvolvido desde o início com foco na privacidade e na segurança", o pesquisador Patrick Wardle descobriu uma Vulnerabilidade de dia zero que dava aos aplicativos instalados e aos comandos do terminal controle total sobre o agente.

A amplitude dos recursos do Muse é impressionante. O assistente pode agendar compromissos, preencher formulários, lidar com solicitações de atendimento ao cliente, fazer compras, gerar imagens, criar documentos e se conectar a aplicativos e serviços. Quando uma tarefa requer uma ferramenta ou aplicativo que não existe, o Muse pode criar um na hora.

No entanto, para que o assistente possa fazer qualquer uma dessas coisas, ele primeiro precisa ter acesso autenticado aos aplicativos e dados mais confidenciais de um usuário. Isso inclui o WhatsApp, e-mail, calendário, contas de redes sociais e praticamente qualquer outro serviço que se conecte à Internet. Como o aplicativo é executado no macOS, ele também precisa de permissões para uma ampla gama de recursos do dispositivo restritos pelo sistema operacional, como escrever arquivos no disco, acessar o microfone e a câmera e monitorar a localização e os calendários.

O zero-day desativou completamente algumas dessas proteções padrão do macOS. Com o Muse instalado, qualquer comando de terminal — por exemplo, um gerado pela surpreendentemente eficaz campanha de ataque ClickFix — poderia acessar o token que autenticava os usuários em suas contas da Meta. Qualquer aplicativo instalado poderia fazer o mesmo. Com a posse do token, um invasor poderia desviar o endpoint que processava transcrições de chats. Em vez de ocorrer em um servidor da Meta, isso poderia acontecer em um servidor controlado pelo invasor.

Com o controle do endpoint, os invasores poderiam interceptar as entradas dos usuários no Muse. Pior ainda, o invasor poderia controlar o resultado gerado. E, como o Muse tem acesso a praticamente todos os recursos do usuário, o resultado tinha o potencial de fazer coisas assustadoras. Os ataques de prova de conceito desenvolvidos por Wardle poderiam executar funções como gravar arquivos mal-intencionados no disco e tirar fotos, em muitos casos sem indicação ao usuário.

A vulnerabilidade, que a Meta acabou mitigando, foi o resultado de várias decisões de design mal pensadas. Lá se vai a promessa de que a segurança e a privacidade foram incorporadas ao Muse desde o início.

Para não ficarem para trás, o Claude da Anthropic, o Codex da OpenAI e o Hermes da Nous Research poderiam ser usados para instalar autonomamente aplicativos mal-intencionados nas redes de algumas das maiores organizações do mundo. Isso porque as plataformas de agentes instalaram cegamente aplicativos mencionados nos arquivos llms.txt e llms-full.txt, uma convenção emergente que os sites usam para fornecer resumos legíveis por máquina do conteúdo e sua estrutura de alto nível. (Pense nesses arquivos como o equivalente de IA ao padrão robots.txt.)

---

**Fonte original:** [Ars Technica](https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/)

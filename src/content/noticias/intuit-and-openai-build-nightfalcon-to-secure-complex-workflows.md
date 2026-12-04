---
title: "A Intuit e a OpenAI criam o NightFalcon para proteger fluxos de trabalho complexos"
date: 2026-12-03
categoria: "atualizacoes"
fonte: "OpenAI"
fonteUrl: "https://openai.com/business/customer-stories/intuit"
resumo: "O NightFalcon combina o contexto de negócios da Intuit com os recursos cibernéticos da OpenAI para automatizar investigações e orientar a correção."
destaque: false
---

À medida que a IA acelera a produção de código, pode se tornar mais difícil acompanhar as vulnerabilidades em todos os sistemas e fluxos de trabalho. A Intuit e a OpenAI colaboraram para enfrentar um desafio comum a muitas empresas: encontrar falhas de segurança em fluxos de trabalho corporativos complexos que abrangem serviços e repositórios.

Juntos, eles criaram o NightFalcon, um sistema de análise de segurança baseado em IA que usa uma combinação de modelos da OpenAI disponíveis por meio do Daybreak Red e do Daybreak Blue. Ele analisa como as regras e permissões de negócios se mantêm em todos os serviços e repositórios, conectando possíveis vulnerabilidades aos fluxos de trabalho que elas afetam para que os engenheiros possam validá-las e corrigi-las. O resultado é uma análise que conecta os problemas em todos os serviços até o impacto nos negócios, fornecendo aos engenheiros o contexto, as evidências e as etapas de reprodução de que precisam para entender o problema e trabalhar em uma solução.

Ao usar o NightFalcon, a Intuit relata que 87% das descobertas do sistema foram vulnerabilidades confirmadas que foram corrigidas, e as demais foram avaliadas como benignas.

— Atticus Tysen, Diretor de Segurança da Informação e Diretor de Informação, Intuit

Como a IA permite que as equipes escrevam e alterem o código com mais rapidez, as equipes de segurança têm mais código para acompanhar. Cada alteração pode afetar quem pode acessar os dados ou onde as regras de negócios são aplicadas. Um recurso pode passar nos testes funcionais e ainda deixar uma brecha de segurança.

Considere um fluxo de trabalho de reembolso em que um serviço registra as solicitações, outro as aprova e um terceiro envia os pagamentos. Se o sistema não verificar quem tem permissão para editar uma solicitação, um usuário poderá alterar o valor aprovado de outra pessoa de US$ 50 para US$ 500. Se essa alteração não desencadear uma nova aprovação, o serviço de pagamento poderá considerar a solicitação como aprovada e pagar o valor mais alto.

Além de falhas de aprovação como esta, o NightFalcon procura lacunas de autorização, permissões excessivas e ausência de autenticação. Ela examina como essas vulnerabilidades afetam todo o fluxo de trabalho da empresa, incluindo quem pode realizar uma ação e qual serviço deve aplicar cada regra.

Investigar essas conexões manualmente em todos os produtos e lançamentos frequentes exige um esforço de engenharia considerável. A Intuit criou o NightFalcon para tornar esse trabalho mais rotineiro e oferecer aos engenheiros um caminho mais claro desde a descoberta até a correção.

---

**Fonte original:** [OpenAI](https://openai.com/business/customer-stories/intuit)

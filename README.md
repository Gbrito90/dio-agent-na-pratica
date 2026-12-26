# DIO Agent na Prática

Desafio de Projeto do Bootcamp [CI&T — Jornada GenAI](https://web.dio.me/track/ci-t-jornada-genai), da [DIO](https://dio.me).

Utilizei o DIO Agent no Google Antigravity para estudar conceitos de IA, destravar um desafio de código e planejar minha evolução para AI Solution Designer, aproveitando minha experiência em recrutamento e tecnologia.

## Minha entrega

As evidências abaixo estão registradas em texto, conforme a alternativa permitida pelo desafio.

### Configure

Instalei e configurei o DIO Agent no Google Antigravity. Na primeira tentativa, o Antigravity se identificou como o assistente padrão. Abri o workspace correto do DIO Agent e repeti a apresentação.

**Prompt utilizado:**

> Oi! Quem é você e como pode me ajudar nos meus estudos na DIO?

**Trecho da resposta do DIO Agent:**

> Oi! Eu sou o **DIO Agent**, seu mentor de tecnologia aqui para acompanhar seus estudos na DIO.
>
> Meu objetivo não é te dar respostas prontas, mas ajudar você a entender os assuntos de verdade e ganhar autonomia para resolver problemas por conta própria.

O agente explicou que pode organizar planos de estudo, explicar conceitos, orientar desafios de código, revisar portfólio e recomendar os próximos passos da carreira AI Builder. A identificação confirmou que o agente havia sido ativado no ambiente.

### Estudar

**Prompt utilizado:**

> Me explique a diferença entre LLM, agente de IA e RAG, utilizando exemplos práticos de recrutamento. Já trabalho com IA e quero me especializar como AI Solution Designer.

**Resumo da explicação recebida:**

| Conceito | Papel na solução | Exemplo em recrutamento |
| --- | --- | --- |
| LLM | Interpretar e gerar linguagem a partir do contexto disponível. | Preparar perguntas de entrevista com base em uma vaga fictícia. |
| RAG | Recuperar informações externas relevantes e fornecê-las ao LLM antes da resposta. | Responder dúvidas sobre benefícios consultando documentos de políticas fictícias. |
| Agente de IA | Planejar etapas e utilizar ferramentas externas para cumprir um objetivo. | Consultar disponibilidade e preparar agendamentos, com aprovação humana quando necessário. |

O agente explicou que RAG não retreina o modelo e que nem toda automação precisa de um agente. Em situações determinísticas, uma regra fixa pode ser mais simples e previsível.

O principal aprendizado foi distinguir o papel arquitetural de cada componente e considerar a complexidade, o custo, a confiabilidade e a supervisão humana antes de escolher uma abordagem.

### Praticar

**Prompt utilizado:**

> Estou travado em um desafio de JavaScript. Preciso somar todos os números de 1 até N, mas meu código retorna apenas o último número porque utilizo soma = i dentro do laço. Me ajude a entender o erro sem entregar a resposta pronta.

O DIO Agent explicou que o operador de atribuição substitui o valor anterior. Usou uma variável como analogia de uma caixinha: a cada iteração, o número guardado é descartado e substituído pelo atual. Para N = 3, o resultado incorreto seria 3 em vez de 6.

**Dica que recebi:**

> Pensando nessa ideia: em vez de descartar o número que já está em `soma`, **o que você precisaria somar com o `i` atual** antes de guardar o novo resultado na caixinha?

A explicação identificou a diferença entre atribuição e acumulação, sem entregar a implementação pronta. O próximo passo do exercício é aplicar esse raciocínio e confirmar o resultado com testes.

### Planejar

**Prompt utilizado:**

> Quero montar um plano de estudos de 30 dias para me tornar AI Solution Designer.
>
> Trilha: https://web.dio.me/track/ci-t-jornada-genai
>
> Meu nível: Analista de IA júnior, com experiência em recrutamento.
>
> Disponibilidade: 1 hora por dia.
>
> Organize os conteúdos por semana, incluindo teoria, exercícios práticos e materiais de apoio.

O DIO Agent organizou uma proposta de 30 horas para conectar o Bootcamp à carreira de AI Solution Designer, usando exemplos de recrutamento e um projeto de portfólio.

| Período | Tema proposto pelo agente | Entrega |
| --- | --- | --- |
| Dias 1–7 | IA generativa e agentes | Mapa de oportunidades de IA em um processo de recrutamento |
| Dias 8–14 | Engenharia de prompt e contexto | Template de prompt testado |
| Dias 15–21 | Assistentes de IA e acompanhamento de tarefas | Especificação de escopo e limites de um assistente |
| Dias 22–28 | Spec-Driven Development e code review | Projeto prático baseado em uma especificação |
| Dias 29–30 | Portfólio e próximos passos | README revisado e planejamento da próxima etapa |

O agente informou que não conseguiu confirmar a carga horária exata da trilha, por isso a distribuição e os marcos são estimativas, não uma garantia de conclusão do Bootcamp em 30 dias. Os nomes e a ordem dos módulos devem ser conferidos na plataforma.

A proposta complementa o plano técnico que eu já havia organizado no Antigravity. O projeto de estudo escolhido é um **AI Recruitment Assistant**, que trabalha exclusivamente com dados sintéticos.

**Documentos complementares:**

- [Plano sugerido pelo DIO Agent](./plano-dio-agent.md)
- [Plano técnico de AI Solution Designer](./plano-de-estudos.md)
- [Cronograma técnico de 30 dias](./cronograma.md)
- [Materiais públicos de estudo](./recursos.md)
- [Modelo de anotações da semana 1](./anotacoes/semana-01.md)

### Como foi para você

Usei o Google Antigravity para configurar o DIO Agent e explorar suas habilidades de estudo, prática e planejamento. A primeira apresentação do assistente foi útil para perceber que ainda estava no ambiente padrão; depois de abrir o workspace correto, o agente se identificou como DIO Agent. Também recebi um erro temporário de capacidade do modelo durante o planejamento, mas o agente retornou uma proposta com a distribuição estimada de conteúdos. A experiência mostrou como utilizar IA como apoio ao aprendizado, organizando os próximos passos e recebendo dicas em vez de apenas copiar respostas prontas.

---

Projeto baseado no [repositório oficial DIO Agent na Prática](https://github.com/digitalinnovationone/dio-agent-na-pratica).

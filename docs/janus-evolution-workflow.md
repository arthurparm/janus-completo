# Workflow de evolução do Janus

Use este fluxo sob demanda para planejar uma fatia, revisar material ou acompanhar uma implementação autorizada. Ele complementa [o fluxo da equipe](equipe.md), inclusive o `/ciclo` do Grok. Não altera a ordem das fases, a prioridade das issues nem a autoridade do revisor. É um procedimento da equipe de desenvolvimento.

## Entrada

- **Claude Code:** `/janus-evoluir revisar formato AGENTS.md`
- **OpenCode:** `Siga docs/janus-evolution-workflow.md no modo revisar formato para AGENTS.md.`

Use o modo explícito. Sem ele, infira `revisar` ou `implementar` só de um pedido inequívoco; o padrão é `planejar`. Se faltar o objetivo, peça-o sem delegar. O modo não amplia autorização.

| Modo | Entrega |
|---|---|
| `planejar` | Alternativas, recomendação e primeira fatia verificável. |
| `revisar` | Parecer de Plano, Entrega ou Formato, conforme o material pedido. Não edite o objeto revisado. |
| `implementar` | Uma fatia da issue autorizada, verificada e submetida aos pareceres aplicáveis. |

## 1. Baseline e investigação

1. Leia [AGENTS.md](../AGENTS.md), [regras](regras.md), [equipe](equipe.md) e a [issue aplicável](../issues/README.md). Registre fase, objetivo, escopo, critério de pronto, ref base e diff relevante, incluindo arquivos novos. Preserve trabalho preexistente.
2. Confirme o estado no contrato executável e nos testes. Separe especificação, revisão estática e resultado observado. Onde o objetivo envolver trajetória ou aprendizado, use [o protocolo de método](metodos.md). `old/` é referência histórica: cite apenas a evidência útil na issue, sem copiar arquivos nem transformar documentação antiga em requisito.
3. Compare manter, evoluir ou substituir o caminho atual. Proponha a menor fatia com resultado mensurável, falhas cobertas e caminho de volta. Quando a atualidade de uma dependência afetar a escolha, confira versão travada, suporte e notas oficiais; registre fonte, data e compatibilidade.

O `janus-critic` pode investigar o checkout em leitura. Dê-lhe uma pergunta, os caminhos permitidos e as referências; peça contrato observado, contraponto, impacto e teste que resolveria a lacuna. Use sessões independentes para perguntas de arquitetura, segurança ou evidência e não envie conclusões dos outros críticos antes do parecer. O escopo delegado não é isolamento: não use o perfil em material que exija recorte técnico sem um ambiente que o imponha.

## 2. Pacote e auditoria

O coordenador prepara o pacote; o `janus-auditor` julga apenas o material recebido; o revisor da equipe continua responsável pelo aceite da issue. Use **Plano** antes de implementar fatia de alto risco, **Entrega** antes de concluir uma implementação e **Formato** quando revisar ou alterar workflow, instruções ou prompts.

| Campo | Conteúdo |
|---|---|
| ID e modalidade | ID da versão e `Plano`, `Entrega` ou `Formato`. |
| Pedido original e critérios | Pedido fiel com redações declaradas, a issue quando aplicável e critérios verificáveis. |
| Estado revisado | Ref base; texto exato ou diff completo da fatia, incluindo arquivos novos; configuração, dependências e outras entradas que influem no aceite. |
| Evidência e omissões | Trechos higienizados com localizador; comando, ambiente e resultado das verificações executadas; lacunas e omissões. |

Registre o conjunto completo localmente e envie só o necessário. Antes da chamada, confira rota, ferramentas efetivas e contexto inicial, incluindo anexos e material injetado pelo cliente. Se não puder confirmar que a sessão não tem acesso aos originais nem os recebeu automaticamente, ou se o recorte higienizado for insuficiente, não envie: registre `PENDENTE`. Omitir ferramenta no texto não basta para restringi-la. Não inclua pareceres anteriores na primeira rodada.

Em **Formato**, o auditor usa a régua da Queli Arte — mandato, independência, rastreabilidade, falhas e aceite — e compara separadamente com GPT/OpenAI e Claude/Anthropic. O coordenador consulta as fontes públicas de [prompts OpenAI](https://developers.openai.com/api/docs/guides/prompt-engineering), [avaliações OpenAI](https://developers.openai.com/api/docs/guides/evaluation-best-practices) e [prompts Claude](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), com consultas genéricas. Envie excertos pertinentes, URL, data e modelo quando relevante. Separe pedido, critérios, material e fontes; o auditor não navega. Preferência de sintaxe não é falha por si só.

## 3. Retorno e aceite

Aceite apenas parecer da tentativa vigente com o ID correto. Se faltar retorno válido, mantenha `PENDENTE`. Timeout, ociosidade e pedido de cancelamento não confirmam encerramento: espere o sinal terminal sem sondagem repetida. Uma nova tentativa por versão é permitida depois de confirmar encerramento e repetir com material suficiente; descarte retornos anteriores depois do novo despacho.

Mudança no plano, diff, base, critérios ou entradas relevantes exige novo ID. Acrescentar evidência do mesmo estado não exige. Se houver trabalho concorrente capaz de mudar a fatia, aguarde liberação confirmada e confira o estado antes de fixar o pacote. Testes e aprovação precisam cobrir o estado entregue.

- `BLOQUEADO`: defeito material demonstrado. Corrija dentro da issue ou leve a decisão ao mantenedor.
- `PENDENTE`: falta evidência indispensável ou parecer válido. Não libera a etapa que exige aprovação.
- `APROVADO`: todos os critérios obrigatórios estão cobertos no estado revisado. Não substitui QA, parecer de segurança ou aceite da equipe.

**Exemplo:** `V2 | Entrega | PENDENTE`: há prova de que uma proposta não executa o efeito antes da autorização, mas falta o resultado de interrupção exigido pela issue. A prova de interrupção no mesmo estado pode completar V2; mudar a configuração que afeta a execução cria V3.

Em `implementar`, valide pelo ponto de entrada real quando o critério for de runtime. Aplique os gates da issue; use a auditoria de **Entrega** contra o pedido original e a de **Formato** quando aplicável. Informe estado e ID revisados, pareceres, verificações (`PASS`, `FAIL` ou `NÃO EXECUTADA`), lacunas e estado do Git. Para o commit local, siga [a regra do corte](regras.md#7-quem-altera-o-corte-commita).

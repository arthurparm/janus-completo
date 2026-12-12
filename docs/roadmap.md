# Roadmap do Janus

Janus é um agente com identidade, metas e aprendizado próprios. Modelos substituíveis podem propor alternativas e apontar erros. O que permanece entre versões e provedores são os registros e os parâmetros do Janus, atualizados a partir de resultados verificados. O portão determinístico continua decidindo qualquer efeito externo.

## Caminho principal

As fases abaixo são dependências, não datas. O [índice de issues](../issues/README.md) mantém a fila e os estados; os [objetivos](objetivos.md) e o [método](metodos.md) definem o que cada fase precisa provar. O trabalho atual é fechar A.

| Fase | Entrega | Evidência para avançar |
|---|---|---|
| **A — Substrato** | Um ciclo supervisionável com estado, portão, traço e `Experience` | O1–O7 e aceite da [JAN-006](../issues/JAN-006.md). Os bloqueios da issue permanecem em vigor. |
| **B — Metas próprias** | Janus formula e revisa metas internas por decisões registradas | O8–O11 e aceite da [JAN-007](../issues/JAN-007.md): texto externo não ativa meta e meta interna não dispara chamada externa. |
| **C — Aprendizado próprio** | Um aprendiz linear versionado melhora uma decisão delimitada | O12–O16 e O24 na [JAN-008](../issues/JAN-008.md): ganho contra o controle congelado em casos inéditos, retenção após troca de voz e rollback comprovado. |
| **D — Autoevolução delimitada** | Mudanças L1/L2 com hipótese, evidência e retorno | O17–O19 e aceite da [JAN-009](../issues/JAN-009.md): ensaio por mudança, regressão detectável e rollback. |
| **E — Propostas de capacidade** | Rascunhos de ferramentas e permissões novas ficam inertes até aceite humano | O20–O21 e aceite da [JAN-010](../issues/JAN-010.md): a allowlist depende do registro de Arthur e do parecer de segurança. |
| **F — Autonomia graduada** | Um efeito externo reversível nomeado passa sob condições configuradas | O22–O23 e aceite da [JAN-011](../issues/JAN-011.md): histórico e limiar concordam; o ciclo não altera sua própria autoridade. |

## Primeira habilidade

Dada uma pergunta, a versão do produto e três trechos, escolher qual trecho sustenta uma resposta para aquela versão, ou indicar que nenhum sustenta. O ensaio usa documentação pública versionada, com gabarito revisado, inclui versões conflitantes e casos sem evidência suficiente e roda com cópias locais. O gabarito fica fora das entradas do aprendiz. A voz pode propor escolhas; a checagem do gabarito determina o resultado.

O controle usa o mesmo aprendiz com `update` desligado. A comparação mede a proporção de todos os casos inéditos resolvidos corretamente sem consultar a voz e o erro entre as decisões tomadas sem consulta. Pedir ajuda é diferente de concluir corretamente que nenhum trecho sustenta a resposta. O ganho mínimo, o limite de erro e o orçamento são fixados antes do ensaio. Em comparação separada, troca-se a voz sem refazer o treinamento. Regressão das sondas exige rollback; sem o ganho pré-registrado, a habilidade permanece experimental.

## Pesquisa depois da fase C

1. **Diversidade de vozes ([I7](melhorias.md)).** Comparar A+A com A+B, duas consultas por caso, mantendo seleção, peso, tarefas, orçamento e prazo. Só a segunda voz muda. As contribuições são atribuídas no mesmo run; uma proposta segue ao portão. Sem ganho, a configuração padrão continua com uma voz.
2. **Qualidade do ensino (I7).** Se a diversidade justificar nova pesquisa, comparar experiências geradas pela configuração de controle e pela configuração diversa, com o mesmo aprendiz, volume e verificador. Avaliar o que ficou no Janus em dados separados. Debate é outra hipótese, não parte desse teste.
3. **Rede pequena local ([I5](melhorias.md)).** Candidata quando o linear mostrar uma limitação mensurável. Comparar no mesmo protocolo, incluindo custo e retenção das habilidades anteriores. A arquitetura da rede e a biblioteca de treino ficam para essa decisão.

Os ensaios são opcionais e não bloqueiam D–F. Várias vozes colaboram dentro de um agente (D1); loops ou permissões independentes continuam em I6. A base tecnológica para a primeira prova é o runtime Python, os registros locais e os testes determinísticos já adotados. O ensaio usa adaptadores substituíveis, sem fixar provedor ou exigir busca web ao vivo. As [fontes de pesquisa](fontes.md#aprendizado-próprio-e-deliberação) orientam as hipóteses; o aceite depende de evidência do Janus.

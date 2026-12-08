# Resultados, escopo implementado e roadmap

## Resultados funcionais comprovados na versão auditada

- Identificação do usuário autenticado e sincronização do último acesso na base de usuários.
- Separação de perfis de solicitante e governança, com validações no back-end.
- Formulário parametrizado para relatar problemas e ideias de melhoria em componentes de produto.
- Registro de perdas físicas, tempo de parada e retrabalho, além de classificação de riscos físicos.
- Salvamento como rascunho, edição enquanto rascunho e lançamento definitivo com bloqueio posterior de edição.
- Ciclo de vida do relato com status e prazo por etapa.
- Verificação automática de vencimento de SLA de 7 dias corridos.
- Armazenamento de fotos de antes/depois no Drive e vínculo dos arquivos ao ID do relato.
- Geração de ficha executiva PDF e notificações de e-mail em eventos relevantes.
- Painel de governança para consulta do backlog, status, responsável e próxima ação.

## Benefícios operacionais qualitativos

| Benefício | Como a solução contribui |
|---|---|
| Centralização | Registros organizados em uma base única, com identificador sequencial |
| Padronização | Campos comuns para contexto, problema, risco e proposta de mudança |
| Rastreabilidade | Associação entre relato, evidências visuais e histórico de status |
| Visibilidade | Acompanhamento de prazos, vencimentos, responsáveis e próxima ação |
| Comunicação | Ficha executiva e notificações automáticas para participantes do fluxo |
| Governança | Acesso por perfil e validação de ações no back-end |

## O que não foi medido

A auditoria não encontrou medições comparativas que permitam quantificar redução de tempo de preenchimento, tempo médio de análise, diminuição de retrabalho ou economia financeira efetiva. Por isso, não são divulgados percentuais de produtividade, valores economizados ou ROI.

## Implementado x planejado

| Item | Estado na versão auditada | Observação |
|---|---|---|
| Conversão de horas/minutos de parada | Implementado | Consolida a duração em minutos totais |
| SLA por etapa | Implementado | Prazo de 7 dias corridos e marcação de vencido |
| Campo de custo da solução | Estrutura disponível | Valor pode ser informado no fluxo de governança |
| Perda financeira mensal calculada | Não implementado | Fórmula presente somente na especificação |
| Cálculo de payback | Não implementado | Campo existente, sem cálculo no código analisado |
| Score e priorização em dois níveis | Planejado | Regras descritas em documentação funcional |
| Projeção N12M e Curva de Pareto | Planejado | Não implementadas na versão analisada |
| Alertas específicos de Segurança do Trabalho | Planejado | Evolução futura |
| Dashboard executivo | Placeholder | Aba prevista, ainda sem painel funcional |

## Roadmap sugerido, não apresentado como entrega concluída

1. Definir e validar as regras de cálculo de perda financeira, custo da solução e payback.
2. Implementar testes unitários e validação das fórmulas com casos controlados.
3. Construir o dashboard de indicadores executivos.
4. Implementar critérios de priorização e projeção somente após validar as premissas de negócio.
5. Medir indicadores antes/depois para comprovar ganhos operacionais.

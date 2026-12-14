# Status do projeto

## Situação atual

- **Etapa:** Discovery — em andamento.
- **Última atualização:** 14/12/2026.
- **Variedades (SRC-023):** seleção com “Outro” abre texto e, ao concluir o cadastro, cria opção local ao cliente vinculada ao produto para reutilização. Comportamento confirmado pelo responsável; adoção geral dos campos ainda pendente com engenharia em Q-021.
- **Escopo global/MVP:** não aprovado; há diretrizes pontuais validadas pelo responsável, conforme abaixo.
- **Arquitetura, stack e módulos aprovados:** nenhum.
- **Estrutura organizacional (SRC-024):** cliente pode possuir várias unidades de armazenamento cadastradas sob sua conta. Maioria com uma unidade é hipótese do responsável. Equipamentos, cadastros e saldos por unidade continuam pendentes; acesso configurável confirmado em SRC-025.
- **Acesso por unidade (SRC-034):** instituição/estúdio atribui unidades tanto aos gestores quanto aos colaboradores. Gestor ajusta permissões funcionais nas unidades atribuídas; não concede acesso a unidades. Substitui atribuição anterior em SRC-025/SRC-027.
- **Situação do cliente (SRC-028 a SRC-031):** estúdio/instituição ativam/inativam clientes dentro de seu alcance. Inativo bloqueia seus usuários; instituição/estúdio acessam para suporte. Reativação preserva configurações, permissões, unidades e bloqueios individuais. Ações de suporte e detalhes de sessão pendentes em Q-035.
- **Situação do usuário (SRC-032/SRC-033):** acesso exige cliente e usuário ativos, além das permissões/unidades; inativo bloqueia sessões abertas. Somente instituição/estúdio ativa/inativa usuários do cliente. Efeito no limite/cobrança pendente em Q-011.
- **Administração de usuários/unidades (SRC-033/SRC-034):** instituição/estúdio criam usuários/unidades, atribuem unidades, classificam gestor e ativam/inativam usuários. Gestor altera permissões funcionais dos demais usuários em suas unidades; não cria usuários/unidades. Conciliação de Q-006/Q-029 resolvida nesse ponto.
- **Planos (SRC-034):** quantidades de usuários e unidades de armazenamento são definidas pelo plano contratado. Valores, contagem, alterações e efeito de inativos continuam pendentes em Q-011.
- **Permissões funcionais (SRC-035):** conjunto único por usuário aplicado igualmente a todas as suas unidades autorizadas, sem configuração distinta por unidade. Não amplia o conjunto de unidades acessíveis. Delegação entre gestores/usuários com escopos diferentes pendente em Q-006.
- **Configuração e cobrança (SRC-036):** cadastro empresarial/contatos, valores, vencimento, limites e status; fluxo desejado de link da licença → pagamento registrado → ativação automática → boas-vindas; cobrança mensal automatizada enquanto ativo. Histórico financeiro sugerido. Abordagem híbrida de pagamentos recomendada pelo agente, ainda sem escolha. Documento em [client-configuration-and-billing.md](docs/discovery/client-configuration-and-billing.md).
- **Mensalidade e atraso (SRC-037):** pós-paga, primeira cobrança no mês seguinte ao pagamento da licença. Tolerância por cliente, padrão 30 dias; ultrapassado prazo sem regularização, inativação automática. Ciclo exato e critério completo de regularização pendentes; precedência manual definida em SRC-038.
- **Regularização e recebimentos (SRC-038):** regularização remove bloqueio automático por atraso, preservando suspensão manual até liberação pela instituição/estúdio. Recebimentos centralizados em conta única do estúdio; distribuição manual diretamente no banco/adquirente. Critério completo de regularização e meios de pagamento pendentes.
- **Vencimento (SRC-039):** primeiro vencimento no dia fixo escolhido no cadastro do cliente, no mês seguinte ao pagamento da licença. Período/proporcionalidade e exceções de calendário continuam pendentes em Q-037.
- **Contexto validado:** parceria entre estúdio e engenharia; responsabilidade do estúdio por planejamento/desenvolvimento; intenção da engenharia de criar aplicativo próprio; origem e uso das referências (SRC-006).
- **Diretrizes declaradas (SRC-007):** estúdio cadastra instituições; instituições comercializam para clientes; clientes têm gestores e colaboradores com restrições personalizáveis; licença mais mensalidade por usuários; vedação de uso simultâneo do mesmo usuário em dois dispositivos. Detalhamento em [modelo de acesso e comercialização](docs/discovery/access-and-commercial-model.md).
- **Proposta do responsável:** pacote mínimo de dois usuários, ainda sem decisão.
- **Acesso entre ambientes validado (SRC-008):** conta própria e identidade rastreável; estúdio acessa instituições e seus clientes; instituições acessam seus clientes; usuários dos clientes seguem o permissionamento de controle de grãos.
- **Permissões no cliente (SRC-009/SRC-010/SRC-034):** instituição/estúdio têm equivalência funcional ao gestor e atribuições administrativas adicionais exclusivas. Matriz funcional detalhada pendente em Q-006.
- **Sessão (SRC-011 e SRC-012):** entrada em outro dispositivo exibirá aviso com confirmar/cancelar; confirmar substitui a sessão anterior e cancelar preserva a anterior sem efetivar a nova entrada.
- **Cadastros iniciais (SRC-013):** estúdio e instituição podem cadastrar clientes e seus primeiros gestores, dentro de seu alcance; somente o estúdio cadastra instituições.
- **Revisão de SRC-014:** autorização anterior de cadastro pelo gestor substituída por SRC-034; somente instituição/estúdio cadastram usuários do cliente.
- **Combustíveis (SRC-016):** unidade configurável por combustível aprovada; unidades reais, conversões e critérios de custo continuam pendentes.
- **Embarques (SRC-017):** cadastro de embarques confirmado; alinhamento com produtor por telefone/WhatsApp relatado. Confirmação por e-mail com botão é proposta do responsável a validar com a engenharia; não há bloqueio/liberação automática aprovados.
- **Proposta de embarque multiprodutor (SRC-018):** reunir grãos de vários produtores em um embarque, habilitável por cliente. Necessidade e configuração pendentes de validação com a engenharia (Q-018).
- **Saldo do produtor (SRC-019):** peso calculado após descontos no recebimento já define o saldo. Campo separado de peso final habilitável por cliente é proposta pendente com a engenharia (Q-019). Comportamento esclarecido em SRC-020: preenchido substitui o calculado no saldo; sem preenchimento mantém o calculado pela amostra.

## Evidências examinadas

- SRC-001 a SRC-005: fontes originais examinadas; SRC-006 a SRC-039: contexto, diretrizes, propostas e esclarecimentos do responsável. Registro completo no [inventário](docs/discovery/source-inventory.md).
- Revisão de 07/12/2026: releitura integral dos documentos Markdown e conferência dirigida dos dois Word, das duas planilhas e das cinco páginas textuais do PDF. Evidências por seção/aba/célula no inventário. Sem recálculo das planilhas ou validação de equipamento.

## Compreensão inicial

**Atualização — SRC-015:** clientes são proprietários de centros que prestam armazenagem para produtores detentores dos grãos. Fluxo e diretrizes atuais em [grain-operation.md](docs/discovery/grain-operation.md). Integração com balança desejada; termometria e ventilação são futuras sem prioridade atual. Visão operacional geral apresentada, MVP ainda não fechado.

O estúdio planejará e desenvolverá o aplicativo em parceria com uma empresa de engenharia que constrói unidades/silos e treina seus clientes. A engenharia costuma contratar software de terceiro para pesagem e deseja um aplicativo próprio. Os processos das fontes são referências para discovery; sua inclusão no produto ainda depende da definição de escopo.

## Pendências e bloqueios

- Q-002 a Q-007, Q-011 e Q-014 a Q-040 pendentes nos detalhes em [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md); Q-001, Q-008 a Q-010, Q-012 e Q-013 respondidas no nível declarado. Conflitos de atribuições anteriores resolvidos por SRC-034; Q-006/Q-029 continuam para demais detalhes.
- Fórmulas, hardware, estoque físico, ciclos de secagem e confirmação de propostas dependem da engenharia. Comercial, perfis detalhados e recorte do MVP exigem decisões do responsável/parceiro.
- Não há especificações globais aprovadas nem cobertura RF/RNF/FEAT/CA/CT completa para handoff. Nenhum trabalho de implementação foi iniciado.

## Revisão da rodada

Revisão consolidada em [review-and-engineering-agenda.md](docs/discovery/review-and-engineering-agenda.md), com resumo confirmado, propostas condicionais, achados, responsáveis sugeridos e pauta priorizada. Corrigidos registros desatualizados sobre sessão, acesso da instituição, peso final e escolha de variedade. Acrescentadas Q-022 a Q-034 como dúvidas de cobertura, sem transformá-las em requisitos. Autorrevisão, sem revisor independente nesta rodada.

## Próxima ação

Retomada em 14/12/2026: dia fixo do primeiro vencimento registrado em SRC-039 e resumo/pauta atualizados. Próxima ação proposta: revisão operacional com engenharia, começando por exemplos conferidos de recebimento de soja/milho e dados técnicos da balança. Propostas de embarque, peso final e variedade permanecem pendentes de validação. Comercial: meios/provedor, proporcionalidade e regularização completa pendentes. Autorrevisão dos documentos afetados, sem revisor independente; nenhum provedor escolhido ou ação externa realizada.

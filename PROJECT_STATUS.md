# Status do projeto

## Situação atual

- **Etapa:** Discovery — em andamento.
- **Última atualização:** 14/12/2026.
- **Variedades (SRC-023):** seleção com “Outro” abre texto e, ao concluir o cadastro, cria opção local ao cliente vinculada ao produto para reutilização. Comportamento confirmado pelo responsável; adoção geral dos campos ainda pendente com engenharia em Q-021.
- **Escopo global/MVP:** não aprovado; há diretrizes pontuais validadas pelo responsável, conforme abaixo.
- **Proposta atual de V1/piloto (SRC-040):** priorizar permissionamento e fluxo de grãos do recebimento ao embarque, adiando planos/licença/mensalidades. Cadastro e limites administrativos preservados como intenção. Recorte e adiamentos ainda em discussão em [v1-pilot-scope-proposal.md](docs/discovery/v1-pilot-scope-proposal.md). Prazo “até março” informado; data concreta e interpretação março/2027 pendentes em Q-042.
- **Limites e balança (SRC-041):** máximo de unidades confirmado. Integração necessária na V1, trabalhada nas visitas de janeiro; agora levantar modelos/documentação com engenharia. Pesagem manual inicial e contingência por falha de conexão confirmadas; permissões/controles pendentes em Q-044. Janeiro/2027 é interpretação do contexto, datas a confirmar.
- **Plataforma (SRC-042):** aplicação web somente online; stack/arquitetura ainda indefinidas, sem design de módulo aprovado globalmente. Offline adiado.
- **Pesagem (SRC-042):** registrar origem manual/balança; entrada manual por padrão sem permissão específica na V1. Permissões gerais continuam aplicáveis; peso manual exige internet. Esclarece a pendência de permissão citada em SRC-041.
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
- **Embarques (SRC-043, revisa SRC-017):** V1 com cadastro e controle adequado do estoque, sem fluxo de confirmação no aplicativo. Confirmação, inclusive proposta de e-mail, fica para versão futura com engenharia. Alinhamento externo com produtor preservado; regras de baixa/correção pendentes em Q-026/Q-033.
- **Proposta de embarque multiprodutor (SRC-018):** reunir grãos de vários produtores em um embarque, habilitável por cliente. Necessidade e configuração pendentes de validação com a engenharia (Q-018).
- **Saldo do produtor (SRC-019):** peso calculado após descontos no recebimento já define o saldo. Campo separado de peso final habilitável por cliente é proposta pendente com a engenharia (Q-019). Comportamento esclarecido em SRC-020: preenchido substitui o calculado no saldo; sem preenchimento mantém o calculado pela amostra.

## Evidências examinadas

- SRC-001 a SRC-005: fontes originais examinadas; SRC-006 a SRC-041: contexto, diretrizes, propostas e esclarecimentos do responsável. Registro completo no [inventário](docs/discovery/source-inventory.md).
- Revisão de 07/12/2026: releitura integral dos documentos Markdown e conferência dirigida dos dois Word, das duas planilhas e das cinco páginas textuais do PDF. Evidências por seção/aba/célula no inventário. Sem recálculo das planilhas ou validação de equipamento.

## Compreensão inicial

**Atualização — SRC-015:** clientes são proprietários de centros que prestam armazenagem para produtores detentores dos grãos. Fluxo e diretrizes atuais em [grain-operation.md](docs/discovery/grain-operation.md). Integração com balança desejada; termometria e ventilação são futuras sem prioridade atual. Visão operacional geral apresentada, MVP ainda não fechado.

O estúdio planejará e desenvolverá o aplicativo em parceria com uma empresa de engenharia que constrói unidades/silos e treina seus clientes. A engenharia costuma contratar software de terceiro para pesagem e deseja um aplicativo próprio. Os processos das fontes são referências para discovery; sua inclusão no produto ainda depende da definição de escopo.

## Pendências e bloqueios

- Q-002 a Q-007, Q-011, Q-014 a Q-042 e Q-044 pendentes ou Propostos em [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md); Q-001, Q-008 a Q-010, Q-012, Q-013 e Q-043 respondidas no nível declarado. Financeiro poderá ser adiado se Q-041 for aprovado; nenhuma pergunta financeira foi tratada como resolvida por esse motivo.
- Fórmulas, hardware, estoque físico, ciclos de secagem e confirmação de propostas dependem da engenharia. Comercial, perfis detalhados e recorte do MVP exigem decisões do responsável/parceiro.
- Não há especificações globais aprovadas nem cobertura RF/RNF/FEAT/CA/CT completa para handoff. Nenhum trabalho de implementação foi iniciado.

## Revisão da rodada

Revisão consolidada em [review-and-engineering-agenda.md](docs/discovery/review-and-engineering-agenda.md), com resumo confirmado, propostas condicionais, achados, responsáveis sugeridos e pauta priorizada. Corrigidos registros desatualizados sobre sessão, acesso da instituição, peso final e escolha de variedade. Acrescentadas Q-022 a Q-034 como dúvidas de cobertura, sem transformá-las em requisitos. Autorrevisão, sem revisor independente nesta rodada.

## Próxima ação

**Diagramas para revisão — 14/12/2026:** criados [fluxo operacional](docs/discovery/operational-flow-diagram.md) e [hierarquia/acesso](docs/discovery/hierarchy-and-access-diagram.md), versão 0.1 em Mermaid. Representações Propostas para apresentação à engenharia, sem novas decisões de negócio. Fluxo distingue descarga/beneficiamento físico do crédito após Concluir e marca classificação de saída, insuficiência e multiprodutor como pendências. Revisar os dois documentos com o responsável e usar a pauta Q-003/Q-014/Q-018/Q-024/Q-026/Q-033/Q-046/Q-047 na reunião; no acesso, Q-006/Q-029/Q-035. Autorrevisão sem revisor independente; sem implementação de produto.

**Decisão mais recente — SRC-047:** responsável confirmou provisoriamente ação explícita Concluir em recebimento/embarque, com crédito/baixa de saldo somente nesse momento. Salvar progresso não movimenta saldo definitivo. Escolha respondida em Q-047; faltam campos/validações e revisão com engenharia. Reserva/insuficiência, multiprodutor, classificação e correções continuam em Q-033/Q-018/Q-046/Q-026. Registros SRC-046 abaixo são históricos, esclarecidos por SRC-047. Autorrevisão sem revisor independente; sem implementação.

**Rodada atual — SRC-046:** proposta de Em andamento → Concluído em recebimentos/embarques e cancelamento de embarque somente antes de Concluído, com permissão e sem exclusão. Registrado para validação com engenharia, sem presumir conclusão automática ou aprovação de ação explícita. Agente propõe salvar progresso e ação Concluir com movimentação única de saldo (Q-047/Q-033). Manter engenharia: insuficiência, rateio multiprodutor e classificação (Q-033/Q-018/Q-046). Resolver tratamento de erros após conclusão e veículo já carregado antes de cancelar (Q-026). Autorrevisão sem revisor independente; nenhuma implementação.

**Atualização vigente — SRC-045:** confirmado que “múltiplos clientes” significa produtores e adotadas duas pesagens no embarque: tara → carregamento → bruto → líquido = bruto − tara. Q-045 respondida como diretriz; não repetir pergunta sobre existência de pesagem. Fluxo revisado em grain-operation.md. Próximas validações: momento da baixa/checagem e insuficiência (Q-033), divisão do líquido se multiprodutor adotado (Q-018), cancelamento após saída física (Q-026) e mistura/segregação (Q-014). Conferir saldo e baixar uma única vez na conclusão é proposta do agente, não aprovação implícita. Diretrizes provisórias de SRC-044 preservadas. Autorrevisão sem revisor independente; sem implementação.

**Histórico SRC-044:** embarques sem exclusão, cancelamento por permissão e conferência do saldo como diretrizes provisórias. Pesagens e terminologia esclarecidas posteriormente em SRC-045; momento da baixa e efeitos de cancelamento ainda pendentes.

SRC-043 registrada: confirmação de embarque adiada, cadastro e controle de estoque mantidos na V1. Detalhar baixas/correções em Q-026/Q-033; Q-016 é pauta futura. Obter modelos/documentação da balança e condições locais de internet/dispositivos com engenharia (Q-005/Q-028). Restam controles de pesagem em Q-044 e recorte/data/aceite em Q-041/Q-042. Autorrevisão sem revisor independente; nenhuma implementação iniciada.

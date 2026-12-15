# Acesso, instituições e comercialização

## Estado e fonte

Levantamento incremental com base em SRC-007 a SRC-014 e SRC-024 a SRC-035 (relatos do responsável). **Validado** indica diretriz declarada pelo responsável, sem aprovação global de design ou de escopo do MVP. Não há arquitetura escolhida. SRC-034 revisa expressamente as atribuições anteriores de cadastro e concessão de unidades pelo gestor.

## Perspectivas declaradas

| Perspectiva | Responsabilidade/acesso declarado | Estado | Pendências |
|---|---|---|---|
| Estúdio de tecnologia | Cadastra instituições/clientes e administra usuários, unidades, perfis e acesso às unidades dos clientes. Acessa com conta própria; tem acesso funcional equivalente ao gestor e atribuições administrativas adicionais (SRC-034). | Validado | Demais ações no ambiente da instituição e matriz funcional detalhada. |
| Instituição | Comercializa e cadastra seus clientes; administra usuários, unidades, perfis e acesso às unidades desses clientes. Acessa com identidade própria e equivalência funcional ao gestor, com atribuições administrativas adicionais (SRC-034). Não cadastra instituições. | Validado | Matriz funcional e administração das próprias contas da instituição. |
| Cliente da instituição | Contrata o aplicativo, reúne os usuários finais e pode possuir várias unidades de armazenamento cadastradas sob sua conta (SRC-024). | Validado | Cadastros compartilhados, saldos e permissões por unidade; vínculo com instituições. |
| Gestor do cliente — acesso total | Acessa plenamente as unidades atribuídas e configura permissões funcionais dos demais usuários. Não cria usuários/unidades, não concede acesso a unidades, não define perfil gestor e não ativa/inativa usuários (SRC-033/SRC-034). | Validado | Matriz funcional e alcance da administração quando os usuários têm unidades diferentes das suas. |
| Colaborador do cliente — acesso parcial | Acessa somente as unidades atribuídas pela instituição/estúdio e as funcionalidades permitidas; restrições funcionais podem ser ajustadas pelo gestor. | Validado | Matriz de ações/registros e relatórios entre unidades. |

“Total” indica acesso funcional do gestor no escopo das unidades que lhe forem autorizadas. Não concede automaticamente acesso a todas as unidades nem poderes globais do estúdio ou das instituições.

## Permissões funcionais por usuário — SRC-035

**Validado pelo responsável:** as permissões funcionais de um mesmo usuário são iguais em todas as unidades de armazenamento às quais ele tem acesso. Não há configuração de permissões funcionais diferente por unidade para o mesmo usuário. Isso não significa que todos os usuários tenham o mesmo conjunto de permissões.

A configuração distingue:

- **Unidades autorizadas:** atribuídas pela instituição/estúdio, determinam onde o usuário pode acessar.
- **Permissões funcionais do usuário:** determinam o que ele pode fazer e são aplicadas igualmente em todas as suas unidades autorizadas. O gestor também pode alterá-las, conforme SRC-034.

Uma alteração no conjunto funcional do usuário tem efeito em todas as suas unidades autorizadas; não concede acesso a unidades novas. **Pendente em Q-006:** quais usuários um gestor pode administrar quando os conjuntos de unidades não coincidem, pois uma alteração funcional pode repercutir em unidade à qual o gestor não tem acesso. Não presumir uma regra de delegação para esse caso.

## Cliente e unidades de armazenamento — SRC-024

**Validado pelo responsável:** cadastrar o cliente e, sob ele, suas unidades de armazenamento, permitindo várias unidades por cliente. Hierarquia organizacional confirmada: estúdio → instituição → cliente → unidades de armazenamento. O cliente e uma unidade física são conceitos distintos.

**Hipótese do responsável, ainda não verificada:** a maioria dos clientes terá somente uma unidade. Essa expectativa não é o limite do produto; o limite de unidades de cada cliente será definido pelo plano contratado (SRC-034).

**Regra vigente — SRC-034:** usuários da instituição ou do estúdio cadastram as unidades e configuram quais unidades cada usuário do cliente pode acessar, tanto gestores quanto colaboradores. Também definem a classificação como gestor. O gestor ajusta permissões funcionais, não o conjunto de unidades autorizadas. O permissionamento distingue acesso à unidade, perfil do usuário e funcionalidades/ações disponíveis.

O alcance da restrição por unidade confirmado é o dos usuários do cliente, incluindo gestores; não foi definida alteração do alcance organizacional já confirmado para usuários do estúdio e das instituições. O gestor não foi autorizado a modificar a própria lista de unidades nem a de outros gestores; a atribuição confirmada para essa configuração é da instituição/estúdio. A instituição atua dentro dos seus próprios clientes, conforme o alcance já validado.

| Usuário que recebe a permissão de unidades | Quem configura, conforme confirmado | Fonte |
|---|---|---|
| Colaborador do cliente | Usuário da instituição ou do estúdio | SRC-034 |
| Gestor do cliente | Usuário da instituição ou do estúdio | SRC-026, SRC-034 |

**Histórico de revisão:** SRC-025/SRC-027 permitiam ao gestor conceder unidades aos colaboradores. SRC-034 substitui essa atribuição pela administração exclusiva da instituição/estúdio; a conciliação levantada em SRC-033 está resolvida. Não aplicar revogação em cascata baseada em concessões de unidades pelo gestor, pois essa capacidade não integra a regra vigente. Efeitos de mudanças de permissões funcionais e de unidades continuam a detalhar em Q-006.

**Validado em SRC-052:** cliente pode ter uma ou várias unidades, cada uma com operação independente. Não há estoque compartilhado nem transferência de grãos entre unidades no piloto. Isso não define reutilização de cadastros nem revoga permissões de acesso de usuários a várias unidades.

Permanecem pendentes em Q-022 e Q-006: equipamentos por unidade, cadastros comuns, permissões iniciais e situação sem unidades autorizadas. Visões consolidadas não foram definidas e relatórios ficam para outra reunião. Limites de usuários e unidades vêm das diretrizes administrativas (SRC-034/SRC-041); preços e forma de cobrança por unidade não foram definidos.

## Cadastro inicial — SRC-013

| Ação | Estúdio | Instituição | Estado |
|---|---|---|---|
| Cadastrar nova instituição | Permitido | Não permitido | Validado |
| Cadastrar cliente e seu primeiro gestor | Permitido nas instituições | Permitido para seus próprios clientes | Validado |

**Regra vigente — SRC-034:** somente instituição/estúdio cadastram os usuários e as unidades dos clientes, atribuem unidades e definem o perfil gestor. O gestor não cria novos usuários ou unidades. A permissão anterior de cadastrar usuários em SRC-014 foi substituída por essa decisão.

As quantidades de usuários e de unidades serão definidas pelo plano contratado. Contagem de contas/unidades inativas, ampliação/redução de plano e tratamento ao atingir o limite permanecem em Q-011. Não há números ou preços aprovados para esses limites. Convites e credenciais ainda serão detalhados.

### Matriz administrativa vigente — SRC-033/SRC-034

| Ação no cliente | Estúdio | Instituição | Gestor do cliente |
|---|---|---|---|
| Criar usuários | Sim | Sim, nos seus clientes | Não |
| Criar unidades de armazenamento | Sim | Sim, nos seus clientes | Não |
| Atribuir acesso a unidades | Sim | Sim, nos seus clientes | Não |
| Classificar usuário como gestor | Sim | Sim, nos seus clientes | Não |
| Ativar/inativar usuário | Sim | Sim, nos seus clientes | Não |
| Ajustar permissões funcionais | Sim | Sim, nos seus clientes | Sim, nas unidades atribuídas; matriz detalhada pendente |

Esta matriz não define permissões para editar/excluir unidades ou usuários, nem para alterar o plano. Tais ações não foram aprovadas por inferência a partir de criar.

## Alcance e identidade confirmados — SRC-008

- Usuários do estúdio acessam instituições e clientes das instituições.
- Usuários de uma instituição acessam os clientes vinculados à própria instituição. Não há autorização declarada para acessar outras instituições ou seus clientes.
- Usuários do cliente acessam as funcionalidades de controle de grãos conforme o permissionamento configurado.
- Cada pessoa utiliza sua própria conta ao acessar outro ambiente, preservando a identidade para rastrear suas ações. Não é necessário assumir a identidade de um usuário do cliente.
- Os usuários da instituição têm equivalência funcional ao gestor nos seus clientes (SRC-009) e atribuições administrativas exclusivas adicionais de SRC-033/SRC-034. A equivalência funcional não reduz esses poderes ao perfil gestor do cliente.
- Os usuários do estúdio também têm equivalência funcional ao gestor (SRC-010), acrescida das atribuições administrativas de SRC-033/SRC-034. Q-009 está resolvida nesse nível; matriz funcional detalhada em Q-006.
- A entrada de usuários do estúdio ou da instituição não foi definida como consumo de uma conta licenciada do cliente.

## Diretrizes comerciais e de sessão

### Configurações e cobrança — SRC-036

Dados cadastrais, valores da licença/mensalidade, vencimento, limites, histórico financeiro proposto e fluxo desejado de ativação por pagamento estão em [client-configuration-and-billing.md](client-configuration-and-billing.md). O responsável deseja link da licença, ativação após pagamento e boas-vindas, além de cobrança mensal automatizada enquanto ativo. SRC-039 define primeiro vencimento no dia fixo cadastrado, no mês seguinte ao pagamento da licença; meios, período/proporcionalidade e histórico detalhado ainda estão em discussão.

Isso acrescenta um gatilho automático à administração manual do status. SRC-038 define que regularização remove bloqueio por atraso, mas não suspensão manual. O critério completo de regularização e demais exceções permanecem em Q-040.

SRC-037 acrescenta mensalidade pós-paga (primeira no mês seguinte ao pagamento da licença) e tolerância de atraso configurável por cliente, padrão 30 dias, com inativação automática após ultrapassar o prazo sem regularização. O fluxo detalhado e as exceções continuam no documento financeiro; a reativação por regularização é esclarecida em SRC-038 abaixo.

**Atualização — SRC-038:** regularização do pagamento remove automaticamente o bloqueio por inadimplência; suspensão manual permanece até liberação manual. Pagamento não ativa usuários individualmente inativos. Conta única do estúdio recebe licença/mensalidades e os repasses são manuais fora do fluxo automatizado do app. Critério de regularização completa ainda a definir.

### Situação do cliente — SRC-028

**Validado pelo responsável:** o acesso dos usuários do cliente depende de o cliente estar ativo. Com cliente inativo, nenhum de seus usuários pode fazer login ou realizar ações no sistema, incluindo gestores e colaboradores. Sessões já abertas não podem continuar autorizando ações após a inativação. O mecanismo técnico de invalidar sessões e a mensagem apresentada ainda serão detalhados.

A ativação do cliente é condição necessária de acesso; continuam aplicáveis as permissões funcionais, unidades autorizadas e demais restrições já definidas. Cliente ativo não significa conceder automaticamente todas as funcionalidades/unidades nem reativar permissões individualmente revogadas.

**Exceção Validada em SRC-029:** usuários da instituição e do estúdio podem acessar o ambiente do cliente inativo para administração e suporte, com suas próprias contas e identidade rastreável. A instituição permanece limitada aos seus clientes; o estúdio mantém o alcance já confirmado. A exceção não libera os usuários do cliente.

| Situação do cliente | Usuários do cliente (gestores/colaboradores) | Usuários da instituição/estúdio |
|---|---|---|
| Ativo | Acesso sujeito às permissões funcionais e unidades autorizadas | Acesso dentro do alcance organizacional já confirmado |
| Inativo | Login e ações bloqueados, inclusive em sessões abertas | Entrada permitida para administração e suporte, com conta própria |

**Validado em SRC-030:** tanto usuários do estúdio quanto da instituição podem ativar ou inativar clientes. O estúdio atua sobre os clientes das instituições; a instituição, sobre seus próprios clientes, conforme o alcance já confirmado. Não foi atribuído ao gestor do cliente poder de alterar a situação do próprio cliente.

**Validado em SRC-031:** inativar o cliente preserva suas configurações. Ao reativá-lo, os usuários anteriormente autorizados podem voltar a acessar com as mesmas permissões e unidades configuradas, mantendo eventuais bloqueios individuais. A mudança de situação não redefine perfis, não libera unidades adicionais e não ativa usuários bloqueados individualmente. Não foi aprovada restauração automática de sessões antigas; a preservação refere-se às configurações de acesso.

**Pendentes em Q-035:** tratamento de ações em andamento, sessões antigas após reativação e quais ações administrativas/de suporte são permitidas no cliente inativo. Não presumir que a exceção autorize novos recebimentos, embarques ou outras movimentações operacionais. Alterações deliberadas de configuração feitas pelo suporte durante a inatividade e seu efeito após reativação ainda precisam ser definidos. Não inferir que a inativação equivale a excluir registros ou unidades, nem que decorre automaticamente de inadimplência.

A decisão trata da situação do cliente inteiro. Não resolve a pergunta distinta sobre colaboradores quando um gestor perde apenas uma unidade; esse caso permanece em Q-006.

### Situação individual do usuário — SRC-032

**Validado pelo responsável:** é possível inativar somente um usuário. Para um usuário do cliente, o acesso à plataforma exige **cliente ativo e usuário ativo**, além das permissões funcionais e unidades autorizadas. Usuário inativo não pode fazer login nem realizar ações em sessão já aberta, mesmo que o cliente permaneça ativo. Inativar um usuário não inativa, por si só, os demais usuários ou o cliente.

| Cliente | Usuário do cliente | Acesso |
|---|---|---|
| Ativo | Ativo | Permitido conforme permissões e unidades autorizadas |
| Ativo | Inativo | Bloqueado |
| Inativo | Ativo | Bloqueado |
| Inativo | Inativo | Bloqueado |

A regra complementa SRC-031: reativar o cliente não reativa automaticamente usuários individualmente inativos. A exceção de acesso da instituição/estúdio ao cliente inativo (SRC-029) é preservada, pois esses usuários usam contas próprias de outro nível organizacional.

**Validado em SRC-033:** somente usuários da instituição ou do estúdio podem ativar/inativar usuários de um cliente, incluindo gestores e colaboradores. A instituição atua nos seus clientes; o estúdio nos clientes das instituições. O gestor pode alterar permissões funcionais dos demais usuários, mas não sua situação ativo/inativo.

**Pendentes em Q-029:** proteção contra deixar cliente sem gestor ativo, situação inicial de novas contas, convites/credenciais e administração das próprias contas da instituição/estúdio. SRC-034 resolve a dúvida sobre cadastro: gestor não cria usuários. Efeito na cobrança/limite contratado permanece em Q-011; não presumir exclusão do histórico ou liberação automática de licença pela inativação.

| Item | Definição | Estado |
|---|---|---|
| Cobrança | Valor de licença e mensalidade baseada na quantidade de usuários disponibilizados. | Validado como diretriz; valores e condições pendentes |
| Limites do plano | Quantidades de usuários e de unidades de armazenamento definidas pelo plano contratado. | Validado — SRC-034; números, contagem e alterações pendentes em Q-011 |
| Simultaneidade | Um mesmo usuário não pode acessar simultaneamente em dois dispositivos. Ao tentar entrar em outro dispositivo, exibir aviso e opções de confirmar ou cancelar. Confirmar encerra a sessão anterior e permite a nova entrada; cancelar preserva a sessão anterior e não efetiva a nova entrada. | Validado — SRC-007, SRC-011, SRC-012 |
| Pacote mínimo | Possivelmente dois usuários: um de acesso total e outro de acesso parcial. | Proposto pelo responsável; ainda não decidido |
| Comercialização | Instituições podem comercializar o aplicativo aos seus clientes. | Validado; responsabilidades de cobrança e gestão contratual pendentes |

Quantidade de usuários disponibilizados e quantidade de sessões simultâneas são conceitos distintos. Ainda não foi definido como contas desativadas, acessos da instituição ou mudanças de pacote afetam a cobrança.

### Aviso de substituição de sessão

**Diretriz validada (SRC-011 e SRC-012):** antes de efetivar a nova entrada, informar no novo dispositivo que a sessão anterior será encerrada, oferecendo confirmar ou cancelar. Confirmar substitui a sessão anterior; cancelar mantém a anterior ativa e não cria a nova sessão. A regra mantém apenas uma sessão ativa por usuário.

**Texto proposto pelo agente:** “Sua conta está conectada em outro dispositivo. Ao continuar, a sessão anterior será encerrada.”

O texto do aviso permanece proposto; o comportamento de confirmar/cancelar está validado. Tratamento de alterações não salvas e comunicação no dispositivo desconectado serão detalhados posteriormente.

## Sugestões do agente — Proposto, sem aprovação

- A identidade própria e a rastreabilidade foram confirmadas em SRC-008. Como detalhamento ainda proposto, registrar na auditoria autor, ambiente acessado, ação, data/hora e resultado.
- Para usuários da instituição, a alternativa de acesso equivalente ao gestor foi escolhida pelo responsável (SRC-009); a proposta anterior de permissões específicas para esse acesso não foi adotada. O detalhamento das permissões do próprio gestor permanece pendente.
- Ao detalhar permissões, distinguir consultar, criar, alterar, excluir/cancelar e exportar. Perfis prontos simplificam a administração; ajustes por ação oferecem flexibilidade, com maior esforço de configuração.
- Avaliar cancelamento/estorno com histórico para movimentos que afetem estoque ou pesagens, em vez de exclusão definitiva. A regra dependerá do processo de cada registro.

## Questões relacionadas

Q-006 e Q-011 em [OPEN_QUESTIONS.md](../../OPEN_QUESTIONS.md) permanecem pendentes. Q-010 foi resolvida: substituição da sessão anterior mediante confirmação, com opção de cancelar. Q-009 foi resolvida: estúdio e instituição acessam o ambiente do cliente com nível equivalente ao gestor, preservando suas próprias identidades.

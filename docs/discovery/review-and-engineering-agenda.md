# Revisão de discovery e pauta para engenharia

**Foco da reunião confirmado pelo responsável — 14/12/2026:** processo do recebimento à secagem/armazenagem e ao embarque, com dados, medições/cálculos operacionais e detalhes sistêmicos relevantes. Relatórios e indicadores de gestão ficam para outra reunião (Q-027), sem exclusão do produto. Usar [roteiro de leitura compartilhada](engineering-walkthrough.md) v0.2; registrar respostas e tempos da gravação para consolidar depois. Esta pauta ampla não deve reintroduzir discussão de dashboards, filtros ou produtividade nesta reunião.

**Roteiro de apresentação — 14/12/2026:** [simulação didática do processo](engineering-walkthrough.md) percorre recebimento, classificação, secagem, armazenagem e embarque com números explicitamente fictícios, perguntas por etapa e variações ao final. Usar na reunião; consultar o mapa técnico como apoio. Nenhum valor ilustrativo é parâmetro ou fórmula aprovados.

**Material de apoio — 14/12/2026:** [mapa de campos, medições e indicadores](operational-fields-and-metrics.md) organiza a validação por etapa/nó do fluxograma, distingue dados informados de cálculos e indicadores e inclui ficha para respostas. Usar Q-027 para escolher indicadores/fórmulas e Q-047 para campos/validações por etapa, sem aprovar automaticamente sugestões de métricas.

**Atualização SRC-047:** ação explícita Concluir e crédito/baixa somente na conclusão aprovados provisoriamente pelo responsável, superando o estado “não aprovado” de SRC-046 abaixo. Validar fluxo com engenharia e definir campos/validações, sem repetir escolha do gatilho de conclusão. Salvar progresso não movimenta saldo definitivo; reserva e exceções continuam pendentes.

**SRC-046 — proposta mais recente:** validar estados Em andamento/Concluído nos dois processos e cancelamento de embarque apenas antes de Concluído, com permissão e sem exclusão. Avaliar correção posterior e veículo carregado ainda em andamento (Q-026), insuficiência (Q-033), rateio (Q-018), classificação de saída (Q-046) e campos/conclusão/crédito do recebimento (Q-047). Ação explícita Concluir e saldo definitivo somente na conclusão são recomendações do agente ainda não aprovadas.

**Rodada SRC-045 — revisão atual:** duas pesagens adotadas como diretriz: tara antes, bruto após carregamento, líquido pela diferença (Q-045 respondida). “Clientes” esclarecido como produtores. Revisar com engenharia insuficiência, momento da baixa/reserva (Q-033), divisão do peso se multiprodutor adotado (Q-018), cancelamento após saída física (Q-026), mistura física (Q-014) e classificação na expedição (SRC-004 seção 4.3). Cancelamento por permissão sem exclusão e checagem de saldo mantidos como diretrizes provisórias; não repetir perguntas já respondidas.

**Data:** 07/12/2026. **Estado:** revisão documental realizada; prioridades e próximos passos **Propostos**. **Método:** autorrevisão, sem revisor independente nesta rodada. Não houve contato com a engenharia nem aprovação global de especificações. Fontes e perguntas estão em [source-inventory.md](source-inventory.md) e [OPEN_QUESTIONS.md](../../OPEN_QUESTIONS.md).

**Retomada em 14/12/2026:** decisões abaixo preservadas; SRC-039 define o primeiro vencimento no dia fixo cadastrado, no mês seguinte ao pagamento da licença. O foco sugerido para a reunião com engenharia é validar operação, cálculos e equipamentos; os detalhes comerciais/financeiros continuam com o estúdio e parceiro, sem serem tratados como dúvidas técnicas de operação dos silos.

**Proposta mais recente — SRC-040:** reduzir a V1 ao permissionamento e fluxo do recebimento ao embarque, com piloto “até março”, adiando financeiro do aplicativo. Em discussão em [v1-pilot-scope-proposal.md](v1-pilot-scope-proposal.md). Priorizar respostas que condicionam operação piloto; não considerar financeiro ou variantes opcionais pré-requisitos sem escolha explícita do recorte.

**Esclarecimentos — SRC-041:** limite é de unidades de armazenamento. Balança obrigatória na V1, com integração trabalhada nas visitas previstas para janeiro; agora obter dados para estudo. Pesagem manual permitida inicialmente e como contingência de conexão; detalhar permissões e histórico (Q-044).

## O que está confirmado pelo responsável

**Atualização — SRC-042:** V1 web somente online, sem offline; origem manual/balança registrada e manual por padrão, sem permissão específica. Validar com engenharia dispositivos/conexão e demais controles, sem reabrir offline como requisito do piloto. Contingência manual trata falha da balança, não falta de internet.

| Tema | Entendimento consolidado | Fonte / documento canônico desta fase |
|---|---|---|
| Negócio | Engenharia constrói e treina; estúdio planeja/desenvolve; centros recebem grãos de produtores contratantes, que continuam detentores da produção. | SRC-006, SRC-015; [visão](product-vision.md) e [operação](grain-operation.md) |
| Cliente e unidades | Cliente cadastrado com suas unidades de armazenamento subordinadas, permitindo várias unidades. Maioria com uma unidade é hipótese do responsável. | SRC-024; [acesso e estrutura](access-and-commercial-model.md) |
| Unidades por usuário | Instituição/estúdio atribui unidades a gestores e colaboradores. Gestor ajusta permissões funcionais, sem atribuir unidades. SRC-034 substitui concessões anteriores pelo gestor. | SRC-026, SRC-034; [acesso](access-and-commercial-model.md) |
| Permissões funcionais | Um conjunto por usuário, igual em todas as suas unidades autorizadas; não existem permissões funcionais diferentes por unidade para a mesma conta. | SRC-035; acesso; Q-006 |
| Situação do cliente | Estúdio/instituição ativam/inativam; inativo bloqueia usuários do cliente, mas permite suporte com conta própria. Reativação preserva configurações, permissões, unidades e bloqueios individuais. Detalhes de suporte/sessão pendentes. | SRC-028 a SRC-031; acesso; Q-035 |
| Situação individual | Usuário pode ser inativado separadamente pela instituição/estúdio (SRC-033). Cliente e usuário precisam estar ativos; permissões/unidades continuam aplicáveis. Impacto comercial pendente. | SRC-032/SRC-033; acesso; Q-029/Q-011 |
| Administração de usuários — atualização | Somente instituição/estúdio cadastram usuários/unidades, atribuem unidades, classificam gestor e ativam/inativam usuários. Gestor altera permissões funcionais. Conciliação resolvida. | SRC-033/SRC-034; Q-006/Q-029 |
| Hierarquia de acesso | Só estúdio cadastra instituições. Estúdio/instituições cadastram clientes e todos os usuários/unidades dentro do seu alcance; gestor não realiza esses cadastros. | SRC-013, SRC-034; [acesso](access-and-commercial-model.md) |
| Acesso entre ambientes | Contas próprias, autoria preservada; estúdio acessa instituições/clientes e instituição acessa seus clientes. No cliente, ambos têm nível de gestor. Colaboradores têm restrições personalizáveis. | SRC-008 a SRC-010; acesso |
| Sessão | Uma sessão por usuário; nova entrada em outro dispositivo pede confirmar/cancelar. Confirmação substitui sessão anterior; cancelamento a preserva. | SRC-007, SRC-011, SRC-012; acesso |
| Comercial | Licença/mensalidade por usuários como diretriz; plano define limites de usuários e unidades. Valores, mínimo, contagem e cobrança por unidades não fechados. | SRC-007, SRC-034; acesso |
| Configuração/cobrança — atualização | Cadastro empresarial, responsável, valores, vencimento, limites/status; link da licença com ativação e boas-vindas após pagamento; cobrança mensal automatizada enquanto ativo. Histórico financeiro e meios de pagamento em discussão. | SRC-036; [configuração e cobrança](client-configuration-and-billing.md); Q-036 a Q-040 |
| Ciclo e inadimplência | Mensalidade pós-paga; primeiro vencimento no dia fixo cadastrado no mês seguinte ao pagamento da licença. Tolerância configurável padrão 30 dias; ultrapassado prazo, inativação automática. Competência/proporcionalidade e regularização completa pendentes. | SRC-037 a SRC-039; Q-037/Q-040 |
| Recebedor e bloqueios — atualização | Conta única do estúdio recebe licença/mensalidades; repasses manuais no banco/adquirente. Regularização remove bloqueio automático por atraso, sem remover suspensão manual. Critério completo de regularização pendente. | SRC-038; Q-038/Q-040 |
| Recebimento/saldo | Leitura direta da balança desejada; registro de amostra; bruto menos tara e descontos determinam saldo do produtor no recebimento. Fórmula ainda não validada. | SRC-015, SRC-019; operação |
| Secagem e acompanhamento | Registrar tempo, consumo/custo; unidade configurável por combustível. Relatórios de estoque geral/por produtor, combustível e embarques desejados. | SRC-015, SRC-016; operação |
| Embarque | V1 com cadastro e controle de estoque, sem confirmação no aplicativo. Confirmação futura a definir com engenharia; alinhamento externo com produtor preservado. | SRC-015, SRC-017, SRC-043; operação |
| Evolução futura | Integração com termometria/ventiladores sem prioridade atual; comando remoto não solicitado. | SRC-015; operação |

Essas confirmações orientam o discovery. Não representam fechamento do MVP, aprovação das fórmulas ou equivalência entre todas as operações dos clientes.

## Propostas que precisamos levar à engenharia

| Proposta | Comportamento já descrito | O que ainda decidir | Questão |
|---|---|---|---|
| Confirmação de embarque — versão futura | Fluxo no aplicativo adiado explicitamente em SRC-043; e-mail continua alternativa não aprovada. | Definir futuramente com engenharia adequação, evidência, contingência e alterações. Não bloqueia V1. | Q-016 |
| Embarque multiprodutor | Flexibilidade habilitável por cliente. | Necessidade, quantidades/autorizações/baixas de cada produtor e padrão da configuração. | Q-018, Q-030, Q-033 |
| Campo separado de peso final | Habilitado e preenchido substitui o calculado no saldo; sem preenchimento usa o calculado pela amostra. | Necessidade, origem/validade do valor e correção após saída já realizada. | Q-019, Q-026 |
| Produtos e variedades | Soja/milho como principais candidatos; dois campos; variedade selecionável com “Outro” que cria opção local ao cliente/produto ao concluir cadastro. Exemplos: soja/BRS 284 e milho/BRS 4103. | Produtos atendidos, significado dos rótulos, obrigatoriedade, desconhecidos/misturas, duplicidades e permissões. “Outro” foi aceito pelo responsável, condicionado à adoção dos campos. | Q-020, Q-021 |

## Achados de consistência e cobertura

| Achado | Evidência | Providência nesta revisão |
|---|---|---|
| Pendências antigas ainda apareciam como atuais | Inventário dizia que confirmação de sessão estava pendente; visão dizia que alcance da instituição estava aberto; produtos dizia que nenhuma alternativa havia sido escolhida. | Sincronizados com SRC-009 a SRC-012 e SRC-023; não foram criadas novas decisões. |
| Saldo calculado e peso informado precisam continuar distintos | SRC-019/SRC-020 e grain-operation.md. | Mantida base validada; campo opcional continua Proposto e condicionado à engenharia. |
| Avariados calculados sem abatimento no líquido da linha examinada | SRC-003, `Recebimento Soja Central Agr.`!AA12 e X12. X12 desconta S12 e V12, sem AA12. | Q-003 priorizada; pedir resultado esperado antes de replicar qualquer fórmula. |
| Referências diferentes na coluna de desconto | Mesma aba, R12/R13 consultam 2ª coluna; R14 consulta 4ª, com cabeçalhos distintos em `Cadastros`!P3:S3. | Não presumir qual está correta; validar descontos e taxa de recepção. |
| Tabelas e unidades não estão especificadas | Total de embarque ligado à soma de pesos com cabeçalho em toneladas, sem conversão explícita nesse caminho; planilha de recebimento converte kg para sacas por 60. | Q-003/Q-032: validar kg, t, sacas e arredondamento por produto. Não presumir saca universal de 60 kg. |
| Dois rótulos já existem na fonte | SRC-003, `Base`!E5:F5 = “Cultivar” e “Variedade do Campo”. | Acrescentada evidência à Q-021 e aos exemplos para engenharia. |
| Campo do secador tem nome/unidade incompatíveis | SRC-005, E5 = “Umid. Ar Grão °C”; SRC-002 fala em temperatura. | Q-024 pede esclarecimento, sem corrigir a fonte por suposição. |
| Não há relação comprovada 1:1 entre recebimento e secagem | SRC-002 descreve descarga com recarga. | Q-024: levantar operação contínua, lotes, pausas e rateio antes de modelar. |
| Rastreabilidade ainda é de discovery | Há fontes, processos e regras candidatas; não há catálogo completo de RF/RNF/FEAT/CA/CT nem matriz integral. | Não declarar handoff pronto; consolidar requisitos e cobertura após validação e escolhas. |

Os demais erros `#REF!` e `#DIV/0!` permanecem documentados no inventário. Não foi realizado recálculo das planilhas. Os achados indicam dúvidas de negócio e qualidade das fontes, não que a engenharia tenha aprovado um comportamento incorreto.

## Pauta sugerida com a engenharia — ordem de maior dependência

| Ordem | Tema e perguntas centrais | IDs | Material a solicitar / resultado esperado |
|---|---|---|---|
| 1 | Recebimento e descontos: peso de entrada/tara, percentual medido versus aplicado, taxa de recepção, bases, avariados, limites e arredondamento. Uma carga pode ter vários talhões/produtores? | Q-003, Q-023 | Exemplos anonimizados completos de soja e milho, tabelas vigentes e cálculos conferidos por operador responsável; incluir carga sem desconto e caso fora do padrão. |
| 2 | Balança: levantar agora equipamentos/indicadores, modelos, interfaces, protocolos, mensagens e condições locais para estudo antes das visitas de janeiro. Integração necessária na V1; definir pesagem manual inicial/contingência. | Q-005, Q-028, Q-044 | Manuais, identificação de balança e indicador, conectores, versão, unidade/resolução/estabilidade, exemplo de leitura, software atual, técnico responsável e datas de visita. Checklist em grain-operation.md. |
| 3 | Estrutura e estoque: unidades, silos/secadores, segregação/mistura, saldo do produtor versus estoque físico, resíduos/perdas e saídas parciais. | Q-004, Q-014, Q-022, Q-033 | Exemplo de entradas de dois produtores e saída parcial; mapa simples dos equipamentos; regra de medição/conciliação. |
| 4 | Secagem e custos: início/fim/pausas, recarga contínua, medições e significado dos campos, combustível e critério de custo. | Q-007, Q-015, Q-017, Q-024, Q-025 | Formulário preenchido anonimizado, exemplo de medição de combustível e comprovante com unidade/preço; esclarecer se custo por produtor é necessário. |
| 5 | Embarque na V1: cadastro, carregamento, pesagens, encerramento, necessidade de reserva, baixa, correções e cancelamento; avaliar necessidade de múltiplos produtores sem presumir inclusão. Confirmação no aplicativo fica para futuro. | Q-018, Q-026, Q-033; Q-016 futura | Um embarque real anonimizado e um caso de alteração/cancelamento, mostrando o efeito no saldo. |
| 6 | Peso final opcional e cadastros: confirmar propostas, produtos, variedade e “Outro”; quem configura exceções por cliente. | Q-019 a Q-021, Q-030 | Aceitar/rejeitar/ajustar cada proposta; exemplos dos campos “Cultivar” e “Variedade do Campo”. |
| 7 | Documentos, resultados e entrada em operação: relatórios essenciais, romaneios, nota fiscal, histórico e saldos iniciais. | Q-027, Q-031, Q-032 | Modelos anonimizados de documentos/relatórios e sistema fiscal atual; definir emissão versus simples registro/importação. |

Não enviar os documentos automaticamente nem incluir dados pessoais nos exemplos de documentação. A lista serve como preparação; o contato com a engenharia cabe ao responsável.

## Decisões que podemos conduzir com o estúdio

| Tema | Questões | Dependência |
|---|---|---|
| Recorte do MVP e sucesso esperado | Q-002 | Custos/viabilidade de integração e prioridades operacionais; medidas de sucesso ainda não definidas. |
| Comercial e usuários | Q-011, Q-029 | Plano limita usuários e unidades; mínimo de dois usuários é proposta. Preços, cobrança por unidade, contagem de inativos, suporte e alterações do pacote não decididos. |
| Configuração, recebimento e automação financeira | Q-036 a Q-040 | Recebedor no estúdio, repasses manuais, dia fixo no mês seguinte e preservação de suspensão manual confirmados. Pendentes meios/provedor, primeiro período/proporcionalidade e critério de regularização. Modelo híbrido segue recomendação Proposta. |
| Permissões e configurações | Q-006, Q-030 | Lista de funcionalidades/ações e efeitos de correção fornecidos pela engenharia. |
| Continuidade e qualidade | Q-028, Q-034 | Dispositivos, conexão, volumes de uso e tolerância à indisponibilidade; apresentar alternativas técnicas depois. |

## Próximos entregáveis propostos

1. Validar as respostas prioritárias com a engenharia, mantendo as decisões já confirmadas como contexto e registrando divergências que surgirem.
2. Mapear AS-IS e TO-BE de recebimento e embarque, com exemplos de saldos; apresentar alternativas relevantes antes de consolidar cada solução.
3. Propor o recorte do MVP e confirmar exclusões/adiamentos, sem confundir processo físico existente com funcionalidade obrigatória do app.
4. Consolidar regras/requisitos em arquivos canônicos e ligar fonte → processo/regra → requisito → funcionalidade → critérios/testes, preservando os IDs já usados.
5. Submeter design por módulo à aprovação; arquitetura e planejamento de implementação somente conforme as autorizações previstas em AGENTS.md.

**Atualizações após a revisão — SRC-024 a SRC-035:** cliente pode ter várias unidades; plano limita usuários e unidades. Instituição/estúdio cadastram usuários/unidades, atribuem unidades, classificam gestor e ativam/inativam. Gestor ajusta permissões funcionais; conjunto funcional de cada usuário é único e vale em todas as suas unidades autorizadas. SRC-034 substitui cadastro/concessão de unidades pelo gestor em SRC-014/SRC-025/SRC-027. Cliente e usuário precisam estar ativos; suporte permanece permitido e reativação preserva configurações. Q-006: delimitar administração funcional quando os conjuntos de unidades do gestor e do usuário diferem. Planos em Q-011 e contas superiores em Q-029; seguir pauta operacional com engenharia.

## Conferência documental

Na revisão inicial foram verificados links locais, definições de SRC-001 a SRC-023 e Q-001 a Q-034 e IDs citados nos 11 arquivos Markdown, sem inconsistências nessa conferência. SRC-024 foi acrescentada na rodada seguinte. Links externos das pesquisas anteriores não foram revalidados nesta rodada. Originais em `source/` preservados; sem commit ou publicação.

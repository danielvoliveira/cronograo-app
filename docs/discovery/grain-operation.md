# Visão operacional dos grãos

## Fonte e estado

SRC-015: descrição direta do responsável sobre a operação. Contexto e comportamentos desejados abaixo **Validados como diretrizes**, sem aprovação global de design ou fechamento do MVP. Pesquisas complementares estão separadas e não definem regras do produto.

## Contexto confirmado

O cliente da instituição é o proprietário da estrutura de armazenamento e presta serviço aos produtores que o contratam. Os produtores são detentores dos grãos e possuem áreas de cultivo divididas em talhões. A colheita é transportada ao centro em veículos, incluindo caminhões e tratores. Não se deve presumir que o centro compra a produção recebida.

## Processo relatado e comportamento desejado

1. O veículo chega carregado e é pesado. Integração com a balança é necessária na V1 para ler o peso (SRC-041); inicialmente os pesos podem ser cadastrados manualmente. Entrada manual também deve permanecer disponível quando houver falha de conexão com a balança. Marca, modelo, protocolo, estabilidade e regras de contingência ainda serão detalhados.
2. Uma amostra é coletada para classificação de quebrados, umidade, avariados e impurezas. Os resultados são registrados no recebimento.
3. Após a descarga, o veículo retorna vazio para pesagem da tara. A diferença entre as pesagens fornece o peso dos grãos antes dos ajustes de classificação.
4. Cálculos ainda a validar determinam a projeção do peso final recebido. Não se deve igualar automaticamente esse saldo calculado a uma medição física após a secagem.
5. O produto segue para secagem e depois para silo. Condições que dispensam secagem e eventuais rotas alternativas ainda precisam ser detalhadas.
6. O produto permanece armazenado até o embarque ao comprador, mediante alinhamento com o produtor detentor do grão. Na V1, haverá cadastro de embarque e controle de estoque, sem fluxo de confirmação no aplicativo (SRC-043). O modelo futuro de confirmação será definido com a engenharia.

## Saldo do produtor e peso final — SRC-019

### Análise do recebimento relatada pelo responsável — SRC-048

**Entendimento provisório — SRC-050:** responsável indica “Peso Líquido (Com Descontos)” (X) como quantidade final a creditar: massa dos grãos antes dos descontos − desconto de umidade em kg − impureza em kg. Proposto para validar com engenharia, conforme linguagem de hipótese do responsável. Nesse entendimento, não subtrair novamente avariados, quebrados ou taxa de recepção; a finalidade e eventual incidência desses itens continuam pendentes, não declaradas inexistentes. Crédito ocorre somente ao Concluir (SRC-047); peso final substitutivo em Q-019 continua proposta separada. Percentual de umidade medido não é o percentual de desconto consultado.

**Decisão posterior — SRC-049, Validado pelo responsável:** adotar **impureza em kg = peso dos grãos antes dos descontos × percentual de impureza da amostra** e **avariados em kg = peso dos grãos antes dos descontos × percentual de desconto de avariados consultado na tabela**. Percentuais expressos como fração no cálculo (2% = 0,02). Substitui os dois pontos divergentes do relato SRC-048, preservado abaixo como histórico. Não equivale a aprovar os condicionais de vazio/zero da planilha, o método de consulta ou a subtração de avariados do saldo final; esses detalhes continuam em Q-003.

O responsável esclareceu que os quatro parâmetros da amostra são percentuais e descreveu consultas às tabelas de umidade e avariados. Isso responde parcialmente à coleta/registro: instrumento, método de amostragem, precisão, limites e quem mede/lança continuam pendentes. A interpretação da planilha não equivale à aprovação das fórmulas no aplicativo.

Conferência dirigida de SRC-003, aba `Recebimento Soja Central Agr.`, linha 12:

| Informação | Fórmula documental verificada | Comparação com relato |
|---|---|---|
| Peso dos grãos antes dos descontos | M12=K12−L12 | Corrobora SRC-048 |
| Desconto de umidade em kg | S12=M12×R12, com condicionais de vazio/zero na planilha | Corrobora uso do percentual consultado; não é usar diretamente a umidade medida |
| Peso após desconto de umidade | U12=M12−S12 | Corrobora; X12 não referencia U12 diretamente |
| Impureza em kg | V12=M12×T12 | Diverge do sinal “−” relatado. Peso multiplicado pela fração percentual; não subtrair percentual de kg |
| Peso líquido com descontos | X12=M12−S12−V12 | Corrobora; avariados não são subtraídos aqui |
| Sacas de 60 kg | Y12=X12/60 | Corrobora nesta planilha; não aprova conversão universal |
| Avariados em kg | AA12=IF(X12=0,0,M12×W12) | Diverge da base X12 descrita pelo responsável. X12 é condição, mas a multiplicação usa M12 |

Taxa de recepção existe em Q12 por consulta à tabela, mas não entra nas fórmulas de S12/V12/X12/AA12 verificadas. Não concluir que não há uso em todo o arquivo nem que é irrelevante. `Cadastros` P3:S3 tem umidade, desconto, taxa de recepção e **desconto total**; R12 consulta desconto e R14 consulta total. A tabela U3:V3 relaciona avariados/desconto. Validar com engenharia qual coluna/base deve valer, efeito no saldo e busca por faixa quando a medição não coincide com a tabela (Q-003). Não escolher arbitrariamente entre relato e fórmula documental.

### Pesagem manual e integração na V1 — SRC-041

**Validado pelo responsável em 14/12/2026:** integração com a balança integra a V1; será trabalhada nas visitas de campo previstas para janeiro. Agora, levantar modelos e informações para estudo com a engenharia (Q-005). Janeiro de 2027 é a interpretação pelo contexto, sem datas de visita confirmadas ou agendamento realizado.

O cadastro manual de peso permite avançar inicialmente e deve continuar como contingência para falha de conexão. Isso se refere ao peso da pesagem (como bruto e tara), não ao campo opcional de peso final após descontos (Q-019). O cálculo de saldo continua a depender das regras de classificação, independentemente da origem da pesagem.

**Validado em SRC-042:** registrar a origem de cada pesagem (manual ou capturada da balança). Entrada manual habilitada por padrão na V1, sem permissão específica; eventual restrição fica para o futuro. Permissões gerais da funcionalidade e unidades autorizadas continuam aplicáveis.

**Sugestões ainda Propostas:** autor, data/hora e motivo de contingência; histórico de correções e não substituir silenciosamente peso confirmado ao reconectar. A aprovação de SRC-042 cobre a origem e disponibilidade manual, não todos esses controles.

**Pendente em Q-044:** validações, justificativa, correção de pesos confirmados e reconciliação após reconectar. Origem registrada e ausência de permissão específica na V1 já estão resolvidas.

### Aplicação web somente online — SRC-042

**Validado pelo responsável:** V1 será aplicação web, funcionando apenas com internet. Modo offline fica para futuro; não há gravação offline ou fila de sincronização aprovada. Isso não define stack/framework.

Falha da conexão com a balança com internet disponível permite entrada manual; falta de internet impede operar o app, inclusive cadastrar peso manual. **Proposta do agente:** informar perda de conexão e distinguir gravação confirmada de envio sem resposta, sem presumir sucesso ou repetir operações sem controle de duplicidade. Mensagens e tratamento de formulários não salvos ainda a detalhar.

### Informações a obter da engenharia antes das visitas — Q-005

- Identificação da unidade piloto, balanças e indicadores de pesagem: fabricante, modelo e versão disponível. Não presumir que plataforma e indicador sejam o mesmo equipamento.
- Manuais e documentação da saída de dados; contatos do fornecedor/técnico responsável, se necessário.
- Interfaces e conectores efetivamente disponíveis, equipamento onde o app será usado e distância/conexão até o indicador.
- Protocolo/parâmetros da comunicação e exemplo de mensagem de peso, se fornecido pelo fabricante/técnico.
- Unidade, resolução, faixa/capacidade e sinalização de leitura estável ou erro; forma atual de capturar bruto e tara.
- Software em uso e possibilidade de coexistência, impressão/numeração do romaneio e restrições para conectar/testar.
- Disponibilidade de equipamento para estudo, responsáveis e datas das visitas. Não executar alteração/teste de hardware antes de autorização específica no local.

A lista é proposta de levantamento técnico, não seleção de protocolo ou modelo e não promessa de compatibilidade com todas as balanças.

**Validado pelo responsável:** o peso calculado no recebimento após os descontos já define o saldo do produtor. A secagem posterior não foi declarada como condição para estabelecer esse saldo. Fórmulas, arredondamento e eventuais correções continuam pendentes em Q-003.

**Proposto pelo responsável, a confirmar com a engenharia:** oferecer campo separado para informar o peso final, como funcionalidade habilitável por cliente, para acomodar diferenças de processo (Q-019). SRC-020 esclarece o comportamento pretendido dessa proposta: quando habilitado e preenchido, o peso final informado substitui o peso calculado na definição do saldo do produtor. Se não for informado, o valor final será o calculado com base na amostra. Com o recurso desabilitado, mantém-se a diretriz de usar o calculado. A funcionalidade e sua habilitação continuam Propostas; o esclarecimento não constitui aprovação da engenharia.

| Situação | Peso usado para definir o saldo | Estado |
|---|---|---|
| Recurso desabilitado | Peso calculado com base na amostra e descontos | Diretriz base Validada em SRC-019 |
| Recurso habilitado, sem peso final informado | Peso calculado com base na amostra e descontos | Comportamento da proposta esclarecido em SRC-020; validação com engenharia pendente |
| Recurso habilitado, com peso final informado | Peso final informado substitui o calculado | Comportamento da proposta esclarecido em SRC-020; validação com engenharia pendente |

A origem do peso final e seu efeito no controle físico por silo ainda não foram definidos. Campo não informado significa ausência de valor; não foi decidido tratar zero como ausência. Validações de valores e correções posteriores devem ser detalhadas antes da implementação.

**Impactos a discutir:** origem do peso, vínculo com recebimento ou lote de secagem, permissões de preenchimento, histórico de alterações e conciliação com saídas já realizadas. Permanecem propostas de investigação, sem regras aprovadas.

## Secagem e custos

Registrar tempo e quantidade de combustível utilizado, permitindo conhecer consumo total e custo. A unidade é configurável por combustível (SRC-016); lenha em “metro linear” e cavaco em tonelada foram as referências iniciais do responsável, sem validação da medição real pelos clientes. Vínculo entre recebimentos, operação do secador e eventual rateio de custos por produtor ainda não foi definido (Q-024/Q-025).

## Visibilidade desejada

Relatórios e dashboards para estoque geral e por produtor, gastos de combustível e embarques aos compradores, apoiando o controle do fluxo completo. Indicadores, filtros e distinção entre estoque físico e saldo por produtor serão detalhados.

## Cadastro e autorização de embarques — SRC-017

### Estados de recebimento e embarque — SRC-046, em discussão

**Proposto pelo responsável para validar com engenharia:** criar recebimentos e embarques como **Em andamento**, passando a **Concluído** após completar as informações. Para embarques, permitir cancelamento somente antes de Concluído, por usuário com permissão; permanece a proibição de exclusão. Não estender automaticamente cancelamento a recebimentos nem presumir reabertura/edição de concluídos.

**Escolha confirmada pelo responsável — SRC-047:** adotar provisoriamente ação explícita **Concluir**, em vez de conclusão automática ao preencher campos. Creditar saldo no recebimento e baixar saldo no embarque somente nesse momento; salvar progresso em Em andamento não movimenta saldo definitivo. Diretriz Validada pelo responsável para posterior validação com engenharia, não aprovação global de design. Campos obrigatórios por etapa e condições de conclusão ainda a especificar.

**Detalhamento candidato do agente:** salvar dados iniciais e primeira pesagem em Em andamento; retomar o mesmo registro, complementar informações e segunda pesagem; exibir resumo/cálculos e pendências; Concluir valida informações e, no embarque, saldo atual, concluindo e movimentando saldo uma única vez. SRC-047 confirma ação explícita e momento do crédito/baixa, não todos os detalhes de telas, campos ou validações. Eventual reserva continua pendente. Concluído refere-se ao recebimento/embarque, não ao término da secagem ou de todo o ciclo do grão.

- Recebimento: identificação/origem e peso carregado → amostra/classificação e descarga → tara → revisão dos cálculos → conclusão.
- Embarque: identificação/destino e tara → carregamento e eventual classificação a validar → peso carregado → revisão do líquido/saldo → conclusão.
- **Proposta do agente:** representar cancelamento de embarque por estado Cancelado, preservando o registro; transição Em andamento → Cancelado, sem transição Concluído → Cancelado. Estado Cancelado, motivo obrigatório e histórico detalhado não foram aprovados nesta rodada.

**Pendências mantidas por solicitação do responsável:** insuficiência após carregamento (Q-033), quantidade de cada produtor (Q-018) e classificação na saída (Q-046) com engenharia. Restrição por status não resolve cancelamento de veículo já carregado mas ainda Em andamento: confirmar tratamento físico. Também definir correção de erro descoberto após Concluído, sem presumir exclusão, cancelamento ou reabertura (Q-026).

### Fluxo revisado — SRC-045

**Validado como diretriz pelo responsável:** embarque com pesagem antes e depois do carregamento, invertendo a sequência física do recebimento. “Múltiplos clientes” em SRC-044 significa **múltiplos produtores**; não confirma por si só adoção do recurso multiprodutor.

| Etapa | Fluxo e estado |
|---|---|
| Abertura | Identificar operação, veículo, produto, comprador e produtor(es), conforme campos ainda a especificar. SRC-004 seção 4.1 descreve comprador/transportadora; não é aprovação de todos os campos. |
| Primeira pesagem | Veículo vazio: registrar tara. Fonte SRC-004 seção 4.2 e diretriz SRC-045. |
| Carregamento | Veículo recebe o produto. Fonte SRC-004 seção 4.3. |
| Classificação na saída | Fonte SRC-004 seção 4.3 prevê conferência de qualidade contratada. Registro e efeitos no app ainda precisam de validação; não copiar descontos do recebimento. |
| Segunda pesagem | Veículo carregado: registrar bruto. Peso líquido embarcado = bruto − tara, conforme SRC-004 seção 4.4. |
| Conclusão e estoque | SRC-047 confirma provisoriamente ação explícita Concluir com baixa somente na conclusão, sem baixa definitiva na abertura. Conferência de saldo antes de concluir já direcionada em SRC-044; insuficiência, reserva, concorrência e distribuição por produtor ainda a especificar (Q-018/Q-033). |

Pesagens seguem diretrizes de origem manual/balança e operação online (SRC-041/SRC-042). Não há confirmação do produtor no app na V1 (SRC-043). Em andamento/Concluído e conclusão explícita compõem o fluxo provisório para validar com engenharia (SRC-046/SRC-047), sem design global aprovado.

**Reavaliação das seis dúvidas anteriores:** existência das pesagens respondida (Q-045); peso líquido apurado pelas duas pesagens elimina a necessidade presumida de quantidade prevista. Insuficiência/multiprodutor continuam com engenharia. Exclusão/cancelamento e checagem de saldo já têm diretrizes provisórias, faltando seus efeitos e o momento da baixa. Mistura física continua pendente (Q-014) e é diferente de propriedade do saldo.

**Riscos remanescentes:** conferir apenas na abertura não protege saldo até a saída; peso total do veículo não identifica a parcela de cada produtor; cancelar registro após saída física não significa que os grãos retornaram ao silo. Discutir reserva/insuficiência, distribuição do líquido e cancelamento/devolução em Q-018/Q-026/Q-033, sem adotar automaticamente soluções.

### Diretrizes provisórias para revisão com engenharia — SRC-044

- Não permitir exclusão de embarques, somente cancelamento, habilitado por permissão funcional de cada usuário. Não presumir configuração por cliente.
- Conferir estoque e saldo do produtor antes de concluir a criação do embarque. Ainda faltam momento da baixa, eventual reserva, tratamento de insuficiência e proteção contra uso simultâneo do saldo (Q-033).
- Confirmar armazenamento dos grãos de diferentes produtores no mesmo local (Q-014), múltiplos titulares (Q-018) e efeitos de cancelamentos/correções (Q-026).
- SRC-045 esclarece “múltiplos clientes” como produtores; não há compartilhamento de saldo entre clientes da instituição aprovado.

Essas diretrizes são **Propostas provisórias do responsável**, não regras definitivamente aprovadas.

**Evidência de pesagens na expedição:** SRC-004, página física 3 (impressa 4), seções 4.2/4.4, prevê tara antes e bruto após carregamento, com líquido pela diferença no romaneio. Adotado como diretriz em SRC-045; Q-045 respondida. Exemplo de 30.000 kg previstos versus 29.500 kg efetivos era hipotético; não aprova campo de quantidade prevista.

**Recorte Validado em SRC-043, 14/12/2026:** na V1, apenas cadastro de embarque com controle adequado do estoque; confirmação de embarque no aplicativo fica para versão futura, a definir com a engenharia. Isso inclui adiar a proposta de confirmação por e-mail abaixo. Não exigir aprovação no aplicativo ou criar uma confirmação manual substituta sem nova decisão. O alinhamento externo com o produtor não é eliminado por esse recorte.

**Pendente para V1:** detalhar momento e quantidade da baixa, saídas parciais, saldo insuficiente, concorrência e correções/cancelamentos (Q-026/Q-033). O adiamento da confirmação não adia a integridade do estoque nem decide o cenário multiprodutor (Q-018).

**Validado como diretriz:** haverá cadastro de embarques, assim como há cadastro de recebimentos. Segundo o entendimento relatado pelo responsável, o alinhamento com o produtor geralmente ocorrerá por ligação telefônica ou WhatsApp; essa prática ainda deverá ser confrontada com a engenharia. Isso não implica integração do aplicativo com telefonia ou WhatsApp.

**Proposto pelo responsável, a confirmar com a engenharia:** enviar e-mail ao produtor com botão para confirmar o embarque, buscando maior segurança. Ainda não foi decidido se essa confirmação será obrigatória, opcional ou se haverá outra forma de registrar a autorização. Não presumir bloqueio ou liberação automática do embarque antes dessa definição.

**Pendente para versão futura (Q-016):** quem solicita e registra a autorização; conteúdo aprovado pelo produtor (produto, quantidade, comprador, destino e demais dados); validade e cancelamento; alteração de embarque já confirmado; exceções sem acesso ao e-mail; identificação do autorizador e evidência registrada. Não é bloqueador da V1.

**Observação de design do agente — Proposto:** um clique em link não comprova, por si só, a identidade do produtor. Caso a ideia seja adotada, avaliar uma página que mostre os dados do embarque e solicite confirmação explícita; a simples abertura do link não deve ser presumida como autorização. Detalhes de autenticação, validade e auditoria serão discutidos após validação do processo com a engenharia.

### Um ou vários produtores por embarque — SRC-018

**Proposto pelo responsável:** permitir que um embarque reúna grãos de vários produtores, como funcionalidade habilitável para cada cliente do aplicativo. Tanto a necessidade dessa flexibilidade quanto sua habilitação por cliente dependem de confirmação com a engenharia (Q-018). Não foi escolhido um comportamento padrão nem quem poderia alterar a configuração.

**Impactos a avaliar, sem regras aprovadas:** discriminação de quantidade e baixa de saldo por produtor; identificação de quais produtores devem autorizar e de quais parcelas; tratamento de autorização parcial, alterações e cancelamento. Esses pontos dependem da validação do cenário e não definem por si só estoque compartilhado fisicamente em um silo.

## Prioridade futura

Leituras da estrutura tecnológica dos silos, como termometria e ventiladores de resfriamento, são uma ideia futura e **não são prioridade agora**, conforme SRC-015. Não foi solicitado comando remoto dos equipamentos. A integração com a balança faz parte da intenção atual; seu protocolo e esforço ainda serão avaliados.

## Pesquisa complementar — referência, sem aprovação de regras

- A [Embrapa, em Secagem e Armazenamento do milho](https://www.embrapa.br/web/agencia-de-informacao-tecnologica/cultivos/milho/producao/colheita-e-pos-colheita/secagem-e-armazenamento), descreve limpeza e secagem para conservação. A secagem reduz água; a limpeza remove materiais e frações indesejadas. Limites variam por produto e processo e não foram adotados no aplicativo.
- O [regulamento de classificação de soja no MAPA](https://sistemasweb.agricultura.gov.br/sislegis/action/detalhaAto.do?codigoTematica=1229339&method=recuperarTextoAtoTematicaPortal) distingue avariados e grãos quebrados/partidos e orienta sua apuração. É referência conceitual; a classificação e as tabelas comerciais aplicáveis devem ser confirmadas por produto.
- A [norma de armazenagem da Conab](https://www.gov.br/conab/pt-br/acesso-a-informacao/institucional/atos-normativos/normas-da-organizacao/operacoes/30-101_norma_de_armazenagem-27-1-2020.pdf) descreve organização por espécie, tipo, qualidade e safra. Isso apoia investigar compatibilidade de lotes; não comprova como os clientes da engenharia operam nem obriga adoção dessas regras particulares.
- A [Embrapa Florestas, capítulo sobre uso energético do eucalipto](https://www.alice.cnptia.embrapa.br/alice/bitstream/doc/1131903/1/EmbrapaFlorestas-2021-LV-EucaliptoEmbrapa-cap25.pdf), menciona comercialização de lenha por volume em metro estéreo. Não é equivalente a metro linear; a medida usada na operação precisa de confirmação.

## Proposta a discutir

### Medição de combustível — pesquisa solicitada pelo responsável

A [Embrapa Florestas, capítulo 25, p. 929](https://www.alice.cnptia.embrapa.br/alice/bitstream/doc/1131903/1/EmbrapaFlorestas-2021-LV-EucaliptoEmbrapa-cap25.pdf) relata uso de lenha em secadoras de grãos com remuneração por metro estéreo. O [Serviço Florestal Brasileiro, seção 11](https://www.gov.br/florestal/pt-br/assuntos/concessoes-e-monitoramento/monitoramento-das-concessoes-florestais/guia-para-medicao-de-produtos-e-subprodutos-florestais-madeireiros.pdf) explica a medição de lenha empilhada: altura × largura × comprimento, incluindo os vazios entre peças. Exemplo ilustrativo: pilha de 2 m × 1 m × 3 m corresponde a 6 st. Não equivale a 6 m³ de madeira sólida; a conversão depende de fator de empilhamento apropriado.

Há também controle por massa: o [catálogo de secadores da fabricante EMA](https://www.ema.ind.br/silos/wp-content/files_mf/15938206022Secadores_.pdf) expressa consumo de lenha em kg/h sob condições técnicas especificadas. Isso não implica que o consumo real do cliente seja obtido automaticamente ou possa ser calculado somente pelas horas do secador.

**Conclusão da pesquisa:** metro estéreo (st) é uma referência documentada para compra de lenha destinada à secagem; kg ou t são alternativas quando há pesagem. “Metro linear” pode representar uma convenção local de retirada de uma pilha de seção fixa, mas isso é hipótese, não prática confirmada desses clientes.

**Proposta do agente:** prever unidade explícita por combustível (lenha em st ou massa; cavaco inicialmente em t, conforme relato), quantidade consumida e custo unitário na mesma unidade. Custo do combustível consumido = quantidade × custo unitário. Não somar unidades diferentes nem converter st em massa por fator universal. Critério de preço de compra/estoque e forma de medir a retirada ainda precisam ser escolhidos. Estimativa visual ou dimensional deve ser identificada como estimativa, distinguindo-a de pesagem.

O responsável informou que não sabe como a lenha é medida pelos clientes. Q-015 permanece pendente de confirmação com a engenharia; nenhuma unidade operacional foi aprovada apenas pela pesquisa.

### Decisão confirmada — SRC-016

O responsável aprovou **unidade configurável por combustível**, para permitir flexibilidade nos cálculos e controles. Estado: **Validado**. A proposta anterior foi aprovada somente quanto à configuração da unidade; st, kg e t são exemplos de unidades possíveis, não uma lista fechada aprovada.

Permanecem pendentes: unidades efetivamente usadas pelos clientes (Q-015), conversões, precisão/arredondamento, critério de custo e tratamento de alteração da unidade de um combustível que já tenha histórico. A aprovação não autoriza conversões automáticas entre volume e massa nem mudanças retroativas de registros.

O [Decreto 3.855/2001, art. 5º, consultado no MAPA](https://sistemasweb.agricultura.gov.br/sislegis/action/detalhaAto.do?chave=1066323993&method=visualizarAtoPortalMapa) contempla armazenagem conjunta de diferentes depositantes para produtos de mesma espécie, classe comercial e qualidade, conforme contrato ou regulamento do armazém. Essa referência explica a possibilidade de mistura; não confirma a prática dos clientes nem substitui o levantamento dos contratos aplicáveis.

Separar o controle de localização física (silo/lote) do saldo devido a cada produtor. Avaliar armazenamento compartilhado de produtos compatíveis, segregado ou híbrido conforme a operação e os contratos. A configuração de mistura e a distribuição de perdas não foram escolhidas.

## Revisão de cobertura — 07/12/2026

A [revisão e pauta para engenharia](review-and-engineering-agenda.md) registra evidências exatas das planilhas e lacunas de fórmulas, secagem, estoque, documentos e correções. As perguntas adicionais estão em [OPEN_QUESTIONS.md](../../OPEN_QUESTIONS.md), Q-022 a Q-034; nenhuma delas foi convertida em requisito aprovado nesta revisão.

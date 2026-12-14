# Visão operacional dos grãos

## Fonte e estado

SRC-015: descrição direta do responsável sobre a operação. Contexto e comportamentos desejados abaixo **Validados como diretrizes**, sem aprovação global de design ou fechamento do MVP. Pesquisas complementares estão separadas e não definem regras do produto.

## Contexto confirmado

O cliente da instituição é o proprietário da estrutura de armazenamento e presta serviço aos produtores que o contratam. Os produtores são detentores dos grãos e possuem áreas de cultivo divididas em talhões. A colheita é transportada ao centro em veículos, incluindo caminhões e tratores. Não se deve presumir que o centro compra a produção recebida.

## Processo relatado e comportamento desejado

1. O veículo chega carregado e é pesado. Deseja-se integração do aplicativo com a balança para ler o peso, reduzir erros de preenchimento e melhorar o controle. Marca, modelo, protocolo, estabilidade da leitura e contingência ainda não foram definidos.
2. Uma amostra é coletada para classificação de quebrados, umidade, avariados e impurezas. Os resultados são registrados no recebimento.
3. Após a descarga, o veículo retorna vazio para pesagem da tara. A diferença entre as pesagens fornece o peso dos grãos antes dos ajustes de classificação.
4. Cálculos ainda a validar determinam a projeção do peso final recebido. Não se deve igualar automaticamente esse saldo calculado a uma medição física após a secagem.
5. O produto segue para secagem e depois para silo. Condições que dispensam secagem e eventuais rotas alternativas ainda precisam ser detalhadas.
6. O produto permanece armazenado até o embarque ao comprador, mediante autorização do produtor detentor do grão. Forma, registro e responsável pela autorização permanecem pendentes.

## Saldo do produtor e peso final — SRC-019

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

**Validado como diretriz:** haverá cadastro de embarques, assim como há cadastro de recebimentos. Segundo o entendimento relatado pelo responsável, o alinhamento com o produtor geralmente ocorrerá por ligação telefônica ou WhatsApp; essa prática ainda deverá ser confrontada com a engenharia. Isso não implica integração do aplicativo com telefonia ou WhatsApp.

**Proposto pelo responsável, a confirmar com a engenharia:** enviar e-mail ao produtor com botão para confirmar o embarque, buscando maior segurança. Ainda não foi decidido se essa confirmação será obrigatória, opcional ou se haverá outra forma de registrar a autorização. Não presumir bloqueio ou liberação automática do embarque antes dessa definição.

**Pendente:** quem solicita e registra a autorização; conteúdo aprovado pelo produtor (produto, quantidade, comprador, destino e demais dados); validade e cancelamento; alteração de embarque já confirmado; exceções sem acesso ao e-mail; identificação do autorizador e evidência registrada.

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

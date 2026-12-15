# Mapa de campos, medições e indicadores por etapa

Para conduzir a conversa em linguagem de negócio, usar o [roteiro didático com uma operação fictícia](engineering-walkthrough.md). Este mapa permanece como referência técnica dos campos e indicadores.

**Versão:** 0.1 — 14/12/2026. **Estado:** Proposto para revisão com o responsável e a engenharia.

Complemento do [fluxograma operacional](operational-flow-diagram.md). Serve como roteiro de reunião, não como formulário definitivo, modelo de banco ou lista completa de requisitos aprovados. A aprovação da elaboração deste documento não aprova seus campos ou indicadores candidatos.

As regras continuam em [operação de grãos](grain-operation.md); as questões canônicas em [OPEN_QUESTIONS.md](../../OPEN_QUESTIONS.md). Fontes identificadas em [source-inventory.md](source-inventory.md). As referências a nós como R2/F1/E5 correspondem ao código do fluxograma.

## 1. Convenções para a reunião

| Marcação | Significado |
|---|---|
| V | Validado como diretriz pelo responsável, não necessariamente pela engenharia |
| VP | Validado provisoriamente pelo responsável, para conferir com engenharia |
| D | Evidência documental; comportamento futuro Pendente de validação |
| P | Proposto pelo agente ou pelo responsável, conforme indicado, sem aprovação |
| ? | Informação ou regra Pendente |

**Campo/medição** é um dado selecionado, digitado ou capturado. **Cálculo** transforma dados de uma operação. **Indicador** consolida informações para responder uma pergunta de gestão. Ter um dado na planilha não significa que ele será obrigatório ou estará na V1.

Para cada linha, confirmar: significado; quem informa; origem manual/capturada/calculada; unidade; precisão; limites; obrigatoriedade para iniciar, salvar ou concluir; possibilidade de correção; necessidade na V1. As tabelas indicam o momento candidato de disponibilidade, não obrigatoriedade aprovada. Papéis operacionais documentais não equivalem a perfis de acesso definidos.

Unidades como kg, %, °C, h e R$ abaixo são evidências ou propostas identificadas, não escolha global de precisão, moeda, unidades ou conversões. Valores não informados não devem ser presumidos como zero.

## 2. Contexto e identificação — R0/R1/E1

| Informação e finalidade | Origem / momento candidato | Unidade / formato | Estado e fonte | Validar / questão |
|---|---|---|---|---|
| Cliente e unidade: contexto da operação | Contexto autorizado do usuário; início | Referências cadastrais; forma de seleção P | V hierarquia/acesso e independência; SRC-024/SRC-034/SRC-052 | Operação/saldo independentes, sem transferência no piloto; reutilização de cadastros pendente. Q-022 |
| Identificador do registro: localizar e retomar | Geração pelo sistema P; início | Identificador; padrão ? | P agente; necessidade de retomada do fluxo | Distinguir ID, viagem e romaneio; Q-023/Q-032 |
| Produtor: titular dos grãos | Seleção cadastral P; início | Referência; cardinalidade ? | V conceito; SRC-015; D SRC-003 C11 | Um produtor por recebimento? Multiprodutor no embarque? Q-023/Q-018 |
| Propriedade/talhão: origem da colheita | Seleção cadastral P; recebimento | Referência; cardinalidade ? | V talhão; SRC-015; D SRC-003 G11 e Base B5:H5 | Pode haver várias origens? Dados mínimos do cadastro? Q-023 |
| Produto agrícola e variedade | Seleção e eventual “Outro”; recebimento/embarque | Referências/texto; estrutura ? | P dois campos; SRC-022; V comportamento de “Outro” condicionado à adoção, SRC-023 | Produtos iniciais, nomes, desconhecido/misturado e duplicidades; Q-020/Q-021 |
| Veículo/placa: identificar a viagem | Operador seleciona/informa P; início | Placa ou outro identificador ? | D SRC-003 F11; SRC-004 seções 1.1/4.2 | Tratores sem placa, reutilização da placa e operações abertas; Q-023 |
| Viagem, data, horário e número de romaneio | Planilha manual; forma futura ? | Sequência, data/hora; padrões ? | D SRC-003 B11/E11/H11 e D11 | Data da operação ou do lançamento? Número próprio/externo? Q-023/Q-032/Q-047 |
| Status: acompanhar preenchimento | Sistema ao iniciar/concluir | Em andamento / Concluído | VP SRC-046/SRC-047 | Campos que permitem cada ação; Q-047. Cancelado continua P, sem estender a recebimento |

Dados de cadastro mestre (produtor, veículo, produto etc.) não estão especificados integralmente aqui. A tabela cobre seu uso na operação, sem presumir CPF/CNPJ, contatos ou campos pessoais adicionais.

## 3. Recebimento: pesagem, amostra e conclusão — R2–R6

| Informação / cálculo | Origem e momento | Unidade / regra conhecida | Estado e fonte | Validar / questão |
|---|---|---|---|---|
| Peso do veículo carregado | Balança ou entrada manual; primeira pesagem | kg na planilha; precisão ? | V SRC-015/SRC-041; D SRC-003 K11 | Unidade da balança, estabilidade, capacidade e validação; Q-005/Q-044 |
| Tara: peso do veículo vazio | Balança ou manual; após descarga | kg na planilha; precisão ? | V SRC-015; D SRC-003 L11 | Repetição/correção de leitura e vínculo com a primeira; Q-044 |
| Origem de cada pesagem | Identificada conforme captura/entrada | Manual / capturada da balança | V SRC-042 | Demais metadados, autor/hora/motivo ainda não fechados; Q-044/Q-034 |
| Umidade da amostra | Resultado informado pelo operador; classificação | % documental | V parâmetro, SRC-015; D SRC-003 O11 | Valor efetivamente medido versus “máx” do cabeçalho, precisão, base e método; Q-003/Q-047 |
| Quebrados e avariados | Resultado da amostra informado; classificação | Unidade/base % a confirmar | V parâmetros, SRC-015; D SRC-003 N11/P11 | Definição, método, limites e incidência de desconto por produto; Q-003 |
| Impurezas | Resultado da amostra informado; classificação | % documental | V parâmetro; SRC-015; D SRC-003 T11 | Base da amostra, limites, precisão e desconto; Q-003 |
| Massa de grãos antes dos descontos | Calculada após as duas pesagens | Carregado − tara; kg na planilha | V princípio; SRC-015; D SRC-003 M12=K12−L12 | Confirmar nome para não confundir com peso do veículo; Q-003 |
| Taxas e descontos aplicáveis | Tabelas/configuração e cálculo; revisão | Percentual e quantidade descontada; regra ? | D SRC-003 Q11:W11, AA11 e Cadastros P3:S3 | Separar desconto físico, taxa de serviço e valor financeiro; Q-003 |
| Quantidade calculada após descontos | Cálculo; revisão antes de Concluir | Fórmula operacional ainda ? | V base de saldo, SRC-019; D SRC-003 X12 | Ordem, base e arredondamento; não copiar fórmula sem revisão; Q-003 |
| Peso final informado, substitutivo | Entrada manual em campo separado, se recurso adotado/habilitado | Mesma unidade do saldo, a definir | P responsável, SRC-019/SRC-020 | Aprovar recurso; se preenchido substitui calculado, se ausente usa calculado. Origem, zero e limites; Q-019 |
| Crédito do produtor | Sistema na ação Concluir | Quantidade final definida; não na secagem | VP SRC-047; V princípio SRC-019 | Campos mínimos, falhas de gravação e impedir duplicidade; Q-047/Q-028 |

### Pontos documentais que precisam de demonstração numérica — Q-003

**Hipótese SRC-050:** responsável indica X, “Peso Líquido (Com Descontos)” = M−S−V, como quantidade final do recebimento a creditar ao Concluir. Isso responde provisoriamente à composição do saldo, não à finalidade da taxa/avariados/quebrados. Validar com engenharia sem acrescentar novo desconto ou presumir irrelevância desses itens; Q-019 continua proposta separada.

**Decisão posterior SRC-049:** impureza em kg = massa antes dos descontos × percentual da amostra; avariados em kg = mesma massa × desconto percentual da tabela. Bases/multiplicações Validadas pelo responsável. Histórico de divergências SRC-048 abaixo superado nesses dois pontos; aplicação de avariados ao saldo e demais regras ainda pendentes.

**Esclarecimento do responsável e conferência — SRC-048:** quatro resultados da amostra são percentuais; instrumentos, precisão e responsáveis ainda pendentes. V12=M12×T12 confirma multiplicação para impureza (sinal de subtração relatado diverge). AA12 testa X12=0, mas calcula M12×W12, não X12×W12 como descrito. Taxa existe em Q12 sem incidência nas fórmulas verificadas; tabela de umidade também possui coluna de desconto total. Ver comparação e limites em [operação de grãos](grain-operation.md). Nada disso aprova fórmula futura sem engenharia.

- SRC-003, aba `Recebimento Soja Central Agr.`: M12 calcula K12−L12; S12 desconto de umidade; V12 impureza sobre M12; X12=M12−S12−V12. AA12 calcula avariados, mas não entra nessa fórmula de X12. **Não escolher automaticamente se deve entrar:** pedir resultado esperado à engenharia.
- R12/R13 consultam a segunda coluna da tabela e R14 a quarta; `Cadastros` P3:S3 distingue desconto, taxa de recepção e total. Confirmar o significado correto e a base por produto.
- Y12 expressa sacas de 60 kg; não presumir fator universal para todos os produtos. Unidades de entrada, cálculo e exibição precisam ser definidas (Q-032).
- Pedir exemplo anonimizado completo: duas pesagens, quatro resultados da amostra, tabela vigente, contas intermediárias, arredondamento e saldo esperado. Não há novo exemplo numérico de negócio aprovado neste documento.

## 4. Direcionamento, secagem e combustível — F0–F2

O grão segue fisicamente após a descarga, sem esperar a conclusão cadastral do recebimento. Não presumir um recebimento por operação do secador; SRC-002 descreve descarga com recarga. Momentos abaixo dependem da delimitação da operação em Q-024.

| Informação / cálculo | Origem e momento candidato | Unidade / formato | Estado e fonte | Validar / questão |
|---|---|---|---|---|
| Equipamento/local de passagem | Operador registra direcionamento, se adotado | Moega, silo pulmão, secador, silo; referências ? | D SRC-004 seções 1.3/2/3; registro no app P | Rastrear todas as passagens ou apenas operações essenciais? Q-007/Q-022/Q-024 |
| Produto e data da secagem | Operador; abertura | Produto, data | D SRC-005 C3:C4 | Início, virada de dia e identificação de operação; Q-024 |
| Início, fim e pausas | Registro pelo operador P | Data/hora, intervalos | V registrar tempo, SRC-015; forma de captura P | Tempo corrido ou efetivamente operado? Recargas e pausas; Q-024 |
| Duração da secagem | Calculada a partir dos registros ou informada, a escolher | h/min; precisão ? | V necessidade, SRC-015; fórmula P | Subtrair pausas? Permitir informar total? Q-024 |
| Hora e operador de cada medição | Registro de acompanhamento | Hora e identificação; formato ? | D SRC-005 B5/J5 | Responsável real versus usuário que lança; frequência e repetição; Q-024/Q-007 |
| Temperatura da fornalha e de secagem | Leituras informadas; acompanhamento | °C documental | D SRC-005 C5:D5 | Quais medições entram na V1, limites e instrumentos? Q-007/Q-024 |
| “Umid. Ar Grão °C” | Leitura da planilha, significado ? | Cabeçalho conflita: umidade versus °C | D SRC-005 E5; sem interpretação escolhida | Temperatura de ar/grão ou umidade? Corrigir nome/unidade com engenharia; Q-024 |
| Umidade do grão na entrada e saída | Leituras informadas; acompanhamento | % documental | D SRC-005 F5:G5 | Coletas por carga, por horário ou por operação? Meta e método? Q-024 |
| RPM e observações | Registro de acompanhamento | RPM sem equipamento identificado; texto | D SRC-005 H5:I5 | Rotação de qual componente, finalidade e necessidade na V1? Q-024/Q-007 |
| Combustível e quantidade consumida | Operador informa consumo; momento ? | Unidade configurável por combustível | V SRC-015/SRC-016 | Como medir lenha/cavaco, precisão e uso de vários combustíveis? Q-015/Q-017/Q-025 |
| Preço unitário e origem do custo | Entrada/cadastro/compra; modelo a escolher | Valor monetário por unidade do combustível | P agente; custo desejado em SRC-015 | Preço de compra, média, histórico ou valor informado? Q-025 |
| Custo do combustível consumido | Calculado, método a escolher | Quantidade × custo unitário compatível, proposta | P agente | Aprovar fórmula e critério histórico; não confundir com custo total de secagem; Q-025 |
| Massa processada e vínculos de origem | Medida ou estimativa, se adotada | Massa e unidade; origem ? | P agente para indicadores; não há medição aprovada | É mensurável sem atribuir toda entrada a um ciclo? Como conciliar recargas? Q-024/Q-027 |

Não somar unidades incompatíveis nem converter volume em massa por fator universal. Registrar h de secador não fornece, por si só, quantidade de combustível consumido. Telemetria de termometria/ventiladores é futura, não pré-requisito dessas medições manuais.

## 5. Armazenagem, localização e saldos — F3/SAL

| Informação / cálculo | Origem e momento candidato | Unidade / regra | Estado e fonte | Validar / questão |
|---|---|---|---|---|
| Localização física do grão | Registro de direcionamento, se adotado | Unidade/silo/lote; estrutura ? | V armazenagem/independência, SRC-015/SRC-052; granularidade P | Mistura, segregação e movimentação dentro da unidade? Transferência entre unidades fora do piloto. Q-014/Q-022 |
| Saldo de cada produtor por produto | Créditos e débitos de operações concluídas | Massa; unidade comum a definir | V consulta desejada, SRC-015; VP momento SRC-047 | Recorte por unidade, safra/variedade e eventual reserva? Q-022/Q-033/Q-027 |
| Saldo inicial | Informação/importação, se necessária | Massa por titular/produto/escopo | P levantamento; Q-031 | Como iniciar piloto com grãos já armazenados sem inventar recebimentos? Q-031 |
| Estoque físico | Medição/inventário ou cálculo, método ? | Massa, volume ou estimativa, a definir | V visibilidade desejada; método Pendente | Como medir e reconciliar com saldo devido aos produtores? Q-004/Q-014/Q-022 |
| Resíduos, perdas e ajustes | Registro/documento de origem a definir | Material, quantidade, unidade e motivo ? | D SRC-003 Controle Saídas H8:M8; saldo I4 negativo | O que sai fisicamente, quem é titular e qual efeito no saldo? Q-004/Q-026 |

**Não equivaler automaticamente:** soma de saldos de produtores, estoque físico medido e saldo disponível para embarque. Podem ter bases diferentes; diferença não é prova automática de perda de secagem. Ajustes, reservas e conversões não estão aprovados.

## 6. Embarque, pesagens e conclusão — E0–E8

| Informação / cálculo | Origem e momento | Unidade / regra conhecida | Estado e fonte | Validar / questão |
|---|---|---|---|---|
| Comprador, transportadora e veículo | Cadastro/seleção pelo operador; abertura | Referências cadastrais; campos mínimos ? | D SRC-004 seções 4.1/4.2; V embarque, SRC-017 | Cadastros indispensáveis e identificação sem placa; Q-023/Q-032/Q-047 |
| Produtor e produto da saída | Seleção; abertura e revisão | Referências; uma ou várias parcelas ? | V propriedade, SRC-015; P multiprodutor SRC-018 | Necessidade de multiprodutor e quem define parcelas; Q-018 |
| Tara e origem da pesagem | Balança/manual; antes de carregar | Peso vazio; kg como candidato | V SRC-045/SRC-042; SRC-004 seção 4.2 | Unidade/precisão e leitura estável; Q-005/Q-044 |
| Classificação de saída | Análise após carregamento, registro no app ? | Parâmetros, unidades e limites ? | D SRC-004 seção 4.3 | O que registrar? Só conformidade contratual ou afeta quantidade? Q-046 |
| Peso carregado e origem | Balança/manual; após carregar | Peso bruto; unidade igual à tara | V SRC-045/SRC-042; SRC-004 seção 4.4 | Correções, falha da balança e coerência; Q-044 |
| Peso líquido embarcado | Calculado após as duas pesagens | Bruto − tara | V SRC-045; RN-004 | Não copiar descontos do recebimento. Efeitos de classificação pendentes; Q-046 |
| Parcela de cada produtor | Distribuição informada ou calculada, método ? | Massa por titular | P condicional ao multiprodutor | Soma das parcelas versus total, precisão e arredondamento; Q-018/Q-033 |
| Saldo consultado e eventual reserva | Consulta antes de concluir; reserva ? | Massa disponível por titular/escopo | VP conferência SRC-044; reserva Pendente | Peso acima do saldo, concorrência e carga já carregada; Q-033 |
| Quantidade debitada e status | Sistema na ação Concluir | Débito somente ao concluir | VP SRC-047 | Relação exata entre líquido, parcelas e débito; validações e duplicidade; Q-033/Q-047 |
| Cancelamento | Usuário com permissão, apenas antes de Concluído | Sem exclusão; estado Cancelado P | Diretriz provisória SRC-044/SRC-046 | Veículo já carregado e tratamento físico; motivo obrigatório não aprovado; Q-026 |
| Romaneio e referência fiscal | Número emitido pela balança na pesagem, segundo relato anterior da engenharia via responsável; captura ou digitação ? | Número por pesagem ou operação ?; documento distinto do identificador | SRC-051, a reconfirmar; D SRC-004 seções 4.4/4.5 | Vínculo entre duas pesagens, integração, documento/reimpressão e fiscal; não presumir numeração pelo app. Q-032/Q-005 |

Confirmação do produtor no app foi adiada (SRC-043/Q-016). Não acrescentar aprovação manual, evidência obrigatória de WhatsApp ou envio de e-mail como requisito desta etapa. Concluído não pode ser cancelado pela diretriz provisória; tratamento de erro posterior permanece em Q-026.

## 7. Indicadores solicitados e candidatos — não são novas funcionalidades aprovadas

Sem metas ou limites numéricos aprovados. Nas linhas “V objetivo”, a necessidade de visibilidade foi declarada; fórmula, relatório e apresentação continuam pendentes. **Unidade indicada é candidata**, salvo evidência explícita. Todos precisam de definição em Q-027; perguntas específicas complementam essa definição.

| Indicador / pergunta de gestão | Dados e cálculo candidato | Unidade e dimensões candidatas | Estado / dependências / validação |
|---|---|---|---|
| Quanto entrou no período? | Somar quantidade creditada de recebimentos concluídos, sem duplicar movimentos | kg ou t; produto, produtor, unidade e período | V objetivo de controle, SRC-015; fórmula/filtros P. Usar data da chegada ou conclusão? Q-027/Q-047 |
| Quanto saiu no período? | Somar débitos de embarques concluídos, não previsões nem cancelados em andamento | kg ou t; produto, produtor, comprador, unidade e período | V objetivo, SRC-015; agregação P; rateio e documentos Q-018/Q-032/Q-027 |
| Quanto é devido a cada produtor e no total? | Saldo inicial + créditos − débitos, incorporando apenas ajustes que forem aprovados | Massa comum; produtor/produto/unidade; posição em uma data | V objetivo, SRC-015; fórmula completa Pendente. Reserva não escolhida; Q-031/Q-033/Q-004/Q-027 |
| Quanto existe fisicamente em cada silo? | Resultado do método de inventário/localização que for escolhido; não inferir medição automática | Unidade física/massa/estimativa a definir; silo/produto/data | V estoque geral como objetivo; detalhamento por silo P. Q-014/Q-022/Q-027 |
| Quanto combustível foi utilizado? | Somar consumos somente de mesmo combustível e unidade, com conversões apenas aprovadas | Unidade configurada; combustível, secador, unidade e período | V objetivo, SRC-015/SRC-016; agregação P. Q-015/Q-017/Q-025/Q-027 |
| Qual foi o gasto com combustível? | Somar custos de consumo segundo critério histórico a escolher; distinguir compra de consumo | Valor monetário; combustível/unidade/período | V objetivo, SRC-015; método Pendente. Não chamar de custo total da operação; Q-025/Q-027 |
| Quanto tempo o secador operou? | Somar durações de operações; não somar intervalos sobrepostos como se fossem tempo de um único equipamento | h; secador/período/unidade | V registrar tempo, SRC-015; indicador agregado P. Definir pausas, recargas e simultaneidade; Q-024/Q-027 |
| Quanto combustível por tonelada seca? | Consumo compatível ÷ massa efetivamente processada, se disponível, na mesma abrangência | Unidade de combustível/t; produto/secador/operação | P agente. Depende da massa processada e limites da operação; não usar peso creditado automaticamente. Denominador zero/ausente → cálculo indisponível, proposta; Q-024/Q-025/Q-027 |
| Qual a produtividade do secador? | Massa processada ÷ tempo de operação definido, se ambos mensuráveis | t/h; secador/produto/operação | P agente. Pausas, mistura, recargas e denominador zero/ausente a definir; Q-024/Q-027 |
| Quanto tempo o veículo permanece na unidade? | Saída física − chegada física, se esses eventos forem registrados | min/h; recebimento ou embarque/unidade/período | P agente. Criar e concluir cadastro não são automaticamente chegada e saída. Exige campos adicionais justificados; Q-027/Q-047 |

Para cada indicador, escolher: pergunta que ajuda a decidir; público e permissões; origem dos dados; fórmula; unidade/base; data de referência/fuso; filtros; tratamento de não concluídos, cancelamentos e correções; atualização; exemplo esperado; necessidade na V1. Não somar produtos ou unidades incompatíveis nem tirar média simples de percentuais de cargas diferentes sem definir ponderação. Painel avançado não é pré-requisito presumido do piloto.

## 8. Roteiro da reunião — proposta de facilitação

1. Percorrer fluxograma e este mapa com um recebimento e um embarque reais anonimizados. Confirmar campos por etapa, não apenas o formulário final.
2. Reproduzir contas com a engenharia: classificação/descontos/saldo (Q-003), saída e divisão entre produtores (Q-018/Q-033/Q-046). Pedir resultado esperado verificável.
3. Examinar uma operação de secagem e uma compra/retirada de combustível: o que realmente medem, com qual instrumento/unidade, e como conhecem o custo (Q-007/Q-015/Q-017/Q-024/Q-025).
4. Mapear silos e titularidade: grãos misturados versus saldo individual, resíduos e inventário (Q-004/Q-014/Q-022); levantar saldo inicial/importação (Q-031).
5. Revisar exceções: saldo insuficiente após carregar, cancelamento em andamento, erro após conclusão, leitura incorreta e perda de conexão (Q-026/Q-028/Q-033/Q-044).
6. Escolher relatórios e indicadores indispensáveis (Q-027), aceitando ou descartando as sugestões. Não coletar dado adicional só porque poderia gerar um gráfico.
7. Fechar pendências gerais com a [pauta existente](review-and-engineering-agenda.md): hardware (Q-005), produtos/variedades (Q-020/Q-021), documentos (Q-032), permissões (Q-006/Q-029/Q-035), escopo e piloto (Q-002/Q-041/Q-042). Confirmação de embarque e financeiro futuro não são bloqueios operacionais presumidos.

### Ficha para anotar uma resposta

Copiar uma ficha por campo, cálculo, indicador ou regra discutida; não duplicar o catálogo de questões.

| Registro | Preencher durante/depois da reunião |
|---|---|
| Etapa/nó e item do mapa | A preencher |
| Questão canônica relacionada | A preencher com Q existente; criar ID só se surgir nova questão |
| Processo atual e variações entre clientes | A preencher |
| Comportamento desejado / decisão para V1 | A preencher; distinguir da prática atual |
| Quem confirmou e quando | A preencher; distinguir engenharia e responsável pelo produto |
| Unidade, precisão, limites e campo obrigatório em qual etapa | A preencher ou marcar Pendente/não aplicável |
| Fonte, instrumento ou origem do dado | A preencher sem copiar dados pessoais |
| Fórmula e exemplo anonimizado com resultado esperado | A preencher quando aplicável |
| Exceções e correções | A preencher |
| Estado, responsável pela pendência e próximo passo | A preencher; prazo somente se acordado |

Após a reunião, consolidar respostas nos arquivos canônicos e atualizar este mapa e o fluxograma. Discordâncias entre engenharia e diretriz do produto devem ser registradas como Conflitantes/Pendentes, não resolvidas silenciosamente. Não tratar ausência de resposta como aprovação.

## 9. Limites e revisão

Conferência documental dirigida: cabeçalhos de SRC-003 `Recebimento Soja Central Agr.` B11:AB11, `Base` B5:K5 e SRC-005 `Planilha Secador Para Preencher` C3:J5, por leitura de XML, sem recálculo. Evidências de fórmulas e páginas do PDF constam no inventário. Conteúdo sem unidade inequívoca foi deixado pendente; exemplos pessoais das planilhas não foram transcritos.

Este é um mapa inicial útil para discovery, não inventário exaustivo de todos os campos das fontes. Frete, caçamba, município e dados agrícolas adicionais aparecem em SRC-003 (J11/Z11/AB11 e Base G5:K5), mas necessidade e significado na V1 precisam de Q-023/Q-027/Q-047; não foram adotados automaticamente. Cadastro comercial do aplicativo tem documento próprio e não deve ser misturado com custo do combustível ou cobrança de armazenagem.

Autorrevisão, sem revisor independente. Não foram definidos stack, banco, limites arbitrários, metas de desempenho ou implementação. **Revisão solicitada ao responsável:** adequação do mapa como roteiro da reunião, sem aprovação implícita dos itens P/D/? como requisitos.

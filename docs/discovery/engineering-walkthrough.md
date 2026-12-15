# Roteiro da reunião — acompanhando uma carga do recebimento ao embarque

**Versão:** 0.2 — 14/12/2026. **Estado:** Proposto para revisão do responsável e discussão com a engenharia.

Este é o roteiro para compartilhar a tela e ler durante a reunião. **Foco desta reunião: processo operacional, dados, medições, cálculos e comportamentos do sistema, do recebimento ao embarque. Relatórios, dashboards e indicadores de gestão ficam para outra reunião.** As medições necessárias à operação, como peso, umidade, tempo e combustível, permanecem aqui.

O [fluxograma](operational-flow-diagram.md) mostra o caminho; o [mapa técnico](operational-fields-and-metrics.md) é material de consulta e preserva os indicadores para discussão posterior. As questões canônicas estão em [OPEN_QUESTIONS.md](../../OPEN_QUESTIONS.md).

## Como conduzir

Leia os trechos em citação e as perguntas em negrito. Faça **uma pergunta de cada vez e aguarde a resposta**. Os textos “Apoio”, referências Q/SRC e tabelas são para consulta; não precisam ser lidos integralmente. As referências não são perguntas adicionais.

Antes de iniciar, avise sobre a gravação e confirme a concordância dos participantes. Use nomes fictícios e evite mostrar dados pessoais ou comerciais de clientes reais. A gravação servirá de apoio à consolidação posterior; não é uma decisão de armazená-la ou publicá-la no repositório.

**Abertura — ler:**

> “Hoje vamos acompanhar uma carga fictícia para entender como vocês trabalham e o que o aplicativo precisa registrar. Vamos separar o que acontece hoje do que queremos para a primeira versão. Relatórios e indicadores serão discutidos em outra reunião. Ao final de cada etapa, vou resumir o que entendi para vocês corrigirem.”

Se uma resposta depender do cliente, peça um caso concreto e anote a variação. Quando houver cálculo, peça a conta e o resultado esperado, não apenas “sim, está certo”. Ao encerrar cada etapa, diga: **“Então, o processo é este: [resumo]. Está correto? O que muda em outros clientes?”** Registre o número da etapa e, se possível, o tempo da gravação. Não é necessário preencher todas as tabelas durante o compartilhamento.

**Todos os personagens, horários, quantidades, percentuais e preços abaixo são fictícios e ilustrativos. Não foram extraídos de operações reais, não são padrões técnicos ou comerciais e não representam decisões aprovadas.** A engenharia pode substituí-los por um exemplo anonimizado que represente melhor a realidade. Não há recomendação de parâmetros de operação do secador neste roteiro.

Três marcações ajudam a conduzir, sem precisar ler as explicações em voz alta:

- **Diretriz atual:** já confirmada pelo responsável pelo produto, algumas provisoriamente; apresentar à engenharia para validação, sem tratá-la como resposta já fornecida por ela.
- **Pergunta:** informação que ainda falta.
- **Hipótese do exemplo:** número ou cenário inventado apenas para avançar a história.

## A história

O **Produtor A** colheu soja no **Talhão Norte** e contratou a **Unidade Alfa** para receber e armazenar seus grãos. Um veículo chega carregado. A unidade recebe, classifica, seca e armazena o produto. Em outro dia, uma parte é retirada para o **Comprador X**.

**Hipótese simplificadora:** o produtor começa com saldo zero, não há outras entradas, saídas, reservas ou ajustes nesse intervalo. Isso não significa que o aplicativo só atenderá esse cenário.

## 1. O veículo chega à unidade

> “Às 8h, chega um veículo com soja do Produtor A, vinda do Talhão Norte. O balanceiro vai abrir o recebimento.”

**Diretriz atual:** o cadastro fica **Em andamento**. Pode ser preenchido progressivamente; saldo definitivo não é creditado ao salvar. O detalhamento de salvar/retomar ainda precisa ser especificado.

**Pergunte à engenharia:**

1. **“O que vocês precisam saber para começar esse atendimento? Quais informações podem ficar para depois, mas precisam estar preenchidas para concluir?”** Percorrer produtor, propriedade/talhão, produto/variedade, veículo e romaneio, sem presumir que todos sejam obrigatórios. (Q-021/Q-023/Q-032/Q-047)
2. **“Na mesma carga pode haver soja de dois talhões ou de dois produtores? Como vocês identificam essa origem hoje?”** Se houver trator sem placa, pedir como localizam o atendimento na segunda pesagem. (Q-023)

**Anotar antes de avançar:** dados mínimos para abrir, dados exigidos ao concluir e forma de identificar a mesma viagem. Não confundir o cliente contratante do aplicativo com o produtor.

## 2. A primeira pesagem e a amostra

> “O veículo carregado pesa **42.000 kg**. A amostra apresenta, apenas para exercício: umidade **18%**, impurezas **2%**, avariados **3%** e quebrados **1%**.”

**Diretrizes atuais:** registrar as pesagens e a classificação; integração com balança necessária na V1, entrada manual disponível por padrão e origem manual/balança registrada. O app exige internet.

**Pergunte:**

3. **“Sabemos que a amostra fornece percentuais de umidade, impurezas, avariados e quebrados. Como cada resultado é medido e quem o informa no sistema?”** Apoio: percentuais e tabelas esclarecidos pelo responsável em SRC-048; ainda confirmar instrumento, amostragem, casas decimais e diferenças entre soja/milho. Os números fictícios não estabelecem limites. (Q-003/Q-047)
4. **“Como o balanceiro sabe que o peso da balança está pronto para ser registrado?”** Depois: **“Se um peso for registrado errado, como ele deve ser corrigido antes da conclusão?”** Apoio: leituras oscilantes, identificação da pesagem e origem manual/balança. Documentação técnica será solicitada no encerramento; não reabrir permissão de entrada manual. (Q-005/Q-044)

**Anotar:** instrumento/método, unidade, precisão e regra de leitura de cada medição. Medição não informada é diferente de zero.

## 3. Descarga, tara e conta do recebimento

> “O veículo descarrega e volta à balança. Vazio, pesa **12.000 kg**. Portanto, vieram **30.000 kg de grãos antes dos descontos**: 42.000 − 12.000.”

**Pergunte:**

5. **“Nosso entendimento é creditar o Peso Líquido (Com Descontos): peso dos grãos antes dos descontos menos umidade em kg e impurezas em kg. Esse entendimento está correto para a operação de vocês?”** Depois: **“Com os 30.000 kg do exemplo, qual percentual a tabela de umidade fornece e qual é o resultado final? Mostrem a conta e o arredondamento.”** Apoio: SRC-050 é hipótese do responsável para validar, não regra global aprovada. Impureza usa 30.000 × 2% = 600 kg; o desconto de umidade não pode ser deduzido dos 18% sem tabela validada. (Q-003)
6. **“Se o saldo é esse peso líquido, qual é a finalidade da taxa de recepção, dos avariados e dos quebrados? São apenas registros, cobranças separadas ou existe alguma regra que ainda altera esse saldo?”** Apoio: SRC-049 confirma as bases dos cálculos de impureza/avariados. O entendimento SRC-050 não acrescenta avariados ao desconto de X, mas não resolve sua finalidade. Registrar eventual divergência da engenharia, sem presumir cobrança ou irrelevância. (Q-003)

**Apoio atualizado após SRC-048 — não precisa ler como nova pergunta:** a planilha confirma impureza em kg = peso antes dos descontos × percentual de impureza, não subtração de percentual; umidade descontada usa percentual consultado, não a umidade medida diretamente. Há também coluna de desconto total na tabela, e as linhas R12/R14 consultam colunas diferentes. Ao pedir a conta da pergunta 5, confirmar qual tabela/coluna e faixa devem valer. Método de coleta e regra futura ainda precisam da engenharia.

**Atualização SRC-049:** as fórmulas de impureza e avariados acima já foram confirmadas pelo responsável pelo produto. A validação com engenharia deve concentrar-se nos detalhes restantes e registrar eventual divergência, não tratar toda a regra como ainda não escolhida.

### Conta a preencher com a engenharia

| Parcela | Resultado da reunião |
|---|---|
| Peso carregado − tara | 42.000 − 12.000 = 30.000 kg, dados fictícios |
| Desconto de umidade: tabela, base e conta | A preencher |
| Impurezas: base e conta | A preencher |
| Avariados/quebrados e outras taxas aplicáveis | A preencher, inclusive quando não se aplicarem |
| Ordem e arredondamento | A preencher |
| Quantidade final a creditar | A calcular pela engenharia |

**Diretriz atual:** uma ação explícita **Concluir** encerra o recebimento e credita o saldo. Não é conclusão automática ao preencher campos nem depende de terminar a secagem. Essa é a escolha provisória do produto a validar com a engenharia. (SRC-019/SRC-047; Q-047)

**Transição — ler:**

> “Se ainda não fecharmos essa conta, vamos deixar a fórmula pendente e usar 28.000 kg de saldo apenas para continuar o exercício. Esse número é inventado: não é o resultado calculado para aquela amostra.”

Se a engenharia calcular outro valor, substituir o crédito e refazer os saldos seguintes. A dúvida da fórmula continua aberta; não adotar desconto fixo ou taxa com base neste exemplo.

## 4. Enquanto o cadastro termina, os grãos seguem para secagem

> “Após a descarga, os grãos seguem pelo caminho físico da unidade. O cadastro do recebimento ainda pode estar aguardando a tara. O secador também recebe produto de outras cargas.”

**Diretriz atual:** a conclusão cadastral e o caminho físico são controles diferentes. Registrar tempo e combustível da secagem é uma necessidade declarada; não foi definido um ciclo de secagem exclusivo para cada recebimento.

**Pergunte:**

7. **“Por onde essa soja passa desde a descarga até o silo?”** Apoio: pedir desenho simples; depois perguntar quais cargas dispensam secagem e como identificam a operação quando entram várias cargas no secador. O exemplo não determina um ciclo por recebimento. (Q-007/Q-022/Q-024)
8. **“Quais leituras vocês precisam registrar para acompanhar e encerrar uma secagem?”** Apoio: abrir a planilha e percorrer os campos um por vez — instrumento, unidade, momento, responsável e critério de encerramento. Esclarecer de qual componente é o RPM e se **“Umid. Ar Grão °C”** significa temperatura ou umidade. Não sugerir limites de operação. (Q-007/Q-024)

### Exemplo para esclarecer o tempo

**Hipótese:** operação das **10h às 14h**, com uma pausa de **30 minutos**.

9. **“Nesse caso, qual tempo vocês consideram como tempo da secagem: 4 horas, 3h30 ou dois registros separados?”** Depois: **“O que conta como pausa e como registram a operação quando ela atravessa a meia-noite?”** Aqui definimos o registro da operação, não um indicador de desempenho. (Q-024)

**Anotar:** começo/fim da operação, tratamento das pausas, quem registra, medições repetidas e vínculo com cargas. A diminuição da umidade não deve ser convertida automaticamente em novo desconto do produtor sem regra confirmada.

## 5. Quanto combustível foi utilizado e quanto custou?

> “Para simplificar a conta, suponhamos que essa operação registrou consumo de **1,2 t de cavaco**, com custo atribuído de **R$ 250 por tonelada**. A multiplicação daria **R$ 300** de combustível.”

**Hipótese do exemplo:** massa e preço inventados; o método de custo também não foi escolhido. Isso é custo de combustível, não custo total de secagem.

**Pergunte:**

10. **“Como vocês sabem que consumiram essas 1,2 t: pesagem, retirada de estoque, estimativa ou outro método? E para lenha, qual unidade vocês usam e como medem?”** Unidade configurável já é diretriz do produto; confirmar unidades reais sem impor metro linear, metro estéreo ou tonelada. (Q-015/Q-017/Q-025)
11. **“De onde vem o preço usado na conta: compra mais recente, média do estoque, preço fixo informado ou outro critério? Se o preço mudar amanhã, o custo histórico de hoje permanece?”** Perguntar também se precisam controlar compras/estoque de combustível ou somente consumo/custo. (Q-025)

**Apoio:** consumo por tonelada e produtividade do secador ficam para outra reunião. Não precisamos definir fórmulas desses indicadores agora. Nesta etapa, registrar como se conhece o consumo, em qual unidade e como o custo da operação é obtido.

## 6. Os grãos ficam armazenados

> “O produto chega ao Silo 1. No nosso exercício, o Produtor A tem **28.000 kg de saldo** após concluir o recebimento, usando a hipótese da etapa 3.”

**Pergunte:**

12. **“No mesmo silo podem ficar grãos de produtores diferentes?”** Depois: **“Como decidem o que pode ser misturado e qual localização precisa ficar registrada no aplicativo?”** Não pressupor mistura nem rastreio individual após misturar. (Q-014/Q-022)
13. **“Como vocês conferem se a quantidade física armazenada está coerente com os saldos dos produtores?”** Apoio: pedir exemplo de diferença; perguntar como registram resíduos, perdas ou ajustes e quem autoriza. Não presumir perda nem desconto automático. (Q-004/Q-026)
14. **“Dentro de uma unidade, além de produtor e produto, o saldo precisa ser separado por safra ou variedade?”** Diretriz confirmada pelo responsável: cada unidade opera independentemente; não há compartilhamento de estoque nem transferência entre unidades no piloto (SRC-052). O objetivo é definir a qual saldo cada entrada/saída pertence, não filtros de relatório. (Q-022/Q-033)

**Anotar:** saldo do produtor, estoque físico e eventual saldo reservado são conceitos distintos. Os **28.000 kg do exemplo não são uma medição física do silo**.

## 7. Uma parte é embarcada para o comprador

> “Em outro dia, o Produtor A combina externamente uma retirada para o Comprador X. Abrimos um embarque Em andamento. A carreta vazia pesa **12.500 kg**; depois de carregar, pesa **32.500 kg**. O peso líquido embarcado é **20.000 kg**.”

**Diretrizes atuais:** tara antes de carregar e bruto depois; líquido = bruto − tara. Conferir saldo antes de concluir. A ação **Concluir** efetua a baixa. Não há confirmação do produtor no app na V1. (SRC-043/SRC-045/SRC-047)

15. **“Além de produtor, produto, comprador, veículo e pesagens, o que precisa estar registrado para concluir essa saída?”** Apoio: segundo informação anterior da engenharia, retomada pelo responsável, o número do romaneio é emitido pela balança ao pesar (SRC-051), ainda sujeito a revisão. Perguntar em seguida, uma por vez: **“Cada pesagem gera um número diferente ou as duas usam o mesmo romaneio?”** **“Esse número chega junto com o peso na integração ou é registrado separadamente?”** Por fim: **“O que o aplicativo precisa fazer em relação à nota fiscal?”** Não presumir emissão fiscal, geração de numeração pelo app ou captura automática do romaneio. (Q-032/Q-005/Q-047)
16. **“Na classificação da saída, quais resultados são registrados? Eles só conferem o padrão exigido pelo comprador ou alteram a quantidade debitada do produtor?”** O procedimento da Vogel descreve classificação na expedição; não copiar os descontos do recebimento. (Q-046)

### Conferência do saldo do exemplo

Se a engenharia confirmar que o débito desta saída é o peso líquido sem outro ajuste:

| Movimento | Saldo ilustrativo do Produtor A |
|---|---|
| Saldo anterior, hipótese da etapa 3 | 28.000 kg |
| Embarque ainda Em andamento | 28.000 kg de saldo definitivo; reserva não definida |
| Concluir embarque de 20.000 kg | 28.000 − 20.000 = **8.000 kg** |

17. **“Nesse exemplo, o débito seria de 20.000 kg e o saldo restante de 8.000 kg? Se não, qual regra muda essa conta?”** Esta é uma conferência do movimento operacional de saldo, não uma definição de extrato ou relatório. (Q-033/Q-046)

**Anotar:** quais dados/tabelas sustentam o valor efetivamente debitado; o líquido do veículo é conhecido, mas regras comerciais adicionais da saída ainda precisam de confirmação.

## 8. Fechamento do exemplo — conferir o processo entendido

> “Terminamos uma sequência fictícia com 30.000 kg recebidos antes de descontos, crédito hipotético de 28.000 kg, embarque líquido de 20.000 kg, saldo hipotético de 8.000 kg, consumo de 1,2 t de cavaco e custo hipotético de R$ 300.”

Esses números têm bases diferentes. Não chamar 30.000 kg de crédito, não chamar 28.000 kg de inventário físico e não somar os dois como entradas independentes. Se os dados forem corrigidos durante a reunião, atualizar este resumo.

**Ler e aguardar confirmação:**

> “O recebimento começa Em andamento, reúne duas pesagens e a classificação e credita o saldo quando o operador conclui. A secagem tem seu próprio acompanhamento e não é condição para concluir o recebimento. No embarque, pesamos vazio e carregado, conferimos o saldo e fazemos a baixa ao concluir. Essa sequência atende à operação de vocês? Qual etapa está faltando ou muda entre clientes?”

Essa é a diretriz provisória do produto apresentada para validação, não uma resposta prévia da engenharia. Se discordarem, registrar a divergência e o motivo, sem alterar a regra silenciosamente.

**Apoio:** confira se cada etapa ficou com seus dados mínimos, responsável, medições/unidades, cálculos, condição de conclusão e vínculo com a etapa seguinte. Relatórios, extratos, gráficos, indicadores e suas metas/filtros não serão definidos aqui. Isso não adia a definição das contas e do saldo operacional.

## 9. Dúvidas extras — depois de percorrer o exemplo principal

Estas são variações para discutir após o fluxo simples. Leia uma linha de cada vez e espere a resposta. Não são exceções cuja solução já esteja escolhida. Se faltar tempo, registre responsável pela resposta e combine o retorno, sem presumir solução.

| Caso para ler à engenharia | Pergunta direta | Referência |
|---|---|---|
| Saldo menor que a carga: o produtor tem 19.000 kg, mas a segunda pesagem indica 20.000 kg | “O caminhão já está carregado. O que vocês fazem fisicamente e o que o sistema deve permitir? Há reserva antes do carregamento?” Não presumir tolerância nem liberação para negativo. | Q-033 |
| Dois operadores atendem o mesmo produtor | “Se cada um tenta concluir uma saída usando o mesmo saldo, qual fluxo operacional precisa ser preservado?” O sistema deverá especificar proteção concorrente, não confiar em saldo consultado anteriormente. | Q-033 |
| Um embarque reúne dois produtores | “Isso acontece e é indispensável na V1? Se forem 20.000 kg no total, quem determina a parcela de cada produtor e com base em quê?” Parcelas fictícias de 12.000 + 8.000 kg apenas ilustram a soma, não regra de rateio. | Q-018/Q-033 |
| Embarque Em andamento precisa ser cancelado com veículo já carregado | “Como os grãos retornam ou como a situação é regularizada antes do cancelamento?” Diretriz provisória: só cancelar antes de Concluído, com permissão; sem excluir. | Q-026 |
| Descobrir erro depois de Concluído | “Como corrigem hoje e qual evidência precisam manter?” Não liberar cancelamento ou reabertura por inferência; tratamento posterior está pendente. | Q-026/Q-044 |
| Peso final diferente do calculado no recebimento | “Existe necessidade de informar um peso final substitutivo? De onde ele vem?” Proposta do produto: recurso habilitável; preenchido substitui o calculado, vazio mantém calculado. Engenharia ainda não validou adoção. | Q-019/Q-030 |
| Carga sem variedade conhecida ou com várias variedades | “Como identificam hoje? Dois campos, produto e variedade, fazem sentido?” Comportamento de “Outro” já definido pelo responsável é cadastro local ao cliente por produto; não é catálogo global. | Q-020/Q-021 |
| Começar piloto com grãos que já estão no silo | “Como levantaremos produtores, saldos e estoque inicial para conferir a migração?” Não simular recebimentos inexistentes nem duplicar importação e lançamentos. | Q-031 |
| Internet cai durante a operação | “Como trabalham hoje nessa situação e quem confere se o registro foi salvo?” V1 somente online; não prometer modo offline. Balança falhar com internet disponível é situação distinta, atendida por peso manual. | Q-028/Q-044 |
| Cadastros usados em mais de uma unidade | “Se um produtor ou veículo já estiver cadastrado em uma unidade, precisa ser cadastrado novamente em outra?” Compartilhamento de cadastros ainda pendente; não confundir com compartilhar saldo. Uma ou várias unidades por cliente, com operação independente; estoque compartilhado e transferência fora do piloto, conforme responsável. | Q-022; SRC-052 |

### Confirmações gerais para encerrar a reunião

- “Qual cliente/unidade fará o piloto, quando ocorrerá e quais operações reais precisam funcionar para considerá-lo bem-sucedido?” Não transformar “até março” em data exata acordada. (Q-002/Q-041/Q-042)
- “Quais modelos de balança/indicador, manuais e contatos técnicos podemos estudar antes da visita de campo?” (Q-005)
- “Quem realiza cada etapa e quais ações precisam ser restritas por usuário?” Depois: “Uma pessoa começa o cadastro e outra precisa continuá-lo? Como a troca de turno acontece?” Usar também o [diagrama de hierarquia](hierarchy-and-access-diagram.md); poderes do gestor não incluem cadastrar usuários/unidades. (Q-006/Q-029/Q-035/Q-047)
- “Quais datas e horários precisam ser registrados: quando o fato aconteceu ou quando alguém o lançou? Pode haver lançamento posterior?” Definir os eventos operacionais, sem discutir relatórios. (Q-023/Q-024/Q-047)
- “Quais dúvidas ficaram sem resposta, quem pode respondê-las e qual material podemos receber?” Prazo somente se combinado. Backup, recuperação e histórico precisam de alinhamento técnico posterior, sem inventar garantias para a reunião. (Q-034)

**Assuntos reservados para depois:** relatórios, extratos de apresentação, dashboards, indicadores de produtividade/consumo e suas metas/filtros (Q-027). Não estão cancelados nem resolvidos; apenas fora da pauta desta reunião. Confirmação de embarque por e-mail, pagamentos do aplicativo e telemetria futura também não devem interromper a validação deste fluxo, nem voltar à V1 por este roteiro.

## 10. Registro das respostas e continuidade

Esta seção é apoio para consolidação, não precisa ser lida na apresentação. Durante a reunião, anote etapa/pergunta e tempo da gravação; depois complete com base nas respostas. Não há gravação ou transcrição analisada neste documento.

| O que registrar | Resposta |
|---|---|
| Etapa e questão Q relacionada | A preencher |
| Como fazem hoje e quais clientes operam diferente | A preencher |
| O que deve entrar na V1 | A preencher; distinguir sugestão de aprovação |
| Dado/medição: nome, quem informa, instrumento, unidade e precisão | A preencher quando aplicável |
| Cálculo: fórmula, base, ordem, arredondamento e resultado esperado do exemplo | A preencher quando aplicável |
| Etapa/pergunta e tempo da gravação | A preencher, se disponível |
| Confirmado por quem e quando; fonte ou exemplo anonimizado | A preencher |
| Pendência, responsável e próximo passo | A preencher; ausência de resposta não significa aprovação |

Revisar as respostas com o responsável pelo produto antes de consolidar mudanças de escopo. Depois atualizar questões canônicas, regras, mapa técnico e fluxograma. Referenciar etapa/pergunta e tempo da gravação quando houver, distinguindo fala da engenharia, interpretação do agente e aprovação do responsável. Não preencher lacunas da gravação por suposição. A [pauta geral](review-and-engineering-agenda.md) é um inventário amplo, não obrigação de abordar todos os assuntos nesta reunião.

**Base e limitações:** cenário construído pelo agente a partir de SRC-015/SRC-016/SRC-019/SRC-041 a SRC-047; recebimento e expedição descritos em SRC-004 seções 1 e 4; fórmulas e taxa em SRC-003 `Recebimento Soja Central Agr.` M12/X12/AA12 e `Cadastros` P3:S3; medições de SRC-005 C3:J5. Os números inventados não são novas fontes de evidência. Autorrevisão, sem revisor independente; documento ainda sujeito à revisão do responsável e sem respostas da engenharia.

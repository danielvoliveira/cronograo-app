# Inventário de fontes

## Convenções

SRC-001 a SRC-005 são referências documentais; sua existência não aprova o comportamento futuro. SRC-006 a SRC-039 registram relatos e decisões do responsável, com aprovação limitada ao conteúdo indicado. Propostas dependentes da engenharia continuam Propostas. Pesquisas externas estão citadas nos documentos temáticos e não substituem a validação operacional. Dados pessoais dos exemplos foram omitidos. Fontes de conversa preservam decisões históricas; quando revisadas, prevalece a decisão posterior explicitamente indicada.

| ID | Arquivo | Tipo | Finalidade observada | Estado da leitura |
|---|---|---|---|---|
| SRC-001 | `source/1. Planejamento Inicial.docx` | Documento Word | Rascunho de cadastros, recebimento, descontos, controles e tópicos a aprofundar. | Lido integralmente |
| SRC-002 | `source/2. Procedimento Silo - Gleidson.docx` | Documento Word | Procedimentos operacionais detalhados de secagem e embarque. | Lido integralmente |
| SRC-003 | `source/1.1 Controle de Recebimento Soja.xlsx` | Planilha Excel | Controle de recebimento de soja, cadastros, saídas e embarques. | Analisada estruturalmente e por fórmulas |
| SRC-004 | `source/3. Procedimento Operacional - Vogel Engenharia.pdf` | PDF, 5 páginas de conteúdo | Procedimento amplo: recebimento, beneficiamento, armazenagem, expedição e responsabilidades. | Lido integralmente |
| SRC-005 | `source/1.2 Controle Secador em Branco.xlsx` | Planilha Excel | Formulário de acompanhamento de secagem. | Analisada integralmente |
| SRC-006 | Relato do responsável nesta conversa, em 05/12/2026 — contexto da parceria e das fontes | Confirmação direta | Origem da iniciativa, responsabilidades da parceria e uso das referências. Consolidado em `product-vision.md`. | Contexto confirmado pelo responsável |
| SRC-007 | Relato do responsável nesta conversa — permissionamento e perspectivas de acesso | Diretrizes diretas e proposta comercial | Hierarquia estúdio/instituição/cliente, perfis, cobrança por usuários e restrição de sessão. Consolidado em `access-and-commercial-model.md`. | Diretrizes registradas; pacote mínimo proposto e detalhes pendentes |
| SRC-008 | Confirmação do responsável — identidade própria e alcance organizacional | Confirmação direta | Estúdio acessa instituições e clientes; instituição acessa seus clientes; identidade própria preservada. | Validado; nível de acesso complementado por SRC-009 e SRC-010 |
| SRC-009 | Resposta do responsável à pergunta sobre permissões da instituição no ambiente do cliente | Confirmação direta | Usuários da instituição terão acesso equivalente ao gestor do cliente. | Validado; matriz detalhada do gestor pendente |
| SRC-010 | Resposta afirmativa do responsável à pergunta sobre permissões do estúdio no ambiente do cliente | Confirmação direta | Usuários do estúdio também terão acesso equivalente ao gestor do cliente. | Validado; matriz detalhada do gestor pendente |
| SRC-011 | Resposta do responsável sobre entrada em outro dispositivo | Confirmação direta | Aviso de encerramento da sessão anterior. | Validado; confirmar/cancelar definido em SRC-012 |
| SRC-012 | Resposta do responsável sobre confirmação do novo acesso | Confirmação direta | O aviso de substituição de sessão terá opções de confirmar ou cancelar a entrada. | Validado; complementa SRC-011 |
| SRC-013 | Resposta do responsável sobre cadastro de clientes, primeiros gestores e instituições | Confirmação direta | Estúdio e instituição podem cadastrar clientes e seus primeiros gestores; somente o estúdio cadastra instituições. | Validado |
| SRC-014 | Resposta afirmativa do responsável sobre cadastro dos demais usuários pelo gestor | Confirmação histórica | Autorizava cadastro pelo gestor até a quantidade contratada. | Decisão histórica revisada por SRC-034: gestor não cadastra usuários; instituição/estúdio cadastram |
| SRC-015 | Relato do responsável — operação de armazenagem para produtores | Diretrizes e contexto | Recebimento, balança, classificação, secagem, combustível, saldos, relatórios e embarque autorizado. | Visão geral Validada; fórmulas/detalhes pendentes; grain-operation.md |
| SRC-016 | Aprovação do responsável — unidade de combustível | Decisão direta | Unidade configurável por combustível. | Validado; unidades reais, conversões e custos pendentes |
| SRC-017 | Relato do responsável — embarques e autorização | Diretriz e proposta | Cadastro de embarques; alinhamento relatado por telefone/WhatsApp; confirmação por e-mail proposta. | Cadastro Validado; confirmação eletrônica Proposta, a validar com engenharia |
| SRC-018 | Proposta do responsável — embarque multiprodutor | Proposta | Embarque com vários produtores, habilitável por cliente. | Proposto; validação com engenharia pendente |
| SRC-019 | Resposta do responsável — saldo e peso final | Decisão e proposta | Peso calculado após descontos define o saldo; campo separado de peso final proposto. | Base Validada; campo opcional Proposto, a validar com engenharia |
| SRC-020 | Esclarecimento do responsável — efeito do peso final | Detalhamento de proposta | Preenchido substitui calculado no saldo; ausente mantém calculado pela amostra. | Comportamento esclarecido; adoção continua Proposta |
| SRC-021 | Relato e pesquisa solicitada — produtos agrícolas | Indicação inicial | Soja e milho como principais candidatos; pesquisa de outros produtos. | Candidatos Propostos, a validar com engenharia; agricultural-products.md |
| SRC-022 | Proposta do responsável, 07/12/2026 — produto e variedade | Proposta | Dois campos e exemplos de soja/milho para revisão com engenharia. | Proposto; necessidade/terminologia a validar |
| SRC-023 | Concordância do responsável, 07/12/2026 — variedade “Outro” | Comportamento desejado | Texto em “Outro” cria opção na conta do cliente para o mesmo produto ao concluir cadastro. | Comportamento Validado pelo responsável, condicionado à adoção dos campos com engenharia |
| SRC-024 | Concordância do responsável, 07/12/2026 — cliente e unidades | Decisão e hipótese | Cliente cadastrado com unidades de armazenamento subordinadas, permitindo várias; expectativa de maioria com uma unidade. | Hierarquia Validada; predominância de uma unidade é hipótese; detalhes em access-and-commercial-model.md |
| SRC-025 | Confirmação do responsável, 07/12/2026 — acesso às unidades | Decisão histórica parcialmente revisada | Unidades acessíveis dos usuários configuráveis; atribuía configuração ao gestor. | Configurabilidade mantida; responsável revisto em SRC-034: somente instituição/estúdio atribuem unidades |
| SRC-026 | Confirmação do responsável, 07/12/2026 — unidades dos gestores | Decisão direta | Gestor também pode ter unidades restritas, configuradas por usuário da instituição ou do estúdio. | Validado; detalha SRC-025 e limita “acesso total” ao escopo autorizado |
| SRC-027 | Confirmação do responsável, 07/12/2026 — limite de concessão do gestor | Decisão histórica | Limitava concessões do gestor às próprias unidades. | Regra de concessão pelo gestor retirada por SRC-034; gestor ajusta permissões funcionais, não atribui unidades |
| SRC-028 | Diretriz do responsável, 07/12/2026 — situação do cliente e acesso | Decisão direta | Cliente inativo bloqueia login e ações de todos os seus usuários; acesso depende de cliente ativo. | Validado; exceção para contas da instituição/estúdio definida em SRC-029 |
| SRC-029 | Confirmação do responsável, 07/12/2026 — suporte em cliente inativo | Decisão direta | Instituição e estúdio podem entrar no ambiente do cliente inativo para administração e suporte. | Validado; ações específicas pendentes; responsáveis pelo status definidos em SRC-030 |
| SRC-030 | Confirmação do responsável, 07/12/2026 — ativação/inativação do cliente | Decisão direta | Estúdio e instituição podem ativar ou inativar clientes, respeitando o alcance organizacional já confirmado. | Validado; preservação na reativação definida em SRC-031 |
| SRC-031 | Confirmação do responsável, 07/12/2026 — preservação de configurações | Decisão direta | Reativação mantém configurações de antes da inativação, inclusive permissões, unidades e eventuais bloqueios individuais. | Validado; não define restauração de sessões ou alteração pelo suporte durante inatividade |
| SRC-032 | Diretriz do responsável, 07/12/2026 — inativação individual | Decisão direta | Possibilidade de inativar usuário; acesso dos usuários do cliente depende de cliente e usuário ativos. | Validado; ativação/inativação exclusiva da instituição/estúdio definida em SRC-033; efeito comercial pendente |
| SRC-033 | Esclarecimento do responsável, 07/12/2026 — status e papel do gestor | Decisão direta | Somente instituição/estúdio ativa/inativa usuários do cliente. Gestor acessa plenamente unidades atribuídas e altera permissões funcionais. | Validado; conciliação de cadastro/atribuição de unidades resolvida em SRC-034 |
| SRC-034 | Revisão do responsável, 07/12/2026 — administração, perfis e limites de plano | Decisão direta que revisa atribuições anteriores | Instituição/estúdio criam usuários/unidades, atribuem unidades e classificam gestor. Gestor ajusta permissões funcionais, sem criar usuários/unidades. Quantidades de usuários/unidades definidas pelo plano. | Validado; substitui cadastro/concessão de unidades pelo gestor em SRC-014/SRC-025/SRC-027; detalhes de planos e matriz funcional pendentes |
| SRC-035 | Confirmação do responsável, 07/12/2026 — permissões funcionais comuns às unidades | Decisão direta | Permissões de cada usuário são as mesmas em todas as unidades de armazenamento autorizadas, sem configuração funcional diferente por unidade. | Validado; delegação entre gestores/usuários com unidades distintas pendente em Q-006 |
| SRC-036 | Descrição atualizada do responsável, 07/12/2026 — configuração e cobrança do cliente | Diretrizes, ideias e pedido de sugestões | Dados cadastrais, valores/vencimento/limites, licença com link e ativação/boas-vindas após pagamento, cobrança mensal automatizada e ideia de histórico financeiro. | Fluxo desejado declarado; histórico e meios recorrentes em discussão. Mensagem substitui a versão anterior: limite é de unidades, não instituições. Pesquisa e propostas em client-configuration-and-billing.md |
| SRC-037 | Respostas do responsável, 07/12/2026 — início da mensalidade e atraso | Diretrizes e pedido de explicação | Mensalidade pós-paga no mês seguinte ao pagamento da licença; tolerância configurável por cliente, padrão 30 dias, seguida de inativação automática. | Diretrizes declaradas; ciclo/data exata e regularização pendentes. Responsável pediu explicação sobre pagamento versus suspensão manual; recebedor dos valores não informado |
| SRC-038 | Confirmação do responsável, 07/12/2026 — bloqueios e recebedor | Decisões diretas | Concordância com liberação por regularização da inadimplência sem desfazer suspensão manual; valores da licença/mensalidades centralizados em conta única do estúdio e repassados manualmente via banco/adquirente. | Validado; critério completo de regularização, meios e provedor pendentes |
| SRC-039 | Definição do responsável e retomada, 14/12/2026 — primeiro vencimento | Decisão direta e pedido de resumo | Primeiro vencimento da mensalidade no dia fixo escolhido no cadastro, combinado com o mês seguinte ao pagamento da licença já definido. Solicita síntese e dúvidas para engenharia. | Dia fixo Validado; competência, proporcionalidade e exceções de calendário pendentes em Q-037 |

## Proveniência confirmada pelo responsável — SRC-006

- SRC-001 foi elaborado parcialmente pelo estúdio em conversas com a empresa de engenharia para listar funcionalidades necessárias. É incompleto e não deve ser tratado como escopo completo ou atualizado.
- SRC-003 e SRC-005 são utilizados em alguns clientes da empresa de engenharia e considerados efetivos por ela para apoiar essas operações. Isso confirma sua utilidade como referência; não valida individualmente fórmulas, limites ou requisitos futuros.
- SRC-002 e SRC-004 foram enviados pela empresa de engenharia como complemento sobre o trabalho operacional realizado.
- As fontes não comprovam um processo uniforme em todos os clientes nem descrevem integralmente o aplicativo de terceiro atualmente contratado.

## Observações de leitura

- Os arquivos foram somente lidos; não foram executadas macros ou scripts.
- SRC-003 contém abas de recebimento, base/cadastros, controle de saídas e seis modelos de embarque. Há validações de dados para produtor, talhão e cultivar; há fórmulas de cálculo e totais.
- Em SRC-003 foram encontrados `#REF!` em totais de vendas/estoque e referências dependentes, além de `#DIV/0!` em linhas vazias da aba `Base`. Isso limita a confiabilidade dos totais calculados da planilha.
- SRC-005 não possui fórmulas ou dados de operação preenchidos; registra campos para data, produto, hora, temperaturas, umidade de entrada/saída, RPM, observação e operador.

## Lacunas e divergências iniciais

- SRC-001 declara que estoque, clientes, vendas e embarques precisam de aprofundamento; SRC-004 já descreve expedição e faturamento como processo operacional. O escopo pretendido ainda é indefinido.
- SRC-001 inclui “quebrado” na amostra, mas não define desconto associado; SRC-004 enumera impurezas, umidade e avariados.
- SRC-003 calcula alguns descontos sobre o peso bruto sem descontos, enquanto os nomes de campos e a fórmula do peso líquido não tornam inequívoca a ordem de todos os descontos. A regra precisa ser confirmada.
- O procedimento técnico de SRC-002 contém limites e instruções de segurança/operação física; ainda não está definido se o software somente registrará dados, orientará operadores ou controlará equipamentos.

## Referências precisas verificadas na revisão de 07/12/2026

| Fonte/local | Evidência e limite |
|---|---|
| SRC-001, seções “Cadastro de Recebimentos”, “Cadastro de Umidades e Descontos” e “Cadastro de Avariados e Descontos” | Fluxo e nomes de campos; regras incompletas, não tabelas aprovadas. |
| SRC-003, `Recebimento Soja Central Agr.`!M12, S12, V12, X12, AA12 | M12 = K12 − L12; S12 calcula desconto de umidade; V12 calcula impureza sobre M12; X12 = M12 − S12 − V12. AA12 calcula avariados separadamente, mas não é subtraído em X12. Confirmar qual deve ser o resultado correto (Q-003). |
| SRC-003, `Recebimento Soja Central Agr.`!R12:R14; `Cadastros`!P3:S3 | R12/R13 consultam a 2ª coluna da tabela; R14 consulta a 4ª. Cabeçalhos diferenciam desconto, taxa de recepção e total. Não escolher automaticamente uma das fórmulas (Q-003). |
| SRC-003, `Recebimento Soja Central Agr.`!G5 e E5:G6 | Referência quebrada propaga erros aos totais de vendas/estoque. |
| SRC-003, `Recebimento Soja Central Agr.`!Y12; `Embarque 1`!D3, F4, H6:H16 | Y12 divide kg por 60; embarque tem cabeçalho em toneladas e total ligado à soma de pesos sem conversão explícita nesse caminho. Confirmar unidades de entrada e exibição (Q-003/Q-032). |
| SRC-003, `Base`!E5:F5 | A planilha já distingue rótulos “Cultivar” e “Variedade do Campo”. É evidência relevante para a proposta de dois campos, sem confirmar o significado usado na operação (Q-021). |
| SRC-003, `Controle Saídas `!H8:M8 e I4 | Há retiradas de resíduos e saldo armazenado negativo; a causa não pode ser determinada apenas pelo arquivo (Q-004). |
| SRC-005, `Planilha Secador Para Preencher`!C3:J5 | E5 está rotulado “Umid. Ar Grão °C”: nome indica umidade, unidade indica temperatura. Comparar com SRC-002, “Procedimento Secando”, que menciona temperatura do ar/grão (Q-024). |
| SRC-004, página física 2, seções 1.1–2.3; página física 3, seções 2.3–4.4; página física 4, seções 4.5–6 | Pesagens, classificação, rotas, secagem, armazenagem, expedição e responsabilidades. A numeração impressa dessas páginas é 3, 4 e 5; o PDF tem cinco páginas físicas. |
| SRC-002, seções de descarga com recarga e embarque | Secador pode descarregar e receber produto simultaneamente; embarque pode ser direto ou passar pela pré-limpeza. Não assumir um ciclo exclusivo por recebimento (Q-024). |

Leitura de planilhas por XML do arquivo, incluindo fórmulas compartilhadas e valores armazenados quando disponíveis. Não houve recálculo em Excel/LibreOffice, validação de equipamento nem reprodução visual completa da planilha. Os valores armazenados podem estar desatualizados. Documentos Word foram lidos por extração de texto; o PDF por extração textual das cinco páginas. Fontes preservadas. Revisão consolidada em [review-and-engineering-agenda.md](review-and-engineering-agenda.md).

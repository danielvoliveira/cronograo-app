# Glossário

| Termo | Definição observada | Estado | Fontes |
|---|---|---|---|
| Balanceiro | Pessoa que registra dados e pesagens de entrada/saída. | Pendente de validação | SRC-004 |
| Classificador | Pessoa que coleta e analisa amostras e informa parâmetros de qualidade. | Pendente de validação | SRC-004 |
| Moega | Ponto/equipamento de descarga para o qual a carga é direcionada. | Pendente de validação | SRC-002, SRC-004 |
| Romaneio | Número/documento associado à pesagem e ao movimento da carga. | Pendente de validação | SRC-001, SRC-003, SRC-004 |
| Tara | Peso do veículo vazio. | Pendente de validação | SRC-001, SRC-003, SRC-004 |
| Talhão | Subdivisão da área de cultivo do produtor, origem da produção recebida. | Validado conceitualmente pelo responsável; cardinalidades pendentes | SRC-001, SRC-015 |
| Silo pulmão | Armazenamento temporário de produto úmido antes das etapas seguintes. | Pendente de validação | SRC-004 |
| Reder | Termo usado no procedimento de silo para descarga do silo; significado técnico a confirmar. | Pendente | SRC-002 |
| Estúdio de tecnologia | Responsável pelo planejamento/desenvolvimento e administração global; acessa com identidade própria e equivalência funcional ao gestor, acrescida da administração de usuários, unidades, perfis e acesso às unidades. | Validado | SRC-006 a SRC-010, SRC-034 |
| Empresa de engenharia | Parceira que constrói unidades/silos, treina clientes e deseja criar aplicativo próprio. | Validado | SRC-006 |
| Cliente da engenharia | Destinatário das obras e treinamento; no modelo apresentado, poderá contratar o aplicativo como cliente de uma instituição. | Validado | SRC-006, SRC-007 |
| Instituição | Organização cadastrada pelo estúdio que comercializa e cadastra seus clientes, administra usuários/unidades/perfis/acesso às unidades e usa contas próprias para acesso funcional e suporte. | Validado | SRC-007 a SRC-009, SRC-013, SRC-034 |
| Cliente da instituição | Contratante do aplicativo que reúne usuários finais dos processos de grãos; distinto do comprador de grãos. | Validado | SRC-007 |
| Gestor / acesso total | Usuário com acesso funcional completo às unidades atribuídas e capacidade de ajustar permissões funcionais dos demais usuários nesse escopo. Não cria usuários/unidades, não atribui unidades, não define gestor e não ativa/inativa contas. | Validado; matriz funcional detalhada pendente | SRC-033, SRC-034 |
| Colaborador / acesso parcial | Usuário do cliente com restrições personalizáveis pelo gestor. | Validado | SRC-007 |
| Acesso embarcado | Acesso a outro ambiente com a própria conta: estúdio acessa instituições/clientes; instituição acessa seus clientes. No cliente, ambos têm nível de gestor. | Validado; matriz detalhada de ações pendente | SRC-007 a SRC-010 |
| Substituição de sessão | Entrada da mesma conta em outro dispositivo mediante aviso e confirmação: confirmar encerra a sessão anterior; cancelar preserva a anterior e não efetiva a nova entrada. | Validado | SRC-007, SRC-011, SRC-012 |
| Centro de armazenagem | Estrutura do cliente da instituição que recebe e armazena grãos dos produtores contratantes. | Validado | SRC-015 |
| Unidade de armazenamento | Unidade física cadastrada sob o cliente, que pode possuir várias. Acesso dos usuários configurável; equipamentos e saldos ainda serão detalhados. | Hierarquia e acesso configurável Validados; detalhes Pendentes | SRC-024, SRC-025 |
| Unidades autorizadas do usuário | Conjunto de unidades que o usuário do cliente pode acessar, atribuído exclusivamente por instituição/estúdio, para gestores e colaboradores. | Validado; configurações iniciais e efeitos de alterações pendentes | SRC-026, SRC-034 |
| Cliente ativo/inativo | Situação alterável pelo estúdio/instituição dentro de seu alcance. Inativo bloqueia usuários do cliente e preserva configurações; reativação mantém permissões, unidades e bloqueios individuais. Suporte com contas próprias permanece permitido. | Validado; ações de suporte e detalhes de sessão pendentes | SRC-028 a SRC-031 |
| Usuário ativo/inativo | Situação individual alterada por instituição/estúdio para contas do cliente. Acesso exige cliente e usuário ativos, permissões funcionais e unidades autorizadas. | Validado; detalhes de contas superiores e efeito comercial pendentes | SRC-032 a SRC-034 |
| Plano contratado | Contratação que define os limites de usuários e unidades de armazenamento do cliente. Não há valores, quantidades ou regras de contagem aprovados. | Validado quanto às duas dimensões; detalhes Pendentes | SRC-034 |
| Permissões funcionais do usuário | Conjunto único de funcionalidades/ações permitidas ao usuário, aplicado igualmente em todas as suas unidades autorizadas. Distinto da lista de unidades às quais pode acessar. | Validado; matriz de ações e limites de administração pendentes | SRC-034, SRC-035 |
| Licença do aplicativo | Cobrança de contratação cujo pagamento deve ser registrado e ativar o cliente automaticamente, seguido de boas-vindas. Condições de exceção/parcelamento não definidas. | Validado como fluxo desejado; detalhes Pendentes | SRC-007, SRC-036 |
| Mensalidade do aplicativo | Cobrança pós-paga enquanto cliente ativo; primeiro vencimento no dia fixo cadastrado, no mês seguinte ao pagamento da licença. Distinta da cobrança de armazenagem do produtor. | Validado como diretriz; competência/proporcionalidade, meios e exceções Pendentes | SRC-036, SRC-037, SRC-039 |
| Tolerância de atraso | Prazo configurável por cliente antes da inativação automática por mensalidade vencida, padrão 30 dias. | Validado; contagem exata e regularização Pendentes | SRC-037 |
| Suspensão manual do cliente | Bloqueio administrativo que permanece após pagamento e exige liberação manual da instituição/estúdio. Distinto do bloqueio automático por inadimplência. | Validado | SRC-030, SRC-038 |
| Recebedor da licença/mensalidades | Conta única do estúdio; repasses são manuais, feitos diretamente pelo banco/adquirente, fora da automação descrita no aplicativo. | Validado; condições de distribuição não definidas | SRC-038 |
| Histórico financeiro do cliente | Espaço proposto para acompanhar mensalidades e pagamentos da licença/uso do aplicativo; campos e acessos ainda a definir. | Proposto | SRC-036 |
| Produtor | Detentor dos grãos recebidos, originados de áreas divididas em talhões; autoriza o embarque ao comprador. | Validado | SRC-015 |
| Peso dos grãos antes dos ajustes | Diferença entre pesagem do veículo carregado e tara; distinto da projeção final após cálculos de classificação. | Validado conceitualmente | SRC-015 |
| Metro linear de lenha | Unidade citada pelo responsável para consumo de lenha; forma de medição precisa ser esclarecida em Q-015. | Pendente | SRC-015 |
| Unidade do combustível | Unidade configurável para medir e controlar cada combustível; unidades concretas e conversões serão detalhadas posteriormente. | Validado quanto à configuração | SRC-016 |
| Cadastro de embarque | Registro de saída de grãos para comprador; autorização do produtor é diretriz do processo, com forma de registro ainda pendente. | Validado quanto à existência | SRC-015, SRC-017 |
| Saldo do produtor no recebimento | Quantidade definida pelo peso calculado após os descontos no recebimento; fórmulas ainda a validar. | Validado quanto ao momento/base de definição | SRC-019 |
| Campo de peso final | Campo separado proposto, habilitável por cliente: preenchido substitui o peso calculado na definição do saldo; sem preenchimento mantém o calculado pela amostra. | Proposto — comportamento esclarecido; validação com engenharia pendente | SRC-019, SRC-020 |
| Produto agrícola / tipo de grão | Nome proposto para identificar soja, milho, trigo etc. | Proposto — nomenclatura pendente em Q-021 | SRC-021 |
| Cultivar | Nas fontes internas, usado como tipo de produto; tecnicamente corresponde a variedade cultivada específica, conforme MAPA. Há proposta de campos separados para produto e cultivar/variedade, com exemplos soja/BRS 284 e milho/BRS 4103. | Proposto — estrutura e terminologia a confirmar com engenharia | SRC-001, SRC-003, SRC-022; MAPA e Embrapa em agricultural-products.md |
| Variedade “Outro” | Opção que abre texto para informar nova variedade; ao concluir o cadastro, a nova opção fica disponível na conta do cliente para o mesmo produto agrícola. | Comportamento desejado Validado pelo responsável; adoção dos campos pendente com engenharia | SRC-023 |

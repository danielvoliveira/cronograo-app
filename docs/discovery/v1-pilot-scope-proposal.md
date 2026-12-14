# Proposta de recorte da V1 para o piloto

**Data:** 14/12/2026. **Fontes:** SRC-040 a SRC-043. **Estado:** recorte global Proposto; decisões pontuais de unidades, pesagem, operação online e adiamento da confirmação de embarque Validadas. Não é design aprovado nem plano de implementação.

## Objetivo e prazo informado

**Decisões posteriores — SRC-042:** aplicação web somente online na V1; modo offline adiado. Cada pesagem registra origem manual/balança. Manual por padrão, sem permissão específica adicional na V1, mantendo permissões gerais. Contingência manual atende falha da balança, não ausência de internet. Esses pontos estão Validados; não representam aprovação global do recorte ou escolha de stack.

O responsável propõe reduzir o MVP para priorizar o permissionamento já discutido e a operação do cliente do recebimento ao embarque, adiando planos comerciais, licença, mensalidades e pagamentos. Informou prazo do piloto “até março”. Pela data da conversa, março de 2027 é a interpretação inicial, mas ano/dia, início versus conclusão do piloto, participantes e critérios de aceitação ainda precisam ser confirmados (Q-042). Não há estimativa de desenvolvimento validada.

O recorte deve permitir validar o fluxo de grãos em uma operação real. Retirar cobrança do escopo não resolve as pendências de balança, cálculos, estoque e embarques; essas são as principais dependências para dimensionar o piloto.

## Abordagens para discussão

| Abordagem | Vantagem | Trade-off |
|---|---|---|
| Retirar somente o financeiro | Elimina integrações de pagamentos, recorrência e conciliação do primeiro lançamento. | “Recebimento ao embarque” ainda pode incluir muitas variações, relatórios e automações não delimitadas. |
| Piloto operacional delimitado, sem financeiro — recomendação do agente | Mantém o fluxo ponta a ponta, definindo produtos, equipamento, registros e saídas essenciais com a engenharia. | Variações menos frequentes e automações opcionais ficariam para etapas futuras, se aprovado. |

Recomendação ainda não escolhida pelo responsável. Não usar o prazo como autorização para retirar integridade, controle de acesso ou rastreabilidade.

## Recorte candidato — Proposto

| Tema | Candidato para V1 | Limite a confirmar |
|---|---|---|
| Organização/acesso | Estúdio, instituição, cliente e unidades; usuários, gestor/colaborador, unidades autorizadas, permissões funcionais por usuário, contas próprias de suporte e regra de sessão. | Fechar matriz e casos pendentes em Q-006/Q-029/Q-035. |
| Administração do cliente | Dados cadastrais/contatos, ativo/inativo e limites de usuários/unidades configurados manualmente por instituição/estúdio. | SRC-041 confirma que o limite citado é de unidades, não de instituições; Q-043 resolvida. Quantidades e contagem de inativos ainda pendentes. |
| Cadastros operacionais | Produtores, talhões, produtos, veículos e compradores necessários ao fluxo. | Evitar cadastros adicionais sem uso comprovado no piloto; soja/milho continuam candidatos. |
| Recebimento | Pesagem manual inicialmente, amostra, descarga/tara, descontos e saldo; integração com a balança obrigatória na V1 e entrada manual preservada como contingência (SRC-041). | Levantar modelos/documentação agora; integração nas visitas de janeiro. Validar fórmulas e controles do manual. Janeiro/2027 é interpretação pelo contexto, sem dias confirmados. |
| Secagem | Registro essencial de operação, tempo e combustível com unidade configurável, se necessário ao fluxo do piloto. | Confirmar medições, vínculo com recebimentos e custo em Q-007/Q-024/Q-025; não excluir o módulo automaticamente por reduzir o MVP. |
| Estoque/embarque | Cadastro de embarque ao comprador e controle adequado de estoque confirmados para V1 (SRC-043); saldo geral e por produtor como diretriz operacional. Sem fluxo de confirmação no aplicativo. | Conferir momento da baixa, saídas parciais, correções, concorrência e casos sem saldo; confirmação será definida com a engenharia para versão futura. |
| Consultas | Listagens e relatórios mínimos para conferir entradas, saídas, saldos e consumo/custo necessário. | Dashboards e análises extensas não são pré-requisito presumido do piloto. |
| Qualidade operacional | Isolamento de dados, autoria das ações, integridade de saldos e recuperação/backup proporcionais ao piloto. | Regras e critérios concretos a especificar, sem valores inventados. |

## Candidatos a adiamento — ainda sujeitos à escolha

- **Proposta do responsável:** catálogo/gestão de planos, licença, mensalidades, links de pagamento, assinatura recorrente, histórico financeiro e bloqueio/reativação automáticos por pagamento/atraso.
- **Recomendação do agente:** embarque multiprodutor, peso final opcional, dashboards avançados e integrações fiscais apenas se não forem necessários à operação piloto. Não foram aprovados esses adiamentos adicionais.
- **Já sem prioridade atual:** integração de termometria/ventilação; comando remoto não solicitado.
- **Adiados explicitamente em SRC-042:** modo offline e eventual permissão específica para entrada manual de pesagens.
- **Adiada explicitamente em SRC-043:** confirmação de embarque no aplicativo, inclusive por e-mail; modelo futuro a definir com a engenharia. V1 mantém cadastro de embarque e controle de estoque.

O alinhamento externo com o produtor permanece como contexto do negócio, sem confirmação obrigatória no aplicativo na V1. Não introduzir um fluxo manual de aprovação como substituto implícito. Também não confundir permissão configurável com todas as variantes de negócio habilitáveis que ainda dependem da engenharia.

## Preparação para pagamentos futuros — proposta do agente

Preservar a identidade organizacional do cliente, seus usuários/unidades, contatos e limites administrativos, sem condicionar o piloto a licença paga ou a uma assinatura externa. Ativação/inativação manual permanece útil para administração. O limite de cadastro pode existir sem motor de planos ou cobrança.

As decisões financeiras estão preservadas em [client-configuration-and-billing.md](client-configuration-and-billing.md). Se o recorte for escolhido, serão registradas como evolução futura, sem apagar suas definições nem implementar antecipadamente infraestrutura financeira, campos financeiros vazios, integrações ou automações sem uso na V1. A representação técnica será decidida na arquitetura, depois do escopo.

## Validações necessárias antes do fechamento

**SRC-045:** duas pesagens no embarque adotadas como diretriz: tara antes e bruto após carregamento; líquido pela diferença. “Múltiplos clientes” significa produtores. Q-045 respondida; recurso multiprodutor ainda depende da engenharia. SRC-044 mantém diretrizes provisórias de não excluir, cancelar por permissão e conferir saldo antes de concluir. Validar momento da baixa, insuficiência, cancelamento após saída física, rateio entre produtores e mistura física (Q-014/Q-018/Q-026/Q-033). Não há compartilhamento de saldos entre contas de clientes da instituição aprovado.

- Q-041: escolher recorte e exceções indispensáveis ao piloto.
- Q-042: confirmar prazo concreto, cliente/unidade piloto, equipamentos e critério de sucesso.
- Q-043 resolvida em SRC-041: quantidade máxima de unidades de armazenamento.
- Q-044: regras e permissões de pesagem manual; checklist técnico antes das visitas em Q-005.
- Q-003/Q-005/Q-014/Q-024/Q-026/Q-033: engenharia valida cálculos, equipamento, estoque, secagem, correções e baixas. Q-016 passa à pauta de versão futura, sem bloquear V1.

Próximo passo proposto: obter modelos/documentação da balança com engenharia e definir pesagem manual; depois fechar checklist de aceite do piloto e design do MVP. A integração continua na V1, embora as leituras iniciais possam ser manuais. Não iniciar execução técnica nesta fase.

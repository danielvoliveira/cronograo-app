# Visão inicial do produto

## Estado

O contexto da parceria (SRC-006), a visão operacional geral (SRC-015) e as diretrizes explicitamente confirmadas nos documentos temáticos estão **Validados pelo responsável**. A validação dos procedimentos específicos com a engenharia, o fechamento do MVP e a aprovação global de design continuam **Pendentes**.

## Contexto confirmado — SRC-006

Um estúdio de tecnologia está formando uma parceria com uma empresa de engenharia que executa obras de unidades de armazenamento e silos. Após as obras, a empresa de engenharia treina seus clientes para colocar em atividade o fluxo de recebimento/classificação, secagem, armazenagem e expedição de grãos.

Para as operações de pesagem, a empresa de engenharia costuma contratar um aplicativo de terceiro e deseja criar um aplicativo próprio. O estúdio será responsável pelo planejamento e desenvolvimento desse aplicativo. A abrangência exata da substituição e as demais funcionalidades serão definidas progressivamente.

As planilhas são utilizadas em alguns clientes e consideradas efetivas pela empresa de engenharia. Os procedimentos complementam o entendimento do domínio. O planejamento inicial é um levantamento parcial produzido nas conversas entre as partes.

## Partes envolvidas — contexto validado

| Parte | Papel confirmado | Limites ainda pendentes |
|---|---|---|
| Estúdio de tecnologia | Planejamento/desenvolvimento; cadastro exclusivo de instituições; administração de usuários/unidades/perfis/acesso às unidades nos clientes; identidade própria e acesso funcional de gestor, com poderes administrativos adicionais (SRC-034). | Demais poderes na instituição e responsabilidades de operação/suporte. |
| Empresa de engenharia | Construção, treinamento e instituição comercializadora; cadastra seus clientes e administra usuários/unidades/perfis/acesso às unidades desses clientes. Identidade própria e acesso funcional equivalente ao gestor com poderes administrativos adicionais. | Governança comercial, usuários da instituição e matriz funcional detalhada. |
| Clientes das instituições | Proprietários dos centros contratados pelos produtores; usuários gestores/colaboradores; cada cliente pode ter várias unidades cadastradas sob sua conta (SRC-015, SRC-024). | Cadastros comuns, equipamentos, permissões e saldos por unidade. |

## Problema observado

**Evidência documental:** o recebimento envolve pesagens, classificação e descontos; a secagem possui formulário de acompanhamento; a expedição relaciona pesagens, qualidade, transporte e faturamento (SRC-001 a SRC-005).

**Motivação confirmada:** a engenharia deseja um aplicativo próprio (SRC-006). O responsável deseja reduzir erros de digitação de peso pela integração com balança e acompanhar saldos, embarques e consumo/custo de combustível (SRC-015). Não foram definidos indicadores mensuráveis de sucesso nem confirmado que o software atual seja a causa dos problemas.

## Limites desta rodada

**Decisão — SRC-042:** aplicação web somente online na V1; modo offline adiado. Pesagem registra origem manual/balança; manual habilitado por padrão sem permissão específica adicional. Integração continua necessária na V1. Stack permanece indefinida.

**Proposta de recorte — SRC-040:** V1 com permissionamento e operação do recebimento ao embarque, adiando planos, licença e mensalidades para priorizar piloto “até março”. Recorte, data e detalhes ainda em discussão em [v1-pilot-scope-proposal.md](v1-pilot-scope-proposal.md); não se trata de aprovação global ou autorização de desenvolvimento.

O modelo de acesso está em [access-and-commercial-model.md](access-and-commercial-model.md), a operação em [grain-operation.md](grain-operation.md) e o catálogo candidato em [agricultural-products.md](agricultural-products.md). Há diretrizes aprovadas pelo responsável, mas o MVP, as fórmulas e o design completo ainda não foram aprovados. A revisão e a pauta para engenharia estão em [review-and-engineering-agenda.md](review-and-engineering-agenda.md).

**Atualização — SRC-015:** a visão operacional geral foi apresentada e está consolidada em [grain-operation.md](grain-operation.md): armazenagem de grãos de produtores, leitura de balança, classificação, secagem, saldos por produtor e embarque autorizado. O MVP, fórmulas, detalhes de integração e arquitetura seguem pendentes. Termometria e ventilação ficam como ideia futura sem prioridade atual.

## Atores identificados nas fontes

- Balanceiro.
- Classificador.
- Operador de moega e secador.
- Operação de armazenagem.
- Produtor, cliente/comprador, transportadora e motorista aparecem como participantes ou dados de processo; seu acesso ao futuro aplicativo não está definido.

## Processos AS-IS identificados

| ID | Processo | Síntese documental | Fontes | Estado |
|---|---|---|---|---|
| PROC-001 | Recebimento e classificação | Pesagem cheia, registro da origem/carga, análise de amostra, descarga, pesagem vazia e cálculo de peso/descontos. | SRC-001, SRC-003, SRC-004 | Pendente de validação |
| PROC-002 | Pré-limpeza e secagem | Direcionamento de produto úmido, pré-limpeza, secagem com medições e pós-limpeza. | SRC-002, SRC-004, SRC-005 | Pendente de validação |
| PROC-003 | Armazenagem | Transferência ao silo, acompanhamento de temperatura e ventilação. | SRC-004 | Pendente de validação |
| PROC-004 | Expedição | Cadastro/conferência de comprador e transportadora, tara, carregamento, classificação, peso bruto, romaneio e nota fiscal. | SRC-003, SRC-004 | Pendente de validação |

## Regras identificadas — estado de validação por item

| ID | Regra observada | Fontes | Estado |
|---|---|---|---|
| RN-001 | O peso líquido do recebimento depende das duas pesagens e de descontos de qualidade. | SRC-001, SRC-003, SRC-004, SRC-015, SRC-019 | Validado pelo responsável quanto ao princípio; fórmula pendente em Q-003 |
| RN-002 | A carga é direcionada conforme a condição de umidade e a configuração operacional da unidade. | SRC-002, SRC-004 | Pendente de validação |
| RN-003 | A secagem é acompanhada por amostras e deve encerrar ao atingir a umidade desejada. | SRC-002, SRC-004, SRC-005 | Pendente de validação |
| RN-004 | A expedição registra tara antes do carregamento e bruto após, apurando líquido = bruto − tara. | SRC-003, SRC-004, SRC-045 | Validado como diretriz pelo responsável; débito/ajustes e design ainda pendentes |

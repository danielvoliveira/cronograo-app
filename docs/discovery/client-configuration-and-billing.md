# Configurações do cliente, licença e mensalidades

**Proposta posterior de faseamento — SRC-040:** o responsável propõe deixar planos, licença, mensalidades e pagamentos para depois da V1 piloto. Este documento preserva as definições financeiras para evolução futura se esse recorte for adotado. Cadastro/contatos, situação e limites administrativos deverão ser discutidos separadamente da cobrança; adiamento ainda em avaliação em [v1-pilot-scope-proposal.md](v1-pilot-scope-proposal.md).

## Estado e fonte

SRC-036 a SRC-038: descrições de 07/12/2026; SRC-039: definição do vencimento em 14/12/2026. Este levantamento registra diretrizes e propostas para brainstorming; não constitui design global aprovado nem autorização de integração. SRC-036 define configuração/cobrança; SRC-037 define pós-pagamento/tolerância; SRC-038 confirma bloqueios/recebedor; SRC-039 define o dia fixo cadastrado.

## Diretrizes declaradas pelo responsável

- Estúdio e instituição cadastram clientes, seus usuários e suas unidades, dentro do alcance já definido em [access-and-commercial-model.md](access-and-commercial-model.md).
- Configurações gerais reúnem dados da empresa, CNPJ, e-mail e telefone do responsável; valores de licença e mensalidade; indicação de pagamento da licença; vencimento da mensalidade; limites de unidades/usuários; status ativo/inativo.
- Ao concluir o cadastro e suas informações, enviar ao responsável um e-mail com link de pagamento da licença.
- Quando a licença for paga, registrar o pagamento, ativar automaticamente o cliente e enviar boas-vindas com próximos passos.
- Automatizar cobrança mensal conforme o cadastro enquanto o cliente estiver ativo.

Esses itens são **Validados como comportamento desejado declarado**, sem definir fornecedor, campos detalhados, estados internos, prazos ou fluxo de exceção. Acesso operacional continua exigindo cliente e usuário ativos, permissões funcionais e unidades autorizadas. Ativar o cliente pelo pagamento não reativa usuários individualmente inativos.

## Dados levantados

| Grupo | Informação declarada | Detalhes pendentes |
|---|---|---|
| Empresa | CNPJ e dados cadastrais | Campos da empresa, unicidade, alterações, validações e relação com unidades. Não presumir um CNPJ por unidade. |
| Responsável | E-mail e telefone | Identificação do responsável financeiro versus operacional, múltiplos contatos e se ele é usuário do app. |
| Licença | Valor e indicação de pagamento | Data, cobrança/transação relacionada, meio e eventual isenção/parcelamento/baixa manual, se necessários. |
| Mensalidade | Valor e dia fixo de vencimento escolhido no cadastro (SRC-039) | Primeira competência, proporcionalidade, dias inexistentes em certos meses, reajustes e alterações de plano. |
| Plano/limites | Máximos de usuários e unidades | Plano reutilizável versus condições negociadas por cliente; números e contagem de inativos pendentes em Q-011. |
| Situação | Ativo/inativo | Administração manual já confirmada; conciliar com ativação automática e suspensão de cobranças (Q-040). |
| Tolerância de atraso | Quantidade de dias antes da inativação automática, padrão 30 | Configurável por cliente para permitir negociação pela instituição; contagem, alterações e administração detalhada pendentes. |

## Fluxo desejado de contratação

1. Instituição/estúdio conclui cadastro e condições comerciais do cliente.
2. Aplicativo envia ao e-mail do responsável o link para pagar a licença.
3. Após confirmação do pagamento, sistema registra a licença como paga e ativa o cliente.
4. Aplicativo envia e-mail de boas-vindas com próximos passos, ainda a definir.
5. Serviço de cobrança mensal segue valor, vencimento e condições configurados para cliente ativo.

**Pendentes:** situação inicial antes do pagamento, possibilidade de ativação manual antecipada, geração/reenvio/expiração do link, licença sem valor, datas inexistentes em certos meses, primeiro período cobrado e criação/ativação/convite dos usuários. Dia fixo do primeiro vencimento definido em SRC-039. Não presumir que pagamento de licença configure autorização para debitar mensalidades automaticamente.

## Mensalidade pós-paga e tolerância — SRC-037

**Validado pelo responsável — SRC-037/SRC-039:** mensalidade pós-paga, com primeiro vencimento no dia fixo escolhido no cadastro do cliente, no mês seguinte ao pagamento da licença. O vencimento não é automaticamente o aniversário do pagamento da licença. Permanecem pendentes o período cobrado na primeira mensalidade, eventual proporcionalidade, datas que não existam em todos os meses e alterações posteriores do dia de vencimento (Q-037).

Exemplo apenas ilustrativo: licença paga em 14/12/2026 e vencimento cadastrado no dia 10 → primeiro vencimento em 10/01/2027. O exemplo não define o valor proporcional nem a competência do primeiro período.

**Validado pelo responsável:** atraso é tolerado até o prazo configurado no cadastro do cliente, com padrão de **30 dias**. Após ultrapassar esse prazo sem regularização, o cliente será inativado automaticamente. O prazo pode ser alterado para atender negociação do cliente com a instituição. O número 30 é o padrão do campo, não um prazo fixo para todos os clientes.

Durante a tolerância, o atraso isolado não dispara inativação automática; outras restrições de cliente/usuário e permissões continuam aplicáveis. A contagem exata a partir do vencimento, horário de processamento, pagamento parcial, várias mensalidades em aberto e efeito de alterar o prazo com débitos existentes ainda precisam ser detalhados. Não presumir cancelamento da dívida ou exclusão dos dados ao inativar.

**Validado pelo responsável em SRC-038:** regularizar o pagamento retira automaticamente o bloqueio por inadimplência; suspensão manual por outro motivo administrativo permanece até liberação manual da instituição/estúdio. Se os dois impedimentos coexistirem, resolver a dívida não remove o impedimento manual. Permissões, unidades e bloqueios individuais permanecem preservados, conforme decisões anteriores.

**Pendentes em Q-040:** quais débitos precisam ser quitados para considerar o cliente regularizado, tratamento de pagamento parcial e cobranças ainda dentro da tolerância. Não presumir que qualquer pagamento isolado baste para reativar. A regra também deve ser aplicada ao pagamento tardio da licença para não desfazer suspensão administrativa posterior; detalhes de precedência do evento serão especificados.

## Recebimentos e repasses — SRC-038

**Validado pelo responsável:** os pagamentos de licença e mensalidades são centralizados em uma conta única do estúdio. A distribuição dos valores será realizada manualmente, diretamente no banco ou adquirente utilizado. O processo de repasse não será automatizado pelo aplicativo no fluxo descrito.

Não há necessidade declarada de split automático, múltiplas contas recebedoras por instituição ou transferências de repasse dentro do aplicativo. Percentuais, calendário e eventual relatório de apoio aos repasses não foram definidos; não presumir que sejam funcionalidades solicitadas. O provedor financeiro e o modelo de cobrança continuam pendentes em Q-038.

## Alternativas pesquisadas e recomendação — Proposto pelo agente

Pesquisa em 07/12/2026, usando documentação oficial. As fontes comprovam possibilidades, não seleção de fornecedor ou disponibilidade de todos os meios na mesma conta comercial.

| Caminho | Funcionamento | Trade-off |
|---|---|---|
| Link por mensalidade | Gerar cobrança e enviar link em cada período; responsável efetua cada pagamento. | Flexibilidade e menor dependência de autorização recorrente, mas exige ação mensal do cliente. |
| Assinatura automática | Responsável autoriza recorrência no cartão de crédito ou Pix Automático, conforme provedor. | Reduz ação mensal, mas exige consentimento, tratamento de falhas e cancelamento da autorização. Não pressupor que cartão de débito aceite a mesma modalidade de crédito. |
| Híbrido | Link da licença; mensalidade com escolha entre recorrência autorizada e link por cobrança. | Maior flexibilidade para clientes; exige delimitar os meios do MVP e evitar cobrança duplicada. **Recomendação do agente**, ainda não escolhida pelo responsável. |

Referências:

- [Asaas — Assinaturas](https://docs.asaas.com/docs/assinaturas): cliente, meio, valor, periodicidade e primeiro vencimento definem a recorrência; gerar assinatura não confirma recebimento. Cada cobrança deve ser acompanhada individualmente.
- [Asaas — origem de receitas](https://docs.asaas.com/docs/como-o-asaas-trata-receitas-na-conta): assinatura com cartão pode cobrar automaticamente; nos demais meios descritos, gerar cobrança não significa debitá-la automaticamente. Diferenciar geração recorrente de cobrança e pagamento recorrente autorizado.
- [Banco Central — Pix Automático](https://www.bcb.gov.br/estabilidadefinanceira/pix-automatico): autorização prévia permite pagamentos recorrentes sem nova autorização a cada pagamento. Não confundir com link/QR Code Pix pago manualmente a cada mês.
- [Asaas — eventos para cobranças](https://docs.asaas.com/docs/webhook-para-cobrancas): existem eventos diferentes para criação, confirmação, recebimento, estorno e contestação. O evento adequado para ativar precisa ser definido com o fornecedor escolhido.
- [Asaas — webhooks e eventos](https://docs.asaas.com/docs/webhooks-e-eventos): eventos assíncronos exigem tratamento de duplicidades/falhas. Não definir arquitetura antes da seleção e do design.

Não foram comparadas tarifas, negociadas condições ou escolhidos Asaas, Mercado Pago ou outro provedor.

## Histórico financeiro — sugestão do responsável, ainda Proposto

Manter espaço para consultar mensalidades e pagamentos. **Detalhamento proposto pelo agente:** separar contrato/configuração, cobrança de cada competência e pagamentos/tentativas. Cobrança não é pagamento: uma cobrança pode ter tentativas sem sucesso, e o total recebido não deve contar duas vezes a mesma transação.

Campos candidatos: competência/período, vencimento, valor contratado naquela cobrança, situação, meio, identificador no provedor, data/valor pago e eventos de cancelamento/estorno. Não são campos aprovados. Alterar a mensalidade atual não deve reescrever cobranças anteriores; essa preservação de histórico é proposta a discutir.

## Ajustes recomendados — Proposto, sem aprovação

- Derivar “licença paga” do registro financeiro confirmado, em vez de uma caixa editável sem evidência; se houver baixa manual, definir permissão e justificativa.
- Usar página de pagamento do provedor para dados do cartão; o app guarda referências necessárias, não precisa assumir a coleta dos dados sensíveis do cartão.
- Ativar pela confirmação autenticada do provedor, vinculada à cobrança e ao cliente, não pelo clique no link ou retorno do navegador. Repetição da mesma confirmação não deve duplicar pagamento, cobrança ou boas-vindas.
- Escolher um único responsável pela emissão recorrente (serviço do provedor ou do app). Não configurar dois emissores independentes para a mesma mensalidade.
- Separar situação de acesso, situação financeira e situação da assinatura como organização do design. As regras de tolerância (SRC-037) e de regularização com preservação do bloqueio manual (SRC-038) estão confirmadas; a representação técnica e os avisos/novas tentativas continuam a definir.
- Definir lembretes, recuperação de pagamento e conciliação de falhas de envio. Falha do e-mail de boas-vindas não deveria apagar pagamento confirmado.

## Questões canônicas e sequência sugerida

Q-011 e Q-036 a Q-040 em [OPEN_QUESTIONS.md](../../OPEN_QUESTIONS.md). Recebedor e bloqueios confirmados em SRC-038; dia fixo do primeiro vencimento confirmado em SRC-039. Pendentes: período/proporcionalidade e exceções de datas, regularização completa e meios/provedor de pagamento. Nada foi contratado ou configurado externamente.

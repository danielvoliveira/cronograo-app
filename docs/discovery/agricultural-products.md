# Produtos agrícolas candidatos

## Estado e origem

SRC-021: responsável indica soja e milho como principais candidatos iniciais, ainda a confirmar com a engenharia, e solicita pesquisa de outros grãos brasileiros para preparar uma listagem. Esta lista é **Proposta**, não escopo aprovado nem indicação de suporte operacional completo.

## Pesquisa

Referências consultadas em 05/12/2026:

- [Conab — segundo levantamento da safra 2026/27, novembro de 2026, tabela 1](https://www.gov.br/conab/pt-br/atuacao/informacoes-agropecuarias/safras/safra-de-graos/boletim-da-safra-de-graos/2o-levantamento-safra-2026-27/e-book_boletim-de-safras-2o-levantamento_2026.pdf).
- [Serviço oficial de acompanhamento da safra brasileira](https://www.gov.br/pt-br/servicos/obter-informacoes-da-safra-brasileira-de-graos): relação de culturas acompanhadas pela Conab.
- [IBGE — LSPA, outubro de 2026](https://ftp.ibge.gov.br/Producao_Agricola/Levantamento_Sistematico_da_Producao_Agricola_%5Bmensal%5D/Fasciculo_Indicadores_IBGE/2026/estProdAgri_202610.pdf): referência complementar sobre produção nacional.
- [MAPA — Registro Nacional de Cultivares, informações ao usuário](https://www.gov.br/agricultura/pt-br/assuntos/insumos-agropecuarios/insumos-agricolas/sementes-e-mudas/registro-nacional-de-cultivares/informacoes-ao-usuario): definição técnica de cultivar.

Soja e milho predominam em volume nos levantamentos nacionais. A relevância nacional não garante demanda nos clientes da engenharia. A seleção abaixo combina a abrangência das estatísticas oficiais com uma proposta de revisão operacional; os grupos não representam ranking estrito por tonelagem.

## Lista para revisão com a engenharia

| Grupo proposto | Produtos candidatos | Justificativa e pendência |
|---|---|---|
| Prioridade inicial indicada pelo responsável | Soja; milho | Ainda confirmar inclusão no MVP e regras por produto. |
| Complementos para primeira revisão | Arroz em casca; trigo; sorgo; feijão | Culturas relevantes nos levantamentos nacionais; confirmar atendimento nas unidades. |
| Ampliação conforme região/demanda | Aveia; cevada; canola; amendoim; girassol; gergelim; triticale; centeio; mamona | Culturas acompanhadas pela Conab; validar adequação de equipamentos, recebimento e controles. |
| Avaliação específica | Caroço de algodão | Distinguir da pluma; a presença de algodão nas estatísticas de safra não significa que o fluxo de grãos do aplicativo deva atender a cadeia inteira. |

Não usar somente “outros” para aplicar regras genéricas de classificação/desconto sem validação. Produto listado não implica que esteja habilitado para movimentação antes de definir suas regras. Essas são recomendações do agente, ainda Propostas.

## Produto e cultivar

SRC-001 usa “cultivar” para soja e a planilha SRC-003 usa esse rótulo para o tipo de produto. A revisão confirmou que `Base`!E5:F5 já contém os dois cabeçalhos “Cultivar” e “Variedade do Campo”; isso reforça a necessidade de perguntar à engenharia como distingue esses conceitos hoje. Tecnicamente, cultivar identifica uma variedade cultivada específica dentro de uma espécie, conforme o MAPA.

**Proposta:** chamar soja, milho, trigo etc. de “produto agrícola” ou “tipo de grão”; se necessário, cadastrar cultivar/variedade como informação separada. Não renomear conceitos aprovados ou impor cadastro adicional antes da validação do responsável (Q-021).

## Pontos para validação

### Proposta de dois campos — SRC-022 (07/12/2026)

O responsável propõe manter no cadastro um campo para **produto agrícola** e outro para preenchimento ou seleção da **cultivar/variedade específica**. O uso do termo cultivar nas planilhas da engenharia deve ser considerado na validação. Estado: **Proposto**, explicitamente pendente de confirmação com a engenharia; não há renomeação ou cadastro adicional aprovado.

Exemplos reais pesquisados para ilustrar os conceitos, sem indicar recomendação agronômica, uso pelos clientes ou inclusão obrigatória no catálogo:

| Produto agrícola | Cultivar/variedade específica | Evidência |
|---|---|---|
| Soja | BRS 284 | [Embrapa — Soja BRS 284](https://www.embrapa.br/en/busca-de-solucoes-tecnologicas/-/produto-servico/10130/soja---brs-284), descrita como cultivar de soja convencional. |
| Milho | BRS 4103 | [Embrapa — Variedade de milho BRS 4103](https://www.embrapa.br/en/busca-de-solucoes-tecnologicas/-/produto-servico/10084/variedade-de-milho-brs-4103), descrita como variedade de milho. |

**Alternativas consideradas:** texto livre facilita registrar informação ainda não cadastrada, mas permite duplicidades; catálogo fechado favorece consistência, mas exige manutenção prévia; seleção com cadastro de nova opção combina os dois. O responsável escolheu o comportamento de seleção com “Outro” em SRC-023, detalhado abaixo, condicionado à validação dos campos com a engenharia.

**Pendências para a engenharia (Q-021):** necessidade operacional desse detalhe, nomes dos campos/cadastro, obrigatoriedade, adequação da seleção com “Outro” definida pelo responsável, responsáveis pelo catálogo e como proceder quando a variedade for desconhecida ou houver mistura. Não presumir que cultivar determine automaticamente descontos ou segregação de estoque.

### Variedade “Outro” e catálogo do cliente — SRC-023

**Validado pelo responsável como comportamento desejado para a proposta dos dois campos:**

1. A seleção de variedade oferece a opção “Outro”.
2. Selecionar “Outro” abre um campo de texto para informar a nova variedade.
3. Ao concluir o cadastro, o texto informado cria uma nova opção de variedade na conta do cliente.
4. Em cadastros futuros dessa conta, a nova opção aparece quando o mesmo produto agrícola for selecionado.

A nova variedade pertence ao catálogo do cliente e está vinculada ao produto selecionado. Não há aprovação para compartilhá-la automaticamente com outros clientes ou produtos. “Outro” é o acionador de preenchimento; a opção criada corresponde ao nome informado.

A concordância define esse comportamento, mas não elimina a validação com a engenharia sobre adoção dos campos e necessidade operacional (Q-021). Permanecem pendentes permissões para criar/editar opções, tratamento de nomes duplicados, campos vazios, variedade desconhecida/misturada e correções de nomes com histórico. Detalhes de persistência em caso de falha do cadastro serão definidos na especificação.

- Q-020: produtos efetivamente atendidos e seleção inicial.
- Q-021: nomenclatura e eventual necessidade de cultivar/variedade.
- Q-003: critérios, descontos e unidades de apresentação por produto; não generalizar tabelas de soja para os demais.

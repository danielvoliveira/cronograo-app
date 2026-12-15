# Fluxo operacional — recebimento ao embarque

**Versão:** 0.1 — 14/12/2026. **Estado:** Proposto para revisão e apresentação à engenharia; não é especificação final nem aprovação global da V1.

Objetivo: conferir a sequência operacional, distinguir movimentação física de saldo do produtor e orientar as perguntas da reunião. Base canônica: [operação de grãos](grain-operation.md), [visão do produto](product-vision.md) e [questões abertas](../../OPEN_QUESTIONS.md).

Complemento para a reunião: [mapa de campos, medições e indicadores por etapa](operational-fields-and-metrics.md), ligado aos nós deste diagrama e às questões canônicas.

## Como ler

- **[V] Validado:** diretriz confirmada pelo responsável; não significa validação da engenharia.
- **[VP] Validado provisoriamente:** escolha do responsável ainda sujeita à revisão com engenharia.
- **[D] Documental:** descrito nas fontes, sem aprovação automática como funcionalidade do app.
- **[P] Proposto:** organização/detalhamento sugerido pelo agente, não aprovado.
- **[?] Pendente:** regra a definir; não representa um caminho de exceção já implementável.
- Setas contínuas representam sequência ou efeito; tracejadas são observações ou ligações de contexto, não etapas obrigatórias. Rótulos preservam o significado sem depender das cores.

## Diagrama

```mermaid
flowchart TB
    subgraph REC["1. Recebimento — registro e pesagens"]
        R0["[V] Chegada do veículo carregado<br/>Grãos do produtor, origem em talhão"]
        R1["[VP] Criar recebimento: Em andamento<br/>[P] Salvar e retomar o mesmo registro"]
        R2["[V] Primeira pesagem: carregado<br/>Coletar amostra e registrar classificação"]
        R3["[V] Descarregar os grãos"]
        R4["[V] Segunda pesagem: veículo vazio / tara"]
        R5["[V] Apurar peso e descontos<br/>[?] Fórmulas e arredondamento: Q-003"]
        R6["[VP] Ação Concluir<br/>Recebimento Concluído: creditar saldo<br/>[?] Campos e validações: Q-047"]
        R0 --> R1 --> R2 --> R3 --> R4 --> R5 --> R6
    end

    subgraph FIS["2. Caminho físico — não depende da conclusão do cadastro"]
        F0["[D] Moega e direcionamento<br/>Silo pulmão / pré-limpeza conforme operação"]
        F1["[V] Secagem<br/>Registrar tempo e combustível<br/>Unidade configurável por combustível"]
        F2["[D] Pós-limpeza e envio ao silo"]
        F3["[V] Grãos armazenados<br/>[?] Mistura ou segregação: Q-014"]
        F0 --> F1 --> F2 --> F3
        FQ["[?] Rotas sem secagem e vínculos entre<br/>recebimentos, secagens e silos: Q-024<br/>Consumo e custo: Q-015 / Q-017 / Q-025"]
        FQ -.-> F1
    end

    SAL["[V] Saldo do produtor e consultas de estoque<br/>[?] Conciliação com estoque físico: Q-004 / Q-022<br/>Crédito não espera o término da secagem"]
    R3 -->|"Grãos descarregados"| F0
    R6 -->|"Crédito na conclusão"| SAL

    subgraph EMB["3. Embarque — registro e pesagens"]
        E0["[V] Alinhamento externo com o produtor<br/>Sem confirmação no aplicativo na V1"]
        E1["[VP] Criar embarque: Em andamento<br/>Identificar produtor e destino<br/>[?] Multiprodutor e divisão: Q-018"]
        E2["[V] Primeira pesagem: veículo vazio / tara"]
        E3["[V] Carregamento dos grãos"]
        E4["[D] Classificação na expedição<br/>[?] Registro e efeitos no app: Q-046"]
        E5["[V] Segunda pesagem: veículo carregado<br/>Peso líquido = bruto menos tara"]
        E6["[VP] Conferir saldo antes de concluir<br/>[?] Insuficiência e reserva: Q-033"]
        E7["[VP] Ação Concluir<br/>Embarque Concluído: baixar saldo"]
        E8["[P] Representar como Cancelado<br/>[VP] Só antes de Concluído e com permissão<br/>Não permitir exclusão de embarques"]
        EQ["[?] Se faltar saldo após carregar:<br/>conduta a definir com engenharia<br/>Sem exceção ou liberação presumida"]
        E0 --> E1 --> E2 --> E3 --> E4 --> E5 --> E6
        E6 -->|"Validações satisfeitas"| E7
        E6 -.->|"Saldo insuficiente"| EQ
        E1 -.->|"Alternativa enquanto Em andamento"| E8
    end

    F3 -->|"Produto físico disponível para carregar"| E3
    SAL -.->|"Consulta; não presume reserva"| E1
    E7 -->|"Débito na conclusão"| SAL

    classDef validado fill:#e7f4e8,stroke:#28643c,color:#173521;
    classDef provisorio fill:#e8efff,stroke:#4566a0,color:#182d52;
    classDef documental fill:#f0f0f0,stroke:#666666,color:#252525;
    classDef pendente fill:#fff3d6,stroke:#9b7018,color:#4c3509;
    class R0,R2,R3,R4,E0,E2,E3,E5 validado;
    class R1,R6,E1,E6,E7,E8 provisorio;
    class F0,F2 documental;
    class R5,F1,F3,FQ,SAL,E4,EQ pendente;
```

## Cuidados para a apresentação

1. **Dois controles diferentes:** os grãos seguem fisicamente após a descarga, enquanto o cadastro aguarda tara e conclusão. O saldo só é creditado ao Concluir; secagem não foi definida como condição para esse crédito (SRC-019/SRC-047).
2. O caminho físico desenhado é o percurso de referência com secagem. Não significa que toda carga precisa secar ou que cada recebimento equivale a uma operação exclusiva do secador. Rotas alternativas e vínculos precisam da engenharia.
3. Em andamento permite preenchimento progressivo sem movimento definitivo de saldo. Telas, campos obrigatórios e detalhamento de salvar/retomar ainda são propostas. Saldo disponível versus eventual reserva continua pendente.
4. A seta de cancelamento vale durante todo o período Em andamento, não apenas na abertura. Cancelar um veículo já carregado exige tratar a situação física (Q-026). **Concluído não pode ser cancelado**, conforme diretriz provisória; correção posterior ainda não definida.
5. Duas pesagens identificam a quantidade total da carga, não a parcela de cada produtor. Multiprodutor continua proposta a validar; não é compartilhamento entre clientes da instituição.
6. Classificação na saída é evidência documental, não aprovação dos mesmos descontos do recebimento. Romaneio e documentos fiscais não foram desenhados como funcionalidades aprovadas; escopo em Q-032.
7. Todas as pesagens registram origem manual/balança. Integração com balança é necessária na V1; entrada manual permanece por padrão. Aplicação somente online (SRC-041/SRC-042).
8. Confirmação de embarque no app é futura. Não há portal do produtor, integração WhatsApp ou aprovação por e-mail presumidos nesta versão.

## Evidências e pauta

| Trecho | Fontes e perguntas |
|---|---|
| Recebimento, pesagens e classificação | SRC-015; SRC-004, página física 2 (impressa 3), seções 1.1–1.4; Q-003/Q-023 |
| Caminho físico e secagem | SRC-002, procedimentos de secagem/descarga; SRC-004, páginas físicas 2–3 (impressas 3–4), seções 2–3; SRC-015/SRC-016; Q-014/Q-024/Q-025 |
| Pesagens na expedição | SRC-004, página física 3 (impressa 4), seções 4.2–4.4; SRC-045; Q-045 respondida |
| Concluir, crédito e débito | SRC-046/SRC-047; Q-047 para campos/validações; Q-033 para reserva, concorrência e insuficiência |
| Cancelamento e múltiplos produtores | SRC-018/SRC-044/SRC-045/SRC-046; Q-018/Q-026 |
| Qualidade de saída e documentos | SRC-004, seções 4.3–4.5; Q-046/Q-032 |

**Revisão solicitada:** confirmar sequência e exceções com o responsável e a engenharia. Diagrama elaborado por autorrevisão, sem revisor independente; as fontes originais não foram alteradas.

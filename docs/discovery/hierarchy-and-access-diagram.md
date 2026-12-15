# Hierarquia organizacional e alcance de acesso

**Versão:** 0.1 — 14/12/2026. **Estado:** Proposto para revisão da representação; diretrizes abaixo confirmadas pelo responsável, sem aprovação global de especificação.

Base canônica: [acesso e comercialização](access-and-commercial-model.md). Este desenho separa organizações, usuários e unidades físicas. Não representa arquitetura técnica, herança automática de permissões ou uma unidade como proprietária de contas.

## Diagrama

Setas contínuas mostram a estrutura organizacional; tracejadas mostram vínculo da conta ou alcance de acesso, conforme rótulo. **[V]** indica diretriz Validada; **[?]** indica Pendente. Vários clientes/unidades estão representados por um único nó para legibilidade, não como limite de quantidade.

```mermaid
flowchart TB
    S["[V] Estúdio de tecnologia<br/>Administração global"]
    I["[V] Instituições<br/>Ex.: empresa de engenharia"]
    C["[V] Clientes de cada instituição<br/>Proprietários dos centros de armazenamento"]
    U["[V] Unidades de armazenamento do cliente<br/>Uma ou várias, conforme limite configurado"]
    S -->|"Somente o estúdio cadastra instituições"| I
    I -->|"Seus clientes; cadastro por instituição ou estúdio"| C
    C -->|"Unidades cadastradas por instituição ou estúdio"| U

    US["[V] Usuários do estúdio<br/>Conta própria e ações rastreáveis"]
    UI["[V] Usuários da instituição<br/>Conta própria e ações rastreáveis"]
    G["[V] Gestor do cliente<br/>Acesso funcional total nas unidades atribuídas"]
    O["[V] Colaborador do cliente<br/>Acesso funcional conforme permissões"]
    S -.->|"Contas do estúdio"| US
    I -.->|"Contas da instituição"| UI
    C -.->|"Usuários do cliente"| G
    C -.->|"Usuários do cliente"| O

    US -.->|"Acessam instituições"| I
    US -.->|"Acessam clientes das instituições"| C
    UI -.->|"Acessam somente seus clientes"| C
    G -.->|"Somente unidades atribuídas por instituição ou estúdio"| U
    O -.->|"Somente unidades atribuídas por instituição ou estúdio"| U

    P["[V] Um conjunto de permissões por usuário<br/>Igual em todas as suas unidades autorizadas<br/>Não concede acesso a novas unidades"]
    G -.->|"Ajusta permissões funcionais dos demais usuários"| P
    P -.->|"Restringe funcionalidades"| O
    Q["[?] Gestor e usuário com unidades diferentes:<br/>alcance da delegação ainda a definir — Q-006"]
    Q -.-> P

    classDef organizacao fill:#e7f4e8,stroke:#28643c,color:#173521;
    classDef usuario fill:#e8efff,stroke:#4566a0,color:#182d52;
    classDef pendente fill:#fff3d6,stroke:#9b7018,color:#4c3509;
    class S,I,C,U organizacao;
    class US,UI,G,O,P usuario;
    class Q pendente;
```

## Quem administra o quê

Resumo das decisões, sem ampliar permissões por inferência. “Instituição” sempre significa seus próprios clientes; “estúdio”, alcance global confirmado.

| Ação | Estúdio | Instituição | Gestor do cliente |
|---|---|---|---|
| Cadastrar instituição | Sim | Não | Não |
| Cadastrar cliente | Sim | Sim, seus clientes | Não |
| Cadastrar usuários/unidades do cliente | Sim | Sim, seus clientes | Não |
| Atribuir unidades e classificar gestor | Sim | Sim, seus clientes | Não |
| Ativar/inativar cliente ou seus usuários | Sim | Sim, seus clientes | Não |
| Ajustar permissões funcionais | Sim | Sim, seus clientes | Sim, dentro do alcance ainda detalhado em Q-006 |
| Operar funcionalidades de grãos | Equivalência funcional ao gestor | Equivalência funcional ao gestor nos seus clientes | Acesso total apenas nas unidades atribuídas |

O colaborador opera nas unidades atribuídas conforme suas permissões; não se presume poder administrativo. Cadastro não implica autorização para excluir usuários/unidades ou alterar limites. Administração das contas do próprio estúdio/instituição continua em Q-029.

## Condições de acesso que não podem ser perdidas no desenho

- **SRC-052:** um cliente pode ter uma ou várias unidades, cada qual com operação independente. Sem estoque compartilhado nem transferência entre unidades no piloto. Acesso do mesmo usuário a várias unidades não une seus saldos; reutilização de cadastros ainda pendente.

- Usuário do cliente precisa de **cliente ativo + usuário ativo + unidade atribuída + permissão para a ação**. Isso vale também para gestor; “total” não significa todas as unidades.
- Cliente inativo bloqueia login e ações dos seus usuários, inclusive sessões abertas. Instituição/estúdio ainda podem entrar com conta própria para administração/suporte; não presumir autorização para movimentar grãos nesse estado (Q-035).
- Reativação preserva configurações e não reativa usuários individualmente inativos.
- Estúdio/instituição acessam com identidade própria, não usando credenciais do gestor. Equivalência funcional ao gestor não elimina seus poderes administrativos exclusivos.
- Cada usuário tem uma sessão ativa. Em novo dispositivo: confirmar encerra a anterior; cancelar preserva a anterior e não efetiva a nova entrada.
- Limites de usuários e unidades são dimensões confirmadas. Contagem de inativos e comportamento ao atingir o limite estão pendentes (Q-011); automação de planos/pagamentos não é parte deste diagrama operacional da V1.
- **Produtor e comprador são atores/cadastros do negócio, não níveis desta hierarquia.** Não foi aprovado acesso próprio ao app para eles; produtor não é o cliente contratante da instituição.

## Rastreabilidade e revisão

| Tema | Fontes / perguntas |
|---|---|
| Hierarquia e acesso com conta própria | SRC-007 a SRC-010, SRC-013, SRC-024 |
| Unidades, administração exclusiva e papel do gestor | SRC-026, SRC-033/SRC-034; Q-006/Q-022/Q-029 |
| Conjunto funcional comum às unidades | SRC-035; Q-006 |
| Ativação, suporte e preservação | SRC-028 a SRC-034; Q-035 |
| Sessão única com confirmação | SRC-011/SRC-012; Q-010 respondida |
| Limites sem definição financeira no desenho | SRC-034/SRC-040/SRC-041; Q-011/Q-041 |

**Revisão solicitada:** validar se a representação comunica corretamente os níveis e responsabilidades. Autorrevisão realizada, sem revisor independente; este documento não resolve a matriz funcional detalhada.

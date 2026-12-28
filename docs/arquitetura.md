# Arquitetura

Visão do sistema inteiro. Os detalhes internos ficam em cada repositório:

- [Diagrama entidade-relacionamento](https://github.com/SINAN-UFSM/sinan-backend/blob/main/docs/database/database.md) do banco
- [Diagrama de contêineres](https://github.com/SINAN-UFSM/sinan-backend/blob/main/docs/assets/c2_model.png) do backend
- [Contrato da API](https://github.com/SINAN-UFSM/sinan-backend/tree/main/docs/api) (OpenAPI)

## Contexto

```mermaid
flowchart LR
    pessoa(["👤 user ou admin"])
    subgraph web["SINAN Web"]
        front["Frontend<br/>Next.js"]
        nginx["nginx<br/>HTTPS"]
        api["API<br/>Express"]
        db[("PostgreSQL")]
    end
    oficial["SINAN oficial"]

    pessoa -->|navegador| front
    front -->|"/api/v1"| nginx
    nginx --> api
    api --> db
    api -.->|"não existe (P10)"| oficial
```

- O navegador só fala com o frontend, que repassa as chamadas de `/api/v1` para a API.
- A API é publicada em um servidor a cada mudança na `main`, com HTTPS no nginx. O repositório do frontend não tem configuração de publicação, então o HTTPS entre o navegador e o frontend ainda precisa ser confirmado.
- Não há integração com outros sistemas.

## Criação de uma notificação

Fluxo previsto pelo contrato da API:

```mermaid
sequenceDiagram
    actor P as Pessoa
    participant F as Frontend
    participant A as API
    participant B as PostgreSQL

    P->>F: Escolhe o paciente e preenche a ficha
    F->>F: Confere os campos obrigatórios
    opt Paciente novo
        F->>A: POST /patients
        A->>B: Grava o paciente
        A-->>F: Identificador do paciente
    end
    F->>A: POST /notifications
    A->>A: Verifica o token e valida a ficha do agravo
    A->>B: Busca o paciente
    B-->>A: Dados atuais do paciente
    A->>B: Grava, em uma só transação, a notificação<br/>(com a cópia dos dados do paciente) e a ficha
    A-->>F: Notificação criada
    F-->>P: Confirmação
```

**Diferenças atuais que impedem esse fluxo:**

- O frontend envia os campos em outro formato (`notification_type_slug`, `form_data`) do que a API espera (`notificationTypeSlug`, `specificFields`).
- Os campos dentro da ficha também diferem, até no botulismo: o frontend usa nomes como `dt_death` e inclui os dados do paciente; a API espera `dtDeath` e recusa campos que não conhece. É preciso converter os nomes e retirar os dados do paciente.
- A API só conhece a ficha de botulismo ([sinan-backend#17](https://github.com/SINAN-UFSM/sinan-backend/issues/17)).
- O paciente novo é gravado antes da notificação. Se a notificação falhar, ele continua cadastrado.

## Situações da notificação

O frontend e a API usam conjuntos diferentes, e nenhum foi validado ([P05](pendencias.md#p05-situações-da-notificação)).

**No frontend**, a situação representa o andamento do caso:

```mermaid
stateDiagram-v2
    state "Pendente (pending)" as pending
    state "Em análise (in_review)" as in_review
    state "Resolvida (resolved)" as resolved

    [*] --> pending
    pending --> in_review: Enviar para análise
    in_review --> resolved: Finalizar
    in_review --> pending: Voltar para pendente
    resolved --> in_review: Reabrir
```

O formulário também permite criar a notificação já em qualquer uma das três situações.

**Na API**, ela indica só se o registro existe ou foi excluído:

```mermaid
stateDiagram-v2
    state "Ativa (ACTIVE)" as ativa
    state "Excluída (DELETED)" as excluida

    [*] --> ativa: Criar
    ativa --> excluida: Excluir
```

A API aceita qualquer texto como situação, mas só devolve notificações `ACTIVE`. Gravar nela uma situação do frontend, como `pending`, faria a notificação sumir das consultas.

Além dos valores, a chamada é diferente: o frontend usa `PATCH /notifications/{id}/status`, que não existe na API. Ela só oferece `PATCH /notifications/{id}`, que exige também o `notificationTypeSlug`. Definir as situações, portanto, não basta para ligar os dois.

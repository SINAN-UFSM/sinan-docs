# Arquitetura

Visão do sistema inteiro. Os detalhes internos ficam em cada repositório:

- [Diagrama entidade-relacionamento](https://github.com/SINAN-UFSM/sinan-backend/blob/main/docs/database/database.md) do banco
- [Diagrama de contêineres](https://github.com/SINAN-UFSM/sinan-backend/blob/main/docs/assets/c2_model.png) do backend
- [Contrato da API](https://github.com/SINAN-UFSM/sinan-backend/tree/main/docs/api) (OpenAPI)

## Partes do sistema

```mermaid
---
title: Partes do SINAN Web
config:
  flowchart:
    rankSpacing: 35
---
flowchart TB
    pessoa(["👤 user ou admin"])
    front["<b>Frontend</b><br/>Next.js<br/>Telas e formulários"]
    subgraph servidor["Servidor da API (Docker)"]
        direction LR
        nginx["<b>nginx</b><br/>Entrada HTTPS"]
        api["<b>API</b><br/>Express<br/>Regras e validação"]
        db[("<b>Banco</b><br/>PostgreSQL")]
        nginx -->|HTTP| api
        api -->|SQL| db
    end
    pessoa -->|"acessa pelo navegador"| front
    front -->|"repassa as chamadas<br/>de /api/v1"| servidor
```

- O navegador só fala com o frontend, que repassa as chamadas de `/api/v1` para a API.
- A API é publicada em um servidor a cada mudança na `main`, com HTTPS no nginx. O repositório do frontend não tem configuração de publicação, então o HTTPS entre o navegador e o frontend ainda precisa ser confirmado.
- Não há integração com outros sistemas, nem com o SINAN oficial ([P10](pendencias.md#p10-relação-com-o-sinan-oficial)).

## Criação de uma notificação

Fluxo previsto pelo contrato da API. Os passos 2 a 4 só acontecem quando o paciente é novo. Em toda chamada, a API verifica primeiro o token de acesso.

```mermaid
---
title: Criação de uma notificação
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    actor P as Pessoa
    participant F as Frontend
    participant A as API
    participant B as Banco

    P->>F: Preenche a ficha e envia
    Note over F: Confere os campos<br/>obrigatórios
    opt Paciente novo
        F->>A: POST /patients
        Note over A: Valida CPF, cartão<br/>SUS e nascimento
        A->>B: Grava o paciente
        A-->>F: Identificador do paciente
    end
    F->>A: POST /notifications
    Note over A: Valida a ficha<br/>do agravo
    A->>B: Busca o paciente
    B-->>A: Dados atuais do paciente
    A->>B: Grava a notificação e a ficha
    Note over A,B: Uma só transação, com a cópia<br/>dos dados do paciente
    A-->>F: Notificação criada
    F-->>P: Confirmação
```

**Diferenças atuais que impedem esse fluxo:**

- O frontend envia os campos em outro formato (`notification_type_slug`, `form_data`) do que a API espera (`notificationTypeSlug`, `specificFields`).
- Os campos dentro da ficha também diferem, até no botulismo: o frontend usa nomes como `dt_death` e inclui os dados do paciente; a API espera `dtDeath` e recusa campos que não conhece. É preciso converter os nomes e retirar os dados do paciente.
- A API só conhece a ficha de botulismo ([sinan-backend#17](https://github.com/SINAN-UFSM/sinan-backend/issues/17)).
- O paciente novo é gravado antes da notificação (passo 3). Se ela falhar depois disso, ele continua cadastrado.

## Situações da notificação

O frontend e a API usam conjuntos diferentes, e nenhum foi validado ([P05](pendencias.md#p05-situações-da-notificação)).

**No frontend**, a situação representa o andamento do caso:

```mermaid
---
title: Situações no frontend
config:
  state:
    rankSpacing: 35
---
stateDiagram-v2
    direction LR
    state "Pendente<br/>pending" as pending
    state "Em análise<br/>in_review" as in_review
    state "Resolvida<br/>resolved" as resolved

    [*] --> pending
    pending --> in_review: Enviar para análise
    in_review --> pending: Voltar para pendente
    in_review --> resolved: Finalizar
    resolved --> in_review: Reabrir
```

O formulário também permite criar a notificação já em qualquer uma das três situações.

**Na API**, ela indica só se o registro existe ou foi excluído:

```mermaid
---
title: Situações na API
---
stateDiagram-v2
    direction LR
    state "Ativa<br/>ACTIVE" as ativa
    state "Excluída<br/>DELETED" as excluida

    [*] --> ativa: Criar
    ativa --> excluida: Excluir
```

A API aceita qualquer texto como situação, mas só devolve notificações `ACTIVE`. Gravar nela uma situação do frontend, como `pending`, faria a notificação sumir das consultas.

Além dos valores, a chamada é diferente: o frontend usa `PATCH /notifications/{id}/status`, que não existe na API. Ela só oferece `PATCH /notifications/{id}`, que exige também o `notificationTypeSlug`. Definir as situações, portanto, não basta para ligar os dois.

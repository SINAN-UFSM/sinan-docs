# Casos de uso

## Diagrama geral

O diagrama mostra o que cada papel já consegue fazer hoje:

- **Linha:** o papel tem acesso a todos os casos do grupo.
- **Seta "herda":** o `admin` pode tudo o que o `user` pode, além de cadastrar usuários e de editar e desativar pacientes e unidades.
- **❓ e borda tracejada:** o `user` tem o acesso, mas falta os preceptores decidirem se deve mantê-lo.

```mermaid
---
title: Casos de uso do SINAN Web
---
flowchart RL
    admin(["👤 admin"])
    user(["👤 user"])

    subgraph acesso["Acesso"]
        uc01(["UC01 Entrar e sair"])
    end
    subgraph notificacoes["Notificações"]
        direction TB
        uc02(["UC02 Registrar"])
        uc03(["UC03 Consultar"])
        uc04(["UC04 Mudar a situação ❓"]):::decidir
        uc02 ~~~ uc03 ~~~ uc04
    end
    subgraph pacientes["Pacientes"]
        direction TB
        uc05(["UC05 Consultar"])
        uc06(["UC06 Cadastrar ❓"]):::decidir
        uc05 ~~~ uc06
    end
    subgraph unidades["Unidades"]
        direction TB
        uc07(["UC07 Consultar"])
        uc08(["UC08 Cadastrar ❓"]):::decidir
        uc07 ~~~ uc08
    end
    subgraph acompanhamento["Acompanhamento"]
        direction TB
        uc10(["UC10 Ver o painel"])
        uc11(["UC11 Ver relatórios ❓"]):::decidir
        uc10 ~~~ uc11
    end
    subgraph usuarios["Usuários"]
        uc09(["UC09 Cadastrar"])
    end
    subgraph manutencao["Editar e desativar"]
        direction TB
        uc12(["UC12 Pacientes"])
        uc13(["UC13 Unidades"])
        uc12 ~~~ uc13
    end

    admin -->|herda| user
    user --- acesso
    user --- notificacoes
    user --- pacientes
    user --- unidades
    user --- acompanhamento
    admin ---- usuarios
    admin ---- manutencao

    classDef decidir stroke:#d97706,stroke-width:3px,stroke-dasharray:6 4
```

O UC06 também acontece dentro do UC02, quando o paciente ainda não está cadastrado (em UML, o UC06 *estende* o UC02). Falta definir quem são as pessoas por trás de cada papel ([P01](pendencias.md#p01-perfis-de-acesso)).

A seguir, os casos que têm regras próprias. As consultas (UC03, UC05, UC07, UC10 e UC11) estão em [Requisitos](requisitos.md).

## UC01 Entrar e sair

- **Quem:** `user` e `admin`.
- **Antes:** a pessoa já foi cadastrada por um administrador. Não há autocadastro.
- **Fluxo:**
  1. Informa e-mail e senha.
  2. O sistema abre a página que ela tentava acessar ou o painel.
  3. Ao sair, a sessão é apagada do navegador na hora, e o sistema pede à API que cancele a renovação.
- **Se algo falha:** com e-mail ou senha errados, o sistema mostra um erro sem dizer qual dos dois está incorreto.
- **Limitação atual:** a saída não espera a resposta da API. Se o pedido falhar, o sistema tenta mais duas vezes e, sem confirmação, avisa na tela de login que a sessão pode continuar ativa no servidor. Mesmo quando dá certo, o token de acesso já emitido vale até expirar, em no máximo 15 minutos.
- **Em aberto:** duração da sessão ([P19](pendencias.md#p19-sessão-govbr-e-termos-de-uso)) e recuperação de senha ([P13](pendencias.md#p13-ciclo-de-vida-dos-usuários)).

## UC02 Registrar notificação

- **Quem:** `user` e `admin`.
- **Antes:** existe ao menos uma unidade ativa.
- **Fluxo:**
  1. Busca um paciente cadastrado ou preenche os dados de um novo (UC06).
  2. Escolhe a unidade notificadora, o agravo e a situação inicial.
  3. Informa a data da notificação, que já vem com o dia atual, e a data da ocorrência.
  4. Preenche a ficha do agravo. Nome, CPF, nascimento e cartão SUS são copiados do paciente quando a ficha tem esses campos. Em parte das fichas, a data da notificação e o nome, a UF e o município da unidade também já vêm preenchidos. Tudo isso pode ser alterado na ficha.
  5. Envia. O sistema confere os campos obrigatórios e registra a notificação.
- **Se algo falha:** o sistema aponta os campos com problema e mantém o que foi preenchido. Se a pessoa tenta sair com a ficha preenchida em parte, ele pede confirmação.
- **Depois:** a notificação guarda uma cópia dos dados do paciente (RN02).
- **Limitação atual:** o fluxo completo só funciona com dados de exemplo (RF11).
- **Em aberto:** [P02](pendencias.md#p02-cadastro-de-paciente-durante-a-notificação), [P04](pendencias.md#p04-acesso-a-dados-de-outras-unidades), [P05](pendencias.md#p05-situações-da-notificação), [P06](pendencias.md#p06-conferência-das-fichas), [P09](pendencias.md#p09-dados-do-cadastro-de-paciente), [P17](pendencias.md#p17-respostas-em-branco-e-valores-pré-selecionados) e [P18](pendencias.md#p18-registros-que-não-são-de-um-só-paciente).

## UC04 Mudar a situação da notificação

- **Quem:** hoje, `user` e `admin`. Falta decidir se o `user` deve poder ([P03](pendencias.md#p03-edição-e-exclusão-de-notificações)).
- **Fluxo:**
  1. Abre a notificação.
  2. Escolhe uma das ações disponíveis: enviar para análise, finalizar, voltar para pendente ou reabrir.
- **Limitação atual:** só funciona com dados de exemplo. O [diagrama de situações](arquitetura.md#situações-da-notificação) mostra a diferença entre o frontend e a API.

## UC06 Cadastrar paciente

- **Quem:** hoje, `user` e `admin`. Falta decidir se o `user` deve poder ([P02](pendencias.md#p02-cadastro-de-paciente-durante-a-notificação)).
- **Fluxo:**
  1. Preenche os dez campos obrigatórios (RN04).
  2. O sistema valida CPF, cartão SUS e data de nascimento e cadastra o paciente.
- **Se algo falha:** um CPF ou cartão SUS já cadastrado é recusado, mas a API ainda responde com um erro genérico.
- **Em aberto:** quem não tem CPF ou cartão SUS não pode ser cadastrado ([P08](pendencias.md#p08-paciente-sem-cpf-ou-cartão-sus)).

## UC08 Cadastrar unidade

- **Quem:** hoje, `user` e `admin`. Falta decidir se o `user` deve poder ([P01](pendencias.md#p01-perfis-de-acesso)).
- **Fluxo:** informa nome, cidade e estado. A unidade fica ativa e disponível para notificações.
- **Em aberto:** identificação oficial da unidade ([P14](pendencias.md#p14-cadastro-de-unidades)).

## UC09 Cadastrar usuário

- **Quem:** só `admin`.
- **Fluxo:**
  1. Informa nome, e-mail, senha, papel e unidade.
  2. O sistema cria a conta. A senha precisa ser repassada à pessoa por fora do sistema.
- **Se algo falha:** um e-mail já usado ou uma senha fraca (RN09) é recusado, com a explicação na tela.

## UC12 Editar ou desativar paciente

- **Quem:** só `admin` na interface. A API ainda aceita as duas ações de qualquer usuário logado ([sinan-backend#18](https://github.com/SINAN-UFSM/sinan-backend/issues/18)).
- **Fluxo:**
  1. Abre o paciente.
  2. Para editar, altera os dados do cadastro e salva. As notificações já registradas não mudam (RN02).
  3. Para desativar, confirma em um aviso. O paciente sai da lista e da busca e deixa de ser oferecido em novas notificações. As já registradas são mantidas.
- **Se algo falha:** um CPF ou cartão SUS de outro paciente é recusado, mas a API ainda responde com um erro genérico ([sinan-backend#28](https://github.com/SINAN-UFSM/sinan-backend/issues/28)).
- **Limitação atual:** não há como reativar o paciente nem cadastrar outro com o mesmo CPF ou cartão SUS. Pelo endereço direto, a página dele ainda abre, sem indicar que está inativo.

## UC13 Editar ou desativar unidade

- **Quem:** só `admin` na interface, com a mesma ressalva do UC12 sobre a API.
- **Fluxo:**
  1. Abre a unidade.
  2. Para editar, altera nome, cidade ou estado e salva.
  3. Para desativar, confirma em um aviso. A unidade continua na lista, como inativa, e deixa de ser oferecida em novas notificações e no cadastro de usuários. As notificações já registradas são mantidas.
- **Limitação atual:** não há como reativar a unidade.

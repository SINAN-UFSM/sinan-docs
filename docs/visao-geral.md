# Visão geral

## Contexto

O SINAN é o sistema nacional usado para registrar e acompanhar doenças e agravos de notificação compulsória. O SINAN Web é uma reimplementação desse sistema para o navegador, desenvolvida na UFSM. A logo do projeto traz as marcas do SUS, da UFSM, do PET-Saúde Digital e da Engenharia de Computação.

Os preceptores coordenam o projeto e decidem as regras de negócio.

## Objetivo

Permitir que profissionais de saúde registrem notificações de agravos pela web, associadas a um paciente e a uma unidade de saúde, e acompanhem esses registros.

Este objetivo foi deduzido do código e dos READMEs. Não há proposta, ata ou termo de abertura nos repositórios ([P16](pendencias.md#p16-documentos-do-projeto)).

## Escopo atual

**Já existe, no todo ou em parte:**

- login e cadastro de usuários por um administrador;
- cadastro, consulta, edição e desativação de unidades de saúde e de pacientes;
- formulários de notificação para 55 fichas;
- painel e relatórios, por enquanto só com dados de exemplo.

**Ainda não funciona de ponta a ponta:** a notificação. O frontend tem 55 fichas, mas a API aceita só a de botulismo, e o formato dos dados difere entre os dois. Os detalhes estão em [Requisitos](requisitos.md).

**Fora do escopo ou não definido:**

- troca de dados com o SINAN oficial ([P10](pendencias.md#p10-relação-com-o-sinan-oficial));
- uso com dados reais de pacientes ([P11](pendencias.md#p11-dados-reais-e-lgpd)).

## Glossário

| Termo | Significado neste projeto |
|---|---|
| **Agravo** | Doença ou evento de saúde que pode ser notificado, como botulismo ou acidente de trabalho |
| **Notificação** | Registro de um agravo em um paciente, feito por uma unidade em uma data |
| **Ficha** | Formulário de um agravo, com os campos específicos dele. No código, é uma *definition* no frontend e uma tabela `notifications_<agravo>` no backend |
| **Unidade notificadora** | Unidade de saúde à qual a notificação é associada |
| **Data da ocorrência** | Quando o agravo ocorreu |
| **Data da notificação** | Quando o registro foi feito |
| **Papel** | Conjunto de permissões de um usuário. Hoje existem `admin` e `user` |
| **Preceptores** | Quem coordena o projeto e decide as regras |
| **Cópia histórica** (*snapshot*) | Dados do paciente copiados para a notificação quando ela é criada. Mudanças posteriores no cadastro não os alteram |
| **Mocks** | Dados de exemplo do frontend, usados para desenvolver sem a API |
| **Slug** | Identificador de um agravo no código, como `botulism` |

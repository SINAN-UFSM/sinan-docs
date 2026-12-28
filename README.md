<img src="images/SINAN.png" alt="Logo do SINAN Web" width="320">

# Documentação do SINAN Web

O SINAN Web é uma reimplementação web do Sistema de Informação de Agravos de Notificação (SINAN), desenvolvida na UFSM. Este repositório reúne o que vale para o projeto inteiro: escopo, requisitos, papéis, casos de uso e arquitetura.

> **Primeira versão, ainda não validada pelos preceptores.** Ela descreve o que o código fazia em 27/12/2026. O fato de algo estar implementado não significa que tenha sido aprovado. O que falta decidir está em [Pendências](docs/pendencias.md).

## Por onde começar

| Documento | O que responde |
|---|---|
| [Visão geral](docs/visao-geral.md) | O que é o projeto, o que ele cobre hoje e o que significam os termos |
| [Requisitos](docs/requisitos.md) | O que o sistema deve fazer e em que estado está cada item |
| [Papéis e permissões](docs/papeis-e-permissoes.md) | O que `user` e `admin` podem fazer |
| [Casos de uso](docs/casos-de-uso.md) | Como as pessoas usam o sistema |
| [Arquitetura](docs/arquitetura.md) | Como as partes se conectam e como uma notificação é gravada |
| [Pendências](docs/pendencias.md) | O que os preceptores precisam decidir |

## Outros repositórios

- [sinan-frontend](https://github.com/SINAN-UFSM/sinan-frontend): interface web. As regras de contribuição estão no [`CONTRIBUTING.md`](https://github.com/SINAN-UFSM/sinan-frontend/blob/main/CONTRIBUTING.md) dele.
- [sinan-backend](https://github.com/SINAN-UFSM/sinan-backend): API e banco de dados. O contrato da API está em [`docs/api`](https://github.com/SINAN-UFSM/sinan-backend/tree/main/docs/api).

Detalhes que só interessam a um dos projetos ficam no repositório dele, para não haver duas versões da mesma informação.

## Como manter

- **Surgiu uma dúvida de regra:** registre em [Pendências](docs/pendencias.md) antes de implementar.
- **Os preceptores decidiram:** preencha a decisão e a data na pendência e atualize os documentos afetados.
- **Um PR mudou o comportamento do sistema:** atualize o requisito, a permissão ou o caso de uso correspondente.
- **Diagramas:** são escritos em [Mermaid](https://mermaid.js.org/), dentro dos próprios arquivos, e o GitHub os exibe automaticamente. Ao criar ou alterar um:
  - dê um título e explique no texto o que linhas, cores e símbolos significam, como recomenda o [C4 model](https://c4model.com/diagrams/notation);
  - mostre só o que existe; o que falta vai para o texto ou para as pendências;
  - agrupe os elementos em vez de ligar todos com todos;
  - não use só a cor para diferenciar algo, e confira os temas claro e escuro na página do GitHub, que pode organizar os elementos de um jeito diferente do editor;
  - deixe livre o canto inferior direito, onde o GitHub põe os botões de zoom.
- **Códigos (`RF01`, `RN01`, `P01`):** não são reaproveitados nem renumerados, para que possam ser citados em issues e PRs.

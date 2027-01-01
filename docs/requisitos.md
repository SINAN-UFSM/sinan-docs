# Requisitos

Levantados a partir do código da `main` dos dois repositórios em 27/12/2026 e revisados em 01/01/2027 (frontend `b1cdcdb`, backend `bb58b57`). **Nenhum foi validado pelos preceptores ainda.**

| Situação | Significado |
|---|---|
| ✅ Implementado | Funciona com a interface ligada à API |
| 🟡 Parcial | Existe só em um dos lados, só com dados de exemplo ou com limitações |
| ❔ A confirmar | Não existe ou depende de uma decisão |

## Requisitos funcionais

### Acesso e usuários

| Código | O sistema deve permitir | Situação | Observações |
|---|---|---|---|
| RF01 | Entrar com e-mail e senha | ✅ | |
| RF02 | Manter a sessão ativa durante o uso e sair | 🟡 | A renovação é automática. A saída apaga a sessão no navegador e tenta cancelá-la no servidor, com aviso se não conseguir confirmar ([UC01](casos-de-uso.md#uc01-entrar-e-sair)) |
| RF03 | Cadastrar usuários, com papel e unidade | ✅ | Só `admin` |
| RF04 | Editar e excluir usuários | 🟡 | Só na API, sem tela. [P13](pendencias.md#p13-ciclo-de-vida-dos-usuários) |
| RF05 | Listar usuários | ❔ | Não há tela nem endpoint |
| RF06 | Recuperar a senha | ❔ | [P13](pendencias.md#p13-ciclo-de-vida-dos-usuários) |

### Unidades e pacientes

| Código | O sistema deve permitir | Situação | Observações |
|---|---|---|---|
| RF07 | Listar, consultar e cadastrar unidades | ✅ | [P14](pendencias.md#p14-cadastro-de-unidades) |
| RF08 | Editar e desativar unidades | ✅ | Na interface, só `admin`. Não há como reativar ([UC13](casos-de-uso.md#uc13-editar-ou-desativar-unidade)) |
| RF09 | Listar, buscar, consultar e cadastrar pacientes | ✅ | A busca só existe no formulário de notificação; a lista de pacientes não tem. Com a API, ela diferencia acentos ([sinan-backend#27](https://github.com/SINAN-UFSM/sinan-backend/issues/27)). [P08](pendencias.md#p08-paciente-sem-cpf-ou-cartão-sus) |
| RF10 | Editar e desativar pacientes | ✅ | Na interface, só `admin`. Não há como reativar ([UC12](casos-de-uso.md#uc12-editar-ou-desativar-paciente)) |

### Notificações

| Código | O sistema deve permitir | Situação | Observações |
|---|---|---|---|
| RF11 | Registrar uma notificação com a ficha do agravo | 🟡 | 55 fichas no frontend e só botulismo na API; o envio à API ainda não funciona. [P07](pendencias.md#p07-agravos-do-escopo) |
| RF12 | Cadastrar um paciente durante a notificação | 🟡 | O paciente é gravado, mas o envio da notificação falha com a API real. [P02](pendencias.md#p02-cadastro-de-paciente-durante-a-notificação) |
| RF13 | Listar e consultar notificações | 🟡 | A API lista e filtra; as telas ainda não seguem o formato dela |
| RF14 | Mudar a situação de uma notificação | 🟡 | Só com dados de exemplo. [P05](pendencias.md#p05-situações-da-notificação) |
| RF15 | Editar e excluir notificações | 🟡 | Só na API, sem tela. Nela, alterar os campos da ficha falha ([sinan-backend#23](https://github.com/SINAN-UFSM/sinan-backend/issues/23)). [P03](pendencias.md#p03-edição-e-exclusão-de-notificações) |

### Acompanhamento

| Código | O sistema deve permitir | Situação | Observações |
|---|---|---|---|
| RF16 | Ver um painel com totais, evolução mensal e mapa | 🟡 | Não há endpoint para os totais. [P15](pendencias.md#p15-painel-e-relatórios) |
| RF17 | Consultar relatórios | 🟡 | Três totais de exemplo, sem endpoint. [P15](pendencias.md#p15-painel-e-relatórios) |
| RF18 | Alterar configurações | ❔ | A tela existe, mas está vazia |
| RF19 | Trocar dados com o SINAN oficial | ❔ | [P10](pendencias.md#p10-relação-com-o-sinan-oficial) |

## Regras de negócio

| Código | Regra em vigor no código | Onde é aplicada |
|---|---|---|
| RN01 | Toda notificação tem um paciente, uma unidade, um agravo, uma data de notificação e uma data de ocorrência | Frontend e API |
| RN02 | A notificação guarda uma cópia dos dados do paciente feita na criação; editar o cadastro depois não a altera | API |
| RN03 | O agravo de uma notificação não pode ser trocado depois da criação | API |
| RN04 | O cadastro de paciente exige nome, CPF, cartão SUS, data e cidade de nascimento, telefone, gênero, raça/cor, escolaridade e endereço | Frontend e API |
| RN05 | CPF e cartão SUS precisam ser válidos e não podem se repetir entre pacientes | Frontend (validade) e API |
| RN06 | A data de nascimento não pode ser futura nem ter mais de 120 anos | Frontend e API |
| RN07 | Campos da ficha podem se tornar obrigatórios conforme outra resposta, como a data do óbito | Frontend. A API só tem uma regra desse tipo: no botulismo, a data da internação quando houve hospitalização |
| RN08 | Só `admin` cadastra usuários e altera nome, papel ou unidade de alguém | Frontend (cadastro) e API |
| RN09 | A senha tem ao menos 8 caracteres, com maiúscula, minúscula, número e símbolo | Frontend e API |
| RN10 | Excluir unidade, paciente ou notificação apenas a desativa; excluir usuário apaga o registro | API |
| RN11 | As datas da notificação e da ocorrência não podem ser futuras, e a ocorrência não pode ser posterior à notificação | Frontend |

As regras de preenchimento de cada ficha ainda precisam ser conferidas com as fichas oficiais ([P06](pendencias.md#p06-conferência-das-fichas) e [P17](pendencias.md#p17-respostas-em-branco-e-valores-pré-selecionados)).

## Requisitos não funcionais

| Código | Requisito | Situação | Observações |
|---|---|---|---|
| RNF01 | Usar HTTPS em produção | 🟡 | Configurado na entrada da API. Falta confirmar no acesso ao frontend e no endereço da API que ele usa (`API_URL`) |
| RNF02 | Guardar senhas só como hash | ✅ | bcrypt |
| RNF03 | Limitar a duração da sessão | 🟡 | Há prazos técnicos, mas nenhum limite de inatividade definido. [P19](pendencias.md#p19-sessão-govbr-e-termos-de-uso) |
| RNF04 | Restringir cada ação ao papel do usuário | 🟡 | [Papéis e permissões](papeis-e-permissoes.md) |
| RNF05 | Interface em português do Brasil | 🟡 | Algumas mensagens da API aparecem em inglês |
| RNF06 | Verificar tipos, estilo e build em cada PR | ✅ | Não há testes automatizados |
| RNF07 | Registrar quem criou, consultou ou alterou cada dado | ❔ | [P12](pendencias.md#p12-registro-de-autoria-e-acesso) |
| RNF08 | Tratar dados pessoais de saúde conforme a LGPD | ❔ | [P11](pendencias.md#p11-dados-reais-e-lgpd) |
| RNF09 | Ter cópia de segurança do banco e recuperação | ❔ | Nada configurado nos repositórios. [P11](pendencias.md#p11-dados-reais-e-lgpd) |
| RNF10 | Atender a critérios de acessibilidade | ❔ | Nenhum critério definido |
| RNF11 | Funcionar em celular e tablet | ❔ | Parte das telas já se adapta. [P21](pendencias.md#p21-uso-em-celular-e-tablet) |

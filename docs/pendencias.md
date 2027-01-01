# Pendências para os preceptores

Decisões que a equipe de desenvolvimento não deve tomar sozinha. "Hoje" descreve o comportamento do código em 01/01/2027, não uma regra aprovada.

**Para responder:** preencha a linha **Decisão** com a escolha e a data.

## Por onde começar

Estas travam trabalho em andamento:

1. [P01](#p01-perfis-de-acesso) a [P04](#p04-acesso-a-dados-de-outras-unidades): quem pode fazer o quê. Bloqueiam o [PR #150 do frontend](https://github.com/SINAN-UFSM/sinan-frontend/pull/150) e a [issue #18 do backend](https://github.com/SINAN-UFSM/sinan-backend/issues/18).
2. [P05](#p05-situações-da-notificação): situações da notificação. Bloqueia a integração das notificações com a API e o [PR #195 do frontend](https://github.com/SINAN-UFSM/sinan-frontend/pull/195).
3. [P06](#p06-conferência-das-fichas), [P07](#p07-agravos-do-escopo), [P17](#p17-respostas-em-branco-e-valores-pré-selecionados) e [P18](#p18-registros-que-não-são-de-um-só-paciente): fichas. Convém resolver antes de criar as tabelas dos demais agravos ([issue #17 do backend](https://github.com/SINAN-UFSM/sinan-backend/issues/17)).
4. [P11](#p11-dados-reais-e-lgpd): precisa de resposta antes de qualquer uso com dados reais.
5. [P22](#p22-marcas-oficiais-na-tela-de-login): marcas oficiais no login. Bloqueia o [PR #190 do frontend](https://github.com/SINAN-UFSM/sinan-frontend/pull/190).

## Acesso

### P01 Perfis de acesso

- **Pergunta:** quem são as pessoas que vão usar o sistema, e dois papéis bastam? Quem será `admin`, e de quais unidades ele pode cadastrar usuários?
- **Hoje:** existem `admin` e `user`, sem definição de quem ocupa cada um. Qualquer `admin` cadastra usuários, inclusive outros `admin`, em qualquer unidade. A [tabela de permissões](papeis-e-permissoes.md) mostra o que o `user` consegue fazer.
- **Opções:** manter os dois papéis e aprovar ou corrigir a lista do frontend; ou criar perfis próprios, como notificador, vigilância e gestor da unidade.
- **Impacto:** menu, telas e regras da API.
- **Decisão:** _pendente_

### P02 Cadastro de paciente durante a notificação

- **Pergunta:** quem tem o papel `user` pode cadastrar um paciente novo ao registrar uma notificação?
- **Hoje:** pode. A lista de permissões do frontend não dá ao `user` o cadastro de pacientes, mas o formulário de notificação o permite ([issue #142 do frontend](https://github.com/SINAN-UFSM/sinan-frontend/issues/142)).
- **Opções:** permitir em qualquer tela; permitir só durante a notificação; ou não permitir.
- **Impacto:** se não puder, o `user` só notifica pacientes já cadastrados por um `admin`.
- **Decisão:** _pendente_

### P03 Edição e exclusão de notificações

- **Pergunta:** depois de enviada, quem pode corrigir uma notificação, mudar a situação dela ou excluí-la? Até quando?
- **Hoje:** não há tela para editar nem excluir, mas a API aceita as duas ações de qualquer usuário logado, embora um erro ainda impeça a correção das respostas da ficha ([issue #23 do backend](https://github.com/SINAN-UFSM/sinan-backend/issues/23)). Os dados do paciente copiados para a notificação não podem ser corrigidos.
- **Opções:** só o autor; qualquer pessoa da unidade; só `admin`; ou conforme a situação da notificação.
- **Impacto:** exige registrar o autor, o que o sistema ainda não faz ([P12](#p12-registro-de-autoria-e-acesso)).
- **Decisão:** _pendente_

### P04 Acesso a dados de outras unidades

- **Pergunta:** uma pessoa pode ver pacientes e notificações de outras unidades? E notificar em nome de outra unidade?
- **Hoje:** pode ver tudo e escolher qualquer unidade ativa, embora cada usuário pertença a uma. O formulário já vem com a primeira unidade da lista, que pode não ser a da pessoa.
- **Opções:** acesso livre; restrito à própria unidade; ou restrito para `user` e livre para `admin`.
- **Impacto:** privacidade dos pacientes e filtros em todas as consultas da API.
- **Decisão:** _pendente_

## Notificações e fichas

### P05 Situações da notificação

- **Pergunta:** por quais etapas uma notificação passa, e quem a leva de uma para outra?
- **Hoje:** o frontend usa pendente, em análise e resolvida, e deixa escolher qualquer uma já na criação. O painel de exemplo usa outros nomes: "Rascunho", "Enviadas" e "Concluídas". A API só distingue ativa e excluída ([diagramas](arquitetura.md#situações-da-notificação)). Uma notificação pode ser marcada como resolvida sem classificação final nem data de encerramento.
- **Opções:** adotar as três etapas do frontend; seguir as do SINAN oficial; ou não ter etapas.
- **Impacto:** banco, API, painel e relatórios.
- **Decisão:** _pendente_

### P06 Conferência das fichas

- **Pergunta:** qual versão das fichas oficiais devemos seguir, quem confere as nossas com elas e o que pode ficar de fora?
- **Hoje:** os repositórios não guardam as fichas oficiais usadas nem a versão delas, e não há registro de conferência completa de nenhuma. Em algumas, a equipe de desenvolvimento comparou parte dos campos e das opções com os dicionários de dados e instrutivos do SINAN. Algumas simplificações já foram feitas: códigos do IBGE e da unidade e o bloco do investigador ficaram de fora de várias fichas; na febre tifoide, duas tabelas viraram texto livre; na tuberculose, falta o acompanhamento. Também há termos com grafia a confirmar, como "pérfuro-cortante", "máculo-papular", "músculo esquelético" e "HbsAg". O [PR #194 do frontend](https://github.com/SINAN-UFSM/sinan-frontend/pull/194) atualizou outros para o acordo ortográfico, como "Cefaléia" para "Cefaleia", o que pode diferir da ficha impressa.
- **Opções:** os preceptores conferem todas; conferem por prioridade, começando pelos agravos mais frequentes ou sensíveis, como violência; ou indicam um responsável por agravo.
- **Impacto:** uma ficha errada coleta dados errados, e corrigir fica mais caro depois de criadas as tabelas no banco.
- **Decisão:** _pendente_

### P07 Agravos do escopo

- **Pergunta:** todas as 55 fichas do frontend entram na primeira versão, ou há uma ordem de prioridade?
- **Hoje:** a API só aceita botulismo; cada nova ficha exige uma especificação e uma tabela no banco.
- **Opções:** todas de uma vez; ou um grupo inicial definido pelos preceptores.
- **Impacto:** define o tamanho da próxima etapa do backend.
- **Decisão:** _pendente_

### P17 Respostas em branco e valores pré-selecionados

- **Pergunta:** quando ninguém responde a um campo, ele fica em branco, vira "Ignorado" ou bloqueia o envio? Uma resposta pode já vir marcada?
- **Hoje:** varia entre as fichas. O envio só exige os campos marcados com `*`, e os demais podem ficar em branco. Em algumas fichas, sintomas já vêm como "Ignorado" e exames como "Não realizado"; em outras, o campo começa vazio e nem sempre há a opção "Ignorado". No acidente por animal peçonhento, cada manifestação e complicação é exigida mesmo quando a resposta é que não houve nenhuma. Em meningite, leptospirose, Chagas e difteria, sintomas e antecedentes que o dicionário do SINAN trata como essenciais (que não impedem o envio) são exigidos, com a opção "Ignorado". A ficha de violência exige 97 dos 141 campos, quase todos com essa opção. Todas as fichas com endereço exigem UF e município de residência, mesmo de quem mora fora do Brasil; o SINAN só os exige de quem mora no país.
- **Opções:** seguir a obrigatoriedade do dicionário de dados do SINAN; exigir tudo, com "Ignorado" sempre disponível; ou exigir só um conjunto mínimo.
- **Impacto:** um valor pré-selecionado pode registrar uma resposta que ninguém deu.
- **Decisão:** _pendente_

### P18 Registros que não são de um só paciente

- **Pergunta:** como registrar surtos, epizootias e inquéritos de tracoma, que envolvem várias pessoas ou animais?
- **Hoje:** o sistema exige um paciente cadastrado em toda notificação. No tracoma, cuja ficha oficial é um boletim com vários casos, cada caso positivo vira uma notificação, e um inquérito sem casos positivos não pode ser registrado.
- **Opções:** permitir notificação sem paciente nesses agravos; criar um registro coletivo; ou manter uma notificação por caso.
- **Impacto:** muda a estrutura da notificação no banco e na API.
- **Decisão:** _pendente_

## Cadastros

### P08 Paciente sem CPF ou cartão SUS

- **Pergunta:** como notificar quem não tem ou não informa esses documentos, como recém-nascidos, estrangeiros e pessoas não identificadas?
- **Hoje:** não é possível. CPF e cartão SUS são obrigatórios, assim como telefone, endereço e os outros campos do cadastro.
- **Opções:** tornar os documentos opcionais; exigir ao menos um; ou aceitar "não informado" com justificativa.
- **Impacto:** cadastro de pacientes, banco e busca de duplicados.
- **Decisão:** _pendente_

### P09 Dados do cadastro de paciente

- **Pergunta:** os campos e opções do cadastro atendem ao que as fichas pedem? A ficha pode ter dados diferentes do cadastro?
- **Hoje:** o gênero é feminino, masculino ou outro, sem "ignorado"; o endereço é um único texto; nome da mãe, município e bairro não fazem parte do cadastro e são digitados de novo em cada ficha. Nome, CPF, nascimento e cartão SUS são copiados para a ficha, mas podem ser alterados nela sem mudar o cadastro. Sexo, raça/cor, escolaridade e telefone não são copiados, e a ficha pode ficar diferente do cadastro. Se a pessoa altera o nome e depois escolhe outro paciente, a alteração é mantida: a ficha fica com o nome de um e o CPF do outro.
- **Opções:** para os campos, seguir o bloco de identificação das fichas oficiais ou manter o cadastro simples. Para as alterações na ficha, não permitir, permitir e descartar ao trocar de paciente, ou manter como está.
- **Impacto:** cadastro de pacientes, relatórios por região e risco de misturar dados de duas pessoas.
- **Decisão:** _pendente_

### P13 Ciclo de vida dos usuários

- **Pergunta:** o que acontece quando alguém esquece a senha, muda de unidade ou deixa a equipe?
- **Hoje:** não há recuperação de senha nem lista de usuários. A API permite que a pessoa exclua a própria conta, e a exclusão apaga o registro.
- **Opções:** desativar em vez de apagar; permitir ou não excluir a própria conta; redefinir a senha por e-mail ou pelo `admin`.
- **Impacto:** apagar o usuário dificulta saber quem fez cada registro ([P12](#p12-registro-de-autoria-e-acesso)).
- **Decisão:** _pendente_

### P14 Cadastro de unidades

- **Pergunta:** como identificar uma unidade sem ambiguidade?
- **Hoje:** só por nome, cidade e estado. Não há código CNES, e duas unidades iguais podem ser cadastradas.
- **Opções:** exigir o CNES; ou importar uma lista oficial em vez de cadastrar à mão.
- **Impacto:** relatórios por unidade e eventual troca de dados com outros sistemas.
- **Decisão:** _pendente_

## Projeto e dados

### P10 Relação com o SINAN oficial

- **Pergunta:** o SINAN Web vai substituir, complementar ou apenas simular o SINAN oficial?
- **Hoje:** não há integração nem exportação de dados.
- **Opções:** uso acadêmico, sem integração; exportação em arquivo; ou integração direta.
- **Impacto:** se houver troca de dados, campos e códigos precisam seguir o padrão oficial desde já.
- **Decisão:** _pendente_

### P11 Dados reais e LGPD

- **Pergunta:** o sistema vai receber dados reais de pacientes? Quando, e quem responde por eles?
- **Hoje:** os repositórios não definem responsável pelos dados, prazo de guarda, cópia de segurança nem hospedagem aprovada para dados de saúde.
- **Opções:** usar só dados fictícios até haver aprovação; ou definir já as condições para o uso real.
- **Impacto:** dados de saúde são sensíveis pela LGPD. Sem resposta, a recomendação é usar apenas dados fictícios.
- **Decisão:** _pendente_

### P12 Registro de autoria e acesso

- **Pergunta:** o sistema precisa registrar quem criou, consultou ou alterou cada notificação e paciente?
- **Hoje:** não registra. Só a data de criação é confiável: existe um campo para a data da última alteração (`updated_at`), mas ele não é atualizado quando o registro muda.
- **Opções:** registrar só a autoria; autoria e alterações; ou também as consultas.
- **Impacto:** o que não for registrado agora não poderá ser recuperado depois.
- **Decisão:** _pendente_

### P15 Painel e relatórios

- **Pergunta:** quais indicadores, períodos e filtros são úteis para quem vai usar?
- **Hoje:** o painel mostra totais por situação, evolução mensal e um mapa; os relatórios, três totais. Quase tudo são números de exemplo.
- **Opções:** aprovar os indicadores atuais; ou indicar os que a vigilância já acompanha.
- **Impacto:** define os endpoints a criar na API.
- **Decisão:** _pendente_

### P16 Documentos do projeto

- **Pergunta:** existem proposta, atas, cronograma ou lista de requisitos que possam ser incluídos ou citados aqui?
- **Hoje:** não há nenhum nos repositórios. Esta documentação foi deduzida do código.
- **Impacto:** esses documentos podem responder a várias das perguntas acima.
- **Decisão:** _pendente_

### P19 Sessão, gov.br e termos de uso

- **Pergunta:** depois de quanto tempo sem uso a pessoa deve entrar de novo? O login com gov.br está no escopo? Quem fornece os termos de uso e a política de privacidade?
- **Hoje:** não há limite de inatividade definido, só prazos técnicos. O acesso dura 15 minutos e é renovado sozinho durante o uso. Quem volta mais de 24 horas depois da última renovação precisa entrar de novo ao abrir uma página. No servidor, a renovação vale por 7 dias. O login é por e-mail e senha, e não há termos nem política de privacidade.
- **Opções:** prazo curto, como 30 minutos, mais seguro em computador compartilhado; ou manter o prazo longo, mais cômodo.
- **Impacto:** segurança dos dados e tela de login.
- **Decisão:** _pendente_

### P20 Mudanças que precisam de aval

- **Pergunta:** que tipo de mudança deve passar por um preceptor antes de entrar no sistema?
- **Hoje:** nenhuma. No frontend, o próprio autor faz o merge, sem aprovação obrigatória.
- **Opções:** exigir aval para mudanças em fichas, permissões e dados de pacientes; ou só para o que estiver nesta página.
- **Impacto:** evita retrabalho, mas pode atrasar entregas se a resposta demorar.
- **Decisão:** _pendente_

### P21 Uso em celular e tablet

- **Pergunta:** o sistema será usado só em computador ou também em celular e tablet? Se for usado, em quais tarefas: registrar notificações ou só consultar?
- **Hoje:** nada foi definido. O frontend tem menu, listagens e mapa do painel adaptados a telas pequenas. As fichas cabem na largura do celular, mas são longas, e o preenchimento delas nele não foi avaliado.
- **Opções:** só computador; computador para tudo e celular só para consultas; ou tudo também no celular e no tablet.
- **Impacto:** desenho e teste de todas as telas, principalmente das fichas, e prioridade das correções para celular.
- **Decisão:** _pendente_

### P22 Marcas oficiais na tela de login

- **Pergunta:** o sistema pode exibir as marcas do Ministério da Saúde, do SUS e do Governo Federal na tela de login? Quem autoriza?
- **Hoje:** a tela mostra uma imagem do Ministério da Saúde quase ilegível, carregada de um site externo. O [PR #190 do frontend](https://github.com/SINAN-UFSM/sinan-frontend/pull/190) a troca pela versão do [manual de identidade visual](https://www.gov.br/saude/pt-br/centrais-de-conteudo/uso-da-marca-do-ms/manual-de-identidade-visual-do-ministerio-da-saude.pdf), que exige as três marcas juntas.
- **Opções:** usar as três marcas, com autorização; ou retirar a imagem e manter só a logo do projeto.
- **Impacto:** as marcas podem dar a entender que este é um sistema oficial. A resposta depende da relação com o SINAN oficial ([P10](#p10-relação-com-o-sinan-oficial)).
- **Decisão:** _pendente_

### P23 Localização das unidades no mapa

- **Pergunta:** o mapa do painel deve mostrar cada unidade, cada município ou só o total por estado? Se for por unidade, de onde vem a localização, e como mostrar as unidades que não a têm?
- **Hoje:** o cadastro de unidade não pede localização, e a API não a guarda. Só as duas unidades de exemplo têm latitude e longitude. Sem elas, o mapa mostra apenas o total por estado. Se só parte das unidades tem localização, as notificações das outras aparecem só na lista ao lado, com o aviso "Fora do mapa".
- **Opções:** manter o total por estado; mostrar por município, a partir da cidade já cadastrada; ou por unidade, com a localização digitada no cadastro ou importada junto com o CNES ([P14](#p14-cadastro-de-unidades)).
- **Impacto:** cadastro de unidades, banco, API e utilidade do mapa ([P15](#p15-painel-e-relatórios)).
- **Decisão:** _pendente_

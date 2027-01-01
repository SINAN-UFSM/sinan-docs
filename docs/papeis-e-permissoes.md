# Papéis e permissões

O sistema tem dois papéis, `admin` e `user`, e cada usuário pertence a uma unidade. **O que cada papel deveria poder fazer ainda não foi decidido.** Esta página mostra o que acontece hoje, para apoiar a decisão ([P01](pendencias.md#p01-perfis-de-acesso) a [P04](pendencias.md#p04-acesso-a-dados-de-outras-unidades)).

## Resumo

- O `admin` pode fazer tudo.
- O frontend tem uma lista de permissões do `user`, criada pela equipe de desenvolvimento, mas a `main` só a aplica ao cadastro de usuários e à edição e desativação de pacientes e unidades. O [PR #150](https://github.com/SINAN-UFSM/sinan-frontend/pull/150), aberto, aplica o restante e aguarda a decisão.
- A API só verifica o papel nas rotas de usuários. Nas demais, basta estar logado ([sinan-backend#18](https://github.com/SINAN-UFSM/sinan-backend/issues/18)).
- Nenhum dos dois restringe dados por unidade.

## O que o papel `user` pode fazer hoje

- **Tela hoje:** o que a interface da `main` mostra.
- **Lista do frontend:** o que `src/lib/permissions.ts` prevê para o `user`, sem aprovação dos preceptores.
- **API:** o que o servidor aceita, mesmo sem tela.

| Ação | Tela hoje | Lista do frontend | API |
|---|---|---|---|
| Ver o painel | Sim | Sim | Sem endpoint |
| Listar e consultar notificações | Sim | Sim | Sim |
| Registrar notificação | Sim | Sim | Sim |
| Mudar a situação da notificação | Sim | **Não** | Sim |
| Editar ou excluir notificação | Sem tela | Não prevista | Sim, mas editar as respostas da ficha falha ([sinan-backend#23](https://github.com/SINAN-UFSM/sinan-backend/issues/23)) |
| Listar e consultar pacientes | Sim | Sim | Sim |
| Cadastrar paciente pela tela de pacientes | Sim | **Não** | Sim |
| Cadastrar paciente durante a notificação | Sim | **Indefinido** | Sim |
| Editar ou desativar paciente | Não | Não | Sim |
| Listar e consultar unidades | Sim | Sim | Sim |
| Cadastrar unidade | Sim | **Não** | Sim |
| Editar ou desativar unidade | Não | Não | Sim |
| Cadastrar usuário | Não | Não | Não |
| Alterar o próprio e-mail e senha | Sem tela | Não prevista | Sim |
| Excluir a própria conta | Sem tela | Não prevista | Sim |
| Editar ou excluir outros usuários | Sem tela | Não | Não |
| Ver relatórios | Sim | **Não** | Sem endpoint |
| Ver configurações | Sim | **Não** | Sem endpoint |

Em negrito, os pontos em que a lista contraria a tela atual ou não define a regra.

## Depois da decisão

1. Registrar a decisão em [Pendências](pendencias.md) e substituir a tabela acima pela regra aprovada.
2. Aplicar a regra primeiro na API, que é quem de fato protege os dados. Esconder um botão não impede o acesso.
3. Ajustar `src/lib/permissions.ts` no frontend para refletir a mesma regra.

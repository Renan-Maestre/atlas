# Produto

## O que é

O **ATLAS** é um workspace de conhecimento em Markdown **compatível com o Obsidian**, acessível pela web, para **times**. Qualquer pessoa ou organização pode usá-lo: basta conectar uma **pasta local** ou um **repositório git** com arquivos `.md`.

Funciona como desenvolver código, só que com documentos: o conteúdo é versionado em git, toda edição feita pelo ATLAS vira uma **solicitação de mudança** (como um PR) e um admin do time aprova antes de ela entrar.

O objetivo final é expor esse conhecimento a agentes de IA por **MCP**, cada time com o seu.

## Fases do produto

| Fase | Entrega | Status |
| :--- | :--- | :--- |
| **1. Clone do Obsidian** | Vaults de `.md`, `[[wikilinks]]`, backlinks, tags, grafo global/local, editor com preview. | 🟡 em desenvolvimento |
| **2. Times e aprovação** | Login (Google ou e-mail e senha), times, papéis, vaults conectados a pastas ou repositórios, solicitações de mudança, autoria por linha. | ⬜ planejado |
| **3. MCP** | Cada time conecta seus agentes ao MCP do time: ler, buscar, backlinks, tags, propriedades; escrita abre solicitação de mudança. | ⬜ planejado |

## Conceitos

| Conceito | Definição |
| :--- | :--- |
| **Vault** | Uma pasta local ou um repositório git com `.md`, como um cofre do Obsidian. Pertence a um time. Um time pode ter vários vaults. |
| **Time** | Grupo de pessoas que compartilha vaults. Uma pessoa pode estar em vários times. |
| **Solicitação de mudança** | Conjunto de edições feitas pelo ATLAS, numa branch própria, que só entra no vault depois de aprovada por um admin. |
| **Papéis** | **Super user** (toda a plataforma), **admin** (gere o time, cria times, aprova mudanças) e **membro** (lê e propõe mudanças). Ver [Usuários, times e permissões](#usuários-times-e-permissões). |

## Princípios

1. **Formato aberto e compatível com o Obsidian.** Um vault do ATLAS abre no Obsidian sem conversão, e vice-versa ([ADR-005](./decisoes.md#adr-005--compatibilidade-com-o-obsidian)). Nada de conteúdo preso no banco.
2. **Git é a fonte da verdade** ([ADR-001](./decisoes.md#adr-001--git-como-fonte-da-verdade-das-notas), [ADR-006](./decisoes.md#adr-006--fontes-do-vault-pasta-local-ou-repositório-git)). O PostgreSQL é um índice derivado, reconstruível ([ADR-002](./decisoes.md#adr-002--postgresql-como-índice-derivado)).
3. **Toda edição pelo ATLAS passa por aprovação** ([ADR-009](./decisoes.md#adr-009--solicitações-de-mudança-fluxo-de-aprovação)), inclusive a dos admins. Edições feitas fora do ATLAS (Obsidian, IDE, `git push`) são aceitas e ficam rastreadas pelo histórico do git.
4. **Autoria visível.** Cada linha mostra quem a escreveu e quando, como o blame inline das IDEs.
5. **Comportamento do Obsidian como referência** ([referência](./referencia-obsidian.md)). Divergências viram ADR.
6. **Produto genérico.** O repositório do ATLAS não contém conteúdo, configuração nem exemplos de nenhum cliente ou projeto específico. Conteúdo real vive nos vaults de cada time.

## O que o ATLAS **não** é

- Não é um editor colaborativo em tempo real (sem CRDT nem cursores simultâneos). Concorrência é resolvida no merge da solicitação de mudança.
- Não é um sistema de arquivos genérico: o foco é Markdown; anexos são suporte.
- Não substitui o provedor git (GitHub, Bitbucket, GitLab): ele usa o repositório, e o histórico continua lá.

## Usuários, times e permissões

Status: ⬜ **planejado** (fase 2). Decisões: [ADR-007](./decisoes.md#adr-007--identidade-e-sessões) (identidade e sessões), [ADR-008](./decisoes.md#adr-008--times-e-papéis) (times e papéis), [ADR-009](./decisoes.md#adr-009--solicitações-de-mudança-fluxo-de-aprovação) (aprovação), [ADR-010](./decisoes.md#adr-010--mcp-por-time) (MCP).

### Como está hoje (e por que não serve)

- Só login Google. O "token" é o `user.id` assinado: **não expira nem pode ser revogado**; vai na URL do redirect e fica no `localStorage`.
- Sem sessão válida, a API devolve **o primeiro vault do banco**, de qualquer usuário (`apps/api/src/plugins/session.ts:34`).
- Rotas de nota não checam o dono. Um usuário tem um único vault. Não existem times, papéis nem aprovação.

### Papéis

Dois níveis: **plataforma** (no usuário) e **time** (na participação).

| Ação | Super user | Admin do time | Membro do time |
| :--- | :---: | :---: | :---: |
| Criar contas de usuário | ✅ | ✅ | ❌ (só a própria, no cadastro aberto) |
| Convidar pessoas para o time | ✅ (qualquer time) | ✅ (seus times) | ❌ |
| Criar times | ✅ | ✅ (vira admin do time criado) | ❌ |
| Gerir membros e papéis do time | ✅ (qualquer time) | ✅ (seus times) | ❌ |
| Conectar / remover vaults do time | ✅ | ✅ | ❌ |
| Ler arquivos, grafo e busca dos vaults do time | ✅ | ✅ | ✅ |
| Editar (abre solicitação de mudança) | ✅ | ✅ | ✅ |
| **Aprovar / rejeitar** solicitações de mudança | ✅ | ✅ (inclusive as próprias) | ❌ |
| Criar token MCP do time | ✅ | ✅ | ✅ (leitura; escrita abre solicitação) |

Regras:
- Uma pessoa pode estar em **vários times**, com papel diferente em cada um.
- Um time tem **vários vaults**; um vault pertence a **um** time.
- Todo time tem pelo menos um admin. O último admin não pode sair nem ser rebaixado.
- A primeira conta criada numa instalação nova vira **super user**.
- Quem não é membro do time **não vê** os vaults dele: a API responde 404, não 403.

### Identidade e sessões

- **Login:** Google (OIDC, só `openid email profile`, com `state` + PKCE) **ou** e-mail e senha (hash **argon2id**). A mesma pessoa pode vincular os dois métodos à mesma conta (casando pelo e-mail verificado).
- **Sessão:** token aleatório de 256 bits num cookie `httpOnly` (`secure` em produção, `sameSite=lax`); o banco guarda só o SHA-256. Expiração deslizante; logout apaga a sessão; "sair de todos os dispositivos" apaga todas.
- **Nada de token na URL nem em `localStorage`.**
- **Modo dev:** `ATLAS_DEV_LOGIN=true` cria um usuário de desenvolvimento com sessão normal. Desligado por padrão.

### Autorização em cada requisição

1. Middleware: cookie → `sha256(token)` → sessão válida → usuário. Sem sessão → **401**.
2. Rotas de time e vault (`/api/teams/:teamId/...`, `/api/vaults/:vaultId/...`) passam por `requireTeamRole(minRole)`; o super user passa sempre.
3. Notas e solicitações de mudança são sempre buscadas pelo vault (`vault_id` + id ou caminho), nunca só pelo id.

### Fluxos principais

| Fluxo | Passos |
| :--- | :--- |
| **Primeiro acesso** | Instalação nova → cadastro → primeira conta vira super user → cria o primeiro time → conecta um vault. |
| **Cadastro aberto** | Qualquer pessoa cria a própria conta (Google ou e-mail e senha). A conta nasce sem times: a pessoa pode criar um vault pessoal num time próprio ou esperar um convite. |
| **Criar conta por outra pessoa** | Super user ou admin cria a conta e já escolhe o time e o papel; a pessoa recebe um e-mail para definir a senha. |
| **Convite para time** | Admin convida pelo e-mail (conta existente ou não) → a pessoa vê o convite → ao aceitar, o time aparece na lista de times dela. Convite tem expiração. |
| **Editar** | Membro edita → as alterações vão para a solicitação de mudança dele → admin revisa o diff e aprova → merge na branch principal ([ADR-009](./decisoes.md#adr-009--solicitações-de-mudança-fluxo-de-aprovação)). |
| **Conectar MCP** | Membro gera um token com escopo do time → configura o agente → o agente vê só os vaults do time ([ADR-010](./decisoes.md#adr-010--mcp-por-time)). |

### Pontos em aberto

- **Decidido em 2026-12-08:** admin cria contas; o cadastro é aberto; admin convida para o time e o time aparece para a pessoa ao aceitar.
- **Decidido em 2026-12-08 — times pessoais:** quem se cadastra sozinho pode criar o próprio time e vira admin dele (equivalente a "meus cofres" no Obsidian).
- **Permissão por pasta** dentro de um vault: fora da primeira versão.

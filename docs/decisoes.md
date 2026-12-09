# Decisões de arquitetura (ADRs)

Cada ADR registra **uma** decisão: contexto, decisão e consequências. Log só de acréscimos: decisão nova = nova seção no fim; em decisão antiga, só a linha de status muda.

| ADR | Decisão | Status |
teste teste ste ste 
| :--- | :--- | :--- |
| [ADR-001](#adr-001--git-como-fonte-da-verdade-das-notas) | Notas vivem em git (substitui o Google Drive) | Aceito — em implementação (API em 2026-12-09; web pendente); complementado pelo 006 |
| [ADR-002](#adr-002--postgresql-como-índice-derivado) | PostgreSQL é índice derivado, reconstruível | Aceito — parcial (índice derivado do git em 2026-12-09) |
| [ADR-003](#adr-003--conflitos-resolvidos-por-merge-de-3-vias-padrão-do-obsidian) | Conflitos por merge de 3 vias (padrão do Obsidian) | Aceito — ajustado pelo 009 |
| [ADR-004](#adr-004--sessões-no-banco-e-vaults-compartilhados) | Sessões no banco e papéis por vault | **Substituído** pelos 007 e 008 |
| [ADR-005](#adr-005--compatibilidade-com-o-obsidian) | Formato e comportamento compatíveis com o Obsidian | Aceito — parcial |
| [ADR-006](#adr-006--fontes-do-vault-pasta-local-ou-repositório-git) | Vault conectado a pasta local ou repositório git; edições externas aceitas | Aceito — em implementação (API em 2026-12-09; web pendente) |
| [ADR-007](#adr-007--identidade-e-sessões) | Login Google ou e-mail e senha; sessões opacas no banco | Aceito |
| [ADR-008](#adr-008--times-e-papéis) | Super user, times com admin e membro; vários vaults por time | Aceito |
| [ADR-009](#adr-009--solicitações-de-mudança-fluxo-de-aprovação) | Toda edição pelo ATLAS vira solicitação de mudança aprovada por admin; autoria por linha | Aceito |
| [ADR-010](#adr-010--mcp-por-time) | MCP com token por time; escrita abre solicitação de mudança | Aceito (fase 3) |
| [ADR-011](#adr-011--acesso-ao-git-pelo-binário-e-edição-direta-na-branch-principal-até-a-etapa-4) | Acesso ao git pelo binário `git`; edição direta na branch principal até a Etapa 4 | Aceito — transitório |

"Aceito" sem outra nota = decidido e ainda **não implementado**.

## Modelo de nova decisão (acrescente no fim do arquivo)

```markdown
## ADR-0XX — Título

- **Status:** Proposto | Aceito | Substituído por ADR-0YY
- **Data:** AAAA-MM-DD

### Contexto
### Decisão
### Consequências
```

## ADR-001 — Git como fonte da verdade das notas

- **Status:** Aceito — em implementação (API em 2026-12-09; web pendente). Complementado por [ADR-006](#adr-006--fontes-do-vault-pasta-local-ou-repositório-git) (pasta local ou repositório remoto).
- **Data:** 2026-12-08
- **Substitui:** a arquitetura com Google Drive como fonte da verdade (ver documentos originais no commit `4c70645`)

### Contexto

A versão inicial guardava o conteúdo no PostgreSQL e sincronizava manualmente com uma pasta do Google Drive. Na revisão de 2026-12-08 o sync apresentou problemas estruturais:

- notas apagadas no ATLAS voltam no sync seguinte (deleção não se propaga);
- mover/renomear não move o arquivo no Drive;
- sem `changes.list`/`pageToken`: toda sincronização varre o Drive inteiro;
- condições de corrida entre auto-save e sync perdem edições;
- exige escopo OAuth `drive` (acesso total ao Drive do usuário) e tokens guardados no banco.

O conteúdo do ATLAS é majoritariamente contexto técnico e regras de negócio mantidos por devs, que já trabalham com git.

### Decisão

Cada vault é um **repositório git** no servidor (`data/vaults/<vaultId>/`), com `origin` remoto **opcional** (Bitbucket/GitHub).

- A API grava os `.md` no working tree e faz commits com o **usuário como autor**.
- Commits de edição ficam na branch da solicitação de mudança e entram na principal por squash ([ADR-009](#adr-009--solicitações-de-mudança-fluxo-de-aprovação)).
- Com remoto configurado: `push` após commits e `pull` periódico/sob demanda; o que chega do remoto passa pela reindexação incremental.
- Quem preferir pode clonar o vault e editar no **Obsidian** ou na IDE — o formato é o mesmo ([ADR-005](#adr-005--compatibilidade-com-o-obsidian)).
- A integração com Google Drive (`services/googleDrive.ts`, `routes/drive.ts`, colunas `drive_*`) vira **legado** e será removida. O login com Google continua, só para identidade (`openid email profile`).

### Consequências

**Positivas**
- Histórico completo, diff e `blame` por nota de graça — útil para auditar mudança de regra de negócio.
- Revisão de mudanças sensíveis por PR é possível quando há remoto.
- A base do merge de 3 vias ([ADR-003](#adr-003--conflitos-resolvidos-por-merge-de-3-vias-padrão-do-obsidian)) vem do próprio histórico.
- Sem dependência de API externa, cotas ou tokens do Google Drive.
- O índice no Postgres pode ser reconstruído a qualquer momento a partir do repositório.

**Negativas / riscos**
- Precisa de disco persistente e backup do diretório de dados no servidor.
- Commits concorrentes no mesmo working tree exigem **lock por vault**.
- Quem não é dev não edita fora da interface web (no Drive editaria) — aceitável para o público-alvo.
- Precisa de uma lib git no Node (`isomorphic-git` ou `simple-git` sobre o binário `git`) — escolha fica para a implementação.
- Migração: notas existentes no Postgres/Drive precisam ser exportadas para o primeiro commit.

## ADR-002 — PostgreSQL como índice derivado

- **Status:** Aceito — parcial (índice derivado do git em 2026-12-09)
- **Data:** 2026-12-08

### Contexto

Ler e parsear todos os `.md` a cada consulta (grafo, backlinks, tags, busca, MCP) não escala. O Obsidian resolve isso com um cache persistente (IndexedDB) endereçado pelo SHA-256 do conteúdo e uma fila de resolução de links incremental ([referência](./referencia-obsidian.md#2-índice-de-metadados-metadatacache)).

Hoje o ATLAS reindexa o vault inteiro em create/rename/delete/sync, o save de uma nota lê o conteúdo de todas as notas, e as tags são recalculadas a cada request.

### Decisão

O PostgreSQL guarda um **índice derivado** das notas, nunca a única cópia do conteúdo:

1. `notes` registra `path`, `content_hash` (SHA-256), `mtime`, `size`.
2. Metadados extraídos ficam em `note_metadata`, chaveados pelo `content_hash`, no formato `CachedMetadata` do Obsidian.
3. Reprocessa uma nota só quando o hash muda.
4. Resolução de links incremental: ao criar/renomear/apagar, re-resolver só as notas que citam o nome afetado.
5. Tabelas auxiliares consultáveis: `note_links`, `note_tags`, `note_headings`, `note_properties`, e `tsvector` para busca.
6. Existe um comando `reindex` que apaga e reconstrói todo o índice de um vault a partir do repositório.

Dados que **não** são derivados (usuários, sessões, membros, tokens) continuam sendo primários no banco.

### Consequências

- Consultas de grafo/backlinks/tags/busca ficam baratas e o MCP consulta o índice diretamente.
- O banco pode ser perdido sem perder notas (só reindexar).
- O parser precisa ser determinístico e versionado: mudar o parser exige reindexar (guardar `parser_version` no metadado, como o campo `v` do Obsidian).
- O parse deve sair da thread da requisição quando o volume crescer (fila/worker).

## ADR-003 — Conflitos resolvidos por merge de 3 vias (padrão do Obsidian)

- **Status:** Aceito — não implementado. Aplicação ajustada pelo [ADR-009](#adr-009--solicitações-de-mudança-fluxo-de-aprovação): o merge acontece ao aprovar uma solicitação de mudança, não a cada salvamento.
- **Data:** 2026-12-08

### Contexto

A documentação antiga dizia que o "estilo Obsidian" era criar uma cópia de conflito. A engenharia reversa do Obsidian 1.15.1 ([referência](./referencia-obsidian.md#5-conflitos-no-obsidian-sync)) mostrou que isso está incompleto:

- O padrão do Obsidian Sync é `conflictAction = "merge"`.
- Para `.md`, o merge usa **diff-match-patch** com 3 versões: base (último conteúdo sincronizado), local e remota: `patch_apply(patch_make(base, diff(base, local)), remota)`.
- Antes de mesclar, o Obsidian guarda um backup do conteúdo local.
- A cópia de conflito (`Nome (Conflicted copy <dispositivo> <AAAAMMDDHHmm>).md`) é a **opção alternativa**, configurável.
- `.json` de configuração é mesclado por chave (o remoto vence por chave).

### Decisão

Adotar o comportamento padrão do Obsidian:

1. Todo salvamento carrega o `baseHash` da versão que o editor abriu.
2. Se o arquivo mudou desde então, a API faz o merge de 3 vias com diff-match-patch (base = versão `baseHash` recuperada do git; local = conteúdo enviado; remoto = conteúdo atual).
3. A versão anterior fica no histórico do git (equivale ao backup do Obsidian).
4. O resultado do merge é devolvido ao editor, que substitui o documento preservando o cursor.
5. Quando a base não existir (ex.: arquivo novo dos dois lados) cai no fallback do Obsidian: cópia de conflito com o nome `Nome (Conflicted copy <usuário> <AAAAMMDDHHmm>).md`.
6. Para pull de um remoto git, usar o merge do próprio git; se houver conflito de texto, aplicar a mesma regra (merge por diff-match-patch, fallback para cópia).

### Consequências

- Duas pessoas editando a mesma nota não perdem trabalho e, na maioria dos casos, nem percebem o conflito.
- O merge por diff-match-patch é "fuzzy": pode produzir texto estranho quando as duas edições mexem no mesmo trecho. Mitigação: histórico no git + aviso na interface quando houve merge.
- Biblioteca: `diff-match-patch` (a mesma usada pelo Obsidian), no `@atlas/core` para ser testável.

## ADR-004 — Sessões no banco e vaults compartilhados

- **Status:** Substituído por [ADR-007](#adr-007--identidade-e-sessões) (identidade e sessões) e [ADR-008](#adr-008--times-e-papéis) (times e papéis) em 2026-12-08.
- **Data:** 2026-12-08

### Contexto

O ATLAS precisa ser usado por várias pessoas. O modelo atual não permite isso com segurança:

- token = `user.id` assinado, sem expiração nem revogação;
- token trafega na URL e fica em `localStorage`;
- fallback anônimo devolve o primeiro vault do banco;
- rotas de nota não checam o dono;
- OAuth sem `state`;
- tokens do Google em texto puro.

### Decisão

1. **Sessões opacas no banco** (`sessions`): token aleatório de 256 bits só no cookie `httpOnly`; o banco guarda o SHA-256. Expiração deslizante; logout apaga a sessão.
2. **Login Google só para identidade** (`openid email profile`), com `state` + PKCE, usuário casado por `google_id`.
3. **Vaults compartilhados** via `vault_members` com papéis `owner` / `editor` / `viewer`.
4. **Autorização em toda rota de vault** (`requireVaultRole`), com notas sempre buscadas por `(vault_id, id)`. Não membro → 404.
5. **Sem fallback anônimo.** Modo local só com `ATLAS_DEV_LOGIN=true`.
6. **Tokens de API** separados para o MCP (fase 3), com escopo de vault e leitura/escrita.

Detalhes de tabelas e fluxos: [Usuários, times e permissões](./produto.md#usuários-times-e-permissões).

### Consequências

- Corrige as falhas de segurança atuais.
- As rotas mudam para `/api/vaults/:vaultId/...` (quebra o contrato atual do front; ainda não há consumidores externos).
- Uma consulta extra por request (sessão + papel) — aceitável; pode ser cacheada por poucos segundos.
- Convites por e-mail exigem `vault_invites` para quem ainda não fez login.

## ADR-005 — Compatibilidade com o Obsidian

- **Status:** Aceito — parcial
- **Data:** 2026-12-08

### Contexto

O ATLAS começa como um clone do Obsidian. Com o vault em git ([ADR-001](#adr-001--git-como-fonte-da-verdade-das-notas)), as pessoas podem clonar o repositório e abrir no Obsidian. Para isso funcionar, os dois precisam interpretar os arquivos do mesmo jeito.

### Decisão

O vault do ATLAS é um vault válido do Obsidian, e o ATLAS reproduz as regras observadas no Obsidian 1.15.1 ([referência](./referencia-obsidian.md)):

| Aspecto | Regra |
| :--- | :--- |
| Formato | Pasta de `.md` em UTF-8, frontmatter YAML, sem metadados proprietários dentro das notas. |
| Wikilinks | `[[alvo]]`, `[[alvo\|texto]]`, `[[alvo#heading]]`, `[[alvo#^bloco]]`, `![[embed]]`, `[[#heading]]` (mesma nota). |
| Resolução de links | Algoritmo `getLinkpathDest` do Obsidian (exato → relativo só com `./`/`../` → sufixo de caminho, priorizando a pasta da nota de origem e o caminho mais curto). |
| Tags | `#tag` com Unicode e `/` para hierarquia; não pode ser só número; também lidas do frontmatter (`tags:`). |
| Aliases | `aliases:` no frontmatter entram na sugestão de links. |
| Metadados | Formato `CachedMetadata` (links, embeds, tags, headings, sections, blocks, listItems, frontmatter). |
| Renomear | Atualiza os links que apontam para a nota (como `alwaysUpdateLinks`). |
| Pasta `.obsidian/` | Ignorada pelo ATLAS e versionada só se o time quiser (fica no `.gitignore` do vault por padrão). |

Divergências intencionais devem virar um novo ADR.

### Consequências

- Testes do `@atlas/core` devem ter casos tirados do comportamento real do Obsidian (fixtures).
- O resolvedor atual precisa ser reescrito ([problemas conhecidos](./roadmap.md#core)).
- Recursos sem equivalente no Obsidian (ex.: permissões) não podem exigir sintaxe nova dentro das notas.

## ADR-006 — Fontes do vault: pasta local ou repositório git

- **Status:** Aceito — em implementação (API em 2026-12-09; web pendente)
- **Data:** 2026-12-08
- **Complementa:** [ADR-001](#adr-001--git-como-fonte-da-verdade-das-notas)

### Contexto

O ATLAS é um produto independente: qualquer pessoa conecta o que já tem, como faz ao abrir um cofre no Obsidian. Um time pode ter vários vaults. O fluxo de aprovação ([ADR-009](#adr-009--solicitações-de-mudança-fluxo-de-aprovação)) exige versionamento, então toda fonte precisa ser um repositório git por baixo.

### Decisão

Um vault é conectado a partir de uma de duas fontes:

| Fonte | Como funciona |
| :--- | :--- |
| **Repositório git remoto** (GitHub, Bitbucket, GitLab, qualquer URL) | O ATLAS mantém um clone em `data/vaults/<vaultId>/`. Faz `fetch` periódico e sob demanda; ao aprovar uma mudança, faz merge e `push` para a branch principal. Credenciais (token ou chave SSH) ficam criptografadas no banco. |
| **Pasta local** (mesma máquina do servidor, modo self-hosted) | O ATLAS usa a pasta no lugar. Se ela não for um repositório git, roda `git init` e faz um commit inicial. Um watcher detecta alterações externas. |

Regras comuns:
- A **branch principal** é configurável (padrão: a branch atual do repositório).
- A pasta `.obsidian/` e o que estiver no `.gitignore` do vault são ignorados pelo índice.
- **Alterações externas são aceitas** (Obsidian, IDE, `git push` direto). O ATLAS só as detecta e reindexa, e a autoria vem do histórico do git.
- Alteração externa numa pasta local que ainda não foi commitada: o ATLAS faz o commit em nome de `ATLAS (alteração externa)`, já que não sabe quem editou.

### Consequências

- Funciona igual para uma pessoa sozinha (pasta local) e para um time distribuído (repositório remoto).
- **Pasta local só existe no modo self-hosted.** Numa instalação compartilhada, o ponto de encontro do time é o repositório remoto.
- **Risco (pasta local):** o working tree é compartilhado com a pessoa que edita fora do ATLAS. O ATLAS nunca troca a branch em checkout. As solicitações de mudança vivem em branches sem checkout (escritas via objetos git). Ao aprovar, só aplica no working tree se os arquivos afetados não tiverem alterações locais pendentes. Se tiverem, a solicitação fica em "aguardando aplicação".
- **Risco (remoto):** `push` rejeitado porque o remoto andou. O ATLAS faz `fetch` + merge e tenta de novo; se houver conflito, a solicitação volta para revisão.
- O caminho `data/` precisa de backup e já está no `.gitignore` do projeto.

## ADR-007 — Identidade e sessões

- **Status:** Aceito — não implementado
- **Data:** 2026-12-08
- **Substitui (em parte):** [ADR-004](#adr-004--sessões-no-banco-e-vaults-compartilhados)

### Contexto

O ATLAS é usado por pessoas de organizações diferentes; nem todas têm Google. O modelo atual (token = id assinado, sem expiração, exposto na URL e no `localStorage`, com fallback anônimo) é inseguro.

### Decisão

1. **Dois métodos de login:** Google OIDC (`openid email profile`, com `state` + PKCE, conta casada por `google_sub`) e **e-mail + senha** (hash argon2id, verificação de e-mail, redefinição de senha por link com expiração).
2. Uma conta pode ter os dois métodos vinculados, desde que o e-mail esteja verificado.
3. **Sessões opacas no banco:** token de 256 bits só no cookie `httpOnly`; o banco guarda o SHA-256; expiração deslizante; logout revoga.
4. **Sem fallback anônimo.** O modo dev fica atrás de `ATLAS_DEV_LOGIN=true`.
5. **Rate limit** em login, cadastro e redefinição de senha.
6. A primeira conta de uma instalação nova vira super user ([ADR-008](#adr-008--times-e-papéis)).

### Consequências

- Corrige as falhas de segurança atuais ([problemas conhecidos](./roadmap.md#segurança-e-sessão)).
- O envio de e-mail (verificação, convite, redefinição) passa a ser necessário. Em dev, os e-mails são logados no console.
- Os tokens OAuth do Google deixam de ser guardados: o Google vira só provedor de identidade.

## ADR-008 — Times e papéis

- **Status:** Aceito — não implementado
- **Data:** 2026-12-08
- **Substitui (em parte):** [ADR-004](#adr-004--sessões-no-banco-e-vaults-compartilhados) (papéis owner/editor/viewer por vault)

### Contexto

O acesso é organizado por grupos de pessoas, não por vault individual. Uma pessoa participa de vários grupos, e cada grupo tem vários vaults. Precisamos de alguém com poder sobre a plataforma inteira, de quem administre cada grupo e de quem só contribua.

### Decisão

- **Papel de plataforma** (em `users.platform_role`): `superuser` ou `user`.
- **Time** (`teams`) com membros (`team_members`) e papel por time: `admin` ou `member`.
- **Vault** pertence a um time (`vaults.team_id`); um time tem N vaults.
- Permissões (matriz completa em [Usuários, times e permissões](./produto.md#papéis)):
  - **super user:** tudo, incluindo criar usuários e colocá-los em times;
  - **admin:** gere membros do time, cria times, conecta vaults, **aprova solicitações de mudança**;
  - **membro:** lê arquivos, grafo e busca dos vaults do time; edita abrindo solicitação de mudança; gera token MCP.
- Autorização por `requireTeamRole(minRole)` em toda rota de time/vault; não membro recebe 404.

### Consequências

- Rotas passam a ser aninhadas por time e vault (`/api/teams/:teamId/...`, `/api/vaults/:vaultId/...`).
- Não há permissão por pasta nem por nota na primeira versão.
- O "último admin" de um time é protegido contra remoção e rebaixamento.

## ADR-009 — Solicitações de mudança (fluxo de aprovação)

- **Status:** Aceito — não implementado
- **Data:** 2026-12-08

### Contexto

O conteúdo de um vault é tratado como código: ninguém altera a versão oficial pelo ATLAS sem revisão. Com git como armazenamento ([ADR-001](#adr-001--git-como-fonte-da-verdade-das-notas)), o modelo natural é o de pull request.

### Decisão

#### Ciclo de vida

```
rascunho ──abrir──▶ aberta ──aprovar──▶ aplicada (merge na branch principal)
    │                 │
    └──descartar──┐   ├──rejeitar──▶ rejeitada
                  ▼   └──(principal mudou e há conflito)──▶ precisa de atualização
              descartada
```

1. **Toda edição feita pelo ATLAS** (web ou MCP) vai para uma solicitação de mudança, **inclusive a de admins**.
2. Ao começar a editar um vault, o usuário ganha (ou reaproveita) um **rascunho**: uma branch `atlas/cr-<número>` criada a partir da branch principal.
3. O auto-save grava commits nessa branch, com o usuário como autor. Muitos commits pequenos não são problema, porque o merge é squash.
4. O autor abre a solicitação com título e descrição. Os admins do time veem o diff por arquivo.
5. **Aprovar** (admin do time ou super user; um admin pode aprovar a própria): squash-merge na branch principal.
   - Mensagem = título da solicitação.
   - Autor do commit = autor da solicitação.
   - Trailer `Aprovado-por: <admin>`.
6. Se a branch principal andou desde a base da solicitação, o merge usa o padrão de 3 vias do [ADR-003](#adr-003--conflitos-resolvidos-por-merge-de-3-vias-padrão-do-obsidian). O resultado aparece **antes** da aprovação. Sem base comum, a solicitação vai para "precisa de atualização".
7. **Rejeitar** mantém a branch por um período de retenção para consulta e depois a apaga.

#### O que cada um vê

- Por padrão, **todos veem a branch principal**: arquivos, grafo, busca e MCP de leitura.
- O autor pode alternar para "minha versão" (a branch do seu rascunho ou solicitação aberta).
- O índice no PostgreSQL ([ADR-002](#adr-002--postgresql-como-índice-derivado)) reflete **só a branch principal**. O conteúdo de uma solicitação é calculado sob demanda a partir do diff.

#### Alterações externas

Commits que chegam direto na branch principal (push, Obsidian, IDE) **não passam por aprovação**. São aceitos, indexados e rastreados pelo histórico do git ([ADR-006](#adr-006--fontes-do-vault-pasta-local-ou-repositório-git)).

#### Autoria por linha

O editor mostra, na linha do cursor, quem a escreveu e quando, como o blame inline das IDEs: `Fulano, há 15 minutos • título da mudança`.
- Fonte: `git blame --porcelain` da branch exibida, em cache por `(vault, caminho, commit)`.
- Linhas editadas e ainda não gravadas aparecem como `Você, não salvo`.
- O hover mostra o commit e o link para a solicitação de mudança de origem.

### Consequências

- Histórico e auditoria completos de quem propôs e quem aprovou cada mudança.
- A experiência de edição muda: a mudança não aparece para os outros até ser aprovada. A interface precisa deixar claro quando se está vendo a versão oficial e quando se está vendo o rascunho.
- Há necessidade de tela de revisão (lista de solicitações, diff, aprovar ou rejeitar) e de notificação dos admins.
- **Fora da primeira versão:** comentários por linha na revisão e espelhar as solicitações como PRs reais no provedor git (GitHub/Bitbucket).

## ADR-010 — MCP por time

- **Status:** Aceito — não implementado (fase 3)
- **Data:** 2026-12-08

### Contexto

Cada time quer conectar seus agentes de IA ao conhecimento **do próprio time**, sem enxergar o de outros times e sem burlar a aprovação.

### Decisão

- Um servidor MCP (`apps/mcp`) que reaproveita os serviços da API. Não duplica regra de negócio.
- Autenticação por **token de API** (`api_tokens`): pertence a um usuário, tem escopo de **um time** e permissão `read` ou `write`. O banco guarda só o hash; o token tem expiração e pode ser revogado.
- O agente enxerga **só os vaults do time** do token, e só a **branch principal**.
- Ferramentas de escrita **abrem ou atualizam uma solicitação de mudança** em nome do dono do token ([ADR-009](#adr-009--solicitações-de-mudança-fluxo-de-aprovação)). O MCP nunca grava direto na branch principal.
- O catálogo de ferramentas espelha a CLI do Obsidian ([referência](./referencia-obsidian.md#6-cli-do-obsidian-mainjs--appjs)): `read`, `search`, `search_context`, `links`, `backlinks`, `unresolved`, `tags`, `properties`, `outline`, `create`, `append`, `property_set`.

### Consequências

- Um mesmo usuário em dois times precisa de dois tokens (ou de um seletor de time na configuração).
- Toda escrita de agente passa por um humano (admin) antes de virar conhecimento oficial.
- O MCP depende das fases anteriores: serviços, times, solicitações de mudança e índice.

## ADR-011 — Acesso ao git pelo binário e edição direta na branch principal até a Etapa 4

- **Status:** Aceito — transitório (a parte de edição direta vale até a Etapa 4)
- **Data:** 2026-12-08
- **Complementa:** [ADR-001](#adr-001--git-como-fonte-da-verdade-das-notas) e [ADR-006](#adr-006--fontes-do-vault-pasta-local-ou-repositório-git). Ajusta temporariamente o [ADR-009](#adr-009--solicitações-de-mudança-fluxo-de-aprovação).

### Contexto

O [ADR-001](#adr-001--git-como-fonte-da-verdade-das-notas) deixou a escolha da lib git para a implementação. O [ADR-009](#adr-009--solicitações-de-mudança-fluxo-de-aprovação) exige solicitação de mudança em toda edição, mas esse fluxo só chega na Etapa 4.

### Decisão

1. **Wrapper próprio sobre o binário `git`**, sem `isomorphic-git` nem `simple-git`. Exige git ≥ 2.38 no servidor, por causa de `merge-tree --write-tree` (merge de 3 vias da Etapa 4) e `blame --porcelain` (autoria por linha). Endurecimento fixo: `core.hooksPath=/dev/null`, `core.fsmonitor=false`, `protocol.allow=never` com liberação explícita por protocolo, `credential.helper=` vazio, sem config global/sistema, `GIT_TERMINAL_PROMPT=0`; segredos só por `GIT_CONFIG_COUNT/KEY/VALUE` no ambiente, nunca em argv nem em mensagens de erro.
2. **Até a Etapa 4, a edição pela web comita direto na branch principal**, com o usuário como autor e o ATLAS como committer, e trava otimista por arquivo (409 se a nota mudou fora do ATLAS). A Etapa 4 troca esse caminho por rascunho `atlas/cr-<n>`.
3. **Só token HTTPS** para repositórios remotos nesta etapa; chave SSH fica para depois.
4. **Lock e watcher em memória** supõem uma única instância da API.

### Consequências

- O servidor e os testes passam a depender do binário `git`.
- Até a Etapa 4 não há aprovação de edição.
- Rodar mais de uma instância da API exige lock distribuído.

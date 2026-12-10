# Arquitetura

## Visão geral (alvo)
[[docs/referencia-obsidian]]
```
   Pessoas (navegador)                         Agentes de IA
          │ cookie de sessão                        │ token de API (escopo: 1 time)
   ┌──────▼───────┐                         ┌───────▼───────┐
   │  apps/web    │                         │  apps/mcp ⬜   │
   └──────┬───────┘                         └───────┬───────┘
          └────────────────┬────────────────────────┘
                   ┌───────▼────────────────────────────────┐
                   │ apps/api (Fastify)                     │
                   │ rotas → serviços → repositórios        │
                   │ auth · times · vaults · solicitações   │
                   │ usa @atlas/core                        │
                   └───┬──────────────────────────┬─────────┘
                       │                          │
        ┌──────────────▼─────────────┐   ┌────────▼──────────────────┐
        │ Vaults (git)               │   │ PostgreSQL                │
        │ pasta local  ou  clone de  │──▶│ primário: usuários,       │
        │ repositório remoto         │   │ sessões, times, vaults,   │
        │ branch principal +         │   │ solicitações, tokens      │
        │ branches atlas/cr-*        │   │ derivado: índice da       │
        └──────────────▲─────────────┘   │ branch principal          │
                       │                 └───────────────────────────┘
        Obsidian / IDE / git push (alterações externas, aceitas)
```

## Monorepo

| Pacote | Papel | Regras |
| :--- | :--- | :--- |
| `packages/core` (`@atlas/core`) | Domínio puro: parse de Markdown e metadados, resolução de links, grafo, merge de 3 vias. | Sem Node, browser, banco nem rede. Testado com `node --test`. |
| `apps/api` (`@atlas/api`) | Fastify 5 + Drizzle + PostgreSQL. Auth, times, vaults, git, solicitações de mudança. | Handlers finos; regra de negócio em serviços. |
| `apps/web` (`@atlas/web`) | React 19 + Vite 6 + Tailwind 4 + CodeMirror 6. | Fala só com `/api` (proxy do Vite). Visual segue a skill `atlas-ui`. |
| `apps/mcp` ⬜ | Servidor MCP por time ([ADR-010](./decisoes.md#adr-010--mcp-por-time)). | Reutiliza os serviços da API. |

## Status por componente

| Componente | Hoje | Alvo |
| :--- | :--- | :--- |
| Fonte das notas | ✅ Pasta local ou repositório git, na API e na web | Pasta local ou repositório git ([ADR-001](./decisoes.md#adr-001--git-como-fonte-da-verdade-das-notas), [ADR-006](./decisoes.md#adr-006--fontes-do-vault-pasta-local-ou-repositório-git)) |
| Vaults | 🟡 N vaults por usuário, na API e na web (dono provisório até os times) | N vaults por time |
| Identidade | 🟡 Só Google; token sem expiração; sem fallback anônimo | Google ou e-mail e senha; sessões no banco ([ADR-007](./decisoes.md#adr-007--identidade-e-sessões)) |
| Times e papéis | ⬜ | Super user, admin e membro ([ADR-008](./decisoes.md#adr-008--times-e-papéis)) |
| Edição | 🟡 Commit direto na branch principal com trava por arquivo ([ADR-011](./decisoes.md#adr-011--acesso-ao-git-pelo-binário-e-edição-direta-na-branch-principal-até-a-etapa-4)) | Solicitação de mudança com aprovação ([ADR-009](./decisoes.md#adr-009--solicitações-de-mudança-fluxo-de-aprovação)) |
| Autoria por linha | ⬜ | Blame inline no editor ([ADR-009](./decisoes.md#autoria-por-linha)) |
| Conflitos | 🟡 409 quando a nota mudou fora do ATLAS; merge de 3 vias na Etapa 4 | Merge de 3 vias ao aprovar ([ADR-003](./decisoes.md#adr-003--conflitos-resolvidos-por-merge-de-3-vias-padrão-do-obsidian)) |
| Índice | 🟡 `notes` derivado da branch principal (`blob_id`, `vaults.indexed_commit`), atualizado pelo diff do git; links reindexam o vault inteiro ao criar/apagar; tags recalculadas a cada request | Cache por hash + reindexação incremental da branch principal ([ADR-002](./decisoes.md#adr-002--postgresql-como-índice-derivado)) |
| Metadados | 🟡 Só wikilinks e tags ASCII | Formato `CachedMetadata` do Obsidian |
| Resolução de links | 🟡 Diverge do Obsidian ([problemas](./roadmap.md#core)) | Algoritmo do Obsidian ([referência](./referencia-obsidian.md#3-resolução-de-wikilinks)) |
| Busca | 🟡 Filtro no cliente, 240 primeiros caracteres | Full-text no Postgres |
| Grafo | 🟡 Canvas na thread principal, O(n²) | Web Worker, parâmetros do Obsidian, escopo do vault |
| Migrations | ✅ `drizzle-kit generate` / `migrate` (`apps/api/drizzle/`) | `drizzle-kit generate` / `migrate` |
| MCP | ⬜ | Fase 3 ([ADR-010](./decisoes.md#adr-010--mcp-por-time)) |

## API atual (`apps/api/src/routes`)

| Método | Rota | Arquivo |
| :--- | :--- | :--- |
| `GET` | `/api/health` | `app.ts` |
| `GET` | `/api/auth/status` · `/api/auth/google` · `/api/auth/google/callback` | `auth.ts` |
| `POST` | `/api/auth/logout` | `auth.ts` |
| `GET` `POST` | `/api/vaults` | `vaults.ts` |
| `GET` `DELETE` | `/api/vaults/:vaultId` | `vaults.ts` |
| `POST` | `/api/vaults/:vaultId/sync` | `vaults.ts` |
| `GET` `POST` | `/api/vaults/:vaultId/notes` (GET = notas, árvore e tags) | `notes.ts` |
| `GET` `PUT` `DELETE` | `/api/vaults/:vaultId/notes/:noteId` (PUT aceita `baseBlobId`) | `notes.ts` |
| `GET` | `/api/vaults/:vaultId/graph` · `/api/vaults/:vaultId/notes/:noteId/connections` | `graph.ts` |

Todas as rotas de vault exigem sessão (401) e respondem 404 para vault de outro usuário. As rotas de time (`/api/teams/:teamId/...`) chegam na Etapa 3.

## Fluxo de edição (alvo)

1. Usuário abre uma nota: vê a **branch principal**, com autoria por linha.
2. Começa a editar: o ATLAS cria ou reaproveita o rascunho dele (`atlas/cr-<n>`). O auto-save comita na branch do rascunho (debounce, uma requisição por vez, sem sobrescrever o que foi digitado durante o salvamento).
3. Usuário abre a solicitação de mudança. Os admins do time veem o diff.
4. Admin aprova: merge de 3 vias se a branch principal andou, squash-merge, `push` se o vault for remoto.
5. A reindexação incremental atualiza o índice só das notas afetadas e das que citam o nome delas.
6. Alterações externas (push, pasta local) seguem o passo 5 direto, sem aprovação.

## Modelo de dados

Fonte: `apps/api/src/db/schema.ts`. Migrations versionadas em `apps/api/drizzle/` (`npm run db:generate` / `npm run db:migrate`). Banco criado antes com `db:push` precisa de baseline: registrar a `0000` como aplicada em `drizzle.__drizzle_migrations`.

### Schema atual ✅

#### `users`
| Coluna | Tipo | Observação |
| :--- | :--- | :--- |
| `id` | uuid PK | |
| `email` | text, unique | Usado para casar o login Google (deveria ser `google_id`). |
| `name`, `avatar_url` | text | |
| `google_id` | text, unique | |
| `created_at`, `updated_at` | timestamptz | |

#### `vaults`
| Coluna | Tipo | Observação |
| :--- | :--- | :--- |
| `id` | uuid PK | |
| `user_id` | uuid FK → users (cascade) | Dono provisório até os times. Unique `(user_id, name)`. |
| `name` | text | |
| `source_kind` | text | `local` · `git`. |
| `local_path` | text | Pasta local. Unique. |
| `remote_url` | text | Repositório remoto (https). |
| `default_branch` | text | |
| `indexed_commit` | text | Último commit da branch principal indexado. |
| `status`, `last_error` | text | `ok` · `erro` e a mensagem do último erro. |
| `last_synced_at` | timestamptz | |

#### `vault_credentials`
| Coluna | Tipo | Observação |
| :--- | :--- | :--- |
| `vault_id` | uuid PK | |
| `kind` | text | |
| `username` | text | |
| `secret` | text | Cifrado (AES-256-GCM, `ATLAS_ENCRYPTION_KEY`). |

#### `notes`
| Coluna | Tipo | Observação |
| :--- | :--- | :--- |
| `id` | uuid PK | |
| `vault_id` | uuid FK → vaults (cascade) | |
| `path` | text | Caminho relativo com `.md`. Unique por vault (`notes_vault_path_idx`). |
| `title` | text | Basename sem extensão. |
| `content` | text | Conteúdo completo (derivado da branch principal). |
| `blob_id` | text | Id do blob git; base da trava de conflito (`baseBlobId`). |

#### `note_links`
| Coluna | Tipo | Observação |
| :--- | :--- | :--- |
| `source_note_id` | uuid FK → notes (cascade) | |
| `target_note_id` | uuid FK → notes (set null), **nulo = link fantasma** | Equivale ao `unresolvedLinks` do Obsidian. |
| `raw_target`, `subpath`, `alias`, `is_embed` | | `subpath` (`#heading`/`#^bloco`) é guardado mas não validado. |

Tags **não** são persistidas: são recalculadas do conteúdo em cada `GET /api/vaults/:vaultId/notes` e `/api/vaults/:vaultId/graph`.

### Schema alvo ⬜

Princípio: **tudo que vem das notas é derivado e reconstruível** a partir do repositório git ([ADR-002](./decisoes.md#adr-002--postgresql-como-índice-derivado)). Identidade, sessões, times, vaults e solicitações de mudança são os dados primários do banco.
fasjdhfvliasdhfça
```
Dados primários                                Índice derivado (só a branch principal)
───────────────                                ───────────────────────────────────────
users            platform_role, password_hash, notes          (vault_id, path, title, content_hash)
                 google_sub, email_verified_at  note_metadata  (content_hash PK → CachedMetadata)
sessions         token_hash, expires_at         note_links     (source, target|null, raw, subpath, alias)
teams            name, slug                     note_tags      (note_id, tag)
team_members     team_id, user_id, role         note_headings  (note_id, heading, level)
vaults           team_id, source_kind,          note_properties(note_id, key, value)
                 local_path | remote_url,       notes.search   (tsvector)
                 default_branch, indexed_commit
change_requests  vault_id, number, author_id,
                 branch, base_commit, status,
                 reviewed_by, merged_commit
vault_credentials vault_id, secret (criptografado)
invites          email, team_id, role, expira
api_tokens       user_id, team_id, scope (fase 3)
```

#### Tabelas primárias (resumo)

| Tabela | Campos principais | Regra |
| :--- | :--- | :--- |
| `users` | `email` (unique), `name`, `platform_role` (`superuser`\|`user`), `password_hash` (argon2id, nulo se só Google), `google_sub` (unique, nulo se só senha), `email_verified_at`, `disabled_at` | Primeira conta da instalação = `superuser`. |
| `sessions` | `user_id`, `token_hash` (unique), `expires_at`, `last_seen_at`, `user_agent`, `ip` | O token em si só existe no cookie. |
| `teams` | `name`, `slug` (unique), `created_by` | |
| `team_members` | PK `(team_id, user_id)`, `role` (`admin`\|`member`) | Pelo menos um admin por time. |
| `vaults` | `team_id`, `name`, `slug`, `source_kind` (`local`\|`git`), `local_path` ou `remote_url`, `default_branch`, `indexed_commit` | Unique `(team_id, slug)`. |
| `vault_credentials` | `vault_id`, `kind` (`token`\|`ssh_key`), `secret` | Criptografado com chave do ambiente (`ATLAS_ENCRYPTION_KEY`). |
| `change_requests` | `vault_id`, `number` (sequencial por vault), `author_id`, `title`, `description`, `branch`, `base_commit`, `head_commit`, `status` (`draft`\|`open`\|`needs_update`\|`merged`\|`rejected`\|`discarded`), `reviewed_by`, `reviewed_at`, `merged_commit` | Diff calculado do git, não guardado. |
| `invites` | `email`, `team_id`, `role`, `token_hash`, `expires_at`, `accepted_at` | |
| `api_tokens` | `user_id`, `team_id`, `name`, `token_hash`, `scope` (`read`\|`write`), `expires_at`, `revoked_at` | Fase 3. |

Papéis e fluxos: [Usuários, times e permissões](./produto.md#usuários-times-e-permissões). Aprovação: [ADR-009](./decisoes.md#adr-009--solicitações-de-mudança-fluxo-de-aprovação).

#### Decisões do índice (inspiradas no Obsidian)

- **Cache endereçado por conteúdo:** `note_metadata` é indexado pelo SHA-256 do conteúdo. Se o hash não mudou, não reprocessa — igual ao `metadataCache[hash]` do Obsidian.
- **Formato dos metadados = `CachedMetadata` do Obsidian** (`links`, `embeds`, `tags`, `headings`, `sections`, `blocks`, `listItems`, `frontmatter`, `frontmatterLinks`, cada um com `position`). Facilita compatibilidade e o MCP.
- **Reindexação incremental:** ao criar/renomear/apagar uma nota, re-resolver só as notas cujos links (resolvidos ou fantasmas) citam o nome afetado.
- **Tags com Unicode** (`#regra-de-negócio`), normalizadas em minúsculas para consulta, preservando a grafia original para exibição.

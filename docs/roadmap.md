# Roadmap

Ordem pensada para chegar logo a uma ferramenta que **times** usem de verdade. O MCP vem depois. Cada etapa termina com typecheck, testes, revisão (`/fechar-tarefa`) e documentação em dia (`/registrar-tarefa`).

## Etapa 0 — Base do projeto ✅ (2026-12-08)
- [x] Repositório git, `.gitignore`, script `typecheck`
- [x] Documentação: visão, arquitetura, modelo de dados, multiusuário, ADRs 001–010, referência do Obsidian
- [x] `CLAUDE.md`, agentes e skills do projeto (`.claude/`)
- [ ] askldfjhgaçksjldhfçlkashdçflkas

## Etapa 1 — Fundação técnica ✅ (2026-12-08)
- [x] Lint + formatador e script `lint`
- [x] Migrations versionadas (`drizzle-kit generate` / `migrate`)
- [x] Camada de **serviços e repositórios** na API (handlers finos, reaproveitáveis pelo MCP)
- [x] Testes de integração da API

## Etapa 2 — Vaults em git ✅ (2026-12-09) ([ADR-001](./decisoes.md#adr-001--git-como-fonte-da-verdade-das-notas), [ADR-006](./decisoes.md#adr-006--fontes-do-vault-pasta-local-ou-repositório-git))
- [x] Abstração de fonte do vault: pasta local e repositório remoto (ler, escrever, commitar, branches sem checkout) — camada em `apps/api/src/git/` (2026-12-08); ligação à API na próxima entrega
- [x] Detecção de alterações externas (watcher na pasta local; fetch no remoto)
- [x] Vários vaults por dono (antes dos times: 1 usuário → N vaults) — concluído em 2026-12-09
- [x] Remover a integração com Google Drive — concluído em 2026-12-09

## Etapa 3 — Identidade, times e papéis ([ADR-007](./decisoes.md#adr-007--identidade-e-sessões), [ADR-008](./decisoes.md#adr-008--times-e-papéis))
- [ ] Sessões no banco; login Google (state + PKCE) e e-mail e senha; sem fallback anônimo
- [ ] Super user, times, admin e membro; `requireTeamRole` em todas as rotas
- [ ] Telas: times, membros, convites, conexão de vault — conexão de vault pronta (2026-12-09)

## Etapa 4 — Solicitações de mudança ([ADR-009](./decisoes.md#adr-009--solicitações-de-mudança-fluxo-de-aprovação), [ADR-003](./decisoes.md#adr-003--conflitos-resolvidos-por-merge-de-3-vias-padrão-do-obsidian))
- [ ] Rascunho por usuário (`atlas/cr-<n>`), auto-save comitando na branch
- [ ] Abrir, revisar (diff), aprovar com merge de 3 vias e squash, rejeitar
- [ ] Alternar "versão oficial" ↔ "minha versão"
- [ ] Autoria por linha no editor (blame inline)

## Etapa 5 — Paridade com o Obsidian ([ADR-002](./decisoes.md#adr-002--postgresql-como-índice-derivado), [ADR-005](./decisoes.md#adr-005--compatibilidade-com-o-obsidian))
- [ ] Resolvedor de links do Obsidian com fixtures de teste
- [ ] Parser `CachedMetadata`: frontmatter, aliases, headings, blocos, tarefas, tags Unicode
- [ ] Índice por hash + reindexação incremental; busca full-text
- [ ] Renomear atualiza links; preview com links clicáveis; grafo em Web Worker

## Etapa 6 — MCP ([ADR-010](./decisoes.md#adr-010--mcp-por-time))
- [ ] `apps/mcp` sobre os serviços da API
- [ ] Tokens de API por time (leitura e escrita)
- [ ] Ferramentas espelhando a CLI do Obsidian; escrita abre solicitação de mudança

> Itens da Etapa 5 que são baratos e isolados no `@atlas/core` (resolvedor de links, tags Unicode) podem ser puxados antes, em paralelo, sem depender das etapas 2–4.

## Problemas conhecidos

Levantamento da revisão de 2026-12-08. Linhas de referência valem para esse snapshot. Quando corrigir um item, remova-o daqui e registre no `CHANGELOG.md`.

Severidade: 🔴 crítico (segurança/perda de dados) · 🟠 alto (funcionalidade quebrada) · 🟡 médio · ⚪ baixo.

Itens marcados com **(legado Drive)** somem quando o [ADR-001](./decisoes.md#adr-001--git-como-fonte-da-verdade-das-notas) for implementado. Não vale a pena corrigi-los antes.

### Segurança e sessão

| Sev. | Problema | Onde |
| :---: | :--- | :--- |
| 🔴 | Token de sessão = `user.id` assinado: não expira, não é revogável; vai na URL (`?auth_token=`) e fica no `localStorage`. | `routes/auth.ts:55-64`, `apps/web/src/hooks/useAuth.ts:18` |
| 🟠 | OAuth sem parâmetro `state` (login CSRF); usuário casado por e-mail, não por `google_id`. | `services/googleOAuth.ts:14-19`, `services/authService.ts:46` |
| 🟡 | `SESSION_SECRET` com valor padrão no código; cookie sem `secure`. | `app.ts:41`, `routes/auth.ts:55-64` |

### Core

| Sev. | Problema | Onde |
| :---: | :--- | :--- |
| 🟠 | `[[Pasta/Nota]]` não resolve quando a nota está em `X/Pasta/Nota.md` (falta o casamento por sufixo do Obsidian). | `packages/core/src/wikilink.ts:131` |
| 🟠 | Regex de tags só ASCII: `#regra-de-negócio` vira `#regra-de-neg`. Aceita tags só numéricas. Regex duplicada no preview. | `wikilink.ts:6`, `apps/web/src/components/MarkdownPreview.tsx:86` |
| 🟡 | Resolução não prioriza notas da pasta da origem; tenta caminho relativo mesmo sem `./`; busca linear em todas as notas por link. | `wikilink.ts:107-143` |
| 🟡 | Anexos (`![[img.png]]`) ganham `.md` e viram sempre link fantasma. `[[A\|B]]` em tabela vira alvo `A\`. `[[#heading]]` é descartado. | `wikilink.ts:45-88` |
| 🟡 | Links fantasma diferenciam maiúsculas (`[[Foo]]` e `[[foo]]` = 2 nós). | `packages/core/src/graph.ts:47` |
| ⚪ | `normalizeNotePath` aceita segmentos `..`. A gravação já usa `toVaultNotePath`; só a resolução de links usa a função antiga. | `wikilink.ts:84` |

### Web

| Sev. | Problema | Onde |
| :---: | :--- | :--- |
| 🟡 | Auto-save: um PUT ainda em andamento quando a pessoa abre outra nota devolve e reexibe a nota antiga; PUTs podem chegar fora de ordem. | `apps/web/src/hooks/useVault.ts` (`saveCurrentNote`) |
| 🔴 | Trocar de nota ou fechar aba com alterações pendentes descarta a edição. | `apps/web/src/hooks/useVault.ts` (`openNoteById`/`closeTab`) |
| 🟠 | Wikilinks e tags no preview não são clicáveis: o react-markdown 10 zera hrefs `atlas-wiki://`/`atlas-tag://` (falta `urlTransform`). | `MarkdownPreview.tsx:84-87` |
| 🟡 | Cada auto-save dispara 5 requests, incluindo o conteúdo de todas as notas (`/api/vault` e `/api/graph`). | `useVault.ts:86-105` |
| 🟡 | Grafo: Canvas na thread principal, repulsão O(n²), `requestAnimationFrame` que nunca para; forças multiplicadas por constantes que não correspondem às do Obsidian. | `components/GraphCanvas.tsx:125-154,264` |
| ⚪ | Código: `SettingsModal.tsx` com cerca de 290 linhas; Esc tratado à mão nos modais em vez de `useDismiss`; filtro duplicado em `ConnectVaultModal`; seletor git/local sem `aria-pressed`. | `components/settings/SettingsModal.tsx`, `components/vault/ConnectVaultModal.tsx` |
| ⚪ | "Copiar minha versão" não avisa se a cópia falhou nem confirma o sucesso. | `components/editor/NoteWorkspace.tsx` |
| ⚪ | Modais sem trap de foco e sem devolver o foco ao fechar. | `SettingsModal.tsx`, `ConnectVaultModal.tsx` |
| ⚪ | Cor fixa `#09090b` nas telas de carregamento. | `App.tsx` |
| ⚪ | A web não tem testes automatizados. | `apps/web` |
| ⚪ | Favoritos e o botão de Ajuda da barra lateral ficaram fora da Entrega 2C. | `components/sidebar/VaultSidebar.tsx` |

### API e dados

| Sev. | Problema | Onde |
| :---: | :--- | :--- |
| 🟡 | Criar ou apagar nota reindexa os links do vault inteiro; tags recalculadas a cada request. | `services/vaultIndexer.ts`, `services/notesService.ts`, `services/graphService.ts` |
| ⚪ | Pasta local pode ser conectada por qualquer usuário dentro das raízes permitidas; até os times (Etapa 3), não há restrição de raiz por usuário. | `services/vaultOriginGuard.ts` |
| 🟡 | Busca só nos primeiros 240 caracteres, filtrada no cliente. | `routes/notes.ts:49` |

### Camada git (Etapa 2)

| Sev. | Problema | Onde |
| :---: | :--- | :--- |
| ⚪ | Janela mínima entre a checagem de conflito e a gravação no disco: se o Obsidian salvar o mesmo arquivo nesse intervalo, a edição dele se perde. | `apps/api/src/git/localFolderSource.ts` |
| ⚪ | Qualquer falha do `update-index` é reportada como "conflito entre arquivo e pasta", mesmo com outra causa. | `apps/api/src/git/plumbing.ts` |
| ⚪ | Ao desfazer uma gravação que falhou, pastas vazias criadas pelo ATLAS ficam no disco. | `apps/api/src/git/localFolderSource.ts` |
| ⚪ | No timeout, o processo `git-remote-https` pode ficar órfão; a limpeza de segredos nas mensagens cobre só o valor completo do header. | `apps/api/src/git/gitRunner.ts` |
| ⚪ | `toVaultNotePath` aceita caracteres que o Obsidian rejeita em nomes (`* ? " < > : \|`). Tratar na Etapa 5. | `packages/core/src/paths.ts` |
| ⚪ | DNS rebinding: o host da URL remota é validado na conexão, mas o git resolve de novo a cada `fetch`/`push`. | `services/vaultOriginGuard.ts` |
| ⚪ | Se o watcher sincronizar entre o commit de um rename e o sync da requisição, a nota renomeada ganha id novo (a resposta já devolve a nota certa). Resolver na Etapa 4, segurando o lock do índice durante o commit. | `services/notesService.ts`, `services/vaultIndexer.ts` |
| ⚪ | Lock e watcher em memória: a API não pode rodar em mais de uma instância (ADR-011). | `apps/api/src/git/keyedMutex.ts` |

### Projeto

| Sev. | Problema |
| :---: | :--- |
| 🟡 | Sem testes na web; testes da API usam repositórios em memória (sem Postgres real) e testes do core cobrem só o caminho feliz. |
| ⚪ | Typecheck de api/web depende de `packages/core/dist` existir (por isso o script `npm run typecheck` builda o core antes). |
| 🟡 | `drizzle-orm` 0.40 tem alerta de SQL injection por escape incorreto de identificadores (correção na 0.45, versão major; `drizzle-kit` 0.30 → 0.31 junto). Hoje os identificadores vêm só do schema estático, sem entrada do usuário. |
| ⚪ | `rea-agents` está nas devDependencies só porque o servidor MCP do REA da máquina aponta para `node_modules/.bin/rea` deste projeto. Instale o REA globalmente, atualize o registro do MCP e remova a dependência. |

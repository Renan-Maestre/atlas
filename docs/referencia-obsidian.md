# Referência: Obsidian 1.15.1 (engenharia reversa via REA)

Comportamentos do Obsidian que o ATLAS usa como especificação. Substitui a análise anterior gerada com Gemini (documentos originais no commit `4c70645`), que tinha lacunas e uma conclusão errada sobre conflitos.

**Legenda:** 🔎 **observado** no código distribuído · 💭 **inferência** · ❓ **desconhecido**. Nada aqui foi observado em execução: toda a análise é estática.

## Método

| Item | Valor |
| :--- | :--- |
| Artefato | `Obsidian-1.15.1.AppImage` — SHA-256 `515ff49b…a51a` |
| Extração | squashfs do AppImage extraído **sem executar** (offset do ELF + `unsquashfs`) |
| Pacote analisado | `resources/obsidian.asar` — SHA-256 `42bf7f34…b2eb`, 369 arquivos / 26 diretórios |
| Ferramenta | REA (`rea-agents` 7.x): `inspect_artifact`, `extract_artifact`, `analyze_javascript_application` + leitura dirigida do JS minificado |
| Data | 2026-12-08 |

Arquivos principais do `obsidian.asar`:

| Arquivo | Tamanho | Papel |
| :--- | ---: | :--- |
| `app.js` | 3,37 MB | Renderer: vault, `MetadataCache`, editor, grafo, Sync, handlers da CLI |
| `main.js` | 220 KB | Processo principal Electron: janelas, protocolo `obsidian://`, **servidor da CLI** |
| `worker.js` | 198 KB | Web Worker que faz o parse de Markdown e extrai metadados |
| `sim.js` | 18 KB | Web Worker da física do grafo (WASM) |

> Limite da análise: o REA marcou cobertura semântica **parcial** nos bundles minificados (~31 mil itens desconhecidos e nenhum canal IPC literal, por causa do aliasing). As conclusões abaixo vêm de trechos lidos diretamente; nomes minificados (`gs`, `sw`, `aJ`…) mudam entre versões.

---

## 1. Parse de metadados (`worker.js`)

O app envia o conteúdo **binário** do arquivo ao worker (`postMessage({metadataCache: buffer})`). O worker decodifica UTF-8, monta uma AST do Markdown e devolve um `CachedMetadata`:

```ts
{
  v: number,                       // versão do parser
  links?:        { link, original, displayText, position }[],
  embeds?:       { link, original, displayText, position }[],
  tags?:         { tag, position }[],
  headings?:     { heading, level, position }[],     // só headings de nível raiz
  sections?:     { type, position, id? }[],          // um por bloco de topo
  blocks?:       Record<idEmMinusculas, { id, position }>,  // blocos ^id
  listItems?:    { position, parent, task?, id? }[], // task = caractere do checkbox
  footnotes?, footnoteRefs?, referenceLinks?,
  frontmatter?, frontmatterPosition?, frontmatterLinks?
}
```

- Campos vazios são **removidos** do objeto (não vêm como `[]`).
- `position` = `{ start: {line, col, offset}, end: {...} }`.
- O texto de exibição padrão de `[[a#b#c]]` é `a > b > c`.

## 2. Índice de metadados (MetadataCache)

🔎 Observado.

Persistido no **IndexedDB** `<appId>-cache`, com dois stores:

| Store | Chave | Valor |
| :--- | :--- | :--- |
| `file` | caminho | `{ mtime, size, hash }` |
| `metadata` | SHA-256 do conteúdo | `CachedMetadata` |

O cache é **endereçado por conteúdo**: dois arquivos idênticos compartilham os metadados. Ciclo de vida:

1. **Ao iniciar:** carrega os dois stores; para cada arquivo do vault, se `mtime`/`size` mudaram ou o hash não tem metadado, reprocessa; senão só enfileira a resolução de links.
2. **`computeFileMetadataAsync`:** lê o binário → `sha256` → se já existe `metadataCache[hash]`, reaproveita; senão manda ao worker. Avisa se demorar mais de 10 s. Fila **sequencial** (um arquivo por vez no worker).
3. **Limpeza:** a cada 10 min apaga metadados cujo hash não é mais referenciado por nenhum arquivo.
4. **Eventos:** `changed(file, data, cache)`, `deleted`, `resolve`, `resolved`, `finished`.
5. **Ignorados:** `userIgnoreFilters` (regex ou prefixo de caminho) saem de tags/busca/links.

### Resolução de links (`resolvedLinks` / `unresolvedLinks`) 🔎

- `resolvedLinks[origem][destino] = contagem` e `unresolvedLinks[origem][textoDoLink] = contagem`.
- `resolveLinks(arquivo)` percorre links + embeds + frontmatterLinks da nota e resolve cada um com `getFirstLinkpathDest`.
- **Incremental (`updateRelatedLinks`):** ao criar um arquivo, só são reprocessadas as notas cujo `resolvedLinks` ou `unresolvedLinks` contém o **basename** do arquivo afetado.
- `isCacheClean()` = nenhuma tarefa de parse em andamento e fila de resolução vazia.

## 3. Resolução de wikilinks

`getLinkpathDest(linkpath, sourcePath)` 🔎 — retorna candidatos ordenados; `getFirstLinkpathDest` pega o primeiro.

1. `linkpath` vazio (`[[#heading]]`) → a própria nota de origem.
2. Busca candidatos no mapa `uniqueFileLookup` pelo **basename em minúsculas** (tenta com e sem `.md`). Sem candidato → não resolvido.
3. Se o link é só o nome do arquivo e existe **um** candidato → ele.
4. Se começa com `./` ou `../` → resolve relativo à pasta da origem e procura correspondência exata.
5. Remove `/` inicial e procura **caminho exato a partir da raiz**.
6. Se o link original começava com `/` e não achou → não resolvido.
7. Senão: candidatos cujo caminho **termina com** o link. Os que estão **dentro da pasta da nota de origem** vêm primeiro; dentro de cada grupo, **caminho mais curto** primeiro.

Detalhes:
- Comparação sempre **sem diferenciar maiúsculas**.
- O teste de sufixo é por string (`endsWith`), sem exigir `/` antes. 💭 Pode casar `xNota.md` com `[[Nota]]`; o ATLAS pode ser mais estrito sem prejuízo prático.
- Aliases do frontmatter **não** entram na resolução; entram só na **sugestão** de links (`getLinkSuggestions`).
- O formato do link gerado depende de `newLinkFormat` (shortest/relative/absolute) e `useMarkdownLinks`.

## 4. Renomear e atualizar links

`fileManager.renameFile` → `runAsyncLinkUpdate`:
1. Espera o cache ficar limpo.
2. Coleta todas as referências que hoje resolvem para o arquivo.
3. Renomeia.
4. Reescreve os links afetados (`updateInternalLinks`). Se `alwaysUpdateLinks` estiver desligado, pergunta antes, mostrando "N links em M arquivos".

## 5. Conflitos no Obsidian Sync

🔎 Observado.

Configuração `conflictAction`, com padrão **`"merge"`** (a outra opção é `"conflict"`).

| Situação | Comportamento |
| :--- | :--- |
| `.md` alterado local e remotamente, com base conhecida | Backup local (`storeTextFileBackup`) → **merge de 3 vias** com diff-match-patch: `patch_apply(patch_make(base, diff_main(base, local)), remoto)` → log "Merge successful". |
| `.md` sem base (primeira sincronização) | Se o arquivo local foi criado há menos de 3 min, o remoto vence (com backup); senão vence o `mtime` mais recente. |
| `conflictAction = "conflict"` | Cria `Nome (Conflicted copy <dispositivo> <AAAAMMDDHHmm>).md` com a versão local; o original recebe a remota. |
| Arquivo vs. pasta com mesmo nome | Renomeia o local para `Nome (Conflicted copy).ext`. |
| `.json` de configuração | Merge raso por chave: o remoto sobrescreve chave a chave. |

O Sync também guarda o estado em IndexedDB (`<appId>-sync`) e há um store separado de backups locais (`<appId>-backup`, índices `path` e `ts`).

## 6. CLI do Obsidian (`main.js` + `app.js`)

O processo principal abre um **servidor local** (`net.createServer` em socket Unix / named pipe no Windows). Cada conexão envia uma linha JSON `{ argv, tty, cwd }`; o comando é repassado à janela do vault, que executa `window.handleCli(argv)`.

- Precisa estar habilitada em *Settings → General → Advanced* (senão responde "Command line interface is not enabled").
- Sintaxe: `comando chave=valor flag`, com `vault=<nome>` opcional como primeiro argumento. Saída em texto ou `format=json|csv|tsv|md`; `--copy` copia para a área de transferência.
- Se o último argumento for uma URI `obsidian://` ou um caminho existente, ela abre isso em vez de rodar um comando.

**115 comandos** registrados (71 do núcleo + 44 de plugins internos). Os mais relevantes para o MCP do ATLAS:

| Grupo | Comandos |
| :--- | :--- |
| Arquivos | `files`, `folders`, `file`, `folder`, `read`, `create`, `append`, `prepend`, `move`, `rename`, `delete`, `open` |
| Grafo | `links`, `backlinks`, `unresolved`, `orphans`, `deadends` |
| Metadados | `tags`, `tag`, `aliases`, `properties`, `property:read`, `property:set`, `property:remove`, `outline`, `tasks`, `task` |
| Busca | `search`, `search:context` (com `query`, `path`, `limit`, `case`, `format`) |
| Consultas | `bases`, `base:query`, `base:views`, `base:create` |
| Histórico | `history`, `history:read`, `history:restore`, `diff`, `sync:history`, `sync:read`, `sync:restore` |
| Outros | `daily:*`, `templates`, `template:read`, `wordcount`, `vault`, `version`, `commands`, `command`, `eval` |

💭 Essa lista é um bom modelo para o catálogo de ferramentas do MCP: as mesmas operações, com parâmetros nomeados e saída JSON.

## 7. Grafo (`sim.js` + `app.js`)

- Física num Web Worker, calculada por um módulo **WebAssembly** (`simulate(..., alpha, center, linkStrength, linkDistance, -repel, 0.9, ...)`), a cerca de 60 fps (`1000/60` ms). Para quando `alpha` < 0,001.
- Posições voltam em `Float32Array` sobre `SharedArrayBuffer` (com contador de versão `Uint32`) ou num `ArrayBuffer` transferível.
- Arrastar um nó fixa `fx`/`fy` (`forceNode`).

| Grupo | Padrões |
| :--- | :--- |
| Forças | `centerStrength 0.1`, `repelStrength 10` (enviado como `-r`, mínimo 1), `linkStrength 1`, `linkDistance 250`, amortecimento `0.9` |
| Filtros | `showOrphans true`, `hideUnresolved false`, `showTags false`, `showAttachments false` |
| Grafo local | `localFile null`, `localJumps 1`, `localForelinks true`, `localBacklinks true`, `localInterlinks false` |
| Exibição | `showArrow false`, `textFadeMultiplier 0`, `nodeSizeMultiplier 1`, `lineSizeMultiplier 1` |

## 8. Outros pontos

- Tags agregadas por hierarquia (`a/b/c` conta para `a/b` e `a`), sem diferenciar maiúsculas, exibidas com a grafia mais frequente.
- Busca e Bases têm operadores como `file`, `path`, `folder`, `name`, `tags`, `ctime`, `mtime`, `size`, `ext`, além de tipos de propriedade (`text`, `number`, `date`, `datetime`, `checkbox`, `multitext`).
- O protocolo `obsidian://` é registrado com `setAsDefaultProtocolClient`.

## Desconhecidos ❓

- Algoritmo interno da busca (ranking, tokenização, operadores booleanos completos) — não analisado.
- Regras exatas do tokenizador de tags (`aE`) para caracteres especiais — verificar com fixtures antes de implementar.
- Protocolo de rede do Obsidian Sync (servidor, criptografia) — fora do escopo.
- Nenhum comportamento foi confirmado em execução.

## Evidência

O bundle completo de evidências do REA (≈86 MB, 11 registros) foi exportado fora do repositório. IDs dos registros principais (reimportáveis com `import_evidence_bundle`):

- Inventário do `obsidian.asar`: `ev_79d74647c7f5…`
- Extração de `app.js`, `main.js`, `worker.js`, `sim.js`: `ev_1cc3cb166188…`
- Análise JS de `main.js`/`sim.js`/`worker.js`: `ev_36e7680ffc79…`

---
name: papis
description: Manage the user's papis bibliography library from the shell. Use when the user mentions papis or their library or bibliography, or wants to find, add, tag, update, cite, export or remove papers.
disable-model-invocation: true
---

# papis

The installed `papis` is the fork's `integration` build (`~/projects/_fork/papis`). It still has known faults; each workaround below names the fork issue that will remove it (`#N` is `Po1ynomial/papis#N`).

## Every call

- Run `papis … </dev/null` with a bash tool timeout. Editors, the picker and confirmations otherwise wait for input forever.
- Use long flags only. Short flags mean different things in different commands.
- stdout carries data only; logs and warnings go to stderr. Add `--log WARNING` (before the subcommand) to drop INFO lines.
- Pass `--all` to every command that takes a query. Without it, a query matching several documents opens the picker, which fails without a terminal and still exits 0 (until #4).
- Once a document is identified, target it with `papis_id:<id>`.

## Reading the outcome

- Exit 2: bad usage (unknown option value, unknown command). Exit 1: the command failed.
- Exit 0 does not prove anything happened (until #5). Check stderr for these markers:

  | stderr contains | Meaning |
  |---|---|
  | `No documents retrieved` | The query matched nothing |
  | `Cannot show the picker` | Several matches and no `--all` |
  | `Duplication Warning` | `add` found an existing document and added nothing |
  | `has no files attached` | The document has no files |

- After a write, re-query the document to confirm the change.

## Finding documents

Query syntax: `key:value` terms, joined by `AND` (default), `OR` or `NOT`. Matching is case-insensitive and values are regexes; a term without a key searches all fields. Quote values with spaces: `title:"computable numbers"`.

```bash
papis list --all 'author:turing year:19[34].' \
  --format '{doc[papis_id]}\t{doc[year]}\t{doc[author]}\t{doc[title]}'
papis export --all --format json 'author:turing'   # full records, incl. _papis_local_folder
papis list --all --file 'papis_id:<id>'            # attached file paths
papis export --all --format bibtex 'papis_id:<id>' # citation; also csl, csv, json, typst, yaml
```

Missing keys print as empty strings in `--format`.

## Adding

```bash
papis add --batch --from doi 10.1112/plms/s2-42.1.230 paper.pdf
papis add --batch --set author 'Alan Turing' --set title 'On Computable Numbers' --set year 1936
```

Other sources: `papis add --list-importers`. Leave `tags` out of `add --set`.

After adding:

1. Find the new id by re-querying a unique field, e.g. `papis list --all 'doi:<doi>' --format '{doc[papis_id]}'`. `add` does not print it (until #6). A `Duplication Warning` means nothing was added.
2. Fix field types: `papis doctor --all 'papis_id:<id>' --checks field-type --fix`. `add --set` stores every value as a string, e.g. `year: '1936'` (until #3).
3. Add tags: `papis tag 'papis_id:<id>' --add physics --add history`.

## Changing

```bash
papis update --batch 'papis_id:<id>' --set journal Mind
papis update --batch 'papis_id:<id>' --append tags physics
papis update --batch 'papis_id:<id>' --remove tags physics
papis tag 'papis_id:<id>' --add physics --remove obsolete
```

For list fields (`tags`, `files`, `author_list`), change items with `--append`/`--remove` or `tag`. To replace a whole list, pass a Python literal: `--set tags "['a', 'b']"`. A plain string like `--set tags "a b"` is split into characters (until #3).

## Destructive commands

Destructive: `rm` (document, `--file` or `--notes`), `mv`, `update --drop`, `tag --drop`, and any write whose query matches more than one document.

1. Resolve the exact documents with `papis list --all '<query>' --format '{doc[papis_id]}\t{doc[title]}'`.
2. List the outcomes for the user: each document (id, title, folder) and what will be deleted, moved or overwritten.
3. Ask for a verbatim confirmation phrase, e.g. "Reply `confirm rm 2` to proceed." Proceed only on that exact reply; anything else cancels.
4. Run the command with the resolved ids, e.g. `papis rm --force 'papis_id:<id>'` or `papis mv --batch --all --to <path> 'papis_id:<id>'`.
5. Re-query to verify. `rm` exits 0 even when nothing matched (until #5).

`merge` always goes through the picker. Leave it to the user and give them the two ids.

## Interactive commands

| Instead of | Do |
|---|---|
| `edit` | `update --set` / `--append` / `--remove` |
| `open` | Give the user the path from `list --file` |
| `browse` | `papis browse --print 'papis_id:<id>'` and give the user the URL |
| `merge`, `init`, `serve`, `config` changes | Leave to the user |

## Libraries and experiments

- Commands use the default library. List libraries with `papis list --libraries`; choose one with `papis --lib NAME …` or a path with `papis --lib /path/to/dir …`.
- To try a command whose effect is unclear, run it against a sandbox library first:

  ```bash
  SBX=$(mktemp -d)
  export PAPIS_CONFIG_DIR="$SBX/config" XDG_CACHE_HOME="$SBX/cache"
  mkdir -p "$PAPIS_CONFIG_DIR" "$SBX/lib"
  printf '[settings]\ndefault-library = sandbox\n\n[sandbox]\ndir = %s/lib\n' "$SBX" > "$PAPIS_CONFIG_DIR/config"
  ```

  A notice about a deprecated config folder then appears on stderr; ignore it.

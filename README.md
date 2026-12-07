# Examples of ZP Příloha 14 — data of the entity server

This repository is the database of the entity server (`zp-pril14-server`). It
holds the confirmed examples of appendix 14 of the Czech archival description
rules (Základní pravidla pro zpracování archiválií) as the application ELZA
uploaded them.

**The server is the only writer.** Do not commit, push or edit files here. The
server refuses to start on a history it did not write. Reading is free:
`git log`, `git diff`, `git show`, `git clone`, `git fetch`.

This file describes layout version 2 (`layout` in `store.json`).

## Files

| File | Content |
|---|---|
| `entities/<number>.xml` | one entity at its current revision, as a CAM v2 `<entity>` (namespace `http://cam.tacr.cz/2025`) |
| `invalid.txt` | the invalidated entities, sorted by number: `<number>`, or `<number> <replacing number>` for a replaced entity |
| `store.json` | the layout version, the number of the next new entity and the transaction that made this commit |

- The number of an entity is its permanent key. It is never changed or given
  again. A file is never moved, renamed or deleted; an invalidated entity keeps
  its file.
- Every invalidated entity is in `invalid.txt`, and only an invalidated entity.
  The list repeats the state that is in the XML (`state`, `replacedBy`).
- The server keeps no order of the entities: ELZA orders them.
- All files are UTF-8 with LF line ends, stored byte for byte
  (`.gitattributes`).

## History

One commit is one transaction. The commits form one line on the branch `main`.

- `store.json` of a commit names its transaction: `transaction.id` is the UUID
  that ELZA gets in the change feed. The other fields say when, by whom and how
  the change was made (`source`: `origin`, `import`, `batch`, `invalidate`,
  `restore`, `upgrade`).
- The entities a transaction changed are the files the commit changes under
  `entities/`.
- The commit message is for people: a subject and the line
  `Transaction: <uuid>`. The server does not read it.

Useful commands:

```
git log --format='%h %ad %an  %s' --date=iso      all transactions
git log -- entities/123.xml                       history of entity 123
git show <commit>:entities/123.xml                entity 123 as of a commit
git diff <commit>~ <commit> -- entities/          what a transaction changed
git log --grep='Transaction: <uuid>'              the commit of a transaction
```

## Backup

`git clone` or `git fetch` from another machine, or `git bundle`. A copy is
consistent at any time, because a commit appears as a whole.

The server may push the branch `main` to another repository after every
commit (`zp14.git.push-branch`): there the same line of commits is the branch
of one installation, e.g. `prod`, and this file still names it `main`.

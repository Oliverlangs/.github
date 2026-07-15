# `.github` — Community health files (Oliverlangs)

Este repo hospeda os **defaults compartilhados** por todos os repositórios do user `Oliverlangs` (Grupo OLV):

- `profile/README.md` — bio pública exibida no perfil do user
- `PULL_REQUEST_TEMPLATE.md` — template padrão de PR
- `ISSUE_TEMPLATE/` — templates de issues (bug, feature, chore)
- `CODEOWNERS` — fallback global de ownership
- `SECURITY.md` — política de disclosure de vulnerabilidades

Qualquer repo do user que **não tenha** o arquivo correspondente localmente vai herdar o daqui.

## Taxonomia canonical (Company / Empresa / Projeto / Time / Tarefas)

Ver `~/brain/wiki/github-structure-olv.md` (source of truth).

### Labels padronizadas (aplicadas cross-repo)

| Grupo | Labels | Uso |
|-------|--------|-----|
| Priority | `priority:P0` `P1` `P2` `P3` | Prioridade quinzenal |
| Type | `type:feat` `fix` `chore` `docs` `refactor` `perf` `test` | Conventional Commits |
| Area | `area:frontend` `backend` `infra` `data` `ai-agent` `brain` | Camada técnica |
| Company | `company:olv-hq` `olivers` `langs1774` `apizza` `rajah` `databite` `canaisdark` `busson` `newco` `ghost-lab7` | Empresa dona |
| Status | `status:WIP` `blocked` `review` `ready` | Estado da tarefa |

### Topics por repo (mínimo 3)

- 1 company (`olivers`, `canaisdark`, etc.)
- 1 vertical (`food`, `tech`, `media`, `real-estate`, `infra`, `hq`)
- 1 tipo (`app`, `worker`, `library`, `docs`, `experiment`)

---

*Mantido por Matheus Busson (Oliverlangs) — Grupo OLV 2k26*

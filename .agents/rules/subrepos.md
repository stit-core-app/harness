---
trigger: always_on
description: "Порядок работы агентов с подрепозиториями stit-core-app (strategy, frontend, backend, infra)."
---

# Подрепозитории `stit-core-app`

При работе во вложенном репозитории сначала читай его `CLAUDE.md` (или `AGENTS.md`), затем узкие правила из его `.claude/rules/*.md` и нужный скилл из `.claude/skills/<имя>/SKILL.md`:

| Подрепо | Инструкция и правила | Скиллы |
|---|---|---|
| `strategy/` | `strategy/CLAUDE.md`, `strategy/.claude/rules/` | подключены в `.agents/skills/` корня и в `strategy/.agents/skills/` |
| `frontend/` | `frontend/CLAUDE.md`, `frontend/.claude/rules/` | `frontend/.claude/skills/` (`smartdev`, `plan`, `release`, `scaffold`, `stack-deep-dive`, `de-template`, `init-service`) |
| `backend/` | `backend/CLAUDE.md`, `backend/.claude/rules/` | `backend/.claude/skills/` (`smartdev`, `plan`, `release`, `scaffold`, `stack-deep-dive`, `infra-handoff`, `triage-failure`, `upgrade`, `de-template`, `init-service`) |
| `infra/` | `infra/CLAUDE.md`, `infra/.claude/rules/` | `infra/.claude/skills/` (`smartdev`, `plan`, `triage`, `add-service`, `bootstrap-vps`, `connect-strategies`, `dr-restore`, `init-project`, `service-deep-dive`, `stack-deep-dive`, `de-template`) |

Команды и проверки каждого подрепо запускаются из его папки (`(cd <репо> && …)` или `git -C <репо> …`). Если скилл вызывает специализированного агента из `.claude/agents/*.md`, передавай текст этого файла в задание субагенту.

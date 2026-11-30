# Навыки Claude Code (из ECC)

Источник: https://github.com/affaan-m/ECC, коммит `4adeee6`, лицензия MIT (`skills/ECC-LICENSE`).

## Что установлено

| Группа | Навыки (`.claude/skills/`) |
|---|---|
| Как работать над проектом | `search-first`, `codebase-onboarding`, `orch-add-feature`, `orch-fix-defect`, `verification-loop` |
| Фронтенд | `react-patterns`, `react-performance`, `typescript-patterns`, `nextjs-turbopack` |
| Бэкенд и база | `backend-patterns`, `api-design`, `postgres-patterns`, `database-migrations` |
| Качество и выпуск | `security-review`, `production-audit` |
| Зависимости для orch-* | `orch-pipeline`, `orch-change-feature`, `tdd-workflow` |

Команды (`.claude/commands/`): `/plan`, `/build-fix`, `/feature-dev`, `/refactor-clean`.

Агенты (`.claude/agents/`), которых вызывают orch-* навыки:
`code-explorer`, `planner`, `architect`, `code-architect`, `tdd-guide`,
`build-error-resolver`, `code-reviewer`, `security-reviewer`,
`typescript-reviewer`, `react-reviewer`, `database-reviewer`, `refactor-cleaner`.

Правила (`.claude/rules/common/`) — общие правила ECC (стиль, тесты ≥80%, безопасность, git),
на которые ссылаются навыки. Claude Code подгружает их в каждую сессию.

## Как пользоваться

Навыки срабатывают сами, когда задача подходит под их описание. Можно вызвать явно:
напишите `/имя-навыка` и задачу.

- **Новый проект / не знаю код** → `/codebase-onboarding` — карта архитектуры и стартовый `CLAUDE.md`.
- **Перед тем как писать код** → `/search-first` — поиск готовых библиотек/решений.
- **Новая фича** → `/orch-add-feature добавить вход через Google`
  Исследование → план (**стоп: вы утверждаете план**) → TDD → ревью → коммит (**стоп: вы подтверждаете**).
- **Баг** → `/orch-fix-defect падает загрузка видео при пустом файле`
  Сначала падающий тест, потом исправление, ревью, коммит после подтверждения.
- **Проверить сделанное** → `/verification-loop` — сборка, типы, линт, тесты, поиск секретов, отчёт PASS/FAIL.
- **Перед релизом** → `/production-audit` — что сломается в проде.
- **Безопасность** → навык `security-review` подключается при работе с авторизацией, вводом,
  секретами, платежами. Примечание: в Claude Code есть встроенная команда `/security-review`
  (ревью текущей ветки); проектный навык с тем же именем может её перекрыть.

Фронтенд/бэкенд-навыки (`react-*`, `typescript-patterns`, `nextjs-turbopack`, `backend-patterns`,
`api-design`, `postgres-patterns`, `database-migrations`) — справочники, Claude берёт их
автоматически, когда пишет соответствующий код.

## Обновить

```bash
git clone --depth 1 https://github.com/affaan-m/ECC /tmp/ecc
```

Затем скопируйте нужные папки из `/tmp/ecc/skills/` в `.claude/skills/`.

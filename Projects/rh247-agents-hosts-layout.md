# rh247-agents: код в корне, снимок каждой машины в hosts/<host>/

**Дата:** 2027-01-01
**Статус:** 🟢 СДЕЛАНО — проверено на Windows и Mint
**Связано:** [[claude-config-cleanup]], [[mint-repo-autopull]], [[codex-remote-mint]], [[agent-supervisor]]

---

## Зачем

Файлы Windows лежали в корне репо (`CLAUDE.md`, `settings.json`, `docs/`, `projects/`,
`codex/AGENTS.md`), файлы Mint — в `hosts/mint/`. Корневой `CLAUDE.md` выглядел общим, хотя он
только для Windows; агент на Mint мог принять его за свой.

## Как устроено теперь

- **Корень — только код:** `skills/`, `tools/`, `hooks/`, `agents/`, `codex/skills/`,
  `codex/hooks.json`, `codex/automations/`. Последние два — настройки Codex только для Windows,
  пары на Mint нет, оставлены в корне.
- **`hosts/<host>/` — снимок машины:** `CLAUDE.md`, `settings.json`, `docs/`, `codex/AGENTS.md`,
  `projects/*/memory/`. `hosts/windows/` и `hosts/mint/` устроены одинаково.
- **Куда пишет бэкап** — `paths.host_backup` в `agent-config.json` машины.
- **Кто бэкапит общий код** — только машина с `"backup_role": "primary"` (Windows). Всем остальным
  `copy_skill.py` разрешает только `--memory` и `--home-config`.
- Без `host_backup` эти два режима останавливаются с ошибкой — снимок не ляжет в корень.
- `agentcfg.setting()` — новая функция в `_common`, читает верхнеуровневые ключи конфига.

## Что изменено

- `git mv` пяти путей в `hosts/windows/` — 106 файлов, история сохранена (git видит переименования).
- `copy_skill.py`, `_common/agentcfg.py`, `save-skill/SKILL.md`, README, `.gitignore`.
- `~/.claude/agent-config.json` на Windows: `paths.host_backup` = `<repo>/hosts/windows`,
  `"backup_role": "primary"`. Mint не менялся.
- Память `project_claude_backup_repo` — новая раскладка.

## Как делали

По правилу «код для Mint — через ветку»: ветка `hosts-windows`, тесты, `/code-review`, слияние.

Ревью нашло две важные ошибки, обе исправлены до слияния:
1. **Защита открывалась не туда.** Машина без `host_backup` считалась главной. Mint с конфигом,
   пересобранным по README (там не было этих ключей), получил бы все режимы и затёр бы код в репо
   своими устаревшими копиями. Теперь общий код бэкапит только явный `primary`; в README добавлен
   `host_backup` для Mint.
2. **Старая копия `agentcfg.py`** без `setting()` роняла весь скрипт, включая разрешённые режимы.
   Теперь есть запасной путь чтения конфига.

## Тесты

Windows:
- `--home-config`, `--memory` — в `hosts/windows/`, в корне ничего не появилось.
- `save-skill`, `_common`, `--tool jsoncheck`, `--codex-hooks` — работают, пишут в корень.
- `py_compile` для `agentcfg.py` и `copy_skill.py`; `jsoncheck` для `agent-config.json` — OK.

Mint (после `pull --ff-only`):
- `copy_skill.py inbox` и `--tool jsoncheck` — `REFUSED`, код 2.
- `--home-config`, `--memory` — в `hosts/mint/`; клон чистый.
- `rt-inbox-bot`, `rt-claude-chat-bot`, `codex-remote` — `active`.

Оба клона на `31cd37c`, без локальных изменений.

**Не проверено живьём:** остановка `--memory`/`--home-config` при отсутствии `host_backup` —
пришлось бы ломать конфиг. Покрыто ревью.

## Хвосты — закрыты в тот же день

- Текст отказа в `copy_skill.py`, `save-skill/SKILL.md` и `hosts/mint/skills/README.md` советовал
  коммитить скиллы Mint напрямую. Теперь — ветка в отдельном клоне или worktree, ревью, слияние.
  Сделано тоже через ветку и `/code-review` (замечаний нет); на Mint проверено живым отказом.
- `rt-inbox-bot` и `rt-claude-chat-bot` перезапущены в 16:40, когда были свободны (в логах только
  таймауты опроса, `claude -p` не запущен). Оба `active`, `NRestarts=0`; inbox-бот взял путь к
  Drive через новый `agentcfg`. `codex-remote` не трогали — он `agentcfg` не использует.
- `__pycache__` от `py_compile` в `save-skill` удалён. Остальные игнорируемые `__pycache__` и
  служебные файлы `harden-skill` в клоне — от обычных запусков, не трогались.

Коммиты в `rh247-agents`: `3a89f7d` (перенос), `31cd37c` (исправления по ревью), `d941c48` (текст отказа).

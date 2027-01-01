# Уборка конфигурации Claude Code на Windows (/doctor) и сокращение ~/CLAUDE.md

**Дата:** 2027-01-01
**Статус:** 🟢 СДЕЛАНО — действует со следующей сессии
**Связано:** [[agent-supervisor]], [[agentic-skill-hardening-plan]], [[codex-remote-mint]]

---

## Зачем

Проверить установку Claude Code на Windows и убрать лишнее из контекста. По данным `/usage`
`~/CLAUDE.md` добавлял около 4 200 токенов (оценка) к каждому запросу.

## Что нашла проверка

- Установка одна, нативная: `C:\Users\RHL49\.local\bin\claude.exe`, 2.1.358 — последняя на `latest`.
  Фоновое автообновление выключено (`autoUpdates: false` в `~/.claude.json`) — новые версии через `claude update`.
- Все файлы настроек читаются. `~/.claude/settings.local.json` и `Documents/.claude/settings.local.json` — только allow-правила.
- Шапки `harden-skill` и `save-skill`: `description:` без кавычек с `Usage: /...` — строгий YAML её отклоняет.
  Claude Code это, похоже, прощал (описания в списке были верные), вред не подтверждён.
- Хуки быстрые: PreToolUse для Bash — медиана 174 мс, максимум 922 мс. Хук Stop
  (`harden-skill/scan.py --commit`) не замерен: он ничего не выводит.
- Правил allow добавлять нечего: около 45 отказов, почти все по одному разу — цепочки, пайпы, heredoc.
- Субагенты уже в основном на Sonnet. Главная цена — основная модель Opus (`model: opus`).
- Окно: 50 сессий, 23.12.2026–01.01.2027.

## Что изменено

**`~/.claude/settings.json`:**
- `permissions.defaultMode = "auto"` — режим auto по умолчанию во всех проектах. deny и ask не менялись.
- `skillOverrides`: `token-report` и `teach` — `off` (по одному запуску летом).
- `enabledPlugins`: `cowork-plugin-management@inline` и `@synced` — `false` (0 запусков; навык работает
  только в режиме Cowork). Сработает ли это для плагина из claude.ai — не проверено; запасной путь `/plugin`.
- `rh247-daily-checkin` оставлен: парный к Codex (`~/.codex/skills/rh247-daily-checkin`, тело в
  `diaries/Protocols/skills/rh247-daily-checkin/PROCEDURE.md`), понадобится при переезде дневников на Claude.

**Шапки навыков:** `harden-skill/SKILL.md`, `save-skill/SKILL.md` — `description: >-`, текст на следующей
строке с отступом. Повторная проверка — строгий YAML читает обе.

**`~/CLAUDE.md`:** 16 928 → ~5 600 знаков (~1 400 токенов, оценка). Все базовые правила остались коротко.
Подробности перенесены дословно:
- `~/.claude/docs/permissions.md` — запуск Python, формат allow-rules, цепочки и `block_chains`, git-хуки, SSH на Mint.
- `~/.claude/docs/tools-and-logs.md` — список инструментов `~/.claude/tools`, правила логов для навыков, меняющих данные.

В начале `CLAUDE.md` — указание читать нужный файл перед allow-rule, хуком, скриптом или навыком, меняющим данные.

**`save-skill`:** `--home-config` теперь зеркалит `~/.claude/docs` в `docs/` репо `rh247-agents`.
Если папки нет (Mint), копия в репо не трогается.

## Один файл правил на машину (добавлено 01.01.2027)

- Правила машины живут в одном файле для обоих агентов: Windows — `~/CLAUDE.md`, Mint —
  `/home/claude/CLAUDE.md`. `~/.codex/AGENTS.md` на обеих машинах только отсылает к нему и
  перечисляет отличия для Codex.
- Новое базовое правило в обоих `CLAUDE.md`: код в `rh247-agents`, который исполняется на Mint, —
  через ветку и ревью, потом слияние в `main`. На Mint ветки не переключать в живом клоне —
  отдельный клон или `git worktree`. Бэкапы и заметки — прямо в `main`. На Mint заодно убрана
  фраза «commit and push from the clone at once», противоречившая правилу.
- Дубль правила в памяти Claude удалён.
- `save-skill --home-config` бэкапит `~/.codex/AGENTS.md`: Windows → `codex/AGENTS.md`,
  Mint → `hosts/mint/codex/AGENTS.md`. Сделано по новому правилу: ветка, `/code-review`
  (одно замечание — проверка на секреты и для `AGENTS.md`), слияние.

## Грабли

1. Ни домашняя папка, ни `Documents` не git-репо — «закоммиченных» CLAUDE.md нет; `~/CLAUDE.md` живёт
   только в бэкапе `rh247-agents`.
2. Push в `rh247-agents` отклонён: на Mint был коммит `0ab9025` (только `hosts/mint/`). Решено rebase,
   пересечений не было.
3. Скрипт сканирования упал на кириллице в выводе (cp1252) — нужен `sys.stdout.reconfigure(encoding="utf-8")`.

## Риски

- Откроет ли Claude файлы из `docs` в нужный момент — не проверено. Признаки промаха: снова скрипты в
  scratchpad, команды мимо allow-rules. Тогда часть правил вернуть в `CLAUDE.md`.
- `harden-skill/SKILL.md` приводит в пример «`~/CLAUDE.md` lines 18-68» — после сокращения номера строк
  устарели. Это только пример в инструкции ревьюеру.

## Откат

- Прежний `CLAUDE.md` — в `rh247-agents`, коммит `93da7fc`.
- Настройки: удалить `defaultMode`, блоки `skillOverrides` и `enabledPlugins` в `~/.claude/settings.json`.

Коммиты в `rh247-agents`: `661b1e4` (harden-skill, settings), `93da7fc` (save-skill), `c7a5fbe` (CLAUDE.md, docs, save-skill),
`0dc47f5` (save-skill + AGENTS.md), `4f4316a` (Windows: правило в CLAUDE.md), `6659dd6` (Mint: правило в CLAUDE.md, AGENTS.md).

Репо приведено к симметрии 01.01.2027: снимок Windows в `hosts/windows/` — см. [[rh247-agents-hosts-layout]].
Пути к `CLAUDE.md`, `settings.json`, `docs/` в этой заметке — на момент записи, до переноса.

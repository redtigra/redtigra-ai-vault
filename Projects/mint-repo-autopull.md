# Автопулл клонов на Mint

**Дата:** 2027-01-01
**Статус:** 🟢 РАБОТАЕТ
**Связано:** [[codex-remote-mint]], [[claude-chat-bot-mint]], [[linux-migration-plan]]

---

## Как устроено

Один скрипт `/home/claude/rh247/maintenance.sh`, cron пользователя `claude`, два режима:

| Когда | Команда | Что делает | Лог |
|---|---|---|---|
| 03:30 каждую ночь | `maintenance.sh` | снимок здоровья хоста + pull | `~/rh247/logs/maintenance-YYYYMMDD.log` |
| :05 каждого часа | `maintenance.sh --pull-only` | только pull | `~/rh247/logs/pull-YYYYMMDD.log` |

Репозитории: `diaries`, `redtigra-tools`, `redtigra-ai-vault`, `rh247-agents`.
Только `git pull --ff-only`: без merge-коммитов, без push. При расхождении pull отказывается и пишет
`PULL FAILED` в лог. Логи хранятся 30 дней.

## Что изменено 01.01.2027

- Добавлен `rh247-agents`. Раньше его не было, хотя скиллы `mail`, `inbox`, `claude-chat`, `_common`
  на Mint — симлинки в него. Утром 01.01 он отставал от GitHub на два коммита.
- Добавлен ежечасный режим `--pull-only`. Было: отставание до суток.
- Копия прежнего скрипта: `maintenance.sh.bak-20270101`; прежний crontab: `~/rh247/scratch/crontab-20270101.bak`.

## Наблюдения

- AI vault «стоял на сентябрьском коммите» не из-за сбоя: новых коммитов с 14.09 не было.
  Ночной pull отрабатывал, логи за 31 день чистые.
- `redtigra-claude` и `rh247-agents` на Mint были двумя клонами одного репозитория на GitHub
  (старое имя перенаправляется, вершины совпадали).

## Дубль `redtigra-claude` убран — 01.01.2027

- Клон был чистый: ни локальных и игнорируемых файлов, ни незапушенных коммитов, ни stash,
  ни симлинков на него. Перенесён в `~/rh247/archive/redtigra-claude-20270101` (не удалён).
- Ссылки переведены на `rh247-agents` / ключ `agents_repo`: `agent-config.json` (ключ
  `redtigra_claude` удалён), `~/CLAUDE.md` хоста, 4 git-правила в `settings.json`,
  `maintenance.sh`, `host-check` (код, SKILL.md, README `skills-linux`).
- Локальный `save-skill` на Mint — своя копия, не симлинк: в нём заменён только ключ. Канонический
  с `--home-config` записал бы CLAUDE.md и settings.json хоста Mint поверх виндовых в репозитории,
  а `--memory` стёр бы из репозитория области памяти, которых на Mint нет.
- `harden-skill/scan.py` узнаёт оба имени, как каноническая версия.
- История (worklog, отчёты, старые заметки, `~/rh247/HANDOFF.md`) не правилась.
- Копии правленых файлов — `*.bak-20270101` рядом с оригиналами.
- `__pycache__/` и `*.pyc` добавлены в `.gitignore` `rh247-agents` (коммит `42facfb`):
  «local changes: 3» в логе pull были именно они.
- Риск: скилл, запушенный с Windows, начинает работать на Mint в течение часа.

## Скрипты хоста под git — 01.01.2027, 16:20

- `maintenance.sh`, `run-task.sh` и `skills-linux` (`host-check` + README) перенесены в
  `rh247-agents/hosts/mint/` (`bin/` и `skills/`). Коммиты `0ab9025` (как были) и `a613b83` (README).
- На Mint `~/rh247/maintenance.sh`, `~/rh247/run-task.sh`, `~/rh247/skills-linux` — симлинки на клон.
  Crontab и симлинк `~/.claude/skills/host-check` не менялись.
- Оригиналы и `.bak` — в `~/rh247/archive/pre-git-20270101/`.
- Проверено: `--pull-only` через симлинк прошёл, `host-check` работает, клон `dirty=0`.
- Правка этих скриптов — через ветку и ревью, потом слияние в `main` (правило с 01.01.2027,
  см. [[claude-config-cleanup]]); на Mint приходит ежечасным pull.

## save-skill и harden-skill на Mint — симлинки на канон — 01.01.2027, 16:24

- Локальные копии на Mint были старыми версиями канона, своих правок в них не было.
  Перенесены в `~/rh247/archive/pre-git-20270101/{save-skill,harden-skill}-local`.
- `copy_skill.py` (коммит `15f646f`): если в `agent-config.json` задан `paths.host_backup`,
  `--memory` и `--home-config` пишут в эту папку, остальные режимы отклоняются (код 2).
  На Windows ключа нет — поведение прежнее. На Mint `host_backup` = `.../rh247-agents/hosts/mint`.
  Причина запрета: общие скиллы на Mint — симлинки в клон или старые копии; их зеркало
  затёрло бы свежие версии с Windows.
- Первый бэкап Mint: память (1 скоуп, 20 файлов), CLAUDE.md, settings.json — `9bad3d1`.
  Проверено на секреты: нет.
- `harden-skill` — симлинк на всю папку: файлы состояния в `.gitignore`, клон остаётся
  чистым. Состояние Mint (`pending.json`, `scan-state.json`, `harden-events.jsonl`)
  перенесено в папку клона.
- CLAUDE.md на Mint: раздел о двух хостах переписан (`be531d4`). Было «после правки —
  `/save-skill <name>`», теперь «общие скиллы не править на Mint».
- Проверено: отказ для `handoff`, бэкап памяти и конфига, `scan.py`, `match_rule.py`,
  `git status` клона чистый.
- Осталось: `handoff`, `takeover`, `teach`, `token-report`, `weekly-vault-report`,
  `xlsx-info` на Mint — старые копии, не симлинки. Разобрано ниже.

## Старые копии скиллов на Mint — 01.01.2027, 16:45

- `teach`, `token-report` совпадали с каноном, `xlsx-info` отставал (нет `--rows`, `--cols`).
  Все три — теперь симлинки в клон. Проверено: запуск через симлинк, клон чистый. Codex на Mint
  видит их через свои прежние симлинки.
- `handoff`, `takeover`, `weekly-vault-report` оставлены копиями намеренно: канон стал тонкой
  обёрткой с путями Windows (`C:/Users/RHL49/Documents/diaries/Protocols/...`), на Mint он
  сломается. Чтобы перевести — обёртки должны брать путь из `agent-config.json`; это правка кода
  через ветку и ревью.
- Старые копии — `~/rh247/archive/pre-git-20270101/`. CLAUDE.md Mint обновлён, снимок `50b67b3`.

## handoff, takeover, weekly-vault-report — пути по машинам — 01.01.2027, 16:50

- Все шесть обёрток (Claude и Codex) перечисляют волт, рабочую папку и архив для Windows и Mint.
  Из общего `handoff/PROCEDURE.md` в волте убраны пути Windows.
- По правилу: ветка `wrappers-per-host`, `/code-review`, слияние — `4a7882c`. Ревью нашло 4 важных:
  симлинки на Mint (оба пункта — плановый следующий шаг), обратные косые в шаблонах путей Codex
  (на Mint путь ломался), handoff с одной машины не виден с другой. Последние два исправлены до слияния:
  `takeover` на Windows смотрит и папку Mint по ssh; Mint не видит Windows (там нет SSH-сервера) и говорит об этом.
- На Mint: Claude `handoff`, `takeover`, `weekly-vault-report` — симлинки на `skills/`; Codex — на
  `codex/skills/` (раньше Codex на Mint читал обёртки Claude и подписался бы `Author: Claude`).
- Проверено: ссылки ведут на нужные обёртки, файлы процедур есть в клоне дневников на Mint, клон чистый.
- Новая процедура попадёт на Mint после автокоммита волта и ежечасного pull.

## Волт на Mint — только чтение; папка воклога по году даты — 01.01.2027, 16:58

- Решение пользователя: до постройки супервайзера Mint в волт не пишет. Было «pull и commit» в
  CLAUDE.md Mint — противоречило правилу волта «не коммитить вручную». Исправлены CLAUDE.md и
  Codex `AGENTS.md` Mint (`533919f`). Проверено: с Mint в волт не было ни одного коммита, веток нет.
- Решение пользователя: воклог — `Worklog/<YYYY>/` по году даты записи, дневная заметка так же.
  Код (`worklog_clock.py`) уже так работал, поэтому Codex с 1 января писал в `2027/`; тексты
  говорили `2026/`. Исправлены протокол волта, `AGENTS.md`, `CLAUDE.md`, 4 процедуры, чеклист
  гигиены, `~/CLAUDE.md`, `myday-queue`, обе обёртки `mail` (`fb608cd`; `cf33666` через ветку и ревью).
- Недельные отчёты (решение пользователя, 17:00): `<YYYY>/Reports/`, год первого дня недели.
  Процедура в волте, описание `daily-vault-report` (`eec53f2`), обе обёртки `weekly-vault-report`
  (`97427d7`, ветка и ревью).

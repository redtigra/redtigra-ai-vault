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

Репозитории: `diaries`, `redtigra-claude`, `redtigra-tools`, `redtigra-ai-vault`, `rh247-agents`.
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
- `redtigra-claude` и `rh247-agents` на Mint — два клона одного репозитория на GitHub
  (старое имя перенаправляется). Дубль; удалять — решение пользователя.
- Риск: скилл, запушенный с Windows, начинает работать на Mint в течение часа.

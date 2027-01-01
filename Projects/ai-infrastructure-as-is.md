# Рабочая AI-инфраструктура — инвентаризация AS-IS

**Дата:** 2027-01-01, срез на 17:30
**Статус:** 📋 СПРАВКА — только факты, без рекомендаций
**Связано:** [[agent-supervisor]], [[codex-remote-mint]], [[claude-chat-bot-mint]], [[mint-repo-autopull]], [[mail-on-mint-shared-inbox]], [[linux-migration-plan]]

PDF для чтения: `Documents/outputs/ai-infrastructure/AI-infrastructure-AS-IS-2027-01-01-rev2.pdf`.

Источник — живая конфигурация и следы работы: crontab, systemd, Планировщик Windows,
`automation.toml` Codex, хуки, даты логов, подписи `Author:` в воклоге за декабрь.
Личный контур не входит: inbox-бот и скиллы inbox/scan с личным Google Drive,
VIES/DPH-помощник, личный дневник, Saddles.

## 1. Компоненты и статус

Статус: **И** — используется (след в декабре 2026 или позже), **Ч** — частично, **П** — только план.

| Компонент | Где | За что отвечает | Статус | Свидетельство |
|---|---|---|---|---|
| Волт `diaries` | Windows, git → GitHub | Источник истины: воклог, `Follow-ups.md`, клиенты, кейсы, протоколы | И | Правки сегодня |
| AI Collaboration Protocol + `Protocols/skills/*/PROCEDURE.md` | волт | Общие правила двух агентов; одна процедура на 10 парных скиллов | И | Читается обоими |
| Claude Code | Windows | Дневная интерактивная работа: финансы, квоты, счета, письма, волт | И | Блоки `Author: Claude` почти каждый рабочий день |
| Codex (десктоп) | Windows | Вечерние/недельные отчёты по расписанию, часть интерактивной работы, Growth Agent | И | Блоки `Author: Codex` 21:0x в будни |
| Скиллы Claude | `~/.claude/skills` | 21 скилл: рабочие (mail, process-finance, generate-*, отчёты, nda-review…), служебные (save-skill, harden-skill) и личные inbox/scan; `claude-chat` — код бота, не скилл | И | Логи скиллов обновлены 01.01 |
| Обёртки Codex | `~/.codex/skills` | 10 парных + свои: daily-work-plan, outlook-triage ×2, ardeti-reconciliation | И | — |
| Инструменты | `~/.claude/tools` | около 20 утилит: COM-отправка писем, tech_cards, worklog_clock, myday… | И | — |
| Хуки Claude | `settings.json` | Разрешения git, запрет цепочек, лог промптов, Stop → harden scan | И | Сработали в этой сессии |
| Хуки Codex | `~/.codex/hooks.json` | Время в каждом ходе, проверка времени заголовков воклога | И? | Настроены; срабатывание не проверял |
| Репозиторий `rh247-agents` | GitHub | Бэкап конфигурации обоих агентов, код для Mint | И | Коммиты 01.01 |
| ai-vault | GitHub | Проектные заметки про агентов | И | — |
| Vault autosync | Планировщик Windows | Коммит и пуш волта | И | Лог 01.01 17:16 |
| Загрузка почты | Mint, cron `claude` | Вложения из M365 → OneDrive `finance-docs-to-sort` | И | Последний прогон 17:15, rc=0 |
| process-finance | Windows | Разбор входящих документов, подшивка, реестр, сверка, пересылка на admin@ | И | `processing-log.html` 01.01 12:39 |
| generate-invoice / generate-quote | Windows | Счета PDF / квоты DOCX+PDF, реестры номеров | И | invoice-log 01.01, quote-log 17.12 |
| Дашборд «Мой день» | Windows, localhost:8790 | Просмотр реестра, отметки «Сделано / Stop» в очередь | И | Очередь 17.12, карточки 18.12 |
| Maintenance / autopull | Mint, cron `claude` | ff-pull 4 клонов каждый час, снимок здоровья в 03:30 | И | `pull-20270101.log` 17:05 |
| Codex Remote | Mint, systemd | Codex с Android через relay | И | Работает с 13:15 |
| Claude chat-бот | Mint, systemd | Claude в Telegram, только чтение | Ч | Служба работает; `bot.py` пишет в журнал только запуск и ошибки — использование не проверить |
| Growth Agent | `Documents/Growth-Agent` | Локальная CRM лидов, поиск покупателей (только Codex) | И | БД 01.01 12:36; код шире README «MVP 1»: `crm`, `lead_flow`, `mail_bridge`; последний коммит 24.11 |
| harden-skill, режим скана | Windows | Авто-поиск промптов у скиллов | Ч | Отметка скана стоит на 17.12, а лог промптов пополняется (01.01 19:41); последнее исправление 12.08 |
| Финансовая сверка | process-finance | PO↔INV | Ч | Маржинальный вид не сделан |
| `run-task.sh` | Mint | Headless-запуск Claude из cron | Ч | Скрипт есть; ни cron, ни таймеры systemd его не вызывают; логов задач нет |
| cron `redtigra` pull-diaries | Mint | Обновление старой копии волта | Ч | Скрипта по пути нет; последний коммит копии 02.06.2026 |
| Агент-супервайзер, шина задач | — | Раздача и перекрёстная проверка задач | П | Дизайн 23.12, шаг 1 ждёт «да» |
| Переезд на Linux | — | Перенос работы с Windows | П | План «на будущее» |

## 2. Схема взаимодействия

```
        M365 (Outlook, Teams)                    Android
          │  Graph (cron)        ▲ коннекторы      │ relay / Telegram
          ▼                      │                 ▼
  ┌── Mint ────────────┐   ┌── Windows ──────────────────────┐
  │ mail cron ─────────┼──►│ OneDrive finance-docs-to-sort   │
  │ Codex Remote       │   │   └► process-finance ──► Operations (клиенты)
  │ Claude chat-бот    │   │ Claude Code ◄─┐                  │
  │ клоны (без пуша)   │   │ Codex ◄───────┤ общие: волт,     │
  └─────────▲──────────┘   │ «Мой день» ───┘ PROCEDURE, скрипты│
            │ pull/час     └──────┬──────────────────────────┘
            │                     │ autosync / save-skill / push
            └──────── GitHub: diaries, rh247-agents, ai-vault
```

## 3. Как передаются данные, задачи, контекст и состояние

- **Документы:** почта → cron на Mint → OneDrive-папка → `process-finance` → папки клиентов + `processing-log.html` → `finance-ledger.csv` и страница сверки.
- **Задачи:** строка в `Follow-ups.md`. Дашборд читает реестр, отметки пользователя идут в `queue.jsonl`, их разбирает `myday-queue`. Отдельной шины задач нет.
- **Контекст между агентами:** воклог с подписью `Author:`, реестр, карточки клиентов, `HANDOFF-*.md`. Прямого канала Claude ↔ Codex нет.
- **Поведение:** одна процедура в волте, тонкие обёртки у каждого агента, скрипты в одной копии.
- **Конфигурация:** Windows → `/save-skill` → GitHub → Mint тянет раз в час; скиллы на Mint — симлинки на клон.
- **Состояние:** водяной знак почты — на Mint (`/home/claude`), водяной знак Teams — на Windows (`~/.teams_watermark.json`), SQLite у Growth Agent, своя память у каждого агента.

## 4. Автоматизации и триггеры

| Что | Триггер | Где |
|---|---|---|
| Загрузка вложений почты | каждые 15 мин 09:00–19:45, раз в час ночью | Mint cron |
| Pull репозиториев | каждый час в :05 | Mint cron |
| Maintenance + снимок здоровья | ежедневно 03:30 | Mint cron |
| Pull старой копии волта (сломан) | каждые 6 ч | Mint cron `redtigra` |
| Дневной отчёт по волту | пн–пт 21:00 | Codex automation |
| Недельный отчёт | вс 18:00 | Codex automation |
| Growth Agent: почта по лидам | пн–пт 09:00 | Codex automation |
| Growth Agent: поиск покупателей | пн, чт 10:00 | Codex automation |
| Напоминание Kickstart Europe | 04.01.2027 09:00, один раз | Codex automation |
| Автопуш волта | раз в час, 08–20 раз в 15 мин | Планировщик Windows |
| Хуки разрешений и лог | каждый вызов shell | Claude Code |
| Скан промптов harden-skill | конец каждого хода (Stop) | Claude Code |
| Время в ходе, проверка воклога | каждый промпт / правка | Codex hooks |
| Codex Remote, chat-бот | всегда, автостарт | Mint systemd |

**С участием человека:** интерактивный `/mail` (разнос в волт, двигает водяной знак),
`process-finance`, счета, квоты, NDA, check-in, отчёт Canonical, отправка писем
(`send_draft.py` только после «да»), публикация в Tracker, отметки в «Моём дне», входы и сопряжения.

Отчёты за 29–31.12 вышли с опозданием, 01.01 в 12:42–12:50. Почему автоматизация не
отработала в эти дни, не проверял.

## 5. Пересечения и дубли

1. **Дневной и недельный отчёт** умеют делать оба агента. Протокол (раздел 8) требует одного редактора. По факту их выпускает Codex по расписанию.
2. **Разбор почты** в четырёх местах: `/mail` + дневной отчёт, `daily-work-plan` и `outlook-work-mail-triage` у Codex, утренняя проверка Growth Agent.
3. **Загрузка почты** разделена: cron на Mint качает вложения, но водяной знак двигает только ручной `/mail`.
4. **Доступ с телефона** двумя путями: Codex Remote и Claude chat-бот. Оба работают на Mint под `claude`.
5. **Копии волта на Mint** две: рабочий клон `claude` (pull каждый час) и старая копия `redtigra` с неработающим cron.
6. **Доступ к Outlook** разными путями: у Claude коннектор M365 + COM-скрипты, у Codex свой коннектор, на Mint — Graph.
7. **Память агентов** раздельная: auto-memory Claude и memories Codex. Общая только у волта.

## Что не проверено

- Срабатывание хуков Codex.
- Реальные сессии chat-бота и Codex Remote с телефона.
- Причина пропуска отчётов 29–31.12.
- Кто обновил БД Growth Agent сегодня: автоматизация или ручная сессия.
- Что из плана MVP 2 Growth Agent уже сделано: README отстаёт от кода.
- Почему скан harden-skill не продвигается после 17.12.

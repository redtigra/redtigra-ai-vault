# Telegram-бот для разговора с Claude на Mint

**Дата:** 2026-12-18 (код), 2026-12-23 (запуск)
**Статус:** 🟢 РАБОТАЕТ
**Связано:** [[mail-on-mint-shared-inbox]], [[linux-migration-plan]]

---

## Зачем

Нужен был способ говорить с Claude на Mint с телефона. Рассматривали три варианта:
Remote Control (`claude --remote-control`), терминал через ssh и Telegram-бот.
Выбран отдельный бот — не тот, что разбирает Inbox.

## Как устроен

- Код: `rh247-agents/skills/claude-chat/bot.py`, на Mint симлинк `~/.claude/skills/claude-chat`.
  `SKILL.md` нет нарочно: это служба, а не скилл.
- Служба: user-unit `rt-claude-chat-bot.service` (`Restart=always`), лежит в
  `hosts/mint/systemd/`.
- Telegram: бот `@rt_mint_claude_bot` (id 9018370897, проверено `getMe` 01.01.2027), long polling через `getUpdates`.
- Каждое сообщение → `claude -p ... --output-format json --resume <session_id>`, рабочая папка
  — домашняя, таймаут 20 минут. `session_id` сохраняется, поэтому разговор продолжается.
- Авторизация Claude: тот же OAuth-токен, что у Inbox-бота (`~/.config/inbox-bot/claude-token`).
- Один рабочий поток: вопросы идут по очереди, пока Claude думает — «печатает».
- Ответ режется на куски по 4000 знаков.
- Файл или фото скачивается в `~/.config/claude-chat-bot/files/`, путь передаётся Claude.

## Конфиг — `~/.config/claude-chat-bot/` (права 700)

| Файл | Что |
|---|---|
| `token` | токен бота, права 600; пишет пользователь сам, в чат не вставляет |
| `owner_id` | кто владелец; ставится первым `/start` |
| `allowed-tools` | по инструменту в строке; читается на каждом вопросе, рестарт не нужен |
| `state.json` | сессия, модель, число ответов |

По умолчанию инструменты: `Read`, `Grep`, `Glob`, `WebSearch`, `WebFetch` — только чтение и
поиск. Если Claude не хватило инструмента, бот пишет это в конце ответа (`permission_denials`).

## Команды

- `/new` — новый разговор;
- `/model sonnet|opus|haiku` — сменить модель, по умолчанию sonnet;
- `/status`, `/help`.

## Запуск 23.12.2026

1. Пользователь создал бота в @BotFather и сам записал токен на Mint.
2. `systemctl --user enable --now rt-claude-chat-bot.service` — старт 10:46.
3. `/start` в 10:47 — владелец назначен.
4. Первый вопрос на opus — ответ получен, сессия сохранена.

## Ограничения

- Windows-вещи недоступны: Outlook COM, Word/Excel COM, OneDrive-папки Operations.
- Права шире чтения — только осознанно, через `allowed-tools`.

Коммит в `rh247-agents`: `2508ab6`.

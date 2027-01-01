# Codex Remote на Mint — доступ к Codex с Android

**Дата:** 2027-01-01 (настройка и запуск)
**Статус:** 🟢 РАБОТАЕТ
**Связано:** [[claude-chat-bot-mint]], [[linux-migration-plan]]

---

## Зачем

Нужен постоянный доступ к Codex с Android без графического входа на Mint. Условия: без
дублирования инфраструктуры, без входящих портов, без копирования credentials между агентами,
рабочие и личные данные раздельно.

## Как устроен

- Codex CLI 0.180.0 (npm, `/usr/local/bin/codex`) — последняя версия на 01.01.2027. Node.js v18.19.1.
- Команда: `codex remote-control` (experimental). Подключение исходящее, через relay OpenAI.
  Новых слушающих портов нет — проверено `ss -tulpn`.
- Пользователь — `claude` (рабочие данные: `~/rh247`, волт `diaries`, скиллы). Не `redtigra`:
  там личные данные, и `claude` их не видит (права 750).
- Вход — отдельный: `codex login --device-auth` под `claude`. `auth.json` от `redtigra` не копировался.
- Служба: user-unit `codex-remote.service`, лежит в `rh247-agents/hosts/mint/systemd/`.
  `Type=forking`, `ExecStart=` обёртка `hosts/mint/bin/codex-remote-start.sh` (вызывает
  `codex remote-control start` и пишет PID app-server в `%t/codex-remote.pid`), `PIDFile=` на него,
  `ExecStop=codex remote-control stop`, `Restart=always`, `UMask=0077`. Linger включён — стартует
  после перезагрузки без входа.
- В приложении ChatGPT машина называется `redtigra-mint`.

## Паритет с Claude

- `~/.codex/AGENTS.md` — короткий, отсылает к `/home/claude/CLAUDE.md` (правила хоста одни на двоих).
- `~/.codex/config.toml`: `sandbox_mode = "workspace-write"`, запись только в `/home/claude/rh247`,
  `approval_policy = "on-request"` — подтверждения приходят на телефон.
- `~/.codex/skills/` — симлинки на `~/.claude/skills/`: handoff, takeover, weekly-vault-report,
  xlsx-info, host-check, mail, teach, `_common`. Копий нет. Codex их видит — проверено `codex exec`.
- Не подключены: `inbox` (личный Google Drive), `claude-chat`, `harden-skill`, `save-skill`,
  `token-report` (только для Claude Code).

## Грабли

1. `--no-daemon` не создаёт управляющий сокет → `codex remote-control pair` падает. Нужен режим демона.
2. `~/.codex` создался с правами 775 (umask 002 у `claude`) → app-server падал:
   «socket parent must be owned by the user or root…». Лечится `chmod -R go-rwx ~/.codex` и `UMask=0077`.
3. Демон — это два процесса: app-server и `pid-update-loop` (автообновление). При двух процессах
   systemd не угадывает главный: app-server падал, а служба оставалась `active` — её держал
   обновлятор (найдено аудитом 01.01). Собственный pid-файл демона в JSON, `PIDFile=` его не читает,
   поэтому обёртка копирует PID в обычный файл. Тест: app-server убит → через 30 с служба
   перезапущена целиком, связь `connected`. Коммит `6a3b42c`.
4. Ручной `codex remote-control start` из SSH оставляет обновлятор в cgroup SSH-сессии, и
   `remote-control stop` его не гасит. Запускать только через systemd.
5. Документация противоречива: страница remote-connections описывает настройку только из десктопного
   приложения, справочник CLI — `remote-control start|stop|pair`.

## Запуск 01.01.2027

1. Вход Codex под `claude` — пользователь, device auth.
2. Демон запущен, `codex remote-control pair` выдал ручной код — сопряжение с Android прошло.
3. Unit переведён в режим демона; тест: процесс убит вручную → через 30 с служба поднялась сама.
4. Перезагрузку машины не проверяли.

## Проверка 01.01.2027, 17:19

- `codex-remote.service` — `active (running)` с 13:15, в журнале `available for remote control as redtigra-mint`.
- Linger — `yes`. sleep/suspend/hibernate/hybrid-sleep — `masked`.
- Сессию с телефона в этой проверке не запускали.
- Слушают только 22 (SSH), 139/445 (Samba), локальные 53 и 631. Порта Codex нет.
- PDF для чтения: `Documents/outputs/codex-remote-mint/Codex-Remote-Mint-2027-01-01.pdf`.

## Suspend

sleep/suspend/hibernate/hybrid-sleep замаскированы. Крышка ноутбука закрыта — logind пытается уснуть
и получает отказ. Менять не нужно; убрать шум в журнале — `HandleLidSwitch=ignore` (нужен sudo).

## Ограничения

- Sandbox запрещает запись вне `rh247`, но не чтение: `~/gdrive` Codex прочитать может, как и Claude.
- Коннекторы аккаунта ChatGPT (Google Drive и др.) приходят с аккаунта, локально не отключаются.
- Демон обновляет себя сам (`autoUpdateEnabled`), копия в `~/.codex/packages/`.
- Новый код сопряжения: `ssh mint-claude "codex remote-control pair"`.

Коммит в `rh247-agents`: `2722454`.

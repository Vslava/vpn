# Handoff: Конфигурационная документация (клиент и сервер)

## Summary

Создана полная документация по конфигурации клиента и сервера (`docs/CONFIG_CLIENT.md`, `docs/CONFIG_SERVER.md`), написанная по фактическому коду, а не по устаревшим текстам. Добавлены agent-скилы в `.agents/skills/` с frontmatter для pi-harness. Исправлена старая документация (TCP → UDP, добавлен `tun_subnet`, ссылки на новые конфиги).

## What Was Done

### Конфигурационная документация
- **`docs/CONFIG_CLIENT.md`** — полное описание клиента: `[tunnel]` (`psk`, `mtu`), `[client]` (`remote`, `max_retries`, `reconnect_max_delay`, `heartbeat_interval`, `heartbeat_timeout`); параметры CLI, валидация и ошибки, `RUST_LOG`, захардкоженные значения (handshake timeout 15s, retries 5×3s, TUN `ts0`), связанное поведение клиента.
- **`docs/CONFIG_SERVER.md`** — полное описание сервера: `[tunnel]` (`psk`, `mtu`), `[server]` (`listen`, `tun_subnet`); распределение адресов в подсети (сервер = network+1, клиенты с network+2); preflight-проверки (root, tun, iptables, ip_forward); захардкоженные значения (idle-таймаут сессии 30s, handshake timeout 10s).

Источник истины для обоих файлов — `src/config.rs`, `src/main.rs`, `src/client.rs`, `src/server.rs`, `src/handshake.rs`, `src/ip_pool.rs`, `src/checks.rs`, `src/tun.rs`, `src/nat.rs`.

### Скилы для agent
- Добавлены `.agents/skills/commit-message/SKILL.md` и `.agents/skills/verification-plan/SKILL.md` (расположение для pi-harness) с YAML frontmatter (`name` + `description`).
- `commit-message`: description взят в кавычки для валидного YAML.
- `verification-plan`: добавлен frontmatter (в `.opencode` версии его не было).
- Существующие копии в `.opencode/skills/` не тронуты.

### Правки старой документации
- **`docs/SETUP_LINUX.md`** — TCP → UDP (слушает/подключается/сокет); добавлен `tun_subnet` в пример `[server]` и полный пример; уточнено описание сервера (multi-client); ссылки на CONFIG-доки.
- **`docs/SETUP_WINDOWS.md`** — `TCP-транспорт` → `UDP-транспорт` в таблице ограничений; «слушает TCP-порт» → UDP; ссылки на CONFIG-доки.
- **`README.md`** — в секцию «Документация» добавлены ссылки на `CONFIG_CLIENT.md` и `CONFIG_SERVER.md`.

### Коммиты
- `72fd327` — chore(skills): add agent skills to .agents/skills with frontmatter
- `eba24a0` — docs(config): add client and server configuration references
- `38687b6` — docs: fix transport references and link config docs in setup guides

## What Didn't Work / Issues Found

- Старая документация (`SETUP_LINUX.md`, `SETUP_WINDOWS.md`) описывала транспорт как **TCP**, хотя по коду (с P3 «UDP transport») используется **UDP**. Расхождение выявлено при сверке конфигурации с `src/transport.rs`, `src/client.rs`, `src/server.rs`; исправлено.

## Key Learnings

- При написании/правке документации конфигурации источником истины должен быть код (`src/`), а не существующие доки — последние могли отстать (TCP vs UDP). Сверка с кодом вскрыла устаревшее описание транспорта.

## Current State

- Конфигурационные доки и правки старой документации закоммичены; документы согласованы с кодом (транспорт — UDP).
- Упоминания `TCP` в `README.md` (L3-туннель поверх TCP/UDP/ICMP) и `SETUP_LINUX.md` («TCP echo» — название Docker-теста) оставлены намеренно, т.к. корректны.

## Relevant Files

- `docs/CONFIG_CLIENT.md`, `docs/CONFIG_SERVER.md` — новая конфигурационная документация
- `docs/SETUP_LINUX.md`, `docs/SETUP_WINDOWS.md` — исправленные setup-гайды
- `README.md` — добавлены ссылки на конфиг-доки
- `src/config.rs` — источник истины для опций конфигурации
- `.agents/skills/commit-message/SKILL.md`, `.agents/skills/verification-plan/SKILL.md` — скилы агента

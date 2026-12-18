# Traffic Sentinel — Linux

## Сборка

Требования: Rust (edition 2021), `cargo`.

```bash
# Debug-сборка
cargo build

# Release-сборка (оптимизированный бинарник)
cargo build --release

# Статическая сборка (musl) — для переноса на другие Linux-машины
# cargo-zigbuild не обязателен, но даёт статический бинарник
cargo build --release --target x86_64-unknown-linux-musl
```

Бинарник: `target/release/traffic-sentinel` (или `target/debug/traffic-sentinel`).

## Конфигурация

На вход — TOML-файл с общей секцией `[tunnel]` и секцией режима (`[client]` или `[server]`).
Полное описание всех опций, валидации и примеры: [CONFIG_CLIENT.md](CONFIG_CLIENT.md)
и [CONFIG_SERVER.md](CONFIG_SERVER.md). Минимальные примеры — в [README.md](../README.md#быстрый-старт).

## Запуск

### Требования

- Linux с поддержкой TUN (`/dev/net/tun`)
- Права root (CAP_NET_ADMIN) для создания TUN и изменения маршрутов

### Сервер

```bash
# Включить IP forwarding
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward

# Запустить
sudo RUST_LOG=info ./traffic-sentinel --mode server --config server.toml
```

Сервер создаёт TUN-интерфейс `ts0`, слушает UDP-порт из `listen` и обслуживает
несколько клиентов одновременно (multi-client). После handshake — форвардит
расшифрованные пакеты в интернет через TUN.
При запуске сервер автоматически настраивает NAT (MASQUERADE) через `iptables`
для внешнего интерфейса (определяется по default route). Если `iptables` не найден —
выводится предупреждение, но сервер продолжает работу.

### Клиент

```bash
sudo RUST_LOG=info ./traffic-sentinel --mode client --config client.toml
```

Клиент:
1. Создаёт TUN-интерфейс `ts0`
2. Сохраняет текущий default route
3. Устанавливает default route через TUN
4. Подключается к серверу по UDP
5. Выполняет handshake (X25519 ECDH + PSK)
6. Форвардит весь трафик через зашифрованное соединение

При разрыве соединения — автоматический reconnect с exponential backoff.

### Graceful shutdown

Отправить `SIGTERM` или нажать `Ctrl+C`:

```bash
kill -TERM $PID
```

При остановке:
- Восстанавливается оригинальный default route
- Удаляется TUN-интерфейс `ts0`
- Закрывается UDP-сокет

### Уровни логирования

Через переменную окружения `RUST_LOG`:

```bash
sudo RUST_LOG=info ./traffic-sentinel --mode client --config client.toml    # INFO и выше
sudo RUST_LOG=debug ./traffic-sentinel --mode client --config client.toml   # DEBUG + INFO + WARN + ERROR
sudo RUST_LOG=warn ./traffic-sentinel --mode client --config client.toml    # WARN + ERROR
sudo RUST_LOG=error ./traffic-sentinel --mode client --config client.toml   # только ERROR
```

### Пример: сервер + клиент на одной машине (для теста)

```bash
# Терминал 1: сервер
echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
sudo ./traffic-sentinel --mode server --config server.toml

# Терминал 2: клиент
sudo ./traffic-sentinel --mode client --config client.toml

# Терминал 3: проверка
ping 8.8.8.8 -c 5
```

## Запуск через systemd

### Установка бинарника и конфигов

```bash
sudo install -m 755 target/release/traffic-sentinel /usr/local/bin/traffic-sentinel
sudo mkdir -p /etc/traffic-sentinel
sudo install -m 600 server.toml /etc/traffic-sentinel/server.toml
sudo install -m 600 client.toml /etc/traffic-sentinel/client.toml
```

В конфигах лежит PSK, поэтому права `600` (владелец — root).

### IP forwarding (только для сервера)

Preflight-проверка сервера требует включённый `ip_forward`. Сделать это постоянным
(готовый файл — [`contrib/systemd/99-traffic-sentinel.conf`](../contrib/systemd/99-traffic-sentinel.conf)):

```bash
sudo install -m 644 contrib/systemd/99-traffic-sentinel.conf /etc/sysctl.d/99-traffic-sentinel.conf
sudo sysctl --system
```

### Готовые unit-файлы

В репозитории лежат примеры unit-файлов:

- [`contrib/systemd/traffic-sentinel-server.service`](../contrib/systemd/traffic-sentinel-server.service)
- [`contrib/systemd/traffic-sentinel-client.service`](../contrib/systemd/traffic-sentinel-client.service)

Установка на нужную машину (только соответствующий сервис):

```bash
# Сервер
sudo install -m 644 contrib/systemd/traffic-sentinel-server.service /etc/systemd/system/

# Клиент
sudo install -m 644 contrib/systemd/traffic-sentinel-client.service /etc/systemd/system/
```

### Управление

```bash
sudo systemctl daemon-reload

# Сервер
sudo systemctl enable --now traffic-sentinel-server
sudo systemctl status traffic-sentinel-server
sudo journalctl -u traffic-sentinel-server -f

# Клиент (на клиентской машине)
sudo systemctl enable --now traffic-sentinel-client
sudo systemctl status traffic-sentinel-client
sudo journalctl -u traffic-sentinel-client -f

# Остановка (SIGTERM → восстановление маршрутов и удаление TUN/NAT)
sudo systemctl stop traffic-sentinel-client
```

### Логирование

В unit-файлах задано `Environment=RUST_LOG=info`. Чтобы менять уровень без правки
установленного юнита, используйте drop-in:

```bash
sudo systemctl edit traffic-sentinel-client
```

```ini
[Service]
Environment=RUST_LOG=debug
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart traffic-sentinel-client
```

Альтернатива — отдельный env-файл:

```ini
EnvironmentFile=-/etc/default/traffic-sentinel
```

```bash
# /etc/default/traffic-sentinel
RUST_LOG=debug
```

Можно задавать уровень точечно по модулям:

```
RUST_LOG=info,traffic_sentinel=debug,traffic_sentinel::handshake=trace
```

Куда попадают логи: `tracing` пишет в stdout/stderr, systemd по умолчанию
перенаправляет их в journald — отдельная настройка не нужна.

```bash
# Live
sudo journalctl -u traffic-sentinel-client -f

# Последние 200 строк / за период
sudo journalctl -u traffic-sentinel-client -n 200
sudo journalctl -u traffic-sentinel-client --since "10 min ago"

# Фильтр по приоритету уже записанных записей
sudo journalctl -u traffic-sentinel-client -p warning
```

> `RUST_LOG` управляет тем, что приложение вообще сгенерирует, а `journalctl -p` —
> фильтр уже записанных записей. При `RUST_LOG=warn` debug-записей в journal не будет.

Чтобы логи пережили перезагрузку, сделайте journal persistent:

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
```

### Важные детали

- **Запуск только от root.** Preflight-проверка требует UID `0` (не хватает
  `CAP_NET_ADMIN`-only). Не задавайте `User=`, `PrivateDevices=yes` и не сужайте
  доступ к `/dev/net/tun` (нужен на запись для создания TUN).
- **`RUST_LOG`.** Без `Environment=RUST_LOG=...` уровень логирования
  по умолчанию — `error`; для диагностики задайте `info` или `debug`.
- **`After=network-online.target`.** Нужно, чтобы к моменту старта был
  default route: клиенту — для сохранения/восстановления маршрута, серверу —
  для определения внешнего интерфейса при настройке NAT.
- **Пути к конфигу — абсолютные.** `ExecStart` не наследует `WorkingDirectory`.
- **`Restart=on-failure`.** При падении/обрыве сервис перезапустится через 5 секунд;
  штатный `systemctl stop` идёт через `SIGTERM` и не рестартует.

## Интеграционные тесты (Docker)

```bash
# End-to-end тест (ICMP, TCP echo, HTTP, DNS)
bash tests/docker_e2e.sh

# Тест reconnect (4 сценария)
bash tests/docker_reconnect.sh

# Тест heartbeat (3 сценария)
bash tests/docker_heartbeat.sh
```

Требуется Docker с `--cap-add NET_ADMIN --device /dev/net/tun`.

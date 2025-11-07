# Collabora CODE с авто-усыплением через systemd socket activation

Идея: Collabora Online (CODE) нужен редко, а память ест постоянно.  
Этот пример показывает, как сделать упрощённый **“scale-to-zero”**:

- контейнер `collabora` полностью выключается, когда им никто не пользуется;
- при первом запросе к `https://office.example.com` он автоматически просыпается;
- первый запрос не теряется — просто подождёт пару секунд.

Используется `systemd-socket-proxyd` и socket-активация systemd поверх стандартного Docker-образа `collabora/code`.

---

## Архитектура

- **Nextcloud**: `https://cloud.example.com` (Nextcloud Office включён).
- **Внешний Collabora CODE**: `https://office.example.com`.
- **nginx** на хосте:
  - принимает HTTPS на `office.example.com`;
  - проксирует на `127.0.0.1:9980`.
- **systemd-сокет**:
  - слушает `127.0.0.1:9980`;
  - при первом подключении стартует сервис `collabora-waker.service`.
- **systemd-сервис**:
  - запускает Docker-контейнер `collabora` (если он выключен);
  - ждёт готовности `http://127.0.0.1:19980/hosting/discovery`;
  - запускает `systemd-socket-proxyd` с `--exit-idle-time=...`, который:
    - проксирует трафик от `127.0.0.1:9980` к `127.0.0.1:19980`;
    - автоматически завершается после N секунд простоя;
- после завершения `collabora-waker.service` выполняет `docker stop collabora`.

Важно про порты:

- nginx ↔ systemd-socket: **127.0.0.1:9980**  
- systemd-socket-proxyd ↔ Docker-контейнер: **127.0.0.1:19980**  
- внутри контейнера `collabora/code` по-прежнему слушает порт `9980/tcp`.

---

## Требования

- Linux с systemd (Debian/Ubuntu и т.п.).
- Установлен Docker / Docker Compose.
- nginx с валидным SSL-сертификатом для `office.example.com`.
- Уже работающий Nextcloud с включённым Nextcloud Office.

---

## Шаг 1. Docker-контейнер Collabora CODE

Пример `docker-compose.yml` (каталог `/opt/collabora`):

```yaml
services:
  collabora:
    image: collabora/code:latest
    container_name: collabora
    restart: unless-stopped

    # ВАЖНО: пробрасываем на 19980, не 9980
    ports:
      - "127.0.0.1:19980:9980"

    environment:
      # Разрешаем WOPI-хост (Nextcloud)
      - aliasgroup1=https://cloud.example.com:443,https://cloud\.example\.com:443
      # Имя сервера Collabora (для логов/диагностики)
      - server_name=office.example.com
      # SSL отключаем внутри контейнера, завершаем TLS на nginx
      - extra_params=--o:ssl.enable=false --o:ssl.termination=true
      # По желанию можно добавить idle-таймауты и словари:
      # - extra_params=--o:ssl.enable=false --o:ssl.termination=true --o:per_document.idle_timeout_secs=600 --o:per_view.idle_timeout_secs=300
      # - dictionaries=en_GB en_US ru_RU
```

Запуск:

```bash
cd /opt/collabora
docker compose up -d
```

Проверка:

```bash
curl -s http://127.0.0.1:19980/hosting/discovery | head
```

Ожидается XML `<wopi-discovery>...`.

---

## Шаг 2. Конфиг nginx для `office.example.com`

Минимальный конфиг (`/etc/nginx/sites-available/office.conf`):

```nginx
server {
    listen [::]:80;
    server_name office.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name office.example.com;

    # общий сниппет с сертификатами и безопасностью
    include /etc/nginx/snippets/ssl-dno.conf;

    # static files
    location ^~ /browser {
        proxy_pass http://127.0.0.1:9980;
        proxy_set_header Host $host;
    }

    # WOPI discovery URL
    location ^~ /hosting/discovery {
        proxy_pass http://127.0.0.1:9980;
        proxy_set_header Host $host;
    }

    # capabilities
    location ^~ /hosting/capabilities {
        proxy_pass http://127.0.0.1:9980;
        proxy_set_header Host $host;
    }

    # main websocket
    location ~ ^/cool/(.*)/ws$ {
        proxy_pass http://127.0.0.1:9980;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 36000s;
    }

    # download, presentation and image upload
    location ~ ^/(c|l)ool {
        proxy_pass http://127.0.0.1:9980;
        proxy_set_header Host $host;
    }

    # Admin Console websocket
    location ^~ /cool/adminws {
        proxy_pass http://127.0.0.1:9980;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 36000s;
    }
}
```

Активируем сайт:

```bash
sudo ln -s /etc/nginx/sites-available/office.conf /etc/nginx/sites-enabled/office.conf
sudo nginx -t && sudo systemctl reload nginx
```


---

## Шаг 3. systemd socket (слушает 127.0.0.1:9980)

`/etc/systemd/system/collabora-waker.socket`:

```ini
[Unit]
Description=Socket to auto-start Collabora CODE container on demand

[Socket]
ListenStream=127.0.0.1:9980
NoDelay=true
Accept=false

[Install]
WantedBy=sockets.target
```

---

## Шаг 4. systemd service + socket-proxyd + авто-остановка

`/etc/systemd/system/collabora-waker.service`:

```ini
[Unit]
Description=On-demand proxy + auto-start for Collabora CODE
Requires=collabora-waker.socket
After=collabora-waker.socket docker.service

[Service]
Type=simple
Restart=on-failure

# 1) Стартуем контейнер, если он ещё не запущен
ExecStartPre=/bin/sh -c 'docker inspect -f "{{.State.Running}}" collabora 2>/dev/null | grep -q true || docker start collabora'

# 2) Ждём ГОТОВНОСТИ по HTTP (200 от /hosting/discovery) на 19980
ExecStartPre=/bin/sh -c 'for i in $(seq 1 60); do curl -sSf http://127.0.0.1:19980/hosting/discovery >/dev/null && exit 0; sleep 1; done; exit 1'

# 3) Прокси: входящий сокет (9980) → контейнер (19980)
#    --exit-idle-time=300  => остановиться после 5 минут простоя
ExecStart=/usr/lib/systemd/systemd-socket-proxyd --exit-idle-time=300 127.0.0.1:19980

# 4) Когда прокси завершился (idle), гасим контейнер
ExecStopPost=/bin/sh -c 'docker stop collabora || true'

StopWhenUnneeded=yes
```

Путь к `systemd-socket-proxyd` может отличаться (`/lib/systemd/systemd-socket-proxyd` и т.п.) — проверь:

```bash
command -v systemd-socket-proxyd
```

Активируем:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now collabora-waker.socket
# сам сервис запустится по первому запросу
```

---

## Шаг 5. Настройка Nextcloud Office

В Nextcloud (под админом):

1. «Настройки» → «Администрирование» → **Nextcloud Office**.
2. Выбрать «Использовать собственный сервер».
3. Ввести: `https://office.example.com`.
4. Сохранить — должно появиться сообщение об успешном подключении Collabora.

---

## Как это работает

1. Контейнер `collabora` остановлен:

   ```bash
   docker stop collabora
   docker ps | grep collabora || echo "collabora stopped"
   ```

2. Пользователь открывает документ в Nextcloud → браузер обращается к `https://office.example.com/...`.

3. nginx соединяется с `127.0.0.1:9980` → systemd-сокет активирует `collabora-waker.service`.

4. `collabora-waker.service`:
   - запускает контейнер `collabora`, если он выключен;
   - ждёт, пока `http://127.0.0.1:19980/hosting/discovery` начнёт отдавать HTTP 200;
   - запускает `systemd-socket-proxyd`, который передаёт текущий запрос в контейнер.

5. Браузер получает ответ (первый запрос может занять пару секунд, но без HTTP 502).

6. При простое > 300 секунд:
   - `systemd-socket-proxyd` завершается по `--exit-idle-time`;
   - `collabora-waker.service` останавливается;
   - `ExecStopPost` выполняет `docker stop collabora`.

7. Следующий запрос к `office.example.com` повторяет цикл.

---

## Настройка под себя

- Таймаут простоя меняется в `collabora-waker.service`:

  ```ini
  ExecStart=/usr/lib/systemd/systemd-socket-proxyd --exit-idle-time=600 127.0.0.1:19980
  ```

- Можно ограничить память контейнера:

  ```yaml
  services:
    collabora:
      mem_limit: 512m
  ```

- Доменные имена:
  - в `aliasgroup1` и nginx замените `cloud.example.com` / `office.example.com` на свои;
  - в Nextcloud Office укажите ваш реальный `https://office.<домен>`.

---

## Предостережения

- Время “пробуждения” зависит от мощности сервера и скорости старта `collabora/code`.
- Если Collabora часто используется большим числом пользователей, постоянный старт/стоп может быть дороже по CPU/IO, чем держать контейнер постоянно запущенным.
- Решение рассчитано на systemd; на других init-системах логика будет отличаться.

PR’ы и улучшения приветствуются 🙂

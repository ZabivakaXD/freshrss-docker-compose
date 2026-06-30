# FreshRSS в Docker с HTTPS (Let's Encrypt)

Контейнеризация и развёртывание самостоятельно размещаемого агрегатора
RSS-лент **FreshRSS** с организацией защищённого доступа по протоколу HTTPS.
Образ приложения собирается **из исходного кода** проекта, вся инфраструктура
описана собственной конфигурацией Docker Compose, а выпуск и продление
TLS-сертификатов выполняются автоматически.

## Архитектура

Проект состоит из четырёх контейнеров:

| Контейнер | Назначение |
|-----------|------------|
| `nginx-proxy` | Обратный прокси, принимает запросы на портах 80/443 и терминирует HTTPS |
| `acme-companion` | Автоматический выпуск и продление сертификатов Let's Encrypt |
| `freshrss` | Само приложение (образ собирается из исходников) |
| `db` | База данных PostgreSQL |

Используются две сети: `web` (прокси, компаньон и приложение) и `internal`
(приложение и база данных). База данных подключена только к `internal`,
поэтому недоступна из интернета.

## Предварительные требования

- Сервер под управлением ОС Linux с публичным (белым) IPv4-адресом.
- Зарегистрированное доменное имя с A-записью, указывающей на адрес сервера.
- Свободные порты 80 и 443 на сервере.

## 1. Установка зависимостей

Установка Docker, плагина Docker Compose и системы Git (на примере Ubuntu):

```bash
apt update
apt install -y ca-certificates curl gnupg git
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | tee /etc/apt/sources.list.d/docker.list > /dev/null
apt update
apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

> **Важно:** пакет `git` обязателен — без него сборка образа из
> Git-репозитория завершится ошибкой `exec: "git": executable file not found`.

## 2. Подготовка файлов проекта

Клонировать репозиторий и создать файл `.env` из шаблона:

```bash
git clone https://github.com/ZabivakaXD/freshrss-docker-compose.git
cd freshrss-docker-compose
cp .env.example .env
```

Затем отредактировать `.env`, указав собственные значения: доменное имя,
контактный e-mail и пароль базы данных.

## 3. Сборка образа и запуск

```bash
docker compose up -d --build
```

Флаг `--build` собирает образ приложения из исходников, `-d` запускает
контейнеры в фоновом режиме. При первом запуске сборка занимает несколько
минут. После запуска `acme-companion` автоматически обращается к Let's Encrypt
и выпускает сертификат для указанного домена.

## 4. Проверка работоспособности

```bash
docker compose ps
docker compose logs -f acme-companion
```

Признак успешного выпуска сертификата — записи в журнале о создании
сертификата (`END CERTIFICATE`), его установке в каталог прокси и
перезагрузке NGINX. После этого приложение доступно по адресу
`https://<домен>`, где открывается мастер первоначальной настройки FreshRSS.

При настройке подключения к базе данных указываются:

| Параметр | Значение |
|----------|----------|
| Тип базы данных | PostgreSQL |
| Хост | `freshrss-db` |
| Имя пользователя | значение `DB_USER` из `.env` |
| Пароль | значение `DB_PASSWORD` из `.env` |
| База данных | значение `DB_NAME` из `.env` |

## 5. Остановка и удаление

```bash
docker compose down        # остановить контейнеры
docker compose down -v     # остановить и удалить данные (тома)
```

## Используемые образы

- Базовый образ приложения: [alpine](https://hub.docker.com/_/alpine)
- База данных: [postgres](https://hub.docker.com/_/postgres)
- Обратный прокси: [nginxproxy/nginx-proxy](https://hub.docker.com/r/nginxproxy/nginx-proxy)
- Выпуск сертификатов: [nginxproxy/acme-companion](https://hub.docker.com/r/nginxproxy/acme-companion)
- Исходный код приложения: [FreshRSS/FreshRSS](https://github.com/FreshRSS/FreshRSS)

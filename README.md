# Effective Mobile DevOps Test Task

Минимальное веб-приложение разворачивается в двух Docker-контейнерах:

- `backend` — Python HTTP-сервер на порту `8080`
- `nginx` — reverse proxy на порту `80`

## Структура проекта

```text
.
├── backend/
│   ├── Dockerfile
│   └── app.py
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
└── README.md
```

## Запуск

Требования:

- Docker
- Docker Compose

Команда запуска:

```bash
docker compose up --build -d
```

## Проверка результата

После запуска выполните:

```bash
curl http://localhost
```

Ожидаемый ответ:

```text
Hello from Effective Mobile!
```

Для остановки:

```bash
docker compose down
```

## Как это работает

Схема взаимодействия:

```text
Client -> nginx:80 -> backend:8080
```

- `nginx` принимает HTTP-запросы на хосте
- `nginx` проксирует запросы на сервис `backend` по имени сервиса внутри Docker-сети
- `backend` отвечает строкой `Hello from Effective Mobile!`
- порт `8080` у backend не публикуется наружу и доступен только внутри docker-сети

## Использованные технологии

- Docker
- Docker Compose
- Nginx
- Python 3.12

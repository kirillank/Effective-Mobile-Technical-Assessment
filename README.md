# Effective-Mobile-Technical-Assessment

Простое веб-приложение на Python, работающее за nginx reverse proxy в Docker.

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

## Используемые технологии

- Python 3
- nginx
- Docker
- Docker Compose

## Запуск проекта

Клонировать репозиторий:

```bash
git clone <repo_url>
cd Effective-Mobile-Technical-Assessment
```

Запустить контейнеры:

```bash
docker compose up --build -d
```

Проверить контейнеры:

```bash
docker compose ps
```

## Проверка

```bash
curl http://localhost
```

Ответ:

```text
Hello from Effective Mobile!
```

## Остановка

```bash
docker compose down
```

## Как это работает

nginx принимает запросы на 80 порту и проксирует их на backend-сервис внутри docker-сети.
Backend работает на Python HTTP server и слушает порт 8080.
Порт backend наружу не публикуется.

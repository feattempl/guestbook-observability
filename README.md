# guestbook — наблюдаемый сервис

Гостевая книга на FastAPI + PostgreSQL. Проект контейнеризирован, настроен и полностью наблюдаем: healthchecks, структурированные логи, RED-метрики, дашборд Grafana и алертинг через Alertmanager с webhook-приёмником в самом сервисе.

## Запуск

```bash
docker compose up --build
```

## Что умеет

GET / -- приветствие (GREETING)

GET /health -- liveness: дешёвый, не трогает БД, всегда 200

GET /ready -- readiness: проверяет PostgreSQL с таймаутом, при недоступности БД отдаёт 503

GET /messages -- список сообщений

POST /messages -- добавить сообщение: {"author": "...", "text": "..."}

GET /metrics -- RED-метрики в формате Prometheus

POST /alerts/webhook -- приёмник алертов от Alertmanager (Pydantic), логирует alert_received

## Наблюдаемость

Логи

Структурированные JSON-логи через structlog. Middleware логирует каждый запрос событием request_completed (метод, путь, статус, длительность), без заголовков и тела запроса -- секреты не утекают.

Метрики
http_requests_total{method,path,status} -- Counter

http_request_duration_seconds{method,path} -- Histogram

Отдаются на GET /metrics.

## Prometheus

UI: http://localhost:9090

Scrape-конфиг: prometheus/prometheus.yml, target app:8000

Правило алерта: prometheus/alert_rules.yml -- HighRequestRate (rate(http_requests_total[1m]) > 10, for: 1m)

## Grafana

UI: http://localhost:3000 (логин/пароль из .env)

Источник данных Prometheus подключается автоматически через provisioning: grafana/provisioning/datasources/default.yaml

Дашборд Guestbook RED (grafana/dashboards/red.json) с тремя панелями:

1. Request rate
2. Error rate (5xx)
3. Latency p95

## Alertmanager

UI: http://localhost:9093

Конфиг: alertmanager/alertmanager.yml

Маршрут webhook → http://app:8000/alerts/webhook

## Приёмочный тест

1. docker compose up --build — все пять сервисов подняты (app, db, prometheus, grafana, alertmanager).

2. curl -i http://localhost:8000/health и curl -i http://localhost:8000/ready оба 200 при живой базе.

3. docker compose stop db → /health всё ещё 200, /ready — 503. Затем docker compose start db и дождаться восстановления.

4. curl -s http://localhost:8000/metrics | grep http_requests_total — есть строки с реальными счётчиками.

5. http://localhost:9090 → Status → Targets — guestbook в состоянии UP.

6. Grafana → дашборд Guestbook RED с тремя панелями, источник данных настроен автоматически.

7. k6 run load-test.js создаёт нагрузку, которая переводит правило HighRequestRate в firing:

видно в http://localhost:9090 → Alerts;

в логах сервиса: docker compose logs app | grep alert_received.

## Нагрузочное тестирование

```bash
k6 run load-test.js
```

## Структура проекта

```text
guestbook-observability/
├── main.py
├── config.py
├── compose.yaml
├── Dockerfile
├── pyproject.toml
├── uv.lock
├── load-test.js
├── .env.example
├── .gitignore
├── prometheus/
│   ├── prometheus.yml
│   └── alert_rules.yml
├── alertmanager/
│   └── alertmanager.yml
└── grafana/
    └── provisioning/
        ├── datasources/
        │   └── default.yaml
        └── dashboards/
            ├── default.yaml
            └── red.json
```
# Big Data Fit


## Состав окружения
| Сервис | Образ | Порты (host:container) | Хранение данных |
| --- | --- | --- | --- |
| Greenplum | `lyasper/greenplum:6` | `5432:5432` | volume `greenplum_data:/data`
| ClickHouse | `clickhouse/clickhouse-server:latest` | `8123:8123`, `9000:9000` | volumes `clickhouse_data:/var/lib/clickhouse`, `clickhouse_logs:/var/log/clickhouse-server`


## Запуск
1. Скопируйте репозиторий (либо просто скачайте `docker-compose.yml`).
2. Выполните `docker compose up -d` в корне проекта.
3. Дождитесь, пока контейнеры перейдут в состояние `healthy` (проверить можно `docker compose ps`).
4. Для просмотра логов используйте `docker compose logs -f greenplum` или `docker compose logs -f clickhouse`.

## Подключение к базам
- Greenplum: `psql -h localhost -p 5432 -U gpadmin -d postgres` (пароль по умолчанию берётся из образа `lyasper/greenplum`).
- ClickHouse HTTP: `http://localhost:8123`, нативный протокол клиентом `clickhouse-client -h localhost -p 9000`.


## Управление жизненным циклом
- Останавливать окружение: `docker compose down`.
- Полностью очистить данные: `docker compose down -v` (удаляет тома Greenplum и ClickHouse).
- Обновить образы: `docker compose pull`.

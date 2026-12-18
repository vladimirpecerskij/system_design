# System Design — Практический курс по проектированию высоконагруженных систем

Репозиторий с практическими работами, архитектурными схемами и спецификациями в рамках курса **System Design**.

## Структура репозитория

### 1. Сквозной проект: Мессенджер (аналог WhatsApp)
- `whatsapp/design_v1_initial.md` — стартовый дизайн до начала курса (расчёт RPS/Storage, модель данных, HLD).
- `whatsapp/design_v2_lesson1.md` — **Итерация 1** (Занятие 1): GeoDNS, L4/L7 балансировка, Stateful/Stateless слои, Redis (`Cache-Aside` + `TLRU`) и Observability.
- `whatsapp/design_v3_lesson2.md` — **Итерация 2** (Занятие 2 «Хранение данных»): Polyglot Persistence (Cassandra LSM + Sharded PostgreSQL + Redis + S3), Transactional Outbox.
- `whatsapp/design_v4_lesson3.md` — **Итерация 3** (Занятие 3 «Распределённое хранение данных»): CAP-профили (`W+R>N` для сообщений, `Loss-less Semisync` для метаданных), защита от Replication Lag (`Read-Your-Own-Writes`, `Monotonic Reads`), Consistent Hashing + VNodes и Virtual Buckets.

### 2. Домашние задания по занятиям
- **Занятие 1 (ДЗ №2):** `social_network/api/rest_api.yml` — спецификация **OpenAPI 3.0.0** REST API для социальной сети (ВКонтакте).
- **Занятие 2 и 3 (ДЗ №2):** `database/schema.dbml` и `database/README.md` — ER-модель базы данных социальной сети с описанием репликации, партиционирования и шардирования для каждого домена.

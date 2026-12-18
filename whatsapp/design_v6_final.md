# Итоговый System Design: Мессенджер WhatsApp (Версия 6.0 — Final)

## 1. Ключевые требования и расчёты (SLA & Capacity)
- **Аудитория:** 200 000 000 DAU по всему миру.
- **Нагрузка (RPS):** запись ~23 150 RPS (пик ~70 000 RPS), чтение ~46 300 RPS (пик ~140 000 RPS), Heartbeat ~1 660 000 RPS.
- **Хранение:** текст ~4.4 ТБ/день (~4.8 ПБ/год с RF=3), медиа <= 1 МБ ~300 ТБ/день (~109.5 ПБ/год в S3), RAM для Presence ~20 ГБ.
- **SLA & Latency:** 99.95% доступность; доставка < 3 сек или Push (APNs/FCM); кросс-девайсная синхронизация прочтения (AckRead).

## 2. Итоговая архитектура (High-Level Design)
1. **Периметр:** GeoDNS -> L7 Reverse Proxy (TLS, лимит 1 МБ) + L4 Load Balancer (Least Connections) для Stateful WebSocket-шлюзов (Chat Gateway + etcd Service Discovery).
2. **Polyglot Persistence:**
   - Cassandra (LSM-tree, Master-less, RF=3, W=2, R=2, шардирование по chat_id + bucket_id, Snowflake ID) для сообщений.
   - PostgreSQL (Master-Slave, Loss-less Semisync, шардирование по user_id/chat_id через 4096 VBuckets + Debezium CDC) для метаданных.
   - Redis Cluster (Cache-Aside с версионированием ключей для профилей и TLRU с TTL 45с для статусов online).
3. **Надёжность:** Idempotency (client_message_id), Retries (Exponential Backoff + Jitter), Transactional Outbox + Kafka, Fan-out для групповых чатов, Circuit Breaker перед APNs/FCM и Graceful Degradation.

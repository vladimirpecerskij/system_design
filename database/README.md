# ER-модель и стратегия распределённого хранения БД (ДЗ №2 — Занятие 3)

Файл `schema.dbml` содержит ER-схему базы данных социальной сети (ВКонтакте) с детальными комментариями по **репликации**, **партиционированию** и **шардированию** каждого домена.

## Сводная таблица стратегий по доменам

| Домен / Таблицы | СУБД | Модель и тип репликации | Ключ и способ шардирования |
| :--- | :--- | :--- | :--- |
| **Пользователи и отношения** (`users`, `user_interests`, `user_relationships`) | PostgreSQL | `Master - Slave` (`Loss-less Semisync` + 2 Async Read Replicas), Read-Your-Own-Writes | `Key-based` (Consistent Hashing + Virtual Buckets) по `user_id` / `requester_id` |
| **Медиа** (`media`) | PostgreSQL + S3 | `Master - Slave` (метаданные) + гео-репликация / Erasure Coding (файлы S3) | `Key-based` по `owner_id` |
| **Посты и комментарии** (`posts`, `comments`) | PostgreSQL | `Master - Slave` (`Semisync` + Read Replicas + CDC Debezium -> Kafka) | `Key-based` по `author_id` (`posts`) и `post_id` (`comments`); партиционирование по дате |
| **Лайки и просмотры** (`post_likes`, `post_views`) | Cassandra / Scylla | `Master-less` (`RF=3, W=2, R=1`, LWW) | `Key-based` (Consistent Hashing + VNodes) по `post_id` |
| **Чаты и сообщения** (`chats`, `chat_members`, `messages`, `message_reads`) | Cassandra + PostgreSQL | `Master-less` (`RF=3, W=2, R=2`, Strong Consistency) для сообщений; `Semisync` для чатов | `Key-based` по `chat_id` + временные бакеты `(chat_id, bucket_id)` |

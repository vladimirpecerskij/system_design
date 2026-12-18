# Дизайн WhatsApp — Версия 2.0 (После Занятия 1: Основные термины и компоненты)

## Что улучшено по итогам лекции
1. **Архитектура ИС и бэкенда:** Выбрана **клиент-серверная микросервисная архитектура** (зоны ответственности разделены между Gateway, Presence, Messaging, Media и Push сервисами; прямого доступа в чужие БД нет — принцип *Bezos Mandate*).
2. **Балансировка и проксирование:**
   - **GeoDNS (MaxMind GeoIP):** направляет пользователей из разных регионов мира в ближайший дата-центр для соблюдения требования доставки `< 3 секунд`.
   - **L4 Load Balancer (Sticky Sessions по `hash(device_id)` / Least Connections):** распределяет долгоживущие **Stateful** WebSocket-соединения по кластеру `Chat Gateway`.
   - **L7 Reverse Proxy (Nginx / Envoy):** терминирует TLS (транспортное шифрование), ограничивает размер загружаемых картинок (`client_max_body_size 1m`) и маршрутизирует REST/HTTPS-запросы в **Stateless** бэкенды.
3. **Кэширование (Внешний кэш Redis Cluster):**
   - **Стратегия Cache-Aside (Read Aside):** используется для профилей пользователей и списка участников групповых чатов (данные меняются редко, преобладает чтение).
   - **Алгоритм вытеснения TLRU (Time-aware LRU):** кэширование активных сессий и статусов `online` с автоматическим истечением по TTL (45 секунд без heartbeat), чтобы избежать устаревших данных.
   - **Кэширование ошибок:** отрицательное кэширование несуществующих `user_id`/`chat_id` для защиты БД от *cache miss attack*.
4. **API для разных задач:**
   - **WebSocket:** двусторонний канал для мгновенной доставки сообщений, статусов `online/offline` и синхронизации прочтения (`AckRead`) между телефоном и ноутбуком.
   - **REST (HTTPS):** загрузка медиафайлов и пагинация истории чатов.
   - **gRPC:** высокопроизводительное бинарное взаимодействие между внутренними микросервисами.
5. **Надёжность (SLA 99.95%) и Observability:**
   - Многозонное резервирование (Multi-AZ / Multi-Region) без единых точек отказа (SPOF).
   - **Метрики (Prometheus + Grafana):** мониторинг RPS, latency p99, размеров очередей Kafka, числа активных WebSocket-соединений.
   - **Трейсинг (Jaeger):** сквозная трассировка пути сообщения от отправки до доставки на второе устройство.
   - **Централизованное логирование:** сбор структурированных логов для быстрого разбора инцидентов.

```mermaid
flowchart TD
    Users[Global Clients: Mobile / Web / Desktop] --> GeoDNS[GeoDNS: Nearest Region]
    GeoDNS --> RProxy[L7 Reverse Proxy / TLS Termination]
    GeoDNS --> L4LB[L4 Load Balancer: Least Connections]

Используйте код с осторожностью.
RProxy -->|REST: Media <= 1MB & History| StatelessAPI[Stateless API Services]
RProxy -->|Static Media| CDN[CDN + S3 Object Storage]
L4LB -->|Stateful WebSockets| GW[Chat Gateway Cluster]
GW <-->|gRPC| Presence[Presence Service]
Presence <--> Redis[(External Cache: Redis TLRU)]
GW -->|gRPC| MsgSvc[Message Service]
MsgSvc <-->|Cache-Aside| Redis
MsgSvc --> Kafka[(Kafka Broker)]
MsgSvc --> Cassandra[(Messages DB: Cassandra)]
MsgSvc --> PgSQL[(Metadata DB: Sharded PostgreSQL)]
Kafka --> SyncWorker[Sync & Push Worker]
SyncWorker -->|Online Devices| GW
SyncWorker -->|Offline Mobile| Push[APNs / FCM Push Service]EOF

git add .
git commit -m "docs: add initial README and WhatsApp design v1 & v2 (post-Lesson 1)"
git push -u origin master

# 3. Создаём ветку develop для Домашнего задания №2 (REST API социальной сети ВКонтакте)
git checkout -b develop

cat << 'EOF' > social_network/api/rest_api.yml
openapi: "3.0.0"
info:
  version: "1.0.0"
  title: Social Network REST API (VK-like)
  description: |
    Спецификация REST API социальной сети в рамках Домашнего задания №2 курса System Design.
    Включает управление друзьями, профили пользователей, ленту постов, загрузку медиафайлов,
    диалоги и личные/групповые сообщения.
servers:
  - url: https://example.com
    description: Production API Gateway (Reverse Proxy)

tags:
  - name: Users
    description: Профили пользователей
  - name: Friends
    description: Управление списком друзей
  - name: Feed & Posts
    description: Публикация постов и просмотр лент
  - name: Media
    description: Загрузка медиафайлов
  - name: Messages
    description: Диалоги, чаты и обмен сообщениями

paths:
  /users/{userId}:
    get:
      tags: [Users]
      summary: Просмотр анкеты пользователя
      operationId: getUserProfile
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: Данные профиля пользователя
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserProfile'
        '404':
          description: Пользователь не найден

  /users/{userId}/friends:
    get:
      tags: [Friends]
      summary: Просмотр списка друзей пользователя
      operationId: getUserFriends
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: integer
            format: int64
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
        - name: offset
          in: query
          schema:
            type: integer
            default: 0
      responses:
        '200':
          description: Список друзей
          content:
            application/json:
              schema:
                type: object
                properties:
                  total:
                    type: integer
                  items:
                    type: array
                    items:
                      $ref: '#/components/schemas/UserProfile'

  /friends/{targetUserId}:
    post:
      tags: [Friends]
      summary: Добавление пользователя в друзья (отправка/принятие заявки)
      operationId: addFriend
      parameters:
        - name: targetUserId
          in: path
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '201':
          description: Заявка отправлена или пользователь добавлен в друзья
        '400':
          description: Некорректный запрос
    delete:
      tags: [Friends]
      summary: Удаление пользователя из друзей
      operationId: removeFriend
      parameters:
        - name: targetUserId
          in: path
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '204':
          description: Пользователь успешно удалён из друзей

  /media:
    post:
      tags: [Media]
      summary: Загрузка медиафайлов для постов или сообщений
      operationId: uploadMedia
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              required: [file]
              properties:
                file:
                  type: string
                  format: binary
      responses:
        '201':
          description: Файл загружен в Object Storage (S3)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/MediaAttachment'

  /posts:
    post:
      tags: [Feed & Posts]
      summary: Публикация нового поста в ленту
      operationId: createPost
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [text]
              properties:
                text:
                  type: string
                  maxLength: 5000
                media_ids:
                  type: array
                  maxItems: 10
                  items:
                    type: string
      responses:
        '201':
          description: Пост опубликован
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Post'

  /feed:
    get:
      tags: [Feed & Posts]
      summary: Просмотр домашней ленты новостей текущего пользователя
      operationId: getHomeFeed
      parameters:
        - name: cursor
          in: query
          description: Курсор пагинации (timestamp или ID последнего поста)
          schema:
            type: string
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
            maximum: 50
      responses:
        '200':
          description: Страница домашней ленты постов
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/FeedResponse'

  /users/{userId}/posts:
    get:
      tags: [Feed & Posts]
      summary: Просмотр ленты постов конкретного пользователя (стена)
      operationId: getUserWallPosts
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: integer
            format: int64
        - name: cursor
          in: query
          schema:
            type: string
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
      responses:
        '200':
          description: Посты на стене пользователя
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/FeedResponse'

  /dialogs:
    get:
      tags: [Messages]
      summary: Просмотр списка диалогов и групповых чатов пользователя
      operationId: getDialogs
      parameters:
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
        - name: offset
          in: query
          schema:
            type: integer
            default: 0
      responses:
        '200':
          description: Список диалогов со счётчиками непрочитанных сообщений
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Dialog'

  /dialogs/{dialogId}/messages:
    get:
      tags: [Messages]
      summary: Чтение истории сообщений в диалоге или чате
      operationId: getDialogMessages
      parameters:
        - name: dialogId
          in: path
          required: true
          schema:
            type: integer
            format: int64
        - name: before_message_id
          in: query
          schema:
            type: integer
            format: int64
        - name: limit
          in: query
          schema:
            type: integer
            default: 30
      responses:
        '200':
          description: Список сообщений в чате
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Message'
    post:
      tags: [Messages]
      summary: Отправка нового сообщения в диалог или чат
      operationId: sendMessage
      parameters:
        - name: dialogId
          in: path
          required: true
          schema:
            type: integer
            format: int64
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [text]
              properties:
                text:
                  type: string
                  maxLength: 4000
                media_ids:
                  type: array
                  items:
                    type: string
      responses:
        '201':
          description: Сообщение успешно отправлено
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Message'

  /dialogs/{dialogId}/read:
    post:
      tags: [Messages]
      summary: Отметка сообщений в диалоге как прочитанных
      operationId: markDialogAsRead
      parameters:
        - name: dialogId
          in: path
          required: true
          schema:
            type: integer
            format: int64
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [last_read_message_id]
              properties:
                last_read_message_id:
                  type: integer
                  format: int64
      responses:
        '200':
          description: Статус прочтения обновлён

components:
  schemas:
    UserProfile:
      type: object
      properties:
        id:
          type: integer
          format: int64
        first_name:
          type: string
        last_name:
          type: string
        avatar_url:
          type: string
          format: uri
        bio:
          type: string
        city:
          type: string

    MediaAttachment:
      type: object
      properties:
        media_id:
          type: string
        url:
          type: string
          format: uri
        type:
          type: string
          enum: [image, video, audio]

    Post:
      type: object
      properties:
        id:
          type: integer
          format: int64
        author_id:
          type: integer
          format: int64
        text:
          type: string
        attachments:
          type: array
          items:
            $ref: '#/components/schemas/MediaAttachment'
        created_at:
          type: string
          format: date-time

    FeedResponse:
      type: object
      properties:
        next_cursor:
          type: string
          nullable: true
        items:
          type: array
          items:
            $ref: '#/components/schemas/Post'

    Dialog:
      type: object
      properties:
        dialog_id:
          type: integer
          format: int64
        type:
          type: string
          enum: [direct, group]
        title:
          type: string
        unread_count:
          type: integer
        last_message:
          $ref: '#/components/schemas/Message'

    Message:
      type: object
      properties:
        message_id:
          type: integer
          format: int64
        dialog_id:
          type: integer
          format: int64
        sender_id:
          type: integer
          format: int64
        text:
          type: string
        attachments:
          type: array
          items:
            $ref: '#/components/schemas/MediaAttachment'
        is_read:
          type: boolean
        created_at:
          type: string
          format: date-time

# Спецификация протокола LNSUPP v2.1

## Общая информация
* **Название:** LNSUPP — Lightweight NSU Peer-to-peer Protocol.
* **Версия протокола:** 2.1 (HTTP/3 + Protocol Buffers v3).
* **Авторы:** _Кулинич Данил, Моисеев Никита, Черкашин Артём._

## Краткое описание
LNSUPP предназначен для обмена файлами и стриминга внутри P2P-сети, разрабатываемой в ходе курса ПАК (десктопное приложение).

Начиная с версии 2.0 протокол работает поверх **HTTP/3 (RFC 9114)** и **QUIC v1 (RFC 9000)** поверх UDP с обязательным шифрованием **TLS 1.3**. Все запросы являются независимыми (*stateless*): маршрутизация и фрейминг выполняются средствами HTTP/3, сериализация структурированных метаданных — средствами **Protocol Buffers v3**, а бинарные чанки файлов передаются сырым потоком байтов в теле HTTP-ответа без дополнительной обёртки.

За счёт мультиплексирования QUIC клиенты переиспользуют одно соединение к трекеру или другому пиру для параллельной отправки нескольких запросов без блокировки начала очереди (*head-of-line blocking*).

---

## Транспортный уровень и безопасность (TLS 1.3)

* **Транспорт:** UDP, QUIC v1 (ALPN: `"h3"`).
* **Порт трекера по умолчанию:** UDP `45500`.
* **Порт пира:** произвольный UDP-порт, на котором клиент запускает локальный HTTP/3-сервер и который передаётся трекеру при регистрации.

### Модель доверия
1. **Клиент ↔ Трекер (строгая проверка):**
   * Сервер трекера использует сертификат, подписанный корневым центром сертификации сети (**Root CA**), с указанием актуальных DNS/IP-адресов в расширении **SAN** (*Subject Alternative Name*).
   * Клиент проверяет цепочку сертификатов и имя хоста трекера через встроенный `TrustStore` (`client-truststore.p12`), содержащий публичный сертификат Root CA.
   * Это гарантирует подлинность `FileManifest` и эталонных SHA-256 хешей всех чанков.
2. **Пир ↔ Пир (шифрование + проверка SHA-256):**
   * Каждый пир запускает HTTP/3-сервер с TLS 1.3-сертификатом (общий dev-сертификат или локально сгенерированный сертификат), не привязанным к конкретному IP-адресу.
   * Клиент при подключении к другому пиру отключает проверку сертификата/имени хоста, сохраняя шифрование канала TLS 1.3.
   * Целостность и подлинность данных обеспечиваются на прикладном уровне: каждый скачанный чанк проверяется по SHA-256 хешу из доверенного `FileManifest`, полученного от трекера. При несовпадении чанк отбрасывается (`HASH_MISMATCH`).

---

## Соглашения о передаче данных

* **Кодировка строк и URL:** UTF-8. Все значения query-параметров в URL (`fileId`, `index`) кодируются по стандарту `application/x-www-form-urlencoded` (UTF-8) на стороне клиента и декодируются на стороне сервера.
* **Формат метаданных:** бинарная сериализация **Protocol Buffers v3** (`tracker.proto`, `peer.proto`). Запросы и ответы передают сериализованный Protobuf непосредственно в теле HTTP-сообщения; проверка заголовков `Content-Type` / `Accept` сервером не требуется.
* **Формат чанков:** в ответе на `GET /peer/chunk` передаются сырые байты файла без Protobuf-обёртки.
* **Размер чанка** Размер в LNSUPP фиксирован и равен 1 МиБ (1 048 576 байт). Индексы чанков начинаются с нуля. Чанк с индексом i начинается со смещения i × 1 048 576 байт. Все чанки, кроме последнего, имеют длину 1 048 576 байт. Последний содержит оставшиеся байты файла и может иметь полную длину. Пустой файл содержит ноль чанков.
При публикации поле FileManifestDto.chunk_size_bytes должно содержать 1048576. Получатель считает манифест с другим значением несовместимым (INCOMPATIBLE_MANIFEST).
* **Формат битовой маски (`BitfieldMessageDto.available_chunks`):** массив байтов в формате `java.util.BitSet.toByteArray()` (младший бит байта `0` соответствует чанку с индексом `0`, бит `k` соответствует чанку `k`; `1` — чанк доступен, `0` — отсутствует).
* **Формат ошибок:** при любом HTTP-статусе, отличном от `2xx`, сервер возвращает **пустое тело ответа**. Клиент определяет причину и стратегию повтора по HTTP-статусу (или сетевому исключению).

---

## HTTP-статусы и трансляция ошибок

| HTTP-статус | Константа (`HttpStatuses`) | Смысл в Трекере | Смысл в P2P | Маппинг в `ErrorCode` на клиенте (`retryable`) |
| :--- | :--- | :--- | :--- | :--- |
| `200` | `HTTP_OK` | Успешный ответ с Protobuf-телом | Успешный ответ с битовой маской или сырыми байтами чанка | — |
| `204` | `HTTP_NO_CONTENT` | Успешная обработка без тела ответа (`heartbeat`, `publish`) | — | — |
| `400` | `HTTP_BAD_REQUEST` | Невалидный Protobuf, отсутствуют или некорректны параметры запроса | Отсутствует `fileId`/`index`, `index < 0` или выходит за границы файла | `INVALID_ARGUMENT` (`false`) |
| `404` | `HTTP_NOT_FOUND` | Неизвестный маршрут; файл или пир не найден на трекере | Неизвестный маршрут; файл не раздаётся или запрошенный чанк отсутствует у пира | `NOT_FOUND` (`false`) |
| `429` | `HTTP_TOO_MANY_REQUESTS` | Трекер временно ограничивает частоту запросов | Пир перегружен (лимит одновременных клиентов/запросов) | Трекер: `TRACKER_UNAVAILABLE` (`true`)<br>Пир: `SOURCE_UNAVAILABLE` (`true`) |
| `503` | `HTTP_SERVICE_UNAVAILABLE` | Трекер временно недоступен | Пир временно приостановил отдачу (аналог Choke) | Трекер: `TRACKER_UNAVAILABLE` (`true`)<br>Пир: `SOURCE_UNAVAILABLE` (`true`) |
| `500` | `HTTP_INTERNAL_SERVER_ERROR` | Внутренняя ошибка трекера | Локальная ошибка чтения чанка с диска на стороне пира | Трекер: `TRACKER_UNAVAILABLE` (`true`)<br>Пир: `SOURCE_UNAVAILABLE` (`true`) |
| _Нет ответа_ | _Таймаут / обрыв QUIC_ | Трекер недоступен или истёк `trackerReadTimeOutMs` | Пир недоступен или истёк `chunkTimeoutMs` | Трекер: `TRACKER_UNAVAILABLE` (`true`)<br>Пир: `CONNECTION_TIMEOUT` (`true`) |

---

## API Трекера (Клиент → Трекер)

Все структуры определены в `tracker.proto` (Java-пакет `ru.nsu.p2p.common.proto.tracker`).

### Базовые Protobuf-структуры Трекера
* **`PeerAddressDto`**: `string host = 1`, `int32 port = 2` (UDP-порт HTTP/3-сервера пира).
* **`PeerInfoDto`**: `string peer_id = 1`, `PeerAddressDto address = 2`, `int64 last_seen_millis = 3` (Unix timestamp в миллисекундах).
* **`FileManifestDto`**:
  1. `string file_id = 1` — SHA-256 хеш всего файла.
  2. `string original_name = 2` — исходное имя файла на диске.
  3. `int64 size_bytes = 3` — общий размер файла в байтах.
  4. `int64 chunk_size_bytes = 4` — размер одного чанка в байтах.
  5. `string media_type = 5` — MIME-тип файла (например, `"video/mp4"`).
  6. `repeated string chunk_hashes = 6` — упорядоченный список SHA-256 хешей всех чанков.
* **`CatalogEntryDto`**: `string file_id = 1`, `string title = 2`, `string description = 3`, `string original_name = 4`, `int64 size_bytes = 5`, `string media_type = 6`, `int32 available_peer_count = 7`.

### Эндпоинты Трекера

#### 1. `POST /tracker/register` — Регистрация пира
* **Константа:** `ApiEndpoints.TRACKER_REGISTER`
* **Тело запроса (`RegisterPeerRequestDto`):**
  * `string peer_id = 1` — уникальный идентификатор клиента.
  * `PeerAddressDto address = 2` — публичный адрес и UDP-порт HTTP/3-сервера клиента.
* **Успешный ответ (`200 OK`, `PeerLeaseResponseDto`):**
  * `PeerAddressDto address = 1` — адрес, под которым трекер зарегистрировал клиента.
  * `int32 heartbeat_interval_seconds = 2` — интервал отправки пульса.
  * `int32 lease_ttl_seconds = 3` — время жизни записи о пире без пульса.
* **Возможные ошибки:** `400`, `500`.

#### 2. `POST /tracker/heartbeat` — Пульс пира
* **Константа:** `ApiEndpoints.TRACKER_HEARTBEAT`
* **Тело запроса (`HeartbeatRequestDto`):**
  * `string peer_id = 1` — идентификатор клиента.
  * `repeated string file_ids = 2` — список `file_id` всех файлов, которые клиент раздаёт в данный момент.
* **Успешный ответ:** `204 No Content` (пустое тело).
* **Возможные ошибки:** `400`, `404` (пир не зарегистрирован или истёк TTL), `500`.

#### 3. `POST /tracker/publish` — Публикация файла в каталоге
* **Константа:** `ApiEndpoints.TRACKER_PUBLISH`
* **Тело запроса (`PublishFileRequestDto`):**
  * `string peer_id = 1` — идентификатор клиента-автора.
  * `FileManifestDto manifest = 2` — полный манифест файла.
  * `string title = 3` — пользовательское название раздачи.
  * `string description = 4` — текстовое описание раздачи.
* **Успешный ответ:** `204 No Content` (пустое тело).
* **Возможные ошибки:** `400`, `500`.

#### 4. `POST /tracker/catalog/search` — Поиск по каталогу с пагинацией
* **Константа:** `ApiEndpoints.TRACKER_CATALOG_SEARCH`
* **Тело запроса (`CatalogQueryDto`):**
  * `string text = 1` — поисковая строка (может быть пустой).
  * `int64 offset = 2` — смещение для пагинации.
  * `int32 limit = 3` — максимальное количество записей на странице.
* **Успешный ответ (`200 OK`, `CatalogResponseDto`):**
  * `repeated CatalogEntryDto entries = 1` — найденные записи.
  * `int64 next_offset = 2` — смещение для следующей страницы (`-1` или `0`, если достигнут конец).
* **Возможные ошибки:** `400`, `500`.

#### 5. `GET /tracker/manifest?fileId={id}` — Получение манифеста файла
* **Константа:** `ApiEndpoints.TRACKER_GET_MANIFEST`
* **Query-параметры:** `fileId` — идентификатор файла (обязательный).
* **Тело запроса:** отсутствует.
* **Успешный ответ:** `200 OK`, тело — `FileManifestDto`.
* **Возможные ошибки:** `400` (отсутствует `fileId`), `404` (файл не найден), `500`.

#### 6. `GET /tracker/peers?fileId={id}` — Получение списка пиров для файла
* **Константа:** `ApiEndpoints.TRACKER_GET_PEERS`
* **Query-параметры:** `fileId` — идентификатор файла (обязательный).
* **Тело запроса:** отсутствует.
* **Успешный ответ (`200 OK`, `PeerListResponseDto`):**
  * `string file_id = 1` — идентификатор файла.
  * `repeated PeerInfoDto peers = 2` — список активных пиров, раздающих файл.
* **Возможные ошибки:** `400` (отсутствует `fileId`), `404` (файл не найден), `500`.

---

## P2P API (Пир → Пир)

Структуры определены в `peer.proto` (Java-пакет `ru.nsu.p2p.common.proto.peer`). В отличие от v1.3, отдельные сообщения `HANDSHAKE`, `HAVE_CHUNK`, `CHOKE`/`UNCHOKE` и `REJECT` не используются: каждый запрос явно указывает `fileId`, актуальность доступных чанков проверяется через повторный запрос битовой маски (*pull-модель*), а перегрузка и отказы передаются через HTTP-статусы.

### Эндпоинты P2P

#### 1. `GET /peer/bitfield?fileId={id}` — Получение битовой маски доступных чанков
* **Константа:** `ApiEndpoints.PEER_BITFIELD`
* **Query-параметры:** `fileId` — идентификатор файла (обязательный).
* **Тело запроса:** отсутствует.
* **Успешный ответ (`200 OK`, `BitfieldMessageDto`):**
  * `bytes available_chunks = 1` — битовая маска доступных у пира чанков (`BitSet.toByteArray()`).
* **Возможные ошибки:** `400` (отсутствует `fileId`), `404` (пир не раздаёт этот файл), `429` / `503` (пир перегружен), `500`.

#### 2. `GET /peer/chunk?fileId={id}&index={i}` — Скачивание сырых байтов чанка
* **Константа:** `ApiEndpoints.PEER_CHUNK`
* **Query-параметры:**
  * `fileId` — идентификатор файла (обязательный).
  * `index` — индекс чанка (`int >= 0`, обязательный).
* **Тело запроса:** отсутствует.
* **Успешный ответ (`200 OK`):** сырые байты запрошенного чанка в теле HTTP-ответа. Размер равен `chunk_size_bytes` из `FileManifest` (для последнего чанка — остаток размера файла).
* **Возможные ошибки:** `400` (некорректный `fileId` или `index`), `404` (файла или чанка `index` нет у пира), `429` / `503` (пир перегружен), `500` (ошибка чтения с диска).

---

## Сценарии взаимодействия

### 1. Жизненный цикл клиента на Трекере
Клиент устанавливает QUIC-соединение (с проверкой Root CA), регистрируется и затем периодически отправляет пульс поверх переиспользуемого HTTP/3-соединения.

```mermaid
sequenceDiagram
    participant C as Клиент
    participant T as Трекер (HTTP/3)

    Note over C, T: Установка QUIC + TLS 1.3 (проверка Root CA)
    C->>T: POST /tracker/register [RegisterPeerRequestDto]
    T-->>C: 200 OK [PeerLeaseResponseDto: interval, ttl]

    Note over C: Запуск HeartbeatManager (интервал = interval)

    loop Каждые heartbeat_interval_seconds
        C->>T: POST /tracker/heartbeat [HeartbeatRequestDto: peerId, fileIds]
        T-->>C: 204 No Content
    end
```

### 2. Публикация файла на Трекере

```mermaid
sequenceDiagram
    participant C as Клиент (Сид)
    participant T as Трекер (HTTP/3)

    Note over C: Вычисление SHA-256 файла и чанков (FileManifest)
    C->>T: POST /tracker/publish [PublishFileRequestDto]
    Note over T: Сохранение в CatalogRepository
    T-->>C: 204 No Content

    Note over C: В следующем heartbeat клиент добавляет fileId в список раздаваемых
    C->>T: POST /tracker/heartbeat [peerId, fileIds + новый fileId]
    T-->>C: 204 No Content
```

### 3. Поиск файла, получение манифеста и списка пиров

```mermaid
sequenceDiagram
    participant C as Клиент
    participant T as Трекер (HTTP/3)

    C->>T: POST /tracker/catalog/search [CatalogQueryDto: text="Matrix"]
    T-->>C: 200 OK [CatalogResponseDto: CatalogPage]

    Note over C: Пользователь выбрал файл

    C->>T: GET /tracker/manifest?fileId={id}
    T-->>C: 200 OK [FileManifestDto + SHA-256 чанков]

    C->>T: GET /tracker/peers?fileId={id}
    T-->>C: 200 OK [PeerListResponseDto: PeerList]
```

### 4. Обработка ошибок Трекера

```mermaid
sequenceDiagram
    participant C as Клиент
    participant T as Трекер (HTTP/3)

    C->>T: GET /tracker/manifest?fileId=unknown_hash
    Note over T: Файл не найден в CatalogRepository
    T-->>C: 404 Not Found (пустое тело)
    Note over C: HttpTrackerGateway транслирует 404 в ClientOperationException(NOT_FOUND)
```

### 5. P2P-скачивание (мультиплексирование чанков)
Качающий пир устанавливает QUIC-соединение с раздающим пиром, запрашивает доступные чанки и параллельно выгружает нужные блоки с обязательной проверкой SHA-256.

```mermaid
sequenceDiagram
    participant A as Пир А (Качающий)
    participant B as Пир Б (Раздающий, HTTP/3)

    Note over A, B: QUIC + TLS 1.3 (шифрование без привязки к IP)
    A->>B: GET /peer/bitfield?fileId={id}
    B-->>A: 200 OK [BitfieldMessageDto]

    Note over A: Выбор нужных чанков (ChunkSelector)
    par Параллельные QUIC-потоки
        A->>B: GET /peer/chunk?fileId={id}&index=0
        A->>B: GET /peer/chunk?fileId={id}&index=1
    end

    B-->>A: 200 OK [сырые байты чанка 0]
    B-->>A: 200 OK [сырые байты чанка 1]

    Note over A: Проверка SHA-256 по FileManifest (при ошибке -> HASH_MISMATCH)
```

### 6. P2P-перегрузка и отказоустойчивость (замена Choke / Reject)

```mermaid
sequenceDiagram
    participant A as Пир А (Качающий)
    participant B as Пир Б (Перегружен / сбой)
    participant C as Пир В (Альтернативный)

    A->>B: GET /peer/chunk?fileId={id}&index=5
    Note over B: Превышен лимит одновременных отдач
    B-->>A: 503 Service Unavailable (или 429 Too Many Requests)
    Note over A: Маппинг в SOURCE_UNAVAILABLE (retryable=true), временная пауза для Пира Б

    A->>C: GET /peer/chunk?fileId={id}&index=5
    C-->>A: 200 OK [сырые байты чанка 5]

    Note over A, C: --- Ошибка чтения с диска ---

    A->>B: GET /peer/chunk?fileId={id}&index=15
    Note over B: Ошибка чтения файла с диска (IOException)
    B-->>A: 500 Internal Server Error (пустое тело)
    Note over A: Переключение на Пир В
    A->>C: GET /peer/chunk?fileId={id}&index=15
    C-->>A: 200 OK [сырые байты чанка 15]
```

---

## Справочник кодов ошибок (`ErrorCode`)

Единый справочник кодов ошибок клиента и бизнес-логики трекера (`ru.nsu.p2p.common.error.ErrorCode`). В HTTP/3 эти коды не сериализуются в тело ответа, а восстанавливаются клиентом из HTTP-статусов, сетевых исключений или локальных проверок.

| Hex-код | Название (Константа) | Описание |
| :--- | :--- | :--- |
| **Общие ошибки (`0x0000` – `0x00FF`)** | | |
| `0x0001` | `INVALID_ARGUMENT` | Переданы неверные параметры (например, пустой `fileId` или отрицательный `index`). |
| `0x0002` | `INVALID_STATE` | Действие недопустимо в текущем состоянии (например, вызов после закрытия или некорректный Protobuf-ответ). |
| `0x0003` | `CANCELED` | Операция прервана пользователем или остановкой клиента. |
| **Ошибки Трекера (`0x0100` – `0x01FF`)** | | |
| `0x0100` | `NOT_FOUND` | Запрошенный ресурс (файл, чанк или пир) не найден. |
| `0x0101` | `TRACKER_UNAVAILABLE` | Трекер не отвечает (таймаут, обрыв сети) либо вернул `429` / `5xx`. |
| **Ошибки Файловой системы (`0x0200` – `0x02FF`)** | | |
| `0x0200` | `TARGET_EXISTS` | Попытка сохранить файл по пути, где уже существует другой файл. |
| `0x0201` | `IO_ERROR` | Ошибка ввода-вывода (нет места на диске, нет прав доступа). |
| `0x0202` | `FILE_CHANGED` | Локальный файл был изменён извне (хеши не совпадают с манифестом). |
| **Ошибки P2P-сети (`0x0300` – `0x03FF`)** | | |
| `0x0300` | `CONNECTION_TIMEOUT` | Не удалось подключиться к пиру или получить ответ за отведённое время. |
| `0x0301` | `SOURCE_UNAVAILABLE` | Нет доступных пиров с нужными чанками либо пир временно перегружен / вернул ошибку чтения (`429`, `503`, `500`). |
| `0x0302` | `HASH_MISMATCH` | Скачанный чанк не прошёл проверку SHA-256 по `FileManifest`. |
| `0x0303` | `INCOMPATIBLE_MANIFEST` | Формат манифеста файла не поддерживается текущей версией клиента. |
| `0x0304` | `DATA_NOT_READY` | Для стриминга: запрошенный чанк ещё не скачан. |
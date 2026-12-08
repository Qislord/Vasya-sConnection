# «Связь Вась» — план разработки

> Версия 0.5 · 2026-12-09
> Приватный кроссплатформенный мессенджер для круга 20–30 человек: инвайты, друзья, текст, голос, демонстрация экрана до 2K со звуком, группы до 10.
> Windows — MVP. macOS — следующий. Android/iOS — позже. Linux — не планируется.
> Ориентир: MVP 4–7 месяцев full-time, полная версия 8–11 месяцев full-time (по вечерам ×2–2,5).

---

## 0. TL;DR — что решили

| Вопрос | Решение |
|---|---|
| Название | **«Связь Вась»** (внутреннее имя — Vasya's Connection) |
| Клиент | **Flutter + Rust-ядро** через `flutter_rust_bridge`; UI на Dart |
| Медиа | **LiveKit Flutter SDK** (`livekit_client` + `flutter_webrtc`) |
| Сервер | Rust (axum + tokio), PostgreSQL, Redis, LiveKit, coturn, Caddy, MinIO |
| Текст | **E2EE store-and-forward:** сервер хранит только шифртекст; недоставленное — 14 дней, после доставки — 3 дня |
| Файлы | P2P для 1:1; для групп и офлайна — шифрованный TTL-релей (MinIO), 3 дня, лимит 100 МБ |
| История | Локально на устройствах; серверная очередь удаляется после доставки/TTL |
| Медиа групп | SFU LiveKit (relay, не хранение); до 10 участников |
| Шифрование | MLS (RFC 9420) для сообщений, DTLS-SRTP для медиа, SFrame E2EE для групп — после MVP |
| Регистрация | Инвайт + email + пароль; email — для подтверждения и сброса пароля |
| Почта | Yandex Mail + app password; свой домен и `noreply@` — позже |
| Домен | На разработке не нужен: `PUBLIC_BASE_URL` (localhost/IP); купить перед внешним тестом |
| Восстановление | Email сбрасывает **только пароль**. Identity-ключ и история при потере устройства теряются |
| Системный звук шаринга | **Обязателен в MVP.** Основной путь — LiveKit/Flutter, при ограничении — нативный WASAPI/ScreenCaptureKit |
| macOS | Сборка **без нотаризации** (экономия $99/год); Gatekeeper обходится вручную |
| Хостинг | Один VPS в РФ |
| Бюджет | ~1 500–3 500 ₽/мес; Apple Developer не покупаем |
| Главные риски | Системный звук шаринга в Flutter; macOS Gatekeeper; TTL-очередь и квоты файлов |

### Что изменилось относительно v0.2

1. **Офлайн-доставка:** вместо строгого P2P — E2EE store-and-forward. Сервер хранит только шифртекст с TTL и удаляет после доставки. Это ваш выбор ради нормального UX.
2. **Файлы:** P2P, но при офлайне получателя или для групп — шифрованный TTL-релей на сервере, лимит 100 МБ.
3. **Системный звук шаринга:** обязателен в MVP, а не «позже». Добавлен нативный путь захвата и gate в Phase 0.
4. **macOS:** без Apple Developer Program; нотаризации нет, пользователи обходят Gatekeeper вручную.
5. **Лимит файла:** 100 МБ.
6. **Стек:** остаётся Flutter + Rust-ядро. Phase 0 проверяет, тянет ли Flutter системный звук; если нет — нативный плагин или запасной Electron.

### Что уточнено в v0.4–v0.5

1. **TTL:** текст — 14 дней недоставленным / 3 дня после доставки; файлы — 3 дня.
2. **Группы:** до 10 участников (обычно 5).
3. **Групповые файлы:** только через MinIO-релей (одна загрузка), не P2P mesh. P2P — это всегда пара; группа из 10 через mesh означала бы 9 копий файла с upload автора.
4. **Почта:** Yandex Mail + app password; свой домен и `noreply@` — позже. Домен на разработке не нужен, `PUBLIC_BASE_URL` настраивается.
5. **Квоты:** 100 МБ/файл; **2 ГБ** одновременного хранения на пользователя; 30 ГБ всего. Это не «разово», а лимит одновременно лежащих файлов; TTL 3 дня освобождает место.
6. **Windows-сигнинг:** сертификат не покупаем; SmartScreen принят, даём инструкцию.
7. **macOS-звук:** macOS выходит **только со звуком**. Если ScreenCaptureKit не готов — откладываем macOS, а не выпускаем без звука.
8. **Мобильные:** после стабильного desktop, но приоритет выше, чем казалось: Flutter позволяет дойти быстро. Мультиустройство проектируем заранее.
9. **Админ:** вы один; добавляем предупреждение о единственной точке отказа и бэкап-доступ.
10. **Секреты:** SMTP app password и адрес — только в `.env`/Docker secret, **никогда в git и в этом плане**.

---

## 1. Принятые решения и их последствия

### 1.1. Почему Flutter + Rust-ядро, а не «всё на Rust»

Короткий ответ: **Rust быстрее там, где есть CPU-нагрузка — криптография, сеть, файлы, сервер. Видео и UI упираются не в язык, а в libwebrtc/C++ и GPU.**

| Стек | RAM клиента (оценка) | Установщик | UI | Шаринг Windows | Шаринг macOS | Мобильные | Скорость разработки |
|---|---|---|---|---|---|---|---|
| **Flutter + Rust-ядро** | 100–200 МБ | 30–60 МБ | GPU, 60/120 fps | LiveKit Flutter SDK | LiveKit Flutter SDK | один код | Средняя |
| Tauri + React + Rust | 80–150 МБ | 10–30 МБ | WebView | WebView2 + патч | **нет getDisplayMedia** → нативный движок | частично | Средняя для Win, высокая для macOS |
| Electron + Rust | 250–500 МБ | 100–150 МБ | Chromium | да | да | нет (отдельные приложения) | Быстрая для desktop |
| Чистый Rust UI (`iced`/`slint`) + нативный медиа | 50–120 МБ | 10–30 МБ | нативный | нужен свой движок | нужен свой движок | возможно | Очень медленная |

Что это значит:

- Сервер на Rust — реальный выигрыш: низкий CPU/RAM, быстрый WebSocket-релей, эффективная криптография.
- Ядро на Rust — тоже выигрыш: MLS, ключи, SQLite, сеть, файловый протокол, тонкая FFI-граница.
- UI и видео — не тот слой, где Rust даст заметную разницу. Flutter рисует через GPU, медиа идёт через нативный libwebrtc. Писать UI на Rust — +2–4 месяца и всё равно нативный медиа-движок.
- Поэтому: **Rust — ядро и сервер, Flutter — UI.** Это разделение по тому, где какая технология реально быстрее.

Ориентир по ресурсам: Flutter-клиент в простое ~100–150 МБ, в звонке с шарингом 1440p — 250–450 МБ (зависит от числа видеоокон и GPU). Electron заметно тяжелее; чистый Rust UI легче, но ценой сроков и качества медиа.

### 1.2. E2EE store-and-forward: что теперь хранит сервер

Вы выбрали офлайн-доставку, поэтому «строгий P2P» заменён на **шифрованную очередь с TTL**. Это не возврат к облаку Telegram: сервер не читает содержимое и не хранит его постоянно.

| Данные | Где | Сколько живёт |
|---|---|---|
| Текст сообщения | PostgreSQL, **только шифртекст** | Недоставленное — 14 дней; после доставки — 3 дня |
| Файл | MinIO, **только шифртекст** | 3 дня после загрузки; удаляется после скачивания всеми + 24 часа |
| История | Локальная БД устройства | Пока пользователь не удалит |
| Ключи MLS | Только клиенты | — |
| Метаданные (кто, когда, с кем) | PostgreSQL | Пока нужно для работы/аудита |

Как это работает:

- Отправитель шифрует сообщение MLS-ключом и отправляет на сервер.
- Сервер кладёт шифртекст в очередь получателя и пытается доставить.
- Получатель онлайн → получает, расшифровывает, подтверждает (ack) → сервер удаляет сообщение (с коротким grace-периодом).
- Получатель офлайн → сообщение ждёт в очереди до TTL; при подключении сервер отдаёт всё накопившееся.
- Файл: сначала пробуем P2P DataChannel; если получатель офлайн или P2P не поднялся — шифрованный блоб в MinIO с TTL и квотой.
- История на новом устройстве по-прежнему не восстанавливается: серверная очередь — это доставка, а не архив.

Что это даёт и чего стоит:

| Плюс | Минус |
|---|---|
| Нормальный UX: можно писать офлайн | Сервер хранит шифртекст и метаданные |
| Не нужно держать отправителя онлайн | Диск и трафик сервера растут (но ограничены TTL и квотами) |
| Группы работают предсказуемо | Нужен cleanup-воркер и мониторинг квот |
| Сервер не может прочитать контент | Компрометация сервера даёт метаданные и шифртекст, но не ключи |

Оценка диска: текст — десятки мегабайт (30 человек × 100 сообщений/день × 1 КБ × 14 дней ≈ 42 МБ). Файлы — главный потребитель: 100 МБ × несколько файлов в день × 3 дня. Квоты: 100 МБ/файл, 2 ГБ одновременного хранения на пользователя, 30 ГБ всего; алерт при 80%.

### 1.3. Мультиустройство — что это и почему не в MVP

«Мультиустройство» — одна учётка одновременно на нескольких устройствах (ПК + телефон), с общей историей и ключами. Это не то же самое, что «войти на другом ПК».

- **MVP:** одно активное устройство на аккаунт. Вход на втором завершает сессию первого (или требует явного «выйти»).
- **Позже:** каждое устройство — отдельный участник MLS; привязка по QR; серверная очередь доставляет каждому устройству; история синхронизируется P2P между своими устройствами.
- **Почему не сейчас:** синхронизация ключей, конфликты истории, отдельные MLS-leaf’ы, защита от кражи устройства. +1–2 месяца.

Офлайн-очередь на сервере немного упрощает будущее мультиустройство: сообщение можно доставить на все привязанные устройства. Но ключи и история всё равно требуют отдельного дизайна.

### 1.4. macOS без нотаризации

Вы не готовы платить $99/год за Apple Developer Program. Значит:

- Собираем macOS-приложение с ad-hoc/self-signed подписью.
- Пользователь при первом запуске делает «ПКМ → Открыть» или снимает quarantine (`xattr -dr com.apple.quarantine`).
- Автообновления macOS (Sparkle) тоже должны обходить Gatekeeper; подпись обновления обязательна, но нотаризации нет.
- Это выглядит подозрительно для новых людей, но для круга друзей приемлемо. В README — понятная инструкция и SHA-256.
- Позже, если проект расширится, $99/год можно добавить без переделки кода.

Системный звук на macOS потребует ScreenCaptureKit (macOS 13+) и разрешения Screen Recording; это отдельная нативная работа в Phase 5. **macOS выходит только со звуком шаринга.** Если ScreenCaptureKit не готов — релиз macOS откладывается; выпускать без звука не будем.

---

## 2. Продукт

### 2.1. MVP (обязательно)

- Регистрация по инвайту: username, email, пароль; подтверждение email.
- Вход, выход, сброс пароля по email, отзыв сессий, опционально TOTP.
- Друзья: поиск по username, заявки, блокировка, presence.
- Личные и групповые текстовые чаты с E2EE; локальная история; офлайн-доставка через шифрованную очередь.
- Вложения: P2P + шифрованный TTL-релей, лимит 100 МБ.
- Голосовой чат 1:1 и групповые комнаты до 10.
- Демонстрация экрана: окно/монитор, 720p/1080p/1440p, 30/60 fps, пауза, индикатор.
- **Системный звук при шаринге** (Windows — MVP; macOS — Phase 5).
- Настройки: устройства, push-to-talk, шумоподавление, лимит битрейта, трей, автозапуск.
- Автообновление Windows, установщик.
- Админ-панель: инвайты, пользователи, баны, квоты, метрики.

### 2.2. Позже

- macOS-сборка (Phase 5), без нотаризации.
- Видео с камеры.
- Мультиустройство и device-to-device sync.
- Мобильные приложения.
- Несколько одновременных шарингов, запись.
- Экспорт/импорт локальной истории.

### 2.3. Вне проекта

- Публичный сервис, каталог серверов, федерация.
- Собственный SFU/кодек/протокол шифрования.
- Анонимность уровня Tor.
- Linux-клиент.

---

## 3. Медиа и передача данных

### 3.1. Что где используем

| Сценарий | Транспорт | Почему |
|---|---|---|
| Текст | WebSocket → шифрованная очередь на сервере | Офлайн-доставка, дёшево |
| Файл 1:1, оба онлайн | WebRTC DataChannel (P2P), TURN при NAT | Не грузит диск сервера |
| Файл 1:1, получатель офлайн | Шифрованный блоб в MinIO, TTL 3 дня | Работает без отправителя |
| Файл в группе | Шифрованный блоб в MinIO (одна загрузка) | P2P — только пара; mesh для 10 = 9 копий upload |
| Голос 1:1 | LiveKit SFU (P2P — позже) | Надёжнее на старте |
| Голос 3–10 | LiveKit SFU | Mesh не масштабируется по upload |
| Шаринг 1:1 | LiveKit SFU (P2P — позже) | 1440p30 = 5–8 Мбит/с |
| Шаринг 3–10 | LiveKit SFU + simulcast | до 45 Мбит/с egress при 10 участниках |
| Системный звук | Отдельный аудиотрек: WASAPI loopback (Win) / ScreenCaptureKit (macOS) | Не смешивать с микрофоном |
| Видео с камеры (позже) | SFU | Тот же LiveKit, отдельный трек |

### 3.2. Битрейты (ориентиры)

| Сценарий | Битрейт на зрителя |
|---|---|
| Голос Opus | 32–64 кбит/с |
| Системный звук Opus | 64–128 кбит/с (стерео) |
| Экран 1080p30 | 3–5 Мбит/с |
| Экран 1440p30 | 5–8 Мбит/с |
| Экран 1440p60 | 9–15 Мбит/с |
| Экран 4K30 | 15–25 Мбит/с (вне MVP) |

Настройки: `contentHint = detail`, `degradationPreference = maintain-resolution`, simulcast-слои, явный `maxBitrate`. Для текста важнее разрешение, для видео — fps.

### 3.3. Рекомендация по этапам

1. **MVP:** все звонки через LiveKit SFU. Так быстрее и надёжнее; 20–30 человек один VPS тянет.
2. **После MVP:** 1:1 через прямой P2P (`flutter_webrtc` + signaling из Rust-ядра), с fallback на TURN/SFU.
3. **Группы 3–10:** всегда SFU.

### 3.4. Почему групповые файлы не через P2P

P2P — это всегда соединение **между двумя** узлами. «P2P для группы» означает mesh: отправитель открывает отдельное соединение каждому участнику и заливает файл N раз. Для группы из 10 это 9 × 100 МБ = 900 МБ upload у автора, причём одновременно. Поэтому:

- **1:1:** P2P DataChannel, при NAT — TURN.
- **Группа:** одна загрузка шифрованного блоба в MinIO, получатели скачивают; TTL 3 дня, лимиты и квоты.
- P2P внутри группы имеет смысл только для звонка (SFU) или маленьких текстовых событий, но не для файлов.

---

## 4. Архитектура

### 4.1. Схема

```mermaid
flowchart LR
  subgraph Client["Клиент «Связь Вась» (Flutter)"]
    UI["Flutter UI (Dart)"]
    Core["Rust core (FFI): crypto, storage, network, files"]
    Media["LiveKit Flutter SDK / flutter_webrtc"]
    SysAudio["Нативный захват системного звука"]
  end

  subgraph VPS["Один VPS в РФ — Docker Compose"]
    Caddy["Caddy: TLS 1.3, reverse proxy"]
    API["Rust API + WebSocket relay + mailbox"]
    PG[("PostgreSQL: метаданные + шифртекст-очередь")]
    Redis[("Redis: presence, pub/sub, rate limit")]
    LK["LiveKit SFU"]
    TURN["coturn: STUN/TURN"]
    Blob[("MinIO: шифртекст-файлы, TTL")]
    SMTP["Yandex Mail SMTP (app password)"]
    Worker["Cleanup worker: TTL, квоты"]
  end

  Friend["Клиент друга"]

  UI --> Core
  UI --> Media
  UI --> SysAudio
  Core -->|HTTPS / WSS| Caddy
  Media -->|WebRTC media| LK
  Media -->|P2P media/files| Friend
  Media -->|TURN relay| TURN
  SysAudio -->|Opus track| Media
  Caddy --> API
  Caddy -->|presigned upload/download| Blob
  API --> PG
  API --> Redis
  API --> Blob
  API --> SMTP
  Worker --> PG
  Worker --> Blob
```

### 4.2. Принципы

- **E2EE + store-and-forward.** Сервер хранит только шифртекст; ключи — на клиентах.
- **Local-first история.** Серверная очередь — не архив; после доставки/TTL контент удаляется.
- **Модульный монолит.** Для 20–30 человек микросервисы — лишняя сложность.
- **Медиа — отдельный самолёт.** Падение API не рвёт установленный звонок.
- **Один VPS + Docker Compose**, готовность к переезду.
- **Rust-ядро не зависит от Flutter.** Позже можно подключить к нативным мобильным UI.

### 4.3. Компоненты

| Компонент | Роль | Технология |
|---|---|---|
| `core` | Крипто, локальная БД, сеть, файловый протокол, модели | Rust-библиотека + `flutter_rust_bridge` |
| `ui` | Экраны, состояние, медиа-контролы | Flutter/Dart, Riverpod |
| `api` | Регистрация, друзья, диалоги, токены LiveKit, инвайты, очередь | Rust, axum, sqlx |
| `signaling` | WebSocket: presence, доставка, ack, вызовы, SDP/ICE | Rust, axum WS |
| `worker` | TTL-очистка, квоты, бэкапы, метрики | Rust, tokio/cron |
| `postgres` | Метаданные + шифртекст-очередь | PostgreSQL 16+ |
| `redis` | Presence, pub/sub, rate limit | Redis 7+ |
| `livekit` | SFU: комнаты, simulcast, шаринг | LiveKit Server |
| `coturn` | STUN/TURN для P2P и NAT | coturn |
| `minio` | Шифртекст-файлы с TTL | MinIO/S3 |
| `caddy` | TLS, ACME, reverse proxy | Caddy 2 |
| `smtp` | Письма подтверждения и сброса | Внешний провайдер |

---

## 5. Стек

### 5.1. Клиент

| Слой | Выбор | Почему |
|---|---|---|
| UI | **Flutter 3.x / Dart 3** | Один код на Windows/macOS/Android/iOS, GPU-рендеринг |
| Состояние | Riverpod (или Bloc) | Предсказуемо, тестируемо |
| Навигация | go_router | Стандарт |
| Ядро | **Rust** + `flutter_rust_bridge` | Крипто, сеть, SQLite, файлы; тонкая FFI-граница |
| Медиа | **`livekit_client`** + `flutter_webrtc` | WebRTC, SFU, шаринг на desktop/mobile |
| Системный звук | Нативный плагин: WASAPI loopback (Win), ScreenCaptureKit (macOS) | Flutter/LiveKit не гарантируют desktop system audio |
| Локальная БД | SQLite + SQLCipher | История и настройки; шифрование на диске |
| Ключи | Windows DPAPI, macOS Keychain, Android Keystore, iOS Keychain | Приватные ключи вне БД и логов |
| Крипто | `openmls`, `ed25519-dalek`, `x25519-dalek`, `chacha20poly1305` | Проверенные реализации |
| Файлы | Rust: chunking, BLAKE3/SHA-256, resume; `flutter_webrtc` DataChannel | P2P + relay |
| Автообновление | `auto_updater` (Sparkle/WinSparkle) или собственный updater | Windows — MSIX/NSIS; macOS — Sparkle |
| Уведомления | Трей, локальные уведомления | MVP desktop |

**Почему не Tauri.** На Windows Tauri ещё можно заставить отдавать экран через WebView2, но на macOS WKWebView не умеет `getDisplayMedia`. Пришлось бы писать нативный медиа-движок — +2–3 месяца и главный риск. Flutter + LiveKit решает это готовым SDK.

**Почему не Electron.** Работает и надёжно захватывает системный звук, но 250–500 МБ RAM и 100–150 МБ установщик — против требования «есть как можно меньше ресурсов». Плюс мобильные всё равно отдельно. Electron остаётся запасным планом, если Flutter не справится со звуком.

**Почему не чистый Rust UI.** `iced`/`slint` дадут лёгкий UI, но медиа-стек всё равно нативный, а разработка UI и видео займёт значительно дольше. Rust остаётся там, где он реально быстрее.

### 5.2. Системный звук: главный технический гейт

В MVP системный звук обязателен. Пути:

1. **Основной:** `livekit_client` + `flutter_webrtc` с `ScreenShareCaptureOptions(captureScreenAudio: true)`. Проверить на Windows и macOS в Phase 0.
2. **Fallback для Windows:** нативный захват WASAPI loopback в Rust → Opus → публикация отдельным аудиотреком. Нужно проверить, умеет ли LiveKit Flutter публиковать кастомный аудиотрек; если нет — нативный плагин на LiveKit C++/Rust SDK или запасной Electron.
3. **Fallback для macOS:** ScreenCaptureKit (macOS 13+) с захватом аудио; нативный плагин. Позже, в Phase 5.

Требования к реализации:

- Системный звук и микрофон — **отдельные треки**; у зрителя отдельные ползунки громкости.
- Opus 48 кГц, стерео, 64–128 кбит/с; DTX не нужен.
- Эхо: если пользователь слушает в колонках, микрофон поймает системный звук. Предупреждение «используйте наушники»; AEC.
- Индикатор «звук системы включён»; возможность выключить.
- Не захватывать звук самого приложения (иначе эхо/петля); фильтрация по процессу/устройству, если возможно.

**Gate Phase 0:** если системный звук не удаётся получить за 2–3 недели, принимаем одно из решений: нативный плагин (ещё 2–4 недели) или переход desktop-клиента на Electron (Rust-ядро сохраняется). Это фиксируется в ADR до Phase 1.

### 5.3. Сервер

| Слой | Выбор |
|---|---|
| HTTP/WS | axum + tower + tokio |
| БД | PostgreSQL + sqlx, миграции в репозитории |
| Кэш/presence | Redis |
| Крипто | `argon2`, `ed25519-dalek`, `rustls`, `jsonwebtoken` (EdDSA) |
| Файлы | MinIO/S3, шифртекст, TTL |
| Email | `lettre` + внешний SMTP |
| Логи | `tracing` + JSON, без payload и PII |
| Метрики | `prometheus` + Grafana |
| Медиа | LiveKit Server |
| NAT | coturn |

### 5.4. Инфраструктура

- Docker Compose: `caddy`, `api`, `postgres`, `redis`, `livekit`, `coturn`, `minio`, `worker`, `prometheus`, `grafana`, `loki`.
- Наружу: 80/443, TURN-порты, UDP-порты LiveKit. Postgres/Redis/MinIO — только внутри.
- SSH по ключам, root-логин запрещён, ufw/nftables, fail2ban.
- Бэкапы: `pg_dump` + restic во внешнее S3; проверка восстановления раз в месяц. Шифртекст в бэкапах — не риск раскрытия, но retention ограничить.
- SMTP: Yandex Mail, порт 465, **app password** (не основной пароль), хранится как Docker secret. На разработке ссылки в письмах ведут на `PUBLIC_BASE_URL` (localhost/IP); при переходе на свой домен — SPF/DKIM/DMARC и `noreply@`.

---

## 6. Данные

### 6.1. Сервер: метаданные + шифртекст-очередь

```sql
users (
  id            uuid primary key,
  username      citext unique not null,
  display_name  text not null,
  email         citext unique not null,
  email_verified_at timestamptz,
  password_hash text not null,          -- Argon2id
  totp_secret   bytea,
  status        text not null,          -- active | banned | deleted
  created_at    timestamptz not null
);

identities (
  user_id       uuid primary key references users(id),
  identity_pub  bytea not null,         -- Ed25519, текущий ключ
  version       int not null,           -- растёт при смене ключа
  updated_at    timestamptz not null
);

devices (
  id            uuid primary key,
  user_id       uuid references users(id),
  name          text,
  device_pub    bytea not null,
  last_seen_at  timestamptz,
  revoked_at    timestamptz
);

sessions (
  id            uuid primary key,
  user_id       uuid references users(id),
  device_id     uuid references devices(id),
  refresh_hash  bytea not null,
  expires_at    timestamptz not null,
  created_ip    inet,
  rotated_from  uuid,
  revoked_at    timestamptz
);

invites (
  id            uuid primary key,
  code_hash     bytea not null,
  created_by    uuid references users(id),
  used_by       uuid references users(id),
  expires_at    timestamptz,
  max_uses      int not null default 1,
  uses          int not null default 0
);

friendships (
  user_low      uuid references users(id),
  user_high     uuid references users(id),
  status        text not null,          -- pending | accepted | blocked
  requested_by  uuid references users(id),
  created_at    timestamptz not null,
  primary key (user_low, user_high)
);

conversations (
  id            uuid primary key,
  kind          text not null,          -- dm | group
  title         text,
  mls_group_id  bytea,
  created_by    uuid references users(id),
  created_at    timestamptz not null
);

conversation_members (
  conversation_id uuid references conversations(id),
  user_id         uuid references users(id),
  role            text not null,
  joined_at       timestamptz not null,
  primary key (conversation_id, user_id)
);

-- Очередь сообщений: только шифртекст, не открытый текст
messages (
  id              uuid primary key,
  conversation_id uuid references conversations(id),
  sender_id       uuid references users(id),
  ciphertext      bytea not null,       -- MLS application message
  epoch           bigint not null,
  created_at      timestamptz not null,
  expires_at      timestamptz not null  -- 14 дней недоставленным
);

message_deliveries (
  message_id    uuid references messages(id) on delete cascade,
  user_id       uuid references users(id),
  delivered_at  timestamptz,
  acked_at      timestamptz,
  primary key (message_id, user_id)
);

-- Файлы: только шифртекст, TTL и квоты
attachments (
  id            uuid primary key,
  conversation_id uuid references conversations(id),
  sender_id     uuid references users(id),
  size_bytes    bigint not null,
  content_type  text,
  blob_key      text not null,          -- MinIO
  nonce         bytea,
  created_at    timestamptz not null,
  expires_at    timestamptz not null    -- 3 дня
);

attachment_deliveries (
  attachment_id uuid references attachments(id) on delete cascade,
  user_id       uuid references users(id),
  downloaded_at timestamptz,
  primary key (attachment_id, user_id)
);

calls (
  id              uuid primary key,
  conversation_id uuid references conversations(id),
  started_by      uuid references users(id),
  mode            text not null,        -- p2p | sfu
  started_at      timestamptz,
  ended_at        timestamptz
);

call_participants (
  call_id     uuid references calls(id),
  user_id     uuid references users(id),
  joined_at   timestamptz,
  left_at     timestamptz,
  primary key (call_id, user_id)
);

email_tokens (
  id          uuid primary key,
  user_id     uuid references users(id),
  purpose     text not null,            -- verify | reset
  token_hash  bytea not null,
  expires_at  timestamptz not null,
  used_at     timestamptz
);

audit_log (
  id          bigserial primary key,
  actor_id    uuid,
  action      text not null,
  target      text,
  ip          inet,
  created_at  timestamptz not null
);
```

**Ключевое:** `messages.ciphertext` и блобы в MinIO — это шифртекст. Сервер не хранит ключи и не может прочитать содержимое. Очередь — не архив: после ack + grace или TTL записи удаляются.

### 6.2. Локальные данные клиента

| Таблица | Назначение |
|---|---|
| `local_messages` | Расшифрованные сообщения, локальная история |
| `local_conversations` | Кэш диалогов, участники, MLS-состояние |
| `local_attachments` | Пути к файлам, хэши, размеры |
| `outbox` | Неотправленное: сообщения, файлы, MLS Welcome |
| `peers` | Публичные ключи, safety numbers, last seen |
| `keys` | Зашифрованные ключи (ключ шифрования — в OS keychain) |
| `settings` | Устройства, hotkeys, лимиты |

История на диске шифруется SQLCipher; ключ — в OS keychain. Файлы лежат в выбранной пользователем папке; приложение хранит путь и хэш. Серверная очередь дополняет локальную историю, но не заменяет её.

### 6.3. TTL и квоты

| Что | TTL | Квота |
|---|---|---|
| Недоставленный текст | 14 дней | — |
| Доставленный текст | 3 дня grace, затем удаление | — |
| Файл | 3 дня | 100 МБ/файл; 2 ГБ одновременного хранения/пользователь; 30 ГБ всего |
| Логи | 7–30 дней | — |
| Аудит | 90 дней | — |

Worker раз в час удаляет истёкшее, считает квоты, шлёт алерты. При заполнении диска — отказ в новых файлах с понятной ошибкой, текст продолжает работать.

---

## 7. Потоки

### 7.1. Регистрация

1. Админ создаёт инвайт (одноразовый, TTL).
2. Клиент генерирует identity-ключ (Ed25519) и device-ключ; приватные части — в OS keychain.
3. `POST /auth/register`: username, email, password, invite, identity_pub, device_pub.
4. Сервер проверяет инвайт, хэширует пароль Argon2id, создаёт пользователя, отправляет письмо с токеном подтверждения.
5. Пользователь подтверждает email; только после этого работает сброс пароля.
6. Возвращаются access (15 мин) + refresh (30 дней, opaque, в БД только хэш).

### 7.2. Сброс пароля

1. Форма «забыли пароль» → email.
2. Сервер всегда отвечает одинаково (не раскрывает, есть ли такой email).
3. Если email есть: одноразовый токен (32 байта), в БД — хэш, TTL 30 минут; письмо со ссылкой.
4. Переход по ссылке → новый пароль → отзыв всех сессий.
5. **Identity-ключ и история не восстанавливаются.** Новое устройство создаёт новый ключ; друзья получают уведомление «ключ безопасности изменился»; safety number меняется; MLS-группы требуют повторного добавления устройства.

### 7.3. Друзья

- Поиск по точному username (rate limit).
- Заявка подписывается identity-ключом; сервер проверяет подпись.
- После принятия создаётся DM и MLS-группа из двух участников.
- Блокировка скрывает presence и разрывает доставку.
- Safety number = хэш обоих identity-ключей; сверка голосом/QR.

### 7.4. Текстовое сообщение (store-and-forward)

```mermaid
sequenceDiagram
  participant A as Отправитель
  participant S as Сервер (API + mailbox)
  participant B as Получатель

  A->>A: MLS encrypt
  A->>S: message.send(id, ciphertext, recipients)
  S->>S: сохранить ciphertext + deliveries (TTL)
  alt B online
    S->>B: message.deliver(id, ciphertext)
    B->>B: decrypt, сохранить локально
    B->>S: message.ack(id)
    S->>S: acked_at; удалить после grace
  else B offline
    S->>A: message.stored
    Note over S: ждёт до TTL (14 дней)
    B->>S: connect
    S->>B: message.deliver(pending...)
    B->>S: message.ack(...)
  end
```

- Сервер хранит **шифртекст**, не открытый текст.
- Идемпотентность: клиентский `message_id`; получатель дедуплицирует.
- Порядок: `seq` на отправителя + timestamp; при retry возможны дубликаты — лечатся дедупом.
- Группа: `message_deliveries` на каждого; UI показывает «доставлено 3/5».
- После ack всех получателей — grace 3 дня (для повторной доставки/мультиустройства), затем удаление.
- Недоставленное — 14 дней, затем удаление. Отправитель видит статус.

### 7.5. Группы и MLS

- MLS-группа на каждый диалог; состояние — на клиентах.
- Сервер хранит `mls_group_id` и состав, но не ключи.
- Новый участник получает Welcome при следующем онлайне; сервер может хранить Welcome как шифртекст (в `messages`), чтобы не зависеть от отправителя.
- Смена состава = новая эпоха; старые сообщения не читаются новым участником.
- Удалённый участник перестаёт получать новые сообщения (сервер проверяет членство).

### 7.6. Звонок 1:1 (P2P, после MVP)

```mermaid
sequenceDiagram
  participant A as Клиент A
  participant S as Signaling (WSS)
  participant B as Клиент B
  participant T as TURN

  A->>S: call.invite(to=B)
  S->>B: call.incoming(from=A)
  B->>S: call.accept
  S->>A: call.accepted
  A->>S: sdp.offer + подпись fingerprint
  S->>B: sdp.offer
  B->>S: sdp.answer
  S->>A: sdp.answer
  A->>S: ice.candidate...
  S->>B: ice.candidate...
  alt прямой канал
    A->>B: DTLS-SRTP media
  else NAT не пробился
    A->>T: relay
    T->>B: relay
  end
```

- DTLS-fingerprint подписывается identity-ключом и проверяется на другой стороне: signaling-сервер не может незаметно подменить медиа-ключи.
- TURN обязателен: CGNAT у мобильных/корпоративных сетей — норма.
- Режим «только relay» для тех, кто не хочет раскрывать IP.

### 7.7. Групповой звонок (SFU)

1. Клиент запрашивает `POST /calls/{id}/token`; сервер проверяет членство и выдаёт короткоживущий JWT LiveKit.
2. Клиент подключается к LiveKit по WSS, публикует Opus/видео/экран/системный звук.
3. LiveKit делает simulcast и dynacast.
4. E2EE групп — после MVP: SFrame + ключ из MLS-эпохи, ротация при смене состава. LiveKit Flutter поддерживает E2EE для аудио/видео на нативных платформах; проверить в Phase 0.
5. Лимиты: до 10 участников комнаты, битрейт публикации, один шаринг в MVP.

### 7.8. Файлы: P2P + TTL-релей

```mermaid
sequenceDiagram
  participant A as Отправитель
  participant S as Сервер
  participant B as Получатель
  participant M as MinIO

  alt B online и P2P поднялся
    A->>S: file.offer(...)
    S->>B: file.offer(...)
    B->>A: accept
    A->>B: DataChannel chunks + ack
    B->>A: file.done
  else B offline / P2P не поднялся
    A->>A: encrypt file (XChaCha20-Poly1305)
    A->>M: upload ciphertext (presigned URL)
    A->>S: file.register(attachment_id, key in MLS message)
    S->>B: deliver message with attachment ref when online
    B->>M: download ciphertext
    B->>B: decrypt, verify hash
    B->>S: file.ack
    S->>S: delete after all acked + 24h / TTL 3d
  end
```

- Чанки 16–64 КБ, окно, backpressure, докачка по смещению.
- Хэш BLAKE3/SHA-256; проверка после записи.
- Файл в MinIO — только шифртекст; ключ и nonce идут внутри MLS-сообщения.
- Лимиты: 100 МБ/файл; 2 ГБ одновременного хранения на пользователя; 30 ГБ всего; TTL 3 дня.
- Группа: одна загрузка в MinIO, получатели скачивают; P2P mesh для групп не используем.
- При заполнении квоты — отказ с понятной ошибкой; текст продолжает работать.

### 7.9. Демонстрация экрана и системный звук

- `livekit_client`: `setScreenShareEnabled(true, options: ScreenShareCaptureOptions(...))`.
- Windows: desktop capturer из `flutter_webrtc`; выбор окна/монитора.
- macOS: разрешение Screen Recording; при отказе — понятная ошибка.
- Пресеты: 720p30, 1080p30, 1440p30, 1440p60; явный `maxBitrate`.
- `contentHint = detail`, `degradationPreference = maintain-resolution`; simulcast.
- **Системный звук:**
  - основной путь — `captureScreenAudio: true`; проверка в Phase 0;
  - fallback Windows — WASAPI loopback (Rust) → Opus → отдельный трек;
  - fallback macOS — ScreenCaptureKit (Phase 5);
  - отдельные ползунки громкости «микрофон» и «звук системы»;
  - предупреждение про наушники и эхо;
  - не захватывать звук самого приложения.
- Индикатор шаринга у всех, пауза, стоп, «кто шарит».

### 7.10. Голос

- Микрофон: Opus 48 кГц, 32–64 кбит/с, DTX/FEC/PLC.
- Обработка: AEC, noise suppression, AGC; опционально RNNoise.
- Push-to-talk (глобальный хоткей), voice activation, mute/deafen, per-user volume.
- Тестировать эхо на колонках, Bluetooth-гарнитурах, смене устройства.

---

## 8. Безопасность

### 8.1. Модель угроз

| Кто/что | Что может | Защита |
|---|---|---|
| Сетевой наблюдатель | Видит трафик, IP, метаданные | TLS 1.3 + E2EE контента |
| Signaling-сервер (в т.ч. скомпрометированный) | Подменить SDP/события, видеть шифртекст | Подписанные fingerprint, E2EE, нет ключей |
| Оператор сервера / принудительный доступ | Читать БД, MinIO, логи | Только шифртекст; ключи у клиентов; TTL |
| Взлом email | Сбросить пароль, войти как новое устройство | TOTP, уведомление о смене ключа, отзыв сессий, 2FA на email |
| Украденное устройство | Читать локальную историю | SQLCipher, OS keychain, автолок, отзыв |
| Вредоносный участник | Мусор, флуд, DoS, переполнение квот | Лимиты, валидация, блокировки, квоты |
| DDoS | Уронить API/SFU/TURN | Лимиты, провайдерская защита, Cloudflare для API |
| Supply chain | Подменить зависимость/обновление | `cargo deny`, lockfile, подписанные обновления, pinned CI |
| Потеря устройства | Потеря истории и ключа | Принято осознанно; device linking позже |

### 8.2. Криптография

| Что | Как |
|---|---|
| Пароли | Argon2id: m=64 MiB, t=3, p=1 |
| Identity | Ed25519 (подписи), X25519 (HPKE в MLS) |
| Сообщения | MLS (RFC 9420), 128/256-bit; forward secrecy + post-compromise security |
| Вложения | XChaCha20-Poly1305, ключ на файл, ключ внутри MLS-сообщения |
| Транспорт | TLS 1.3 (rustls/Caddy), HSTS |
| P2P медиа/файлы | DTLS-SRTP / DTLS-SCTP; fingerprint подписан identity-ключом |
| Групповое медиа | SFrame E2EE (после MVP); ключ из MLS-эпохи |
| Access | JWT EdDSA, 10–15 мин, `aud`/`iss`/`jti`, привязка к device |
| Refresh | 256-бит opaque, в БД SHA-256, ротация с детектом reuse |
| Локальная БД | SQLCipher; ключ в OS keychain |
| Серверная очередь | только шифртекст; ключи никогда не покидают клиент |
| Бэкапы | restic + шифрование; retention ограничен |

**Не делать:** самописные шифры, ECB, «XOR-обфускацию», приватные ключи в БД/логах, пароли в логах, отключение проверки TLS, JWT в незащищённом хранилище.

### 8.3. Аутентификация и email

- Инвайт-only; регистрация без инвайта невозможна.
- Email подтверждается; сброс пароля — только для подтверждённых.
- Токены сброса: 32 байта, хэш в БД, TTL 30 мин, одноразовые, rate limit по IP и email.
- Одинаковый ответ на «email есть/нет» — защита от перечисления.
- TOTP как второй фактор; recovery-коды.
- При сбросе пароля — отзыв всех сессий.
- Смена identity-ключа — событие для друзей: «ключ безопасности изменился», новый safety number.
- Админ не может войти под пользователем.

### 8.4. Потеря устройства и смена ключа

1. Новое устройство генерирует новый identity-ключ.
2. Сервер обновляет `identities.identity_pub`, `version++`, отзывает старые устройства.
3. Друзья получают уведомление; safety number меняется; сверка голосом/QR.
4. MLS-группы: новое устройство добавляется как новый leaf; нужен онлайн-участник, который пришлёт Welcome. Старые сообщения недоступны.
5. Если старое устройство доступно — позже device linking по QR и перенос ключа/истории.

### 8.5. Таблица атак и мер

| Атака | Вектор | Мера |
|---|---|---|
| Credential stuffing | Утечки паролей | Argon2id, rate limit, 2FA |
| MITM signaling | Подмена SDP/fingerprint | TLS + подпись fingerprint |
| Impersonation | Подмена ключа | Safety number, уведомление о смене, TOFU |
| Replay | Повтор сообщений/токенов | `message_id`, `jti`, TTL, MLS-эпохи |
| Email takeover | Сброс пароля | TOTP, 2FA на email, уведомления, отзыв сессий |
| Mailbox flooding | Много сообщений/файлов | Квоты, rate limit, TTL, алерты |
| Storage exhaustion | Заполнение MinIO | Квоты на пользователя/общий диск, отказ, cleanup |
| TURN abuse | Бесплатный relay | Временные HMAC-креды, квоты, лимит трафика |
| DoS API/WS | Флуд | Connection caps, rate limit, таймауты, fail2ban |
| DoS SFU | Много комнат/публикаций | JWT с правами, лимиты, мониторинг |
| IP disclosure | P2P раскрывает адреса | Relay-only режим, предупреждение |
| Malformed media | Битые RTP/данные | Обновляемый WebRTC, лимиты, изоляция |
| Path traversal | Имена файлов | UUID-имена, без пользовательских путей |
| Update hijack | Подмена обновления | Подпись, HTTPS, pinned key |
| Supply chain | Вредоносные зависимости | `cargo deny`, `cargo audit`, lockfile, SBOM |
| Локальная кража | Доступ к диску | SQLCipher, OS keychain, автолок |

### 8.6. Особенность серверной очереди

- В БД и MinIO только шифртекст; утечка не даёт прочитать переписку.
- Но метаданные (кто, когда, с кем, размер) остаются; минимизировать и ограничивать retention.
- TTL-удаление должно реально удалять блобы и записи; бэкапы — с ограниченным retention, иначе «удалённое» живёт в бэкапах.
- Логи не должны содержать payload, ключи, SDP с приватными данными.
- Компрометация сервера позволяет DoS и подмену signaling, но не чтение контента; подписи fingerprint закрывают MITM.

### 8.7. E2EE и SFU

- 1:1 P2P: DTLS-SRTP завершается на клиентах — сервер медиа не видит.
- Группы через SFU: без SFrame сервер видит медиа. SFrame E2EE — после MVP.
- С SFrame сервер не может делать запись/транскрипцию/анализ содержимого.
- Метаданные звонков остаются на сервере.

### 8.8. macOS без нотаризации

- Пользователь получает предупреждение Gatekeeper; обход — вручную.
- Публикуем SHA-256 и подпись артефакта; инструкция в README.
- Автообновление macOS тоже может требовать подтверждения; предупредить.
- Не советуем отключать Gatekeeper глобально; только «ПКМ → Открыть» для конкретного приложения.
- Риск: пользователь скачает подделку. Ссылка на релиз — только официальный канал.

---

## 9. Приватность

- Минимизация: username, email, публичные ключи, технические метаданные. Без телефона и геолокации.
- Email — PII; хранится для входа/восстановления; удаляется при удалении аккаунта.
- Серверная очередь: шифртекст + метаданные; TTL; удаление после доставки.
- IP: для P2P предупреждаем, что участники видят IP; режим relay-only.
- Логи: 7–30 дней, без контента и payload.
- Удаление аккаунта: метаданные, очередь и блобы удаляются; локальная история — у пользователя.
- Экспорт: локальный экспорт истории и файлов (Phase 5).
- Никакой телеметрии по умолчанию; crash reports — с согласия.
- Приватность экрана и звука: индикатор всегда виден; захват только по явному действию; предупреждение, что системный звук может содержать уведомления/музыку; DRM-окна могут быть чёрными.
- Локальные бэкапы: рекомендация пользователю; приложение не отправляет их на сервер.

---

## 10. Хостинг и стоимость

### 10.1. Один VPS в РФ

| Плюс | Минус |
|---|---|
| Задержка 5–40 мс | Юрисдикция РФ: 152-ФЗ, ОРИ, «пакет Яровой» |
| Нет блокировки сервера для российских пользователей | Меньше свободы по протоколам/анонимности |
| Оплата в рублях | При публичном сервисе — обязанности оператора |
| 152-ФЗ: локализация данных | Сервер доступен оператору/государству |

Для invite-only круга друзей риск ниже, чем для публичного сервиса, но перед расширением на вуз — консультация юриста.

### 10.2. Конфигурация и цены (ориентир)

| Статья | Ориентир |
|---|---|
| VPS 4–6 vCPU / 8–12 GB / 100–160 GB NVMe, 200 Мбит/с–1 Гбит/с | 1 000–2 500 ₽/мес |
| Трафик | 3–10 ТБ/мес или безлимит на порту |
| Домен | На разработке не нужен; купить перед внешним тестом | 0–1 500 ₽/год |
| TLS (Let's Encrypt) | 0 ₽ |
| SMTP | Yandex Mail + app password; лимиты бесплатного ящика | 0 ₽ |
| Внешние бэкапы (S3, 100–300 GB) | 100–400 ₽/мес |
| Apple Developer для macOS | **0 ₽** (без нотаризации) |
| Apple Developer для iOS (позже) | $99/год — обязателен для установки на iPhone |
| Windows-сигнинг | 0 ₽ (SmartScreen будет ругаться) или $300–500/год |
| **Итого без сигнинга** | **~1 500–3 500 ₽/мес** |

Диск: текст — десятки мегабайт; файлы — 2 ГБ одновременного хранения на пользователя, 30 ГБ всего, TTL 3 дня. 100–160 ГБ NVMe хватает с запасом. Основные расходы — трафик SFU/TURN и RAM.

### 10.3. Расчёт нагрузки (20–30 человек)

Допущения: 15 одновременных, комнаты до 10, 1440p30 шаринг + системный звук.

| Нагрузка | Расчёт | Вывод |
|---|---|---|
| Голос | 10 × 9 × 32 кбит/с ≈ 2,9 Мбит/с на комнату | Незаметно |
| Системный звук | 10 × 9 × 96 кбит/с ≈ 8,6 Мбит/с на комнату | Незаметно |
| Шаринг 1440p30 | 5 Мбит/с × 9 зрителей ≈ 45 Мбит/с на комнату | 2 комнаты ≈ 90 Мбит/с пик |
| Трафик (верхняя оценка) | 90 Мбит/с × 3 ч/день × 30 ≈ 3,6 ТБ/мес | Нужен тариф 3–10 ТБ |
| Типичный трафик | 1 комната 2 ч/день ≈ 1,2 ТБ/мес | Комфортно |
| Файлы | 100 МБ × несколько/день; TTL 3 дня | 10–30 ГБ диска |
| TURN при NAT | Часть медиа/файлов идёт через relay | Заложить 1–3 ТБ запаса |
| CPU | SFU пересылает, не транскодирует | 4 vCPU достаточно |
| RAM | Postgres + Redis + API + LiveKit + coturn + MinIO | 8–12 GB с запасом |
| Диск | Очередь + MinIO + логи | 100–160 GB хватает |

Узкое место — **трафик и upload автора шаринга**, не CPU. 30 клиентов на одном VPS не симулировать — нагрузочные тесты локально/в лаборатории.

### 10.4. TURN и порты

- coturn: 3478 UDP/TCP, 5349 TLS. Для сетей «только 443» нужен отдельный IP (или `turns` на 443 с отдельным адресом).
- LiveKit: 7880 (HTTP/WS), 7881 (TCP fallback), 7882 UDP.
- MinIO — только внутри Docker-сети; наружу — через Caddy на отдельном поддомене (`files.…`) с TLS и короткоживущими presigned URL, либо потоково через API. Прямого доступа к консоли MinIO из интернета нет.
- Второй IP обычно 100–300 ₽/мес; заложить, если нужен relay-only.

---

## 11. Масштабирование

| Этап | Пользователи | Что менять |
|---|---|---|
| 1 | 20–30 | Один VPS, Docker Compose, модульный монолит |
| 2 | 100–300 | Вынести LiveKit и MinIO на отдельные серверы; Redis для WS-нод; managed Postgres |
| 3 | 500–2 000 | Кластер SFU, TURN-кластер, S3/CDN для файлов, региональная маршрутизация |
| 4 | 2 000+ | Федерация/регионы, Kubernetes, выделенная эксплуатация |

Что заложить сразу:

- UUID вместо автоинкремента.
- Репозитории, без SQL в хендлерах.
- `EventBus` (in-memory → Redis pub/sub).
- `MediaEngine`-абстракция (LiveKit → P2P/нативный).
- Абстракция `BlobStore` (MinIO → S3/CDN).
- Конфиг только через env.
- Health-check и метрики с первого дня.
- Версионирование API и идемпотентность.
- TTL/квоты как часть домена, не «прикрутим потом».

---

## 12. Дорожная карта

Оценки — один разработчик full-time. По вечерам ×2–2,5. Если Flutter/Dart новые — добавьте 3–4 недели.

### Phase 0 — Spike и медиа-гейт (2–4 недели)

- [ ] Flutter-приложение на Windows и macOS: окно, трей, FFI к Rust.
- [ ] LiveKit Flutter SDK: 1:1 и группа 6, голос.
- [ ] Шаринг экрана: Windows и macOS, 1440p30/60, замер CPU/битрейта.
- [ ] **Системный звук шаринга на Windows:** `captureScreenAudio`, замер; если не работает — прототип WASAPI loopback → отдельный трек.
- [ ] Системный звук на macOS: проверить, зафиксировать путь (ScreenCaptureKit).
- [ ] `flutter_webrtc` DataChannel: файл 100 МБ P2P, докачка, хэш.
- [ ] MinIO: загрузка/скачивание шифртекста, presigned URL.
- [ ] coturn: TURN/TLS, symmetric NAT.
- [ ] Замер RAM/CPU клиента в простое и в звонке.
- [ ] **Решение по медиа:** Flutter справляется или нужен нативный плагин/Electron. ADR.

**DoD:** два клиента (Windows + macOS), 1:1 голос + шаринг 1440p30 + системный звук на Windows, файл 100 МБ P2P через TURN, измеримые цифры. Если системный звук не работает — решение принято до Phase 1.

### Phase 1 — Фундамент (4–6 недель)

- [ ] Rust-core: модели, крипто-обёртки, SQLite/SQLCipher, сеть, FFI.
- [ ] Flutter shell: онбординг, логин, профиль, настройки, трей.
- [ ] Сервер: axum, Postgres, миграции, Docker Compose, Caddy, MinIO, деплой.
- [ ] Регистрация по инвайтам, email-подтверждение, сброс пароля, TOTP.
- [ ] Сессии, устройства, отзыв, rate limit.
- [ ] Очередь сообщений: схема, TTL, worker, ack.
- [ ] Админ-панель/CLI для инвайтов и квот.

**DoD:** регистрация по инвайту с подтверждением email, вход, сброс пароля, отзыв сессии, перезапуск сервера без потерь.

### Phase 2 — Друзья и чат (4–6 недель)

- [ ] Друзья: поиск, заявки, блокировки, presence.
- [ ] MLS-группы на диалог; шифрование/расшифровка.
- [ ] Store-and-forward: серверная очередь, доставка, ack, TTL, удаление.
- [ ] Офлайн-доставка: накопление, доставка при подключении, статусы.
- [ ] Локальная история, поиск, непрочитанные.
- [ ] Файлы 1:1: P2P DataChannel + TTL-релей в MinIO, лимиты, квоты.

**DoD:** два клиента обмениваются E2EE-сообщениями; офлайн-получатель получает накопленное при входе; файл 100 МБ доходит и через P2P, и через релей; сервер хранит только шифртекст.

### Phase 3 — 1:1 звонки, шаринг, системный звук (5–7 недель)

- [ ] Signaling вызовов, LiveKit-токены.
- [ ] 1:1 голос через LiveKit (P2P — позже).
- [ ] Шаринг экрана: пресеты, пауза, индикатор, fullscreen.
- [ ] **Системный звук:** отдельный трек, громкость, предупреждение об эхе.
- [ ] Устройства, push-to-talk, mute/deafen, качество связи.
- [ ] Тесты NAT, Wi-Fi, VPN, Bluetooth, колонки.

**DoD:** стабильный 1:1 звонок 60+ минут, шаринг 1440p30 читаемого текста со звуком, восстановление после смены сети.

### Phase 4 — Группы до 10 (4–6 недель)

- [ ] LiveKit-комнаты, simulcast, dynacast.
- [ ] Групповой голос до 10, участники, per-user volume, модерация.
- [ ] Групповой шаринг + системный звук.
- [ ] Групповые файлы через MinIO/TTL.
- [ ] SFrame E2EE: проверить поддержку Flutter SDK; если нет — нативный fallback или отложить.
- [ ] Нагрузочные тесты: 10 участников, 1440p, 2 часа.
- [ ] Метрики RTT/loss/jitter/bitrate/CPU.

**DoD:** группа 10 с шарингом 1440p30 и звуком работает 2 часа без деградации.

### Phase 5 — macOS, харденинг, релиз (6–9 недель)

- [ ] macOS-сборка без нотаризации; инструкция Gatekeeper; SHA-256.
- [ ] Системный звук macOS через ScreenCaptureKit. **Релиз macOS не выпускаем, пока звук не работает.**
- [ ] Автообновление: Windows MSIX/NSIS, macOS Sparkle (с учётом Gatekeeper).
- [ ] Windows SmartScreen: инструкция (сертификат не покупаем).
- [ ] Пентест-чеклист, `cargo audit`/`cargo deny`, fuzz парсеров.
- [ ] Бэкапы, мониторинг, алерты, runbook.
- [ ] Политика конфиденциальности, удаление аккаунта, экспорт.
- [ ] 2 недели реального использования с друзьями.

**DoD:** версия, которую можно ставить друзьям без объяснений «не нажимай эту кнопку», с понятной инструкцией для macOS и работающим звуком шаринга.

### Phase 6 — Мобильные (следующая фаза, приоритет выше)

- [ ] iOS/Android UI на Flutter; Rust-core через FFI.
- [ ] iOS требует Apple Developer $99/год (TestFlight/установка); Android — бесплатная самоподпись.
- [ ] LiveKit mobile SDK; камера, микрофон.
- [ ] Шаринг экрана: ReplayKit (iOS), MediaProjection (Android) — отдельная нативная работа, не «просто собрать».
- [ ] Push-уведомления: UnifiedPush/WebPush или собственный канал (FCM в РФ недоступен).
- [ ] Мультиустройство: device linking, P2P sync истории.

**DoD:** телефон + ПК в одном аккаунте, звонок и шаринг работают.

### Итого

| Режим | MVP (Phase 0–3) | Полная версия (0–5) | С мобильными |
|---|---|---|---|
| Full-time | 4–7 месяцев | 8–11 месяцев | +3–5 месяцев |
| 15–20 ч/нед | 9–14 месяцев | 16–22 месяцев | +6–10 месяцев |

---

## 13. Тестирование

### 13.1. Автотесты

- Rust unit: крипто-обёртки, домен, парсеры WS/REST, TTL, квоты, файловый протокол.
- Rust integration: API + Postgres + MinIO через testcontainers; регистрация/друзья/очередь.
- Flutter unit/widget: экраны, состояние, outbox, офлайн-статусы.
- E2E: два Flutter-клиента в integration_test; сообщения, офлайн-доставка, файл.
- Fuzz: парсеры SDP/JSON/файловых чанков.
- Load: 30 WS-клиентов, 10 медиа-участников (локально/в лаборатории).

### 13.2. Ручная матрица

| Сценарий | Проверять |
|---|---|
| NAT | full cone, restricted, port-restricted, symmetric, CGNAT |
| Сеть | Wi-Fi, Ethernet, VPN, смена сети в звонке, 5% loss, 200 мс RTT |
| Железо | 2–16 ядер, iGPU/dGPU, 60/144/240 Гц, несколько мониторов, DPI |
| Аудио | гарнитура, колонки+микрофон (эхо), Bluetooth, mute в ОС, системный звук |
| Экран | окно, монитор, fullscreen-игра, DRM, HDR, 4:3 |
| macOS | Gatekeeper, Screen Recording, retina, несколько дисплеев |
| Офлайн | получатель офлайн, закрытие отправителя, TTL, повторная доставка, дубликаты |
| Файлы | 100 МБ, обрыв, докачка, квота, нехватка места, хэш |
| Email | подтверждение, сброс, истёкший токен, повторное использование, enumeration |
| Безопасность | отзыв сессии, смена ключа, флуд, неверный токен, переполнение квот |

### 13.3. Метрики

- Время до первого кадра шаринга.
- Битрейт/разрешение/fps у зрителя.
- Loss, jitter, RTT.
- CPU/GPU/RAM автора и зрителя.
- Доля TURN-relay сессий.
- Ошибки ICE/DTLS по типам сетей.
- Глубина очереди, время доставки, TTL-удаления.
- Занятый диск MinIO и квоты.

---

## 14. CI/CD, подпись, обновления

- GitHub Actions: `cargo fmt`, `clippy -D warnings`, тесты Rust, `flutter analyze`, `flutter test`, `cargo deny`.
- Сборка: Windows (MSIX/NSIS), macOS (DMG/PKG), позже Android/iOS.
- Rust-core: кросс-компиляция под Windows/macOS/Android/iOS (`cargo-ndk`, Xcode toolchain).
- **macOS без нотаризации:** ad-hoc/self-signed, DMG, инструкция Gatekeeper, SHA-256. Sparkle-обновления — с подписью, пользователь может подтверждать вручную.
- **Windows без сертификата:** SmartScreen-предупреждение; инструкция для друзей. Позже — OV/EV или Azure Trusted Signing.
- Автообновление:
  - Windows: MSIX + App Installer или WinSparkle.
  - macOS: Sparkle.
  - Подписанный manifest, staged rollout, откат.
- Артефакты: SHA-256, подпись, SBOM.
- Перед релизом: чистая Windows VM + macOS VM, Defender/Gatekeeper.

---

## 15. Риски и запасные планы

| Риск | Вероятность | Влияние | План |
|---|---|---|---|
| Системный звук в LiveKit Flutter на Windows не работает | Высокая | Высокое | Phase 0 gate; WASAPI loopback в Rust; нативный плагин; запасной Electron |
| Системный звук на macOS сложен | Высокая | Среднее | ScreenCaptureKit в Phase 5; **без звука macOS не выпускаем** — при задержке откладываем релиз |
| Шаринг экрана в LiveKit Flutter нестабилен | Средняя | Высокое | Phase 0 spike; нативный плагин захвата; fallback Electron |
| Flutter + Rust FFI сложен | Средняя | Среднее | `flutter_rust_bridge`, тонкий API, core без Flutter-зависимостей |
| macOS Gatekeeper отпугивает | Высокая | Среднее | Инструкция, SHA-256, «ПКМ → Открыть»; позже $99 |
| Очередь/файлы растят диск | Средняя | Среднее | TTL, квоты, алерты, отказ в новых файлах |
| TTL удаляет нужное | Средняя | Среднее | 14 дней для текста, 3 для файлов; статусы; локальная история; экспорт |
| Групповой файл грузит канал | Средняя | Среднее | Одна загрузка в MinIO, лимиты, квоты |
| E2EE групп в LiveKit Flutter отсутствует | Средняя | Среднее | Проверить Phase 0; нативный SDK fallback; временно transport-only |
| Email-доставляемость / лимиты Yandex | Средняя | Среднее | App password, лимиты ящика, позже свой домен + SPF/DKIM/DMARC |
| Потеря ключа/истории | Средняя | Высокое | Уведомления, safety number, экспорт, device linking |
| Единственный админ | Средняя | Высокое | Бэкап-доступ, runbook, второй оператор при расширении |
| Мобильный шаринг экрана сложен | Высокая | Среднее | ReplayKit/MediaProjection, отдельная фаза |
| Юридика при расширении на вуз | Средняя | Высокое | Invite-only, консультация, минимизация данных |
| Один разработчик не тянет объём | Высокая | Высокое | Фазы, готовые SDK (LiveKit, coturn, openmls), не писать SFU/кодек |

---

## 16. Юридические аспекты РФ (не юридическая консультация)

- **152-ФЗ**: персональные данные россиян локализуются в РФ. Сервер в РФ — соблюдение; email и username — персональные данные.
- **149-ФЗ, реестр ОРИ**: при публичном сервисе возможны обязанности организатора распространения информации. Invite-only круг друзей риск снижает, но не обнуляет.
- **«Пакет Яровой»**: хранение трафика/содержимого, предоставление ключей. У вас нет ключей, но шифртекст и метаданные есть; обязанности могут применяться.
- **Шифрование**: использование гражданами не запрещено; ограничения касаются сертифицированных СКЗИ в отдельных сферах и провайдерских услуг.
- **Практика**: invite-only, без публичного каталога, минимум данных, политика конфиденциальности, удаление аккаунта, без монетизации на старте.
- **TTL и удаление**: юридически «удалено» должно быть удалено и из бэкапов в разумный срок; иначе TTL — фикция. Настроить retention бэкапов.

---

## 17. Согласованные решения

| Вопрос | Решение |
|---|---|
| Домен | На разработке не нужен; `PUBLIC_BASE_URL` (localhost/IP). Для теста с друзьями за пределами localhost понадобится домен или временный поддомен — купить перед бетой, имя на ваш выбор. |
| Почта | Yandex Mail + app password (не основной пароль). Свой домен и `noreply@` — позже. |
| TTL | Текст: 14 дней недоставленным / 3 дня после доставки. Файлы: 3 дня. |
| Квоты | 100 МБ/файл; 2 ГБ **одновременного** хранения на пользователя; 30 ГБ всего. Это не «разово»: файл занимает место, пока лежит, и освобождает после TTL/скачивания. |
| macOS-звук | macOS выходит **только со звуком шаринга**. Если ScreenCaptureKit не готов — релиз macOS откладывается, без звука не выпускаем. |
| Windows-сигнинг | Сертификат не покупаем; SmartScreen принят, даём инструкцию. |
| Группы | До 10 участников; обычно 5. |
| Админ | Вы один; нужен бэкап-доступ и runbook. |
| Мобильные | После стабильного desktop, но приоритет выше: Flutter позволяет дойти быстро. Мультиустройство проектируем заранее. |
| Групповые файлы | Одна загрузка в MinIO; P2P mesh не используем. |

### 17.1. Секреты (не коммитить)

SMTP-доступ настраивается только через окружение или Docker secret:

```env
SMTP_HOST=smtp.yandex.ru
SMTP_PORT=465
SMTP_USER=<ваш ящик>
SMTP_PASSWORD=<app password>
PUBLIC_BASE_URL=http://localhost:8080
```

- `.env` — в `.gitignore`; в репозитории только `.env.example` с пустыми значениями.
- App password, отправленный в чат, **считаем скомпрометированным**: перевыпустить в Яндексе после настройки, включить 2FA.
- Адрес почты и пароль не попадают в `PLAN.md`, логи, скриншоты и коммиты.

### 17.2. Что осталось решить

Архитектурных вопросов нет. Операционные мелочи: купить домен перед бетой, указать точный Yandex-ящик в `.env`, пересмотреть TTL/квоты после первых недель реального использования.

---

## 18. Чеклисты

### 18.1. Безопасность перед релизом

- [ ] TLS 1.3, HSTS, валидный сертификат.
- [ ] Argon2id, уникальные соли, пароли не в логах.
- [ ] Refresh-ротация и детект reuse.
- [ ] Email-токены: хэш, TTL, одноразовость, rate limit.
- [ ] TOTP и recovery-коды протестированы.
- [ ] Приватные ключи только в OS keychain, не в БД/логах.
- [ ] SQLCipher включён, ключ не рядом с БД.
- [ ] В БД и MinIO только шифртекст; ключи не покидают клиент.
- [ ] TTL-удаление работает и для блобов, и для записей; бэкапы с retention.
- [ ] Квоты и алерты по диску.
- [ ] CSP/entitlements минимальны; DevTools выключены в релизе.
- [ ] Подпись обновлений, pinned key, HTTPS-only.
- [ ] `cargo deny`/`cargo audit` без critical.
- [ ] Rate limit на логин, регистрацию, поиск, заявки, WS, сброс пароля, файлы.
- [ ] TURN-креды временные, квоты включены.
- [ ] Postgres/Redis/MinIO не доступны из интернета.
- [ ] Бэкапы шифрованы, восстановление проверено.
- [ ] Тест: отзыв сессии, бан, удаление аккаунта, смена ключа.
- [ ] Тест: подмена SDP/fingerprint отклоняется.
- [ ] Тест: офлайн-доставка, TTL, дубликаты, переполнение квот.
- [ ] Индикатор шаринга и системного звука; предупреждение о захвате.
- [ ] Политика конфиденциальности и удаление данных.

### 18.2. Чеклист Phase 0

- [ ] Flutter + Rust FFI работает на Windows и macOS.
- [ ] LiveKit Flutter: голос 1:1 и группа 6.
- [ ] Шаринг 1440p30/60 на Windows и macOS; замер CPU/битрейта.
- [ ] **Системный звук Windows:** работает или есть прототип WASAPI loopback.
- [ ] Системный звук macOS: понятен путь (ScreenCaptureKit) и сроки.
- [ ] Файл 100 МБ P2P через DataChannel, докачка, хэш.
- [ ] MinIO: загрузка/скачивание шифртекста, TTL.
- [ ] coturn: TURN/TLS, symmetric NAT.
- [ ] RAM/CPU в простое и в звонке.
- [ ] Решение по медиа-слою зафиксировано в ADR.

### 18.3. Документы в репозитории

- `docs/PLAN.md` — этот файл.
- `docs/THREAT_MODEL.md` — расширенная модель угроз.
- `docs/ADR/` — решения (Flutter, LiveKit, store-and-forward, system audio, macOS unsigned).
- `docs/RUNBOOK.md` — деплой, бэкапы, инциденты, квоты.
- `docs/PRIVACY.md` — политика конфиденциальности.

---

## 19. Что делать прямо сейчас

1. Перевыпустить Yandex app password (отправленный в чат считаем скомпрометированным) и положить его в `.env`, не в git.
2. Сделать Phase 0 spike на Windows и macOS — особенно **системный звук** и шаринг 1440p.
3. Поднять тестовый VPS, LiveKit и MinIO, снять реальные цифры трафика и диска.
4. Зафиксировать решения в ADR.
5. Только после этого — Phase 1.

---

*План отражает компромисс, который вы выбрали: офлайн-доставка важнее строгого отсутствия серверного хранения, поэтому сервер держит только шифртекст с TTL и квотами. Flutter + Rust-ядро даёт один код на Windows/macOS/мобильные и низкие ресурсы, но системный звук шаринга — главный технический гейт Phase 0. 20–30 человек — масштаб, на котором всё помещается на один недорогой VPS, а зрелые open-source компоненты (LiveKit, coturn, openmls, MinIO) закрывают самые рискованные части.*

### 📁 **1. Примерная файловая структура (на FastAPI)**

```
backend/
├── app/
│   ├── main.py                   # Точка входа
│   ├── config.py                 # Конфигурации и переменные окружения
│   ├── database.py               # Подключение к PostgreSQL
│   ├── dependencies.py           # Общие зависимости (например, current_user)
│   ├── models/                   # SQLAlchemy-модели
│   │   ├── meeting.py
│   │   ├── user.py
│   │   └── file.py
│   ├── schemas/                  # Pydantic-схемы
│   │   ├── meeting.py
│   │   ├── user.py
│   │   └── auth.py
│   ├── crud/                     # CRUD-операции
│   │   ├── meeting.py
│   │   ├── user.py
│   │   └── file.py
│   ├── api/                      # Роутеры
│   │   ├── api_v1/
│   │   │   ├── meeting.py
│   │   │   ├── auth.py
│   │   │   ├── user.py
│   │   │   └── file.py
│   ├── services/                 # Бизнес-логика (ASR, протоколы и т.д.)
│   │   ├── processing.py
│   │   ├── summarizer.py
│   │   └── auth.py
│   └── utils/                    # Утилиты (теги, аудио-конвертация)
├── tests/
│   └── ...
├── alembic/                      # Миграции базы данных
├── requirements.txt
└── docker-compose.yml
```

---

### 🗄️ **2. Структура данных в базе (PostgreSQL)**

#### Таблица: `users`

* `id`
* `username`
* `email`
* `hashed_password`
* `role` (user / admin)
* `is_active`

#### Таблица: `meetings`

* `id`
* `title`
* `date`
* `created_by` → `users.id`
* `status` (pending / processing / done)
* `transcript_path`
* `summary_path`
* `video_path`
* `access_level` (public / restricted / private)

#### Таблица: `meeting_access`

* `id`
* `meeting_id` → `meetings.id`
* `user_id` → `users.id`
* `permission` (viewer / editor / owner)

#### Таблица: `files`

* `id`
* `meeting_id`
* `filename`
* `path`
* `type` (audio / video / transcript / summary)

---

### 🔐 **3. Механизм доступа**

Каждая встреча может иметь:

* **access\_level:**

  * `public`: все пользователи организации видят встречу
  * `restricted`: только указанные пользователи/группы
  * `private`: только создатель
* Таблица `meeting_access` определяет, кто конкретно имеет доступ.

**Проверка доступа** внедряется как `Depends(get_current_user)` + проверка по `meeting_access`.

---

### 🔌 **4. Основные маршруты API (FastAPI)**

#### 📦 `/api/v1/auth`

* `POST /login` – аутентификация
* `POST /register` – регистрация (если нужно)
* `GET /me` – информация о текущем пользователе

#### 🗂 `/api/v1/meetings`

* `GET /` – список встреч (фильтрация + доступ)
* `POST /` – создание новой встречи
* `GET /{meeting_id}` – получение информации о встрече
* `PUT /{meeting_id}` – редактирование метаданных
* `DELETE /{meeting_id}` – удаление
* `POST /{meeting_id}/upload-file` – загрузка файла
* `GET /{meeting_id}/transcript` – получить транскрипт
* `GET /{meeting_id}/summary` – получить протокол
* `GET /{meeting_id}/access` – список прав доступа
* `POST /{meeting_id}/access` – добавление пользователя
* `DELETE /{meeting_id}/access/{user_id}` – убрать доступ

#### 👥 `/api/v1/users`

* `GET /` – список пользователей (для выбора участников)
* `GET /{user_id}` – профиль
* `PUT /{user_id}` – редактировать профиль

---

### ⚙️ **5. Фоновая обработка (асинхронно)**

* Загруженный файл помещается в очередь.
* Worker:

  * Конвертирует формат (если нужно)
  * Делает транскрипцию (Whisper, Vosk и т.д.)
  * Генерирует протокол (через локальную NLP-модель)
* Прогресс можно отслеживать через:

  * `GET /meeting/{id}/status`
  * WebSocket (опц.)

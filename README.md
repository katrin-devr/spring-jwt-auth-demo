# 🔐Spring JWT Auth Demo

>Backend demo-проект авторизации и ролей на Java / Spring Boot.
>Проект показывает типовой сценарий auth-модуля для веб-сервиса: регистрация, авторизация, JWT access/refresh tokens, роли доступа, защищённые эндпоинты, Swagger/OpenAPI, PostgreSQL и Docker-запуск.
---

## ⚙️ Основные возможности

- Регистрация пользователей с валидацией e-mail.
- Подтверждение регистрации через код.
- Авторизация по логину и паролю.
- Генерация JWT access и refresh токенов.
- Обновление (ротация) токенов.
- Ролевая модель пользователей (`GUEST`, `USER`, `ADMIN`, `SUPER_ADMIN`).
- Админ-эндпоинты для управления ролями.
- Поддержка профилей: `dev`, `test`, `docker`.
- Swagger UI для проверки и документирования API.
- Инициализация базы данных с `SUPER_ADMIN` по умолчанию.

Сервис покрывает типовой backend-сценарий аутентификации и авторизации для веб-сервиса: регистрация, вход, роли, токены и защищённые административные действия.

---

## 🧰 Технологии

| Компонент | Статус | Описание                                |
|------------|--------|-----------------------------------------|
| **Java** | ✅ | Версия 17                               |
| **Spring Boot** | ✅ | 3.2.10                                  |
| **Spring Data JPA** | ✅ | Работа с PostgreSQL                     |
| **Spring Security** | ✅ | JWT-аутентификация                      |
| **Spring Validation** | ✅ | Проверка входных DTO                    |
| **Flyway** | ✅ | Миграции базы                           |
| **PostgreSQL** | ✅ | Основная БД                             |
| **JJWT 0.12.6** | ✅ | Работа с JWT                            |
| **Swagger (Springdoc)** | ✅ | API-документация                        |
| **JUnit 5 / Mockito / Testcontainers** | ✅ | Тестирование                            |
| **Docker / Compose** | ✅ | Контейнеризация                         |
| **Lombok / MapStruct** | ✅ | Генерация и маппинг DTO                 |
| **Eureka Client (Netflix)** | ⚙️ | Подключен, но отключен в Docker-профиле |

---

## 🏗 Архитектура проекта (основные файлы и директории)

    .
    ├── src/main/java/com/example/auth_module/
    │   ├── config/           # классы конфигурации
    │   ├── controller/       # REST-контроллеры
    │   ├── service/          # сервисы и бизнес-логика
    │   │   ├── impl/         # реализации сервисов
    │   │   └── security/     # JWT, фильтры, security-конфигурация
    │   ├── model/            # JPA-сущности
    │   ├── dto/              # DTO (запросы и ответы)
    │   ├── repository/       # Spring Data репозитории
    │   └── exception/        # обработка ошибок
    ├── src/main/resources/
    │   ├── application.properties
    │   ├── application-dev.properties
    │   ├── application-test.properties
    │   ├── application-docker.properties
    │   └── db/migration/postgres/
    ├── Dockerfile
    ├── docker-compose.yml
    ├── .env.example
    ├── pom.xml
    └── README.md


~~~

## 🚀 Запуск сервиса (Docker)

### 1. Подготовь `.env`

Создай файл `.env` в корне проекта на основе `.env.example`:
~~~ bash
cp .env.example .env
~~~
Пример .env.example:

 ~~~ env

# База данных
POSTGRES_DB=postgres
POSTGRES_USER=root
POSTGRES_PASSWORD=root

# JWT секрет
JWT_SECRET=change-me-secret-key-1234567890-abcdef

# Настройки сервиса
AUTH_SERVER_PORT=8081
~~~
### 2. Собери и запусти контейнеры
~~~bash
docker compose up --build -d
~~~
### 3. Проверка

Swagger UI → http://localhost:8081/swagger-ui/index.html

Просмотр логов:
~~~bash
docker compose logs -f auth-service

~~~ 
### 4. Что поднимается

#### Docker Compose поднимает:

rent_db — PostgreSQL

auth-service — Spring Boot сервис аутентификации и авторизации


### 🧩 Flyway миграции и SUPER_ADMIN
При запуске в Docker автоматически выполняются все Flyway-скрипты:

src/main/resources/db/migration/postgres/

Скрипт V14__create_super_admin.sql создаёт суперпользователя:

~~~sql

-- Создаём SUPER_ADMIN
INSERT INTO user_info (id, date_registration, login, password_hash, username, verification)
VALUES (
    1,
    now(),
    'superadmin@mail.com',
    '$2a$10$GIG0LCr4wmI9ENvUzbhCkuBzZzug0BK/68M8kiJ1WJZj9Ju5A76Ya', -- хэш пароля:  Admin123!
    'SUPER_ADMIN',
    'verified'
)
ON CONFLICT (id) DO NOTHING;

-- Назначаем роль
INSERT INTO user_roles (user_id, roles)
VALUES (1, 'SUPER_ADMIN')
ON CONFLICT (user_id, roles) DO NOTHING;
~~~
**Данные суперпользователя:**

| Поле | Значение |
|------|-----------|
| username | SUPER_ADMIN |
| login | superadmin@mail.com |
| password | Admin123! |
| roles | SUPER_ADMIN |
| verification | verified |

💡 Этот пользователь создаётся автоматически при первом старте контейнера.
Можно использовать для входа и смены ролей обычных пользователей.

🔑 Основные эндпоинты
Базовый путь: /api/auth

| Метод | URL | Описание |
|--------|-----|----------|
| POST | /registration | Регистрация нового пользователя |
| POST | /authorization | Авторизация (логин + пароль + код) |
| POST | /refresh | Обновление JWT токена |
| PATCH | /admin/{id}/role | Изменение роли пользователя (только ADMIN / SUPER_ADMIN) |

### 📬 Пример регистрации


POST /api/auth/registration
~~~ json
{
  "usernameValue": "Alex",
  "loginValue": "alex@mail.com",
  "passwordValue": "123456",
  "code": ""
}
~~~
Ответ:

~~~ json

"код отправлен"
~~~
В текущей showcase-конфигурации отправка письма реализована через mock `email-sender`: код подтверждения логируется в консоль и используется при авторизации в поле `code`.

### 🔐 Авторизация

POST /api/auth/authorization
~~~ json
{
  "usernameValue": "Alex",
  "loginValue": "alex@mail.com",
  "passwordValue": "123456",
  "code": "4321"
}
~~~
Ответ:

~~~ json

{
  "accessToken": "jwt-token",
  "refreshToken": "refresh-token",
  "expiryTime": 1730482000
}
~~~
### 🔄 Обновление токена


POST /api/auth/refresh
~~~ json
{
  "refreshToken": "refresh-token"
}
~~~
Ответ:

~~~ json

{
  "accessToken": "new-jwt",
  "refreshToken": "new-refresh"
}
~~~
### ⚙️ Смена роли


PATCH /api/auth/admin/{id}/role
~~~ json
{
  "role": "ADMIN"
}
~~~
### 🧠 Тестирование
Запуск всех тестов из корня проекта:

~~~ bash
./mvnw test
~~~
Генерация отчёта покрытия (JaCoCo):

~~~bash

mvn verify
~~~
Результат:
auth-module/target/site/jacoco/index.html

Покрыты:

AuthServiceImpl — регистрация и авторизация;

RefreshTokenService — ротация токенов;

UserAdminServiceImpl — смена ролей;

UserExceptionHandler — MVC-ошибки;

Контроллеры через @WebMvcTest.

### **📘 Swagger UI**
Полная документация API доступна после запуска:

🔗 http://localhost:8081/swagger-ui/index.html

Swagger включает:

Примеры запросов/ответов.

Описания DTO (UserRequestDto, TokenResponseDto, SenderDto).

Глобальные ошибки (ApiError).

Примеры статус-кодов (200, 401, 409, 502).

## 🔗 Интеграция


Сервис может использоваться как самостоятельный backend-модуль авторизации или как часть более крупной микросервисной архитектуры.

При необходимости он может работать вместе с API Gateway, service discovery и другими backend-сервисами.

### 🧾 **Обработка ошибок**
Все исключения централизованы через UserExceptionHandler → ApiError.

Пример ответа:

~~~ json

{
  "error": "Invalid or expired refresh token",
  "code": 401,
  "path": "/api/auth/refresh",
  "timestamp": "2025-11-06T14:45:31.123Z"
}
~~~
Типы ошибок:

| Ошибка | Код | Сообщение |
|---------|-----|-----------|
| Повторная регистрация | 409 | "Пользователь с таким логином уже существует" |
| Некорректный e-mail | 400 | "Invalid email format" |
| Неверный пароль | 401 | "Unauthorized" |
| Просроченный токен | 401 | "Invalid or expired refresh token" |
| Ошибка интеграции | 502 | "Error send message" |

---
## 📌 Назначение проекта

Demo-проект для демонстрации backend-реализации авторизации, ролей и защищённых API на Java / Spring Boot.

---
📄 Лицензия
Проект распространяется под MIT License и может свободно использоваться, изменяться и адаптироваться в соответствии с условиями лицензии.
---
## 💬 Примечание
Сервис может использоваться как автономный backend-сервис аутентификации и авторизации или микросервисной backend-архитектуры.


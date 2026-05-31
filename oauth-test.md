# Звіт з лабораторної роботи №4
## OAuth 2.0 та Keycloak

**Студент:** Ніколаєнко Данило Денисович  
**Realm:** danil  
**Сервер Keycloak:** http://localhost:8080  
**OpenAPI-специфікація:** oauth-openapi.yaml  
**Інструменти тестування:** Postman, Swagger UI (http://localhost:8081)

---

## 1. Мета роботи

Налаштувати сервер авторизації Keycloak, отримати токени за чотирма OAuth 2.0 потоками, описати їх у документації OpenAPI 3 та перевірити роботу через OpenAPI Client.

--- 

## 2. Налаштування Keycloak

У realm danil створено:

- 4 OAuth-клієнти: oauth-code-client, oauth-implicit-client, oauth-password-client, oauth-service-client
- клієнт nest-app (Bearer-only) з ролями admin та user
- realm-ролі app-admin, app-user (composite з client roles nest-app)
- користувачів user1, user2, user3 з відповідними ролями
- групи developers та managers

Детальні кроки налаштування — у файлі KEYCLOAK-SETUP.md.

---

## 3. OpenAPI 3 — опис потоків авторизації

Файл oauth-openapi.yaml містить опис ендпоінтів Keycloak та чотири схеми securitySchemes:

| Потік | Схема OpenAPI | Grant type | Client ID |
|-------|---------------|------------|-----------|
| Authorization Code | oAuth2AuthorizationCode | authorization_code | oauth-code-client |
| Implicit | oAuth2Implicit | token | oauth-implicit-client |
| Password | oAuth2Password | password | oauth-password-client |
| Client Credentials | oAuth2ClientCredentials | client_credentials | oauth-service-client |

Ендпоінти:

- GET /protocol/openid-connect/auth — Authorization Code та Implicit
- POST /protocol/openid-connect/token — отримання токена
- GET /protocol/openid-connect/userinfo — перевірка access token

---

## 4. Тестування через OpenAPI Client

Swagger UI запущено локально:

    docker compose -f docker-compose.swagger.yml up -d

Адреса: http://localhost:8081

Проведено тестування:

1. Authorize → oAuth2Password → client_id oauth-password-client, user1 / password123
2. GET /protocol/openid-connect/userinfo → Execute → відповідь 200 OK

Додатково всі потоки протестовано в Postman (колекція postman/Lab4-OAuth-Keycloak.postman_collection.json).

---

## 5. Результати тестових запитів

Загальні URL:

- Token: POST http://localhost:8080/realms/danil/protocol/openid-connect/token
- Auth: GET http://localhost:8080/realms/danil/protocol/openid-connect/auth
- UserInfo: GET http://localhost:8080/realms/danil/protocol/openid-connect/userinfo

### 5.1 Authorization Code Flow

Крок 1. Запит у браузері (GET):

    http://localhost:8080/realms/danil/protocol/openid-connect/auth?client_id=oauth-code-client&response_type=code&scope=openid profile email&redirect_uri=http://localhost:8080/*&state=lab4

Після входу user1 у redirect URL отримано параметр code.

Крок 2. Обмін code на token (Postman, POST):

    grant_type=authorization_code
    client_id=oauth-code-client
    client_secret=***
    code=<code з браузера>
    redirect_uri=http://localhost:8080/*

Відповідь 200 OK:

    {
      "access_token": "eyJhbGciOiJSUzI1NiIs...",
      "expires_in": 300,
      "refresh_expires_in": 1800,
      "refresh_token": "eyJhbGciOiJIUzUxMiIs...",
      "token_type": "Bearer",
      "id_token": "eyJhbGciOiJSUzI1NiIs...",
      "scope": "openid profile email"
    }

### 5.2 Implicit Flow

Запит у браузері (GET):

    http://localhost:8080/realms/danil/protocol/openid-connect/auth?client_id=oauth-implicit-client&response_type=token&scope=openid profile&redirect_uri=http://localhost:8080/*&state=lab4

Відповідь у fragment URL після входу user1:

    access_token=eyJhbGciOiJSUzI1NiIs...
    token_type=Bearer
    expires_in=900
    scope=openid profile email

Refresh token не видається — це нормально для Implicit Flow.

### 5.3 Resource Owner Password Credentials Flow

Запит (Postman / Swagger UI, POST):

    grant_type=password
    client_id=oauth-password-client
    client_secret=***
    username=user1
    password=password123
    scope=openid profile

Відповідь 200 OK:

    {
      "access_token": "eyJhbGciOiJSUzI1NiIs...",
      "expires_in": 300,
      "refresh_expires_in": 1800,
      "refresh_token": "eyJhbGciOiJIUzUxMiIs...",
      "token_type": "Bearer",
      "id_token": "eyJhbGciOiJSUzI1NiIs...",
      "scope": "openid profile email"
    }

У токені: preferred_username user1, realm role app-user, client role user (nest-app).

### 5.4 Client Credentials Flow

Запит (Postman, POST):

    grant_type=client_credentials
    client_id=oauth-service-client
    client_secret=***

Відповідь 200 OK:

    {
      "access_token": "eyJhbGciOiJSUzI1NiIs...",
      "expires_in": 300,
      "token_type": "Bearer",
      "scope": "profile email"
    }

Refresh token відсутній — автентифікація без участі користувача.

### 5.5 Перевірка токена (UserInfo)

Запит (GET):

    Authorization: Bearer <access_token>

Відповідь 200 OK:

    {
      "sub": "d4ea10a8-f8f2-4329-b43d-968a22d89548",
      "email_verified": true,
      "name": "User One",
      "preferred_username": "user1",
      "given_name": "User",
      "family_name": "One",
      "email": "user1@example.com"
    }

---

## 6. Підсумкова таблиця

| Потік | Статус | Примітка |
|-------|--------|----------|
| Authorization Code | OK | code у браузері, token у Postman |
| Implicit | OK | access_token у fragment URL |
| Password | OK | user1, роль app-user |
| Client Credentials | OK | без refresh_token |
| UserInfo (OpenAPI Client) | OK | Swagger UI, 200 OK |

---


## 7. Репозиторій

https://github.com/oracholeg/web_2_lab_4

# Налаштування Keycloak

## 1. Запуск

```bash
docker compose -f docker-compose.keycloak.yml up -d
```

Admin Console: http://localhost:8080 (admin / admin)

## 2. Realm danil

Create realm → danil
 
## 3. Клієнти

### oauth-code-client (Authorization Code)

- Client authentication: ON
- Standard flow: ON
- Valid redirect URIs: http://localhost:8080/*
- Web origins: http://localhost:8081
- PKCE: вимкнено

### oauth-implicit-client (Implicit)

- Client authentication: OFF
- Implicit flow: ON
- Valid redirect URIs: http://localhost:8080/*

### oauth-password-client (Password)

- Client authentication: ON
- Direct access grants: ON
- Web origins: http://localhost:8081

### oauth-service-client (Client Credentials)

- Client authentication: ON
- Service accounts roles: ON

### nest-app

- Bearer-only
- Client roles: admin, user

## 4. Composite roles

Realm role app-admin → Action → Add associated roles → nest-app → admin  
Realm role app-user → Action → Add associated roles → nest-app → user

## 5. Групи

- developers: user1, user3
- managers: user2

## 6. Користувачі

| User  | Password    | Roles              | Group      |
|-------|-------------|--------------------|------------|
| user1 | password123 | app-user           | developers |
| user2 | password123 | app-admin          | managers   |
| user3 | password123 | app-user, app-admin| developers |

Для кожного користувача заповнити Email, First name, Last name.  
Credentials → Set password, Temporary: OFF.

Role mapping → Assign role → app-user / app-admin.

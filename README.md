# Лабораторна робота №4. OAuth 2.0 / Keycloak

Realm: danil

## Запуск

```bash
docker compose -f docker-compose.keycloak.yml up -d
docker compose -f docker-compose.swagger.yml up -d
```

Keycloak: http://localhost:8080  
Swagger UI: http://localhost:8081

## Файли
 
- oauth-openapi.yaml — OpenAPI 3
- oauth-test.md — звіт
- KEYCLOAK-SETUP.md — налаштування Keycloak
- postman/ — колекція для тестів

Методичка: https://github.com/lisnayk/backend-examples/blob/master/06-oauth-server/Readme.md

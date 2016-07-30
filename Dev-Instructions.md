# Welcome to the rowcord wiki!

Instructions to get your dev environment running are found here.

## Stuff to install

1. Java 8
    1. Using Java8 u71
2. Gradle 2.10+
    1. Using 2.14
3. Postgres 9.4+
    1. Using 9.6 Beta 3
4. IntelliJ 15+ (optional)
    1. Using IntelliJ 16.1
5. [Swagger Editor](https://github.com/jiaweizhang/swagger-editor) (local)
    1. `npm install`
    2. `npm start`
    3. [http://localhost:8081](http://localhost:8081)

## Database setup

1. Create database `test` with user `postgres` (password `password`) (Swagger endpoint coming soon)
2. Hit the `/api/admin/dbup` endpoint to upgrade (Swagger endpoint coming soon)
3. Hit the `/api/admin/dbdown` endpoint to downgrade (wipe) (Swagger endpoint coming soon)

## Testing

1. Run Unit Tests
2. Run Integration Tests (coming soon)
3. Manual endpoint testing using Swagger Editor
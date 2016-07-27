# Welcome to the rowcord wiki!

Instructions to get your dev environment running are found here.

## Stuff to install

1. Java 8
2. Gradle 2.10+
3. Postgres 9.4+
4. IntelliJ 16 (optional)
5. [Swagger Editor](http://swagger.io/swagger-editor/) (local)
    1. Go into `server.js` to change the port from the default `8080` (Java Spring conflict) to `8081`

## Database setup

1. Create database `test` with user `postgres` (password `password`)
2. Hit the `/api/admin/dbup` endpoint to upgrade (Swagger endpoint coming soon)
3. Hit the `/api/admin/dbdown` endpoint to downgrade (wipe) (Swagger endpoint coming soon)

## Testing

1. Run Unit Tests
2. Run Integration Tests (coming soon)
3. Manual endpoint testing using Swagger
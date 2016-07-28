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
5. [Swagger Editor](http://swagger.io/swagger-editor/) (local)
    1. Go into `server.js` to change the port from the default `8080` (Java Spring conflict) to `8081`

## Database setup

1. Create database `test` with user `postgres` (password `password`) (Swagger endpoint coming soon)
2. Hit the `/api/admin/dbup` endpoint to upgrade (Swagger UI endpoint exists)
3. Hit the `/api/admin/dbdown` endpoint to downgrade (wipe) (Swagger UI endpoint exists)

## Testing

1. Run Unit Tests
2. Run Integration Tests (coming soon)
3. Manual endpoint testing using Swagger Editor
4. Manual endpoint testing using Swagger UI 
    1. Run the Application
    2. http://localhost:8080/swagger-ui.html
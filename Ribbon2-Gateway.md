## General

Gateway module serves as frontend for REST API methods. It also perform authentication of requests and calls underlying modules during request. Users, their passwords and groups contains in gateway db. 

Gateway by now is only central node for messages.

## Configuration

Example:
```java
{
    "http": {
        "port": 9000,
        "url": "http://localhost:9000",
        "authType": "HEADER",
        "authTokenName": "x-ribbon2-auth",
        "authTokenSecret": "d1d97a4a-00af-454a-bd9a-b617d3297ceb",
        "authTokenValidDays": 30
    },
    "db": {
        "jdbcUrl": "jdbc:postgresql://localhost:5432/ribbon2-gateway",
        "driver": "org.postgresql.ds.PGSimpleDataSource",
        "username": "ribbon2",
        "password": "ribbon2"
    }
}
```

By now each param is required.

List of params:
 - `http.port` - port for HTTP server (can be overridden by `HTTP_PORT` env variable);
 - `http.url` - url of this server from outside (not used, can be overridden by `HTTP_URL` env variable);
 - `http.authType` - type of auth for request. By now only `HEADER` supported (can be overridden by `HTTP_AUTH_TYPE` env variable);
 - `http.authTokenName` - name of the auth header (can be overridden by `HTTP_AUTH_TOKEN_NAME` env variable);
 - `http.authTokenSecret` - secret for signing JWT token (can be overridden by `HTTP_AUTH_TOKEN_SECRET` env variable);
 - `http.authTokenValidDays` - default validity period of token in days (can be overridden by `HTTP_AUTH_TOKEN_VALID_DAYS` env variable);
 - `db.*` - self-explainatory database settings. Settings can be overridden by following variables: `DB_JDBC_URL`, `DB_USERNAME` and `DB_PASSWORD`;

## Startup

Gateway can be started like normal Java application or in Docker image. Project contains ready-to-use Dockerfile.

During startup gateway will create two users (`root` and `user`) and two groups (`Admins` and `Users`). By default password for new users equals their login. For each new user and group notification will be released in bus.

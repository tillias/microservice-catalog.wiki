It is possible to import microservice and it's dependencies programmatically using API

You must have "ROLE_IMPORT" authority to perform such an import.

1. Send authentication request:
```
curl --location --request POST 'http://localhost:8080/api/authenticate' \
--header 'Content-Type: application/json' \
--data-raw '{"username":"import","password":"import","rememberMe":false}'
```

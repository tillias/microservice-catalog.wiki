It is possible to import microservice and it's dependencies programmatically using special API

You must have "ROLE_IMPORT" authority to perform such an import.

1. Send authentication request and acquire Bearer:
```
curl --location --request POST 'http://localhost:8080/api/authenticate' \
--header 'Content-Type: application/json' \
--data-raw '{"username":"import","password":"import","rememberMe":false}'
```

2. Invoke import:
```
curl --location --request POST 'http://localhost:8080/api/import' \
--header 'Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJpbXBvcnQiLCJhdXRoIjoiUk9MRV9JTVBPUlQiLCJleHAiOjE2MTA4NjYzNDF9.g0RFDcGUvOTSZmnw9B0H1_uqQ5q0_7hKT0evO31kf47bacDKODslxEBn1_hzWs4J9E218_A2qCVvk7KvTUT0sQ' \
--header 'Content-Type: application/json' \
--data-raw '{
  "name": "Import Service 3",
  "dependencies": [
    {
        "name": "Dependent Service 1"
    },
    {
        "name": "Dependent Service 2"
    }
  ]
}'
```

Following data structure is expected as import descriptor:
```
{
    "name": "Import Service 3",
    "description": "Default description because nothing was provided during import",
    "imageUrl": "IMPORT_IMAGE",
    "apiUrl": "IMPORT_API_URL",
    "gitUrl": "IMPORT_GIT_URL",
    "ciUrl": "IMPORT_CI_URL",
    "team": "IMPORT_CI_URL",
    "dependencies": [
      {
          "name": "Dependent Service 1"
      },
      {
          "name": "Dependent Service 2"
      }
}
```

Dependencies can contain the same fields as parent microservice (except own dependencies, will be ignored) or you can completely omit them if you only want to import microservice.

Only **name** field is mandatory, if others not specified "IMPORT_*" text will be used and you can later change them using UI.

If status object, team object is already present, those will be reused. If not, these will be created automatically with "IMPORT_*" name and you can change this using UI after import is finished.

If dependent microservice not present in data storage, those will be created automatically and linked against source microservice.
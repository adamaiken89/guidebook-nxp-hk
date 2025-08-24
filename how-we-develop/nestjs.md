# NestJS <!-- omit in toc -->

## OpenAPI specification

1. Remote schema

   https://{DOMAIN}/api-json (Swagger json)
   https://{DOMAIN}/api (Swagger Documentation)

2. Generate locally

   ```bash
   yarn generate:openapi
   ```

   A JSON file will be generated in `openapi/swagger.spec.json`

## Naming convention

- All modules are in plural form
- Except `src/migrations`, all file names should be lowercase with `-` as the delimiter between words
- All entities should be in singular form and placed under `entities` folders
- Due to TypeORM conventions, file names in `src/migrations` are `{TIMESTAMP}-{MigrationName}`, where `MigrationName` is PascalCase

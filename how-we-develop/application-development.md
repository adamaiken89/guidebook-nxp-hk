# Application development <!-- omit in toc -->

Table of contents

- [Data security](#data-security)
- [Interfaces](#interfaces)
  - [Request](#request)
  - [Response](#response)
  - [Style](#style)
- [Database](#database)
  - [Transaction](#transaction)
  - [TypeORM](#typeorm)
- [Quality assurance](#quality-assurance)
- [Pull request and code review](#pull-request-and-code-review)
- [Refactoring](#refactoring)
- [Reference](#reference)

## Data security

- Always validate inputs (sanitization)
  - Wrong interfaces can crash the app and introduce unexpected bugs
- Check all ID references carefully
  - Is the ID the expected type? (integer vs UUID)
  - Does the ID actually exist?
  - Does the ID belong to the same module?

## Interfaces

API interfaces are very important

- Clean
- Unsurprising
  - Uniform interfaces
- Focused
  - Group resources
  - Avoid sending random fields without scoping

### Request

1. Set default values if necessary

2. Standardize the way to use `header`, `param`, `query`, and `body`

  For example:

  ```bash
  POST https://qualitycontrol.nexplore.com/projects/PROJECT-ID?notifyUsers=true

  Authorization: Bearer TOKEN

  {
    "name": "project name",
    "code": "code",
    "participants": ["adam", "benny", "carlos", ...]
  }
  ```

  Replace PROJECT-ID and TOKEN with your own values

- `header` = General settings on that domain (e.g. `Authorization`)
- `param` = Identifier of resource (e.g. `projectId`)
- `query` = Non-core features (e.g. `notifyUsers`)
- `body` = Persistent data

### Response

1. Categorize user errors correctly (4xx status code). It reduces user friction.

- Data input errors
- Unauthorized action
- Unauthenticated

1. Categorize system errors correctly (5xx status code). It helps with setting alerts

- Database queries
- Connection errors
- Business logic

### Style

REST is NOT necessary

- However, we should apply some of the constraints to make our API style consistent
- For more information, see [REST API](../what-we-share/rest-api.md)

- If using REST, PUT is often simpler to implement than PATCH

## Database

- Review your database table structure, indexing, and queries carefully. For more information, see [Database Design](database-design.md)

### Transaction

Make sure changes from multiple SQL queries are applied atomically and roll back the changes if any errors occur

- Should ONLY be used when modifying data

- Avoid fetching data inside a transaction
- Avoid making external actions inside a transaction, such as:
  - Sending emails
  - Sending messages to a service bus
  - Making remote API calls

### TypeORM

- Avoid using `orWhere` unless absolutely necessary (it often requires brackets)
- Minimize the use of brackets in queries
- Use `andWhere` or `orWhere` only if the conditions are optional

  ```typescript
  const photosRepo = getRepository(Photo);
  let getPhotosQuery = photosRepo
     .createQueryBuilder('p')
     .where('p.projectId = :projectId', { projectId });

  // Correct use
  if (startDate) {
     getPhotosQuery = getPhotosQuery.andWhere('p.startDate >= :startDate', { startDate });
  }

  const photos = await getPhotosQuery.getMany();
  ```

- `Promise.all` [does not work well](https://github.com/medusajs/medusa/issues/5529) with `transaction`

## Quality assurance

- **Unit tests** are helpful. For more information, see [Developer Testing](dev-testing.md)
- **Integration tests** can expose a lot of issues
- **Smoke tests** can ensure the system is working in a timely manner

## Pull request and code review

- Discover something you do not know
- Audit the change of code

## Refactoring

Be aware of code smell

- Make code more manageable and easier to write and understand
- Tools are available; for more information, see [SonarQube for IDE](../what-we-use/sonarqube.md)

## Reference

- [Refactoring Guru](https://refactoring.guru)
- [Refactoring](https://martinfowler.com/books/refactoring.html)
- [Tidy First?](https://www.oreilly.com/library/view/tidy-first/9781098151232)

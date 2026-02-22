# Schema-first API design <!-- omit in toc -->

Table of contents

- [Problem statement](#problem-statement)
- [Unblock downstream teams](#unblock-downstream-teams)
- [Task separation on backend (for big tasks)](#task-separation-on-backend-for-big-tasks)
- [When to be ready](#when-to-be-ready)
- [Facilitator](#facilitator)
- [Challenges](#challenges)
- [Further discussion](#further-discussion)
- [Reference](#reference)

## Problem statement

Some teams are more critical than the other teams to affect the overall delivery schedule

```mermaid
graph LR
    infra[Infrastructure Team]
    back[Backend Teams]
    front[Frontend Teams]
    qa[QA Team]

    infra --blocks--> back
    back --blocks--> front
    back & front --blocks--> qa
```

## Unblock downstream teams

- For backend teams, the API is the final product
- For DevOps teams, always work on the sandbox first; after the change is verified, roll out to other environments ([Infrastructure as product](https://www.thoughtworks.com/insights/articles/infrastructure-as-product))
- To shorten the lifecycle, we provide mock APIs with agreed interfaces
- Teams can work on the expected deliveries together

## Task separation on backend (for big tasks)

One story can be split into these types of tasks:

1. Mock APIs
   - New APIs added
   - Interfaces agreed
2. DB
   - How fields changed
   - What indices were added
   - What constraints were applied
3. Business logic
   - Change existing business logic or replace mock implementation on mock APIs
4. Producer logic
   - Change existing business logic or replace mock implementation on producer
5. Consumer logic
   - Change existing business logic or replace mock implementation on consumer

## When to be ready

Before the sprint starts

## Facilitator

- Change of API interfaces
  - [Swagger module](https://docs.nestjs.com/openapi/introduction) in NestJS can generate OpenAPI 3.0 in JSON
    - A script can generate the latest OpenAPI 3.0 when a new commit is created locally
- Change of database structures
  - [mermerd](https://github.com/KarnerTh/mermerd) runs daily to generate the latest schema and open a pull request

## Challenges

- Cannot guarantee the mock interfaces the same to the final products
  - Uncertainties on wrong work
- Overlook some tasks
  - Mock APIs cannot reflect all the interactions
- Introduce more communication overhead
- Be adaptive to change
  - Maintain the same style
  - Adhere to the industrial standards

## Further discussion

- [Automate API deployments with APIOps](https://learn.microsoft.com/en-us/azure/architecture/example-scenario/devops/automated-api-deployments-apiops)

## Reference

- [Designing APIs with Swagger and OpenAPI](https://www.manning.com/books/designing-apis-with-swagger-and-openapi)
- [OpenAPI Initiative](https://www.openapis.org)

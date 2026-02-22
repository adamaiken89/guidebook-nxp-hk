# Developer testing (2) – Strategies <!-- omit in toc -->

Table of contents

- [The objective of writing test cases](#the-objective-of-writing-test-cases)
- [The bottom line](#the-bottom-line)
- [Simulating behaviours and practical definition](#simulating-behaviours-and-practical-definition)
- [Test strategies](#test-strategies)
  - [Developer – unit test](#developer--unit-test)
  - [Developer – integration test](#developer--integration-test)
  - [Functional – smoke test](#functional--smoke-test)
  - [Acceptance – end-to-end test](#acceptance--end-to-end-test)
- [Reference](#reference)

## The objective of writing test cases

Verify things working as `EXPECTED`

## The bottom line

- Verify things through output
- Avoid testing any internal structures or workings
  - Test with mocking for non-configurations (No good, consider STUB)
  - Test the data by accessing into database or cache directly (No good, please review your interfaces)

## Simulating behaviours and practical definition

- Stub
  - return the prepared result without running the business logic
- Mock
  - Returns the prepared result AND assert the targeted INPUTS (maybe also the number of times it has called) without running the business logic
- Spy
  - Keep as how it works but asset the targeted inputs (maybe also the number of times it has called)

- Quick Check
  - [Mocks aren't stubs](https://martinfowler.com/articles/mocksArentStubs.html)
  - [Best practices for spies, stubs and mocks in Sinon.js](https://semaphoreci.com/community/tutorials/best-practices-for-spies-stubs-and-mocks-in-sinon-js)

## Test strategies

### Developer – unit test

- `When` test against the pure functions
- `Verify` the output, period
- Give you `confidence` on business logic
- Tools: Jest

### Developer – integration test

(1)

- `When` test against the APIs
- `Verify` the output and sometimes the cache hit
- DO NOT mock ANY implementations other than configurations. if needed, DO NOT WRITE
- Give you `confidence` on part of business logic, database query, cache
- Tools: Jest, Supertest

(2)

- `When` test against the functions that are NOT exposed to APIs, e.g. background jobs
- `Verify` the output and sometimes the cache hit
- Avoid mocking the implementations
- Give you `confidence` on part of business logic, database query, cache
- Tools: Jest

### Functional – smoke test

- `When` test against the client
- `Verify` UI display with minimal interaction
- Gives confidence in part of business logic, database query, and cache
- Tools: Playwright

### Acceptance – end-to-end test

- `When` test against the client
- `Verify` UI with real user stories
- Gives confidence in business logic, database query, cache, and usability
- These are disposable tests; QA engineers review them regularly and decide if better ones are needed
- Tools: Playwright

## Reference

- [Unit Testing Principles, Practices, and Patterns](https://www.manning.com/books/unit-testing)
- [Test your microservices](https://loopback.io/doc/en/lb4/Testing-your-application.html)

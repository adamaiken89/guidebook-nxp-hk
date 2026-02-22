# Naming <!-- omit in toc -->

Table of contents

- [Introduction](#introduction)
- [Variables](#variables)
- [Functions](#functions)
  - [Interact with databases and cache](#interact-with-databases--cache)
  - [Transform data from record](#transform-data-from-record)
  - [Fetch records from list](#fetch-records-from-list)
  - [Async job creation](#async-job-creation)
  - [Validation](#validation)
- [Reference](#reference)

## Introduction

- Naming is a well-known hard topic in computer science. These recommendations are based on experience and inspired by Ruby on Rails conventions
  > There are only two hard things in Computer Science: cache invalidation and naming things. — Phil Karlton
- Always name fields within local scope; do not refer to the original argument names
- Avoid using `type` because it is a reserved concept in TypeScript
- Assume the variable is `data`

## Variables

- Before validation: `rawData`
- After validation: `data`
- After update: `newData`
- Comparison from logs: `newData` and `originalData`

## Functions

### Interact with databases / cache

- `findSomething`
- `deleteSomething`
- `updateSomething`
- `createSomething`

Common confusion:

- `get` vs `fetch` vs `find`

### Transform data from record

- `transformSomething`

### Fetch records from list

- `fetchSomething`

### Async job creation

- `doSomethingLater`

### Validation

- `throwInvalidData()` if throws `error`
- `validateData` if returns `true / false`

## Reference

- [Two hard things](https://martinfowler.com/bliki/TwoHardThings.html)
- [Linguistic anti-patterns](https://www.linguistic-antipatterns.com/?tab=%22Confusable-methods%22)

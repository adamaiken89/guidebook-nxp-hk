# REST API design <!-- omit in toc -->

Table of contents

- [Concepts](#concepts)
  - [Six constraints](#six-constraints)
- [Interfaces of REST API](#interfaces-of-rest-api)
  - [Input](#input)
    - [Non-REST](#non-rest)
    - [REST (1)](#rest-1)
    - [REST (2)](#rest-2)
    - [HTTP verbs](#http-verbs)
  - [Output](#output)
    - [Status code](#status-code)
    - [Examples](#examples)
- [Discussion (1)](#discussion-1)
  - [All actions with side effect target one resource at one call. WHY???](#all-actions-with-side-effect-target-one-resource-at-one-call-why)
  - [Is it possible to handle multiple different resources / same resource with different types at one call?](#is-it-possible-to-handle-multiple-different-resources--same-resource-with-different-types-at-one-call)
  - [If supporting multiple resources in a single call, think about -](#if-supporting-multiple-resources-in-a-single-call-think-about--)
- [Standard \& Framework](#standard--framework)
  - [Richardson Maturity Model](#richardson-maturity-model)
  - [JSON::API](#jsonapi)
- [Discussion (2)](#discussion-2)
  - [Singular resource vs Plural resource(s)?](#singular-resource-vs-plural-resources)
  - [How to configure different shape of the output?](#how-to-configure-different-shape-of-the-output)
  - [How to add some additional checking?](#how-to-add-some-additional-checking)
- [Issues on REST](#issues-on-rest)
  - [If working for multiple resources](#if-working-for-multiple-resources)
  - [Hard to describe some endpoints accurately through REST](#hard-to-describe-some-endpoints-accurately-through-rest)
  - [Very hard to describe non-data status change](#very-hard-to-describe-non-data-status-change)
  - [Filtering collection data can be very hard](#filtering-collection-data-can-be-very-hard)
- [Reference](#reference)
- [Further Reading](#further-reading)

## Concepts

- [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) = Representational State Transfer

- Safe API

### Six constraints

- Uniform interface
- Client-server
- Stateless
- Cache-able
- Layered system
- Code on demand (optional)

## Interfaces of REST API

### Input

- Resource must be noun, no verbs in URI

#### Non-REST

- `GET https://api.control.nexplore.com/core/ + getEntity/:id`
- HTTP Verb: (no use)
- URI: (directory) + action + resource + identifier

#### REST (1)

- `GET https://api.control.nexplore.com/core/ + entities/:id`
- HTTP Verb: action
- URI: (directory) + resource + identifier

#### REST (2)

- `GET https://api.control.nexplore.com/core/ + entities`
- HTTP Verb: action
- URI: (directory) + resource (collection)

#### HTTP verbs

- Only use the following

- Create: Post
- Retrieve: Get
- Remove: Delete
- Replace: Put
- Partial Update: Patch

### Output

#### Status code

- Create: 201
- Retrieve: 200
- Remove: 204
- Replace: 200
- Partial Update: 200
- (Async task): 202
- (User Errors): 4XX
- (System Errors): 5XX

#### Examples

- Retrieve one: `GET /entities/:id`
- Retrieve all: `GET /entities`
- Create: `POST /entities`
- Update/Replace: `PATCH or PUT /entities/:id`
- Remove: `DELETE /entities/:id`

## Discussion (1)

### All actions with side effect target one resource at one call. WHY???

### Is it possible to handle multiple different resources / same resource with different types at one call?

- mPOST?
- mGET?
- mPUT?

### If supporting multiple resources in a single call, think about

- How to manage transactions when more than one resource is involved?
- How to manage failures? (rollback / atomic / best effort)

## Standard and framework

### [Richardson Maturity Model](https://martinfowler.com/articles/richardsonMaturityModel.html)

- Level 0 – None
- Level 1 – Resources
- Level 2 – HTTP verbs
- Level 3 – Hypermedia controls

### [JSON:API](https://jsonapi.org)

- A complete specification for implementing REST API at Level 3

## Discussion (2)

### Singular resource vs plural resource(s)?

- De facto standard: plural (but opinionated)

### How to configure different shape of the output?

- Use query parameters for additional options

### How to add some additional checking?

- Put that information in headers?

## Issues on REST

### If working for multiple resources

- How to make it transactional?

### Hard to describe some endpoints accurately through REST

- Too few operations (verbs) allowed

  e.g. upload, send, deliver

### Very hard to describe non-data status change

- lock / unlock / approved?

### Filtering collection data can be very hard

- Query parameters are string-based and hard to type

  e.g. null vs 'null' vs undefined vs '' (empty string)

  → Consider GraphQL

## Reference

- [API Design Patterns](https://www.manning.com/books/api-design-patterns)
- [Web API的设计与开发 (Chinese)](https://book.douban.com/subject/27054104) or [Web API: The Good Parts (Japanese)](https://www.amazon.co.jp/Web-API-Parts-%E6%B0%B4%E9%87%8E-%E8%B2%B4%E6%98%8E/dp/4873116864)
- [REST API Tutorial](https://restfulapi.net)
- [Dissertation – Architectural Styles and the Design of Network-based Software Architectures](https://ics.uci.edu/~fielding/pubs/dissertation/fielding_dissertation.pdf)

## Further reading

- [Architectural Styles and the Design of Network-based Software Architectures – Roy Fielding](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm)

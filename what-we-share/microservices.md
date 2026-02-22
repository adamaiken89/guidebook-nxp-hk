# Microservices <!-- omit in toc -->

Table of contents

- [Unpopular opinion](#unpopular-opinion)
- [Introduction](#introduction)
- [~~Buzzwords~~ Characteristics](#buzzwords-characteristics)
- [Relationship with software-oriented architecture](#relationship-with-software-oriented-architecture)
- [Comparison](#comparison)
- [Beauty and ugly](#beauty-and-ugly)
- [Service boundary](#service-boundary)
  - [Coupling](#coupling)
- [Communication protocols](#communication-protocols)
  - [Ideally](#ideally)
  - [Choices](#choices)
- [Reference](#reference)

## Unpopular opinion

Start with a monolith unless you are certain you have enough engineers and [C10k](https://en.wikipedia.org/wiki/C10k_problem) traffic at launch

## Introduction

- **Service** – An application that processes and returns information to another application
- **Microservices** – Independently deployable services (by boundary)

## ~~Buzzwords~~ Characteristics

- Business domain - focus on one business function
- Own state - the state can only _manipulate_ by itself
- Size - meaningless
- Flexibility / Alignment of Architecture & Organization - reduce Work Friction

## Relationship with software-oriented architecture

- The alternative to monolithic architecture
- Multiple services vs big-bang service
- Microservices are a set of opinionated practices for doing SOA well

## Comparison

- Monolith
  - Big bang (can be bad)
  - Modular monolith
- SOA
  - Distributed monolith (bad)
  - Microservices

## Beauty and ugly

- Clear boundary

  - ✓ Mature production that fits scaling and organisation needs
  - ✗ Startup / MVP / new projects

- More services
  - ✓ Large teams – autonomous teams can work in parallel
  - ✗ Small teams – same work repeated across services

## Service boundary

- Defining service boundaries is very hard
- It requires a lot of business validation to find the right one
- Do not strive for a clear boundary first
- Always strive for a clear nature at each level

### Coupling

- Domain coupling (lowest)
  - Consume functionality from another independent service
- Pass-through coupling
  - Consume functionality from another service via an intermediate service
- Common coupling
  - Shared data (e.g. flipping global state)
- Content coupling (highest)
  - Shared business logic

## Communication protocols

### Ideally

- Make backward compatibility
- Explicit interface
- Technology neutral
- Simple
- No details leaked

### Choices

- Remote procedural calls
  - SOAP
  - gRPC
- REST
  - Richardson Maturity Model Level 2
  - JSON:API → HATEOAS? → Too much?
- GraphQL
- Message broker
  - Webhook?

## Reference

- [Fallacies of distributed computing](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing)
- [Building Microservices](https://www.oreilly.com/library/view/building-microservices-2nd/9781492034018)

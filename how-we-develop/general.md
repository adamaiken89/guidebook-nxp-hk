# General <!-- omit in toc -->

## Philosophy

### [Boy/Girl-scout Engineer](https://www.stepsize.com/blog/how-to-be-an-effective-boy-girl-scout-engineer)

`Always leave the code better than you found it`

You should consider tidying up the code at the same time you submit a change.

For example:

- Extract constants
- Extract enums
- Name complicated anonymous functions
- Leave application logs where useful
- Tidy up the content of application logs

### Deliver your change with quality and confidence

`Write more pure functions and automated tests`

- `functions` expect that inputs and outputs are always present
- `pure` describes a function that does not change non-outputs. In JS/TS, be aware of `Promise`, `async/await`, reading current time, or generating random values

### Development methodology

We follow [Scrum](scrum.md) with a [lean](../what-we-share/lean.md) mindset

### Development flow

```mermaid
stateDiagram-v2

  state "To Do" as ToDo
  state "In Progress" as InProgress
  state "Ready for Review" as ReadyForReview
  state "In Dev Environment" as ToDev
  state "QA Testing" as QATesting
  state "Release Ready" as ReleaseReady
  state "In UAT Environment" as ToUAT
  state "Done" as Done

  classDef dev fill:blue
  classDef qa fill:orange,color:black
  classDef pl fill:purple

  [*] --> ToDo: (sprint) starts
  ToDo --> InProgress: (dev) starts
  InProgress --> ReadyForReview: (dev) submit<br />change
  ReadyForReview --> ToDev: (dev) approve change<br />& deploy
  ReadyForReview --> InProgress: (dev) reject

  ToDev --> QATesting: (qa) start<br />testing
  QATesting --> ReleaseReady: (qa) verify<br />the work
  QATesting --> InProgress: (qa) discover<br />defects

  ReleaseReady --> ToUAT: (dev) deploy
  ToUAT --> Done: (owner) sign off<br />& (dev) deploy
  Done --> [*]

  note right of ToDev
    Developer in blue
    QA in orange
    Product Lead & Developer in purple
  end note

  class ToDo dev
  class InProgress dev
  class ReadyForReview dev
  class ToDev dev
  class QATesting qa
  class ReleaseReady qa
  class ToUAT dev
  class Done pl

  class Dev dev
  class Qa qa
  class Pl pl
```

## Resources

- [Functional-light JavaScript](https://github.com/getify/Functional-Light-JS)
- [You Don't Know JS](https://github.com/getify/You-Dont-Know-JS)
- [O'Reilly for Public Libraries](https://www.hkpl.gov.hk/tc/e-resources/e-books/disclaimer/180265/o-reilly-for-public-libraries)

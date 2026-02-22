# Tacit programming / point-free style <!-- omit in toc -->

## Introduction

- Functional Light JavaScript

  > A popular style in the FP world that reduces visual clutter by removing unnecessary parameter–argument mapping

- Point = argument
- Point-free = using a function without explicit arguments (e.g. one argument consumed through a functional chain)

## A simple example

```typescript
const sumOfValues = sum(
  values.filter(isEven).map(divideByTwo).map(incrementByThree),
);
```

```typescript
// General functions
const isCertainMultiples = (value: number, mod: number) => value % mod === 0;
const divideBy = (value: number, divider: number) => value / divider;
const increment = (value: number, incrementValue: number) =>
  value + incrementValue;
```

```typescript
// Currying and name it
import * as R from "ramda";

const curriedIsCertainMultiples = R.curry(isCertainMultiples);
const curriedDivideBy = R.curry(divideBy);
const curriedIncrement = R.curry(increment);

const isEven = curriedIsCertainMultiples(2);
const divideByTwo = curriedDivideBy(2);
const incrementByThree = curriedIncrement(3);
```

## Reference

- [Tacit programming – Wikipedia](https://en.wikipedia.org/wiki/Tacit_programming)
- [Tacit programming – APL Wiki](https://aplwiki.com/wiki/Tacit_programming)
- [What are advantages and disadvantages of point-free style in functional programming?](https://stackoverflow.com/questions/5671271/what-are-advantages-and-disadvantages-of-point-free-style-in-functional-progra)

# Type systems <!-- omit in toc -->

Table of contents

- [Categories of type systems](#categories-of-type-systems)
- [Specify the return type when](#specify-the-return-type-when)
- [When to bypass typing](#when-to-bypass-typing)
- [Tips](#tips)
- [Reference](#reference)

## Categories of type systems

- Structural typing
- Nominal typing
- Duck typing

## Specify the return type when

- Write a library
- Have more than one `return`
- Be very slow on TS compilation level
- Expose a OpenAPI response with recursive nature
- Check the video for [Don't use return types](https://www.totaltypescript.com/tips/dont-use-return-types-unless) by Matt Pocock

## When to bypass typing

1. The original type is `unknown`

   1. It is very `complex`
   2. You are 100% sure about the structure

2. The input of test cases and
   1. It is very complex
   2. The other attributes are `irrelevant` to the output

## Tips

1. Be permissive to use `unknown` + `type guard` rather than `any` / type assertion

2. Avoid using type assertion in production code (test files are fine)

3. Avoid using `Pick` or `Omit`. You might be tempted to use class functions that might not work

4. Prefer generics rather than type annotation

5. Prefer type inference rather than type annotation, if not `any`

6. Narrow down the scope by type annotation, e.g. tuple, or value collections

7. Discriminated Union Types

   - Make use of an additional property to match `struct`
   - `kind` is a popular attribute name

8. Align types at runtime by validation

   - Receive data from interfaces
   - Fetch data from remote call
   - Fetch data from database

9. Use JavaScript Feature to differentiate objects / `structs`

   - `isInstanceof` for class naming
   - `typeOf` for primitive types

10. Use branded types to differentiate classes with same attributes (nominal types)

11. Prefer Pattern Matching rather than Index Signature

12. Avoid using `!`

13. Inlay Hints is a great feature in VS Code. It can show the types inferred. Check [VS Code Settings](../what-we-use/vs-code.md#settings)

## Reference

- [Typescript Cookbook](https://www.oreilly.com/library/view/typescript-cookbook/9781098136642)
- [Programming with Types](https://www.manning.com/books/programming-with-types)

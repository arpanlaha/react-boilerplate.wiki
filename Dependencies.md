# Dependencies

The following dependencies are introduced by writing in TypeScript:

## `typescript`

TypeScript itself is required in order to compile down to JavaScript at runtime.

## `@types`

One of the downsides to developing in TypeScript is relying on packages to ship with type definitions. Usually, type definitions are only included if a package is itself written in TypeScript (`next` and `redux` are examples of JavaScript libraries that ship with type). To circumvent this, the [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) monorepo maintains a massive collection of types for most popular libraries that are maintained by the open-source community and follow the naming convention `@types/<package-name>`. The following dependencies are required due to their corresponding packages not shipping with types:

- `@types/node`
- `@types/react`
- `@types/react-redux`

In the case of dependencies that neither ship with types or have a corresponding `@types` package, you must either ignore TypeScript errors by placing a comment with the `@ts-ignore` tag above the import declaration, or define the types yourself. In this boilerplate's case, `next-page-transitions` falls into this category, so errors are circumvented as follows:

```ts
// @ts-ignore
import { PageTransition } from "next-page-transitions";
```

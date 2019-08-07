The following dependencies are introduced by writing in TypeScript:

## `typescript`

TypeScript itself is required in order to compile down to JavaScript at runtime.

## `@types`

One of the downsides to developing in TypeScript is relying on packages to ship with type definitions (usually in an `index.d.ts` file). Usually, type definitions are only included if a package is itself written in TypeScript ([Next](https://github.com/zeit/next.js/tree/canary/packages/next/types) and [Redux](https://github.com/reduxjs/redux/blob/master/index.d.ts) are examples of JavaScript libraries that ship with type definitions). To circumvent this, the [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) monorepo maintains a massive collection of types for most popular libraries that are maintained by the open-source community and follow the naming convention `@types/<package-name>`. The following dependencies are required due to their corresponding packages not shipping with types:

- `@types/node`
- `@types/react`
- `@types/react-redux`

However, as `@types` packages may not be at the same level of quality or correctness as types shipped directly with the packages themselves and may also be slower to update if type definitions in the main library change, you should be a bit wary when using them.

In the case of dependencies that neither ship with types or have a corresponding `@types` package, you must either ignore TypeScript errors by placing a comment with the `@ts-ignore` tag above the import declaration, or define the types yourself. In this boilerplate's case, `next-page-transitions` falls into this category, so errors are circumvented as follows:

```ts
// @ts-ignore
import { PageTransition } from "next-page-transitions";
```

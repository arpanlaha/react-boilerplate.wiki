# Types

As this boilerplate operates in `strict` mode by default, types are required to be fed into components for custom props or state, and all function return types must be specified. Oftentimes, a type you want to use will fall into one of three categories:

- A base TypeScript type (`string`, `boolean`, `Error`) - primitives will be lowercase while objects will be uppercase.
- A package type (`Component`, `Store`) - sometimes, these are intuitive; however other times you may need to do some digging to find the type you need. Oftentimes, looking at the structure of types you're already using (right click + "Go to definition" or "Peek definition" in VSCode) will tell you the type you need to use.
- A type that doesn't exist - in this case, you'll need to define the type yourself. This will most often happen when specifying custom component state or props.

## Creating types

When you want to define a type, create an `interface` with properties corresponding to the structure you want. For example, `Head` has optional props for `title`, `description`, and `keywords`, so we define `HeadProps` and `Head` as follows:

```ts
interface HeadProps extends Props<Component> {
  title?: string;
  description?: string;
  keywords?: string;
}

class Head extends Component<HeadProps> {...}
```

`HeadProps` extends `Props<Component>`, which is JavaScript's version of class inheritance that also holds for TypeScript interfaces. Additionally, as all the props are optional, they are marked by a question mark after their corresponding keys.

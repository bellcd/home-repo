# TypeScript

General style rules in [JAVASCRIPT.md](JAVASCRIPT.md) also apply to TypeScript files.

- Never use `as` casts. Create a Zod schema (named with a `z` prefix) and runtime-parse instead. `as const` is fine: it narrows a literal, and there is nothing to parse.
- Avoid `any`. When other code presents values typed as `any`, Zod-parse them at the boundary layer to get a proper type.
- When a TypeScript type is needed from a Zod schema, infer it on the immediate next line:

  ```ts
  const zUser = z.object({ name: z.string() });
  type User = z.infer<typeof zUser>;
  ```

- Never reach for a type by indexed access, e.g. `SubscriptionStatus['type']` or `ReturnType<typeof f>['items'][number]`. Use the named type, and export it only if another module imports it. Or inline it if it fits on a line: `'trialing' | 'active'`.
- Only use the `satisfies` keyword when it's actually needed.
- Use `undefined` instead of `null` for app-internal absence. Reserve `null` for boundaries to systems you don't control: E.g. React render returns, DOM/framework API types, external payloads.
- Replace a non-null assertion (`x!`) with a check that throws, or narrow the type so no check is needed. `?.`, a `??` default or a skipping `if` aren't replacements: they turn the case the assertion called impossible into a silent default or skip. In a test, `?.` is fine when the assertion after it fails on `undefined`:

  ```ts
  // Prefer
  const run = runs.get(id);
  if (run === undefined) throw new Error(`No run ${id}`);
  // Over
  const cost = runs.get(id)?.cost ?? 0;
  ```

- Array types: `T[]` is fine for a simple element type (`string[]`, `User[]`). When the element type is more complicated, such as an inline object literal, a union, or a function type, use the `Array<T>` form so the brackets don't trail off the end of a long line. A union or function element type only precedes `[]` in parentheses, since `A | B[]` parses as `A | (B[])`:

  ```ts
  // Prefer
  type Targets = Array<{ value: string; success: string }>;
  type Ids = Array<string | number>;
  type Callbacks = Array<() => void>;
  // Over
  type Targets = { value: string; success: string }[];
  type Ids = (string | number)[];
  type Callbacks = (() => void)[];
  ```

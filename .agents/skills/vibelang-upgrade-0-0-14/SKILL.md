---
name: vibelang-upgrade-0-0-14
description: "Upgrade a project from VibeLang 0.0.13 to 0.0.14 or later: read before changing the `vibelang`, `vibelang-runtime` or `vibelang-vite` version across 0.0.14, and when an upgrade reports `EK0401`, `EK0403` or `TS17019`."
---

# Upgrading VibeLang from 0.0.13 to 0.0.14

0.0.14 is the breaking step. The compiler now tracks many more calls as
throwing, and plain VibeLang code never throws, so code that compiled on
0.0.13 fails in bulk. 0.0.15 adds nothing to this list: the same probe file
reports the same errors on 0.0.14 and 0.0.15, so go straight to the newest.

Expect the size. One 1,400-file codebase had about 4,000 failing sites: 1,175
bare `JSON.stringify` calls, 2,700 bare test assertions, and a few hundred
others.

## What breaks

| Was accepted on 0.0.13 | Now | Code |
|---|---|---|
| A type that ends in `!` after its error slot: `A!E!` | Write `A!E` | `TS17019` |
| `JSON.stringify(x)`, `s.repeat(n)`, `n.toFixed(d)`, `encodeURI(s)`, `encodeURIComponent(s)`, `Uint8Array` base64 and hex methods, `Temporal.*.from` | Throwing calls | `EK0401` in a plain function, `EK0403` in effect code |
| Calls into `effect` and `@effect/platform-*` that can throw: `Redacted.value`, `Effect.runSync`, `Schema.decodeUnknownSync(s)(x)`, `Option.getOrThrow`, `Result.getOrThrow`, anything named `*Unsafe` | Throwing calls | `EK0401`, `EK0403` |
| Assertions from `@effect/vitest` written bare in effect code: `assert.equal(a, b)`, `expect(a).toBe(b)` | Throwing calls | `EK0403`, "An unwrapped call … that may throw" |
| A call whose callback contains one of the above: `xs.map((x) => JSON.stringify(x))` | Reported once, on the outer `xs.map`, not on the inner call | `EK0401`, `EK0403` |
| A function whose contract names its errors, once a call inside it is tracked | The contract no longer holds | `EK9201` |

## The fix for each

| Where | Write |
|---|---|
| Effect code, and the throw should stay a defect as it was | `try orDie(Effect.try(() => call))` |
| Effect code, and the failure should be typed | `try Effect.try({ try: () => call, catch: (cause) => new Failed({ cause }) })` |
| A test assertion | `try Effect.try(() => assert.equal(a, b))` |
| A plain function | A total form: one that returns a fallback where the built-in would throw. Write each once, in a plain function with a JavaScript `try`/`catch`, and call it everywhere. There is no way to keep the throw: make the function `effect` if the failure matters |
| `Effect.runSync(e)` at module level, where `e` cannot fail | A `module` block function marked `/** @throws {never} */` whose parameter is `Effect.Effect<A>`, so an effect that can fail does not typecheck; wrap those in `orDie` first, which is what `runSync` did to them |
| A test that needs a callback to throw | Build the callback in a `module` block: a factory marked `@throws {never}` that returns the throwing function |
| Code a generator writes | Fix the generator, then regenerate. Never the output |

A plain function's `try`/`catch` statement is JavaScript's, and a throwing call
is allowed inside its `try` block. That is how a total form is written
without a `module` block:

```vibe
export function jsonText(value: unknown): string {
  try {
    return JSON.stringify(value)
  } catch {
    return "null"
  }
}
```

## Order of work

1. **Move the three packages together**, pinned exactly: `vibelang`,
   `vibelang-runtime`, `vibelang-vite`. Rename and rebase any package patch,
   since a patch is keyed by version and will not apply.
2. **Fix syntax errors first.** `TS17019` is a parse error, and a file with a
   parse error reports nothing else. Until they are gone the semantic errors
   are hidden.
3. **Fix generators and regenerate** before reading any count.
4. **Build leaves before dependents.** A package whose dependency failed to
   build reports hundreds of `TS2307`, `TS7006` and `TS18046` errors that are
   not real. Ignore every count until the dependencies of that package build.
5. **Fix in rounds.** Typecheck, fix what is reported, typecheck again.
   Dependents show their own errors only after their dependencies pass.

## Scripting it

The compiler reports the line and column where each failing call starts, and
names the callee, so the rewrite can be scripted. What went wrong when it was:

- **`try` is not allowed inside the arrow.** `Effect.try(() => assert.equal(try load(), 1))`
  is `EK0501`. An argument that runs an effect has to be bound first:
  `const loaded = try load()`, then the assertion. Do this by hand, or only
  where the wrapped call is a whole statement. Hoisting out of an object
  literal, an `if` without braces or a conditional expression breaks the
  code, or runs an effect that was conditional.
- **Wrap the outermost call only.** When a reported call sits inside another
  reported call, wrapping both nests a `try` inside an arrow.
- **A statement must not start with `(`.** Writing `(try orDie(…))` on its
  own line after a line with no semicolon makes the previous expression a
  call. At statement position, write `try orDie(…)` with no parentheses.
- **Wrapping loses narrowing.** Inside the arrow, a property or `let` narrowed
  earlier is wide again (`TS2345`, `TS18048`). Bind it to a `const` first.
- **`EK4806` is a warning, not a failure.** `Effect.try(() => …)` reports that
  its failure is `unknown`. It is expected on assertions.
- **Check what a total form changes.** Replacing a throw with a fallback
  changes behaviour in the cases that used to crash. Say so in the change.

## Checking the result

`vibelang --noEmit -p .` on every package, then each package's tests. A
typecheck proves the code compiles, not that a hoisted effect still runs in
the same order or that a fallback is acceptable: read the diff of every
hoist and every total form outside tests.

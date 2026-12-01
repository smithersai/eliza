---
name: elizalang
description: "Declare a plugin's ontology: read before writing or changing a `.eliza` file, before adding an action to a plugin, and when `pnpm gen` reports a problem in one."
---

# elizalang

elizalang is [VibeLang](../shell/SKILL.md) plus three declaration forms for a
plugin's ontology: `object`, what the plugin keeps; `link`, how two objects
relate; and `action`, what the agent may do to one, who may ask and where it
is offered. A `.eliza` file is a `.vibe` file in every other respect, so read
the [shell skill](../shell/SKILL.md) first. Its rules are in
[spec/elizalang](../../../spec/elizalang/index.md), and the compiler is
[packages/elizalang](../../../packages/elizalang/src/lower.vibe).

Write an action as a declaration, never as a hand-built `Action` literal: the
description, role gate, context gate, tool parameters, parameter decoding and
receipts all come from it.

## A source

[packages/plugin-pty/src/action.eliza](../../../packages/plugin-pty/src/action.eliza)
is the working example. Its shape:

```
// spec/pty/policy.md, "Store sessions belong to the operator, not to a self-reported client"
import type { ActionResult } from "@elizaos/core"

object PtySession "pty.session" {
  sessionId: string
  cols: number
}

action PTY_SESSION on PtySession {
  describe "Control interactive PTY sessions: list, read, resize or stop."
  brief "Control PTY sessions."
  tags resource:terminal capability:execute
  contexts code terminal
  role OWNER
  service PTY_SERVICE
  param op: "list" | "stop" "PTY operation to run." "Operation."
  param sessionId?: string "Target PTY session identifier." "Session ID."
  effect stop "pty.stop" durable
}

export const ptySessionAction = PTY_SESSION.action({
  handler: async (runtime, { op, sessionId }, raw): Promise<ActionResult> => {
    if (op !== "stop" || sessionId === undefined) return { success: false, text: `Unsupported: ${String(raw.op ?? "")}` }
    const observedAt = new Date().toISOString()
    return { success: true, text: "Stopped.", effectReceipts: [PTY_SESSION.receipt("stop", sessionId, { receiptId: newReceiptId(), observedAt })] }
  },
})
```

Everything outside the three forms is VibeLang and passes through unchanged.

## The forms

A form starts at the left margin, optionally after `export`. A body is one
statement per line, and its closing `}` stands on a line of its own.

| Form | Write | Becomes |
|---|---|---|
| object | `object Name "namespace.kind" {` then `property: string \| number \| boolean` lines | `const Name: OntologyObject<"namespace.kind">`. The kind is what a receipt names as its resource |
| link | `link name: From -> To`, or `->>` when one `From` has many `To` | `const name: OntologyLink` |
| action | `action NAME on Object {` then the statements below | `const NAME`, with `NAME.action(…)`, `NAME.receipt(…)` and `NAME.declaration` |

| Action statement | Takes | Required | Becomes |
|---|---|---|---|
| `describe` | one `"string"` | yes | `description`, what the model reads to choose the action |
| `brief` | one `"string"` | no | `descriptionCompressed` |
| `role` | `NONE`, `GUEST`, `USER`, `MEMBER`, `ADMIN` or `OWNER` | yes | `roleGate: { minRole }` |
| `contexts` | one or more context names | yes | `contexts`, and `contextGate: { anyOf }` over the same list |
| `tags` | one or more `facet:value` | no | `tags` |
| `service` | one service type | no | `validate`: the action is offered only while that service is registered |
| `model` | `TEXT_LARGE`, `TEXT_SMALL` or `LOCAL` | no | `modelClass` |
| `cache stable` | `global`, `agent`, `conversation`, `room`, `entity`, `turn` or `none` | no | `cacheStable: true` and `cacheScope` |
| `strict` | nothing | no | `toolSchemaStrict: true` |
| `param` | `name: type "description" "brief"`; `name?:` when optional | no | one tool parameter, and one field of the handler's parameters |
| `effect` | `name "namespace.operation" durable` or `provider_accepted` | no | one receipt `NAME.receipt("name", id, stamp)` can file |

| Parameter type | The handler receives | Tool schema |
|---|---|---|
| `string` | the string when it has a non-blank character, else `undefined` | `string` |
| `text` | any string, the empty one too | `string` |
| `number` | a finite number | `number` |
| `boolean` | a boolean | `boolean` |
| `"a" \| "b"` | one of the literals | `string` with `enum` |

Every parameter reaches the handler as its type or `undefined`, the required
ones too: a model may omit or mistype any of them, and the handler decides
what a missing one means. `raw` is what was sent, for an error message that
quotes it.

## Using a declared action

| Call | Gives |
|---|---|
| `NAME.action({ handler, summarize?, validate? })` | the `Action` to list in the plugin. `handler(runtime, parameters, raw)` receives the decoded parameters; `validate` replaces the `service` check |
| `NAME.receipt(effect, id, { receiptId, observedAt })` | an applied receipt whose `resource` is the action's object kind and `id`, and whose `operation` and `commit` are the effect's |
| `NAME.declaration` | the declaration as data |

Import the lowered module by the source's name with `.vibe` added:
`import { ptySessionAction } from "./action.eliza.vibe"`.

## What the compiler refuses

Each is reported as `file:line message`, with the fix in the message, and no
VibeLang is written for that source.

| Mistake | Rule |
|---|---|
| A link end, or an action's object, that is not an object declared in the file | [A link or action names only declared objects](../../../spec/elizalang/index.md) |
| An action without `describe`, `role` or `contexts` | [A declared action is offered and gated exactly as written](../../../spec/elizalang/index.md) |
| An effect whose operation is outside its object's namespace: `"files.delete"` on a `pty.session` | [A receipt names the object its action is on](../../../spec/elizalang/index.md) |
| Two objects of one kind; a name, statement, parameter or effect declared twice | the same |
| A role, model class, cache scope, commit, property type or parameter type that does not exist | the message lists the ones that do |

What the forms cannot see, the `types` stage does: a handler that reads a
parameter the action does not declare, or files an effect it does not name,
fails `vibelang --noEmit` on the line of the `.eliza` source, because every
form is lowered onto the line it started on.

## Adding it to a package

| Step | Change |
|---|---|
| depend | `"@elizaos/elizalang": "workspace:*"` in `dependencies` |
| generate | `"gen": "node --import vibelang/register ../elizalang/src/bin.vibe src"` in `scripts`. Turborepo runs `gen` before `build`, `typecheck` and `test` |
| run it by hand | `pnpm --filter <package> gen`, after any change to a `.eliza` file |

`src/**/*.eliza.vibe` is generated and ignored by Git: never edit or commit
one. Guards the spec proves stay in the spec: call them from the handler
through `gen/<name>.effect.vibe`, as the example calls `validTerminalGeometry`,
and never restate one as a statement of the action.

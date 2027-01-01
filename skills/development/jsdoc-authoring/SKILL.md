---
name: jsdoc-authoring
description: >-
  Write or review JSDoc and TSDoc for a developer scanning an editor hover.
  Give public APIs a short example. Omit obvious internal documentation. Use
  when writing or reviewing any `/** */` doc comment, when the user wants code
  documented, or invokes `/jsdoc`.
---

# JSDoc Authoring

Assume the reader sees the signature and glances at the first line. What would they get wrong if they stopped there?

## 1. Find the audience

_Done when you know, for every symbol in scope, whether it is public API and what its signature already says, and you hold the repository's doc convention._

- Follow the repository's documentation rules, lint checks and example format.
- Trace public package entry points through re-exports, subpaths and inherited members. Treat exports used only inside a package as internal.
- Check the implementation, a real call site and relevant tests. In a review, consider deleting existing comments as well as filling gaps.

## 2. Draft

_Done when every symbol in scope has a comment that passes every step 3 check, or deliberately has none._

### Public API

- **Lead with the behaviour that changes how someone uses the API.** Write one short sentence. A noun phrase works for a type or field.
- **Keep the example close.** Give each exported symbol an `@example` starting with its public import. Show the common use with minimal setup. Add a second example only when it prevents a distinct mistake.
- **State each fact once.** Let code show the call and its result. Add a sentence only for a constraint or risk the example hides, such as ownership or timing. Put critical warnings before the example. Leave walkthroughs to the guide.
- **Give each public interface member its own brief summary.** Cover routine members in the enclosing example. For a method with its own calling pattern, show it directly. Reuse an obvious receiver from the enclosing example.

Use a result comment when it teaches something, such as inferred types, order or identity. For subscriptions and async work, show the relevant effect, cleanup or sequence.

```ts
/**
 * Keeps each item once using `Set` equality until you call `flush()`.
 *
 * @example
 * import { UniqueQueue } from "@acme/queue";
 *
 * const queue = new UniqueQueue<string>();
 * queue.add("title");
 * queue.add("done");
 * queue.add("title");
 * queue.flush(); // ["title", "done"]
 * queue.flush(); // []
 */
```

Use tags for facts still missing. Keep units, valid ranges and hidden defaults in `@param` or `@default`, exceptional results in `@returns`, actionable failure conditions in `@throws`, and replacements in `@deprecated`. Preserve type annotations in JavaScript. Omit redundant types in TypeScript.

### Internal code

Start with no comment. Read the name, signature and nearby code. Keep at most one short line if it saves the next reader from tracing a subtle rule, dependency or reason. Apply this to helpers, props, fields, overloads and test utilities too.

- Delete `/** Forwards published entries to the engine. */` above a one-line delegate call.
- Keep `/** Matches objects by identity and primitives by index. */` above list matching.
- Explain a shared rule once at its definition. Document an override only where its behaviour differs.

## 3. Verify

_Done when every check passes for every symbol in scope._

- Hide the prose after the first sentence. Can the reader find the main behaviour and example quickly?
- Cut prose that repeats the signature or example. For internals, also cut what the body makes obvious.
- Type-check examples with their expected setup. Verify imports and observable outcomes. For stateful examples, trace each transition. Test claims like "always", "never" or "unchanged" on failure paths too.
- Run relevant repository checks after edits. Report material findings and verification limits. Group repeated cuts.

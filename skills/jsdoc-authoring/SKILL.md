---
name: jsdoc-authoring
description: >-
  Write or review JSDoc and TSDoc comments — a one-line summary of what the code
  does, only the tags the signature cannot carry, and an `@example` for public
  API. Use when writing or reviewing any `/** */` doc comment, when the user
  wants code documented, or invokes `/jsdoc`.
---

# JSDoc Authoring

The reader is a **developer hovering the symbol in their editor**, or scanning generated API docs. The signature already tells them the name, the parameters, and the types. Write **one line** on what the code does in domain words, then add only what the signature leaves out: the unit, the edge case, the side effect, the error, the reason. Public API also gets an `@example`.

## 1. Read the code and the convention

_Done when you know, for every symbol in scope, whether it is public API and what its signature already says, and you hold the repository's doc convention._

- **In scope**: the symbols the user named, or, for a file or module, every exported symbol plus the internal ones whose behaviour their name and types leave unclear.
- **Public API** is what a consumer imports across a package boundary: reachable from the `exports`, `main`, or `types` entry in `package.json`, an `index.ts` barrel, or a shared library or SDK. Everything else is internal, even when exported between files.
- Read each symbol's body, a call site or two, and its tests. The comment describes the behaviour the code has.
- **Match the house convention** in neighbouring doc comments: JSDoc or TSDoc tags (`@template` or `@typeParam`), hyphen after the parameter name, fenced or bare examples. Check for enforced rules: `eslint-plugin-jsdoc` in the ESLint config, `tsdoc.json`, a TypeDoc config. An enforced rule wins over house style, and house style wins over this skill.

## 2. Draft

_Done when every symbol in scope has a comment that passes every step 3 check, or deliberately has none._

- **Summary: one sentence, third person, present tense**: `Formats`, `Returns`, `Retries`. It adds what the name leaves out: the domain meaning, the condition, the side effect. An internal symbol whose name and types say it all keeps no comment.
- **Add a second paragraph only for the why** or a constraint a caller must respect: call order, threading, cost, a workaround with its link.
- **A tag earns its line by carrying information the signature does not:**
  - `@param name - …` when the name and type leave the unit, range, or allowed values open. Document only those parameters, unless an enforced rule requires all.
  - `@returns …` when the summary and type leave a case open: the `null`, the `-1`, the empty array.
  - `@throws {ErrorType} …` for every error a caller should handle, with the condition that raises it.
  - `@default …` on an optional property or option whose default the signature does not show.
  - `@deprecated …` with the replacement and, when known, the version that removes it.
  - `{@link Symbol}` or `@see` for the related symbol, spec, or ticket that explains the code.
- **Types live in the signature.** In TypeScript, write `@param bytes - …` with no `{type}`. In plain JavaScript the JSDoc types are the type system, so `@param {number} bytes - …` keeps them.
- **Tags the parser infers from code stay out**: `@function`, `@name`, `@async`, `@static`, `@memberof`, `@public`.
- **Object members carry their own comment**: each prop, option, or interface field gets a `/** … */` above it, so the call site shows it on hover.
- **Public API gets an `@example`**, one per distinct use, at most two: the common call, then the case that surprises. Use the shortest realistic call, import from the package entry, and show the result in a trailing `// =>` comment. Fence it in ` ```ts ` unless the house style is bare.

Internal:

```ts
/** Retries once, because the first request after app resume often hits a stale socket. */
async function fetchWithResumeRetry(request: Request): Promise<Response>;
```

Public API:

````ts
/**
 * Formats a byte count for display, rounded to one decimal place.
 *
 * @param bytes - Size in bytes; negative values format as `0 B`.
 * @returns The value in the largest unit that keeps it at 1 or above.
 *
 * @example
 * ```ts
 * import { formatBytes } from '@acme/format';
 *
 * formatBytes(1536); // => '1.5 kB'
 * ```
 */
export function formatBytes(bytes: number): string;
````

Props:

```ts
export type BadgeProps = {
  /** Count shown in the badge; hidden at 0, capped at `99+`. */
  count: number;
  /** @default 'neutral' */
  tone?: "neutral" | "alert";
};
```

Bad: `/** Gets the user. @param {string} id - The id. @returns {Promise<User>} The user. */` on `getUser(id: string): Promise<User>`. Every word repeats the signature.

## 3. Verify

_Done when every check passes for every symbol in scope._

- **The summary stands alone** in a hover popup: a stranger knows what the symbol does and when to call it.
- **Every tag says something the signature does not.** A tag that restates a name or type comes out.
- **Every claim is true to the code**: parameter names and order match, every `@throws` is actually thrown, every `@default` matches the real default.
- **Every public API symbol has an `@example`** that would type-check pasted into a consumer's file, with a result comment that matches what the code returns.
- **The repository's checks pass** on the touched files: its lint, typecheck, and doc build when configured.
- Report the symbols you documented and any you deliberately left without a comment.

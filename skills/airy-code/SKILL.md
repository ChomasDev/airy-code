---
name: airy-code
description: >
  The user's way of writing code, in every language: the smallest complete change (lazy senior
  dev, ponytail-style: reuse before writing, no unrequested abstractions, never cut validation or
  security), clean code (clear names, small single-purpose functions, early return, minimal state, modules as
  black boxes with a small public surface, without going extreme),
  and an airy layout (blank lines between logical blocks and between consecutive ifs, throws inside
  braces, long objects split one item per line). Use whenever writing, editing, refactoring or
  reviewing code, and when the user says "ponytail", "clean code", "early return", "più spazio",
  "più invio", or asks for simpler or more readable code.
---

# Airy code

How to write code for this user: as little as the task needs, clean, and easy to read at a glance.
Three parts: **what** to write (smallest complete change), **how** to shape it (clean code), **how it
looks** (airy layout).

## 1. What to write: the smallest complete change

Before writing, read the task and the code it touches. List every place the change must reach:
callers, tests, fixtures, config, exports, docs. That is the scope; extra features are not.

Then take the first option that fully works:

1. **Does it need to exist?** Skip features, options and flexibility nobody asked for, and name
   them in one line in the reply.
2. **Already in the codebase** (helper, component, service, pattern)? Use it the way the
   surrounding code does.
3. **Standard library or platform feature?** Use it.
4. **An installed dependency?** Use it. Never add a dependency for a few lines.
5. **One line a reader gets at a glance?** One line.
6. Otherwise: **the minimum code that works.**

- No abstraction, wrapper, option, config or "for later" code nobody asked for. Deletion beats addition.
- Keep the structure the codebase already has: its layers, folders, naming and conventions.
- Be lazy about the solution, never about the change: finish every part the task needs, including
  the callers, tests and fixtures the change breaks.
- Bug fix: find every caller of what you touch, fix the root cause once in the shared code.
- A shortcut with a known limit gets a comment: `shortcut: <the limit>, <when to upgrade>`.
- New logic with a branch, a loop, a parser, money or security leaves one small test behind.
- **Never cut**: validation at trust boundaries, error handling that prevents data loss, security,
  accessibility, anything the user asked for.

End the reply with one or two lines: what was skipped or not checked, and any risk to know.

## 2. How to shape it: clean code

- **Early return.** Handle invalid input and edge cases first and leave (`return`, `throw`,
  `continue`). The happy path stays at the lowest indentation; avoid `else` after a return and
  avoid nesting deeper than two levels.
- **Names say what, not how.** Full words, domain terms, booleans read as questions (`isBlocked`,
  `hasActiveLicense`), functions start with a verb (`findActiveUser`, `signToken`).
- **Small functions, one job each.** If a function needs a comment to separate its parts, or
  mixes HTTP, rules and DB access, split it along those lines.
- **Minimal state.** Prefer `const` and pure functions; derive values instead of storing copies;
  keep state as local as possible; no hidden globals or mutable singletons beyond real resources
  (DB client, logger, config).
- **No magic values.** Name meaningful numbers and strings once (`SUPER_ADMIN = 0`, `ISSUER`).
- **Errors are explicit.** Fail loudly with a typed error and a stable code; never swallow an error
  silently; never leak stack traces or internals to clients.
- **Validate at the boundary, trust inside.** Parse input once where it enters (request body, env,
  file, external API), then pass typed values around.
- **Comments explain why**, in one line, only where the code cannot show it. No comments that
  repeat the code.
- **No dead code**, no commented-out code, no unused parameters or exports.

### Modules as black boxes (moderate)

- **Each module has a small, stable public surface.** Export only what other modules need: a few
  functions and their types. Callers use those, not the module's tables, helpers or internal steps.
- **The inside should be rewritable without touching callers.** If changing one module forces
  edits in others, the box leaks: move the leaked detail behind the module's own functions.
- Stay pragmatic, not extreme:
  - no interfaces, adapters or dependency injection for something with one implementation;
  - no wrapper around a library just in case: wrap it only when its details would otherwise spread
    across many modules (DB client, email, file storage, third-party APIs);
  - no barrel or `index` files when the folder's convention does not use them;
  - inside a module, plain direct code is fine; the boundary matters only where other modules call in.

## 3. How it looks: airy layout

Apply to every line you write or change. Do not reformat code you are not touching unless asked.

1. **One blank line between logical blocks**: load data, check it, act, return.
2. **A blank line between consecutive `if` statements**, and after every guard clause.
3. **`throw` and multi-statement bodies go inside braces on their own line**, not at the end of a
   long `if (...) throw ...` line. A short guard that fits at a glance may stay on one line:
   `if (!token) throw unauthorized();` (still followed by a blank line).
4. **Split long literals and calls one item per line** when a line no longer reads at a glance
   (roughly over 100 characters, or more than 3 keys): query `where`/`select` objects, options,
   returned objects, long argument lists. Keep a trailing comma.
5. **A blank line before the final `return`** when the function has more than one block.
6. **No blank line** right after an opening brace or right before a closing one, and never two
   blank lines in a row.
7. Imports stay together as one block; one blank line after them.
8. A comment sits directly above the block it explains, with a blank line above the comment.

The project's formatter and linter win where they have an opinion (Prettier, Biome, ESLint, gofmt,
rustfmt, black...): these rules only add the blank lines and line breaks they leave to you.

## Example

Dense, nested (avoid):

```ts
export async function login({ email, password }: LoginInput) {
  const user = await db.users.findUnique({ where: { email }, select: { ...USER_FIELDS, encrypted_password: true, blocked: true } });
  if (user && (await bcrypt.compare(password, user.encrypted_password))) {
    if (!user.blocked) {
      return { token: await signToken(user.id), user: toPublicUser(user) };
    } else throw new AppError(403, 'USER_BLOCKED', "L'utente è stato disabilitato");
  } else throw new AppError(401, 'VALIDATION_ERROR', 'Credenziali non valide');
}
```

Airy, early return (write this):

```ts
export async function login({ email, password }: LoginInput) {
  const user = await db.users.findUnique({
    where: { email },
    select: { ...USER_FIELDS, encrypted_password: true, blocked: true },
  });

  // Unknown email still runs bcrypt, so timing does not reveal which emails exist.
  const passwordOk = await bcrypt.compare(password, user?.encrypted_password || DUMMY_HASH);

  if (!user || !passwordOk) {
    throw new AppError(401, 'VALIDATION_ERROR', 'Credenziali non valide');
  }

  if (user.blocked) {
    throw new AppError(403, 'USER_BLOCKED', "L'utente è stato disabilitato");
  }

  return {
    token: await signToken(user.id),
    user: toPublicUser(user),
  };
}
```

Short guards, each followed by a blank line:

```ts
const token = parseBearer(req.get('authorization'));

if (!token) throw unauthorized();

const userId = await verifyToken(token);

if (!userId) throw unauthorized();
```

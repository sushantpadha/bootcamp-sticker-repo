# Codebase Tour

A guided introduction to this sticker-manager app — written for someone who knows
programming but hasn't seen this codebase before.

---

## 1. Architecture Overview

The code is organized in four layers, each with one job and a strict rule about
what it's allowed to touch:

**Domain** (the center) contains pure data types and business logic with zero
dependencies on browsers, frameworks, or databases. Sticker, Pack, the sort
strategies, the selection predicates — all live here. You could run this code in
a CLI, a test, or a server without changing a line.

**Ports** sit just outside domain. They are *interfaces only* — no implementations.
They describe what the application needs from the outside world: a database, a
clipboard, a timer, a file picker. The application layer writes to these interfaces,
not to any real browser API.

**Application** is where the logic lives: the engine that holds state, the nine
editing modes, the commands, the upload pipeline, the services. It depends on
domain types and port interfaces. It never mentions IndexedDB, localStorage, or
`navigator` — only the abstract ports.

**Infra** (the outer ring) contains the real implementations of the ports: the
IndexedDB adapter, the localStorage key-value store, the navigator clipboard
wrapper, the JSZip codec, the DOM file picker. Browser globals appear *only* here.

**Why this exists:** The separation makes every layer independently testable.
The entire engine and all nine modes run in tests using in-memory fakes that
implement the same port interfaces as the real adapters. Swapping real infra for
fakes is a single-line change in the composition root — nothing else in the
codebase cares which implementation it's talking to.

The composition root (`bootstrap/composition.ts`) is the one place that
instantiates adapters and wires everything together. No other file is allowed to
`new` an adapter or read a browser global.

---

## 2. Guided Reading Order

### General Track — understand the whole app end to end

| # | File | What to look for |
|---|------|-----------------|
| 1 | `docs/ARCHITECTURE.md` | Layer boundaries, dependency rules, the composition-root rule |
| 2 | `docs/DOMAIN.md` | Every entity shape and substitutable contract — the vocabulary of the whole system |
| 3 | `src/domain/entities/sticker.ts` | The Sticker type; note `data: ArrayBuffer` (never Blob) and the factory guard |
| 4 | `src/domain/entities/pack.ts` | The Pack type; note how small it is — mutation routes through services, not here |
| 5 | `src/app/ports/database.ts` | The `Database` + `Repository` interfaces and the `TxScope` brand that enforces single-transaction discipline |
| 6 | `src/app/engine/appState.ts` | The immutable snapshot that React reads; understand `visibleStickers` as a derived value |
| 7 | `src/app/engine/engine.ts` | The store (subscribe/getSnapshot/dispatch), the Mode FSM, how `transitionTo` batches notifications |
| 8 | `src/app/modes/mode.ts` | The five-method Mode interface — the FSM's spine |
| 9 | `src/app/modes/normalMode.ts` | The stateful default mode; note the Timer-driven gg/yy/digit buffers |
| 10 | `src/app/commands/command.ts` | The Command interface and CommandOutcome type |
| 11 | `src/infra/idb/idbDatabase.ts` | How real IDB transactions are pre-loaded synchronously before the body runs |
| 12 | `src/test/fakes/fakeDatabase.ts` | The in-memory fake that mirrors the same contract — compare it to idbDatabase |
| 13 | `src/bootstrap/composition.ts` | The wiring: every port fulfilled, every adapter instantiated exactly once |

### LSP Track — understand specifically where and why LSP was applied

| # | File | What to look for |
|---|------|-----------------|
| 1 | `docs/DOMAIN.md` (LSP macro-decisions) | The four binding decisions and the design rule: "find behavior that is *genuinely* common" |
| 2 | `src/domain/selection/sidebarSelection.ts` | The `SidebarSelection` interface and all four implementations — read together to see the seam |
| 3 | `src/domain/sort/stickerSort.ts` | Three sort strategies with identical signatures; note the `byId` tiebreaker that makes all three obey strict weak ordering |
| 4 | `src/app/modes/mode.ts` | The total-input / total-output contract; understand why "never throw" is a postcondition |
| 5 | `src/app/commands/command.ts` | `CommandOutcome` as a value type — commands can't throw their way out of the contract |
| 6 | `src/app/upload/stickerCandidate.ts` | Two upload sources (file drop vs clipboard paste) behind one interface |
| 7 | `src/app/ports/database.ts` | `TxScope` branded type that prevents the fake from weakening the "no nested async" postcondition |
| 8 | `src/test/fakes/` (all files) | See how every fake upholds the same error surface as its real counterpart — fakes that swallow errors are explicitly forbidden |

---

## 3. LSP in This Codebase

### Seam 1: Mode

**Interface:** `Mode` — `src/app/modes/mode.ts`

```
onEnter(engine)
handleKey(evt, engine) → void
statusline(engine) → StatuslineModel
overlay(engine) → OverlayModel | null
onExit(engine)
```

**Concrete implementations:** `NormalMode`, `SearchMode`, `CommandMode`,
`ConfirmMode`, `RenameMode`, `TagsMode`, `PackAssignMode`, `UploadMode`,
`HelpMode` — all in `src/app/modes/`.

**Contract postconditions enforced:**
- `handleKey` is *total*: every mode accepts every possible `KeyEvent` without
  throwing. Unknown keys silently drop. If any mode threw on an unrecognized key,
  the engine's catch-and-flash would swallow the error, but the mode would be in
  an unknown state going forward.
- `statusline` and `overlay` never throw. The React render path calls these on
  every frame with no try/catch.
- `onExit` must leave the engine in a state that is valid for *any* successor
  mode — not just the mode that normally follows.

**What breaks if a subtype violates it:** If `ConfirmMode.handleKey` threw on
`Escape` instead of transitioning back to Normal, the engine's error handler
would show a flash but the mode would remain stuck in Confirm — the user
would be trapped.

**Concrete example:** `NormalMode` holds three Timer-driven input buffers (gg
detector, yy detector, digit buffer). Each buffer is drained and cleared in
`onExit` so that no pending timeout fires after the mode has been replaced. A
mode that left a dangling timer would trigger a dispatch into a different mode's
state — a substitution violation invisible at the interface but catastrophic at
runtime.

---

### Seam 2: SidebarSelection — and why UngroupedPack would have been wrong

**Interface:** `SidebarSelection` — `src/domain/selection/sidebarSelection.ts`

```typescript
interface SidebarSelection {
  readonly key: string;
  label(): string;
  matches(s: Sticker): boolean;
}
```

**Concrete implementations:** `AllSelection`, `PackSelection(packId, packName)`,
`UngroupedSelection`, `FavouritesSelection`.

**The design decision:** The spec requires a sidebar row for ungrouped stickers
— those with `packIds.length === 0`. The tempting implementation is an
`UngroupedPack extends Pack` with a sentinel id. That would be a Liskov
violation: `Pack` implies `id` (a UUID), `name` (renameable), `createdAt`
(persisted). None of those apply to the ungrouped virtual entry. Any code that
received a `Pack` and called `:pack rename` on it would operate on a phantom id
that doesn't exist in the database — silent data corruption.

The fix is to keep the selection *axis* (`SidebarSelection`) separate from the
entity *axis* (`Pack`). `SidebarSelection` carries only what the sidebar
genuinely needs: a display label and a filter predicate. Mutation operations
(`rename`, `delete`, `persist`) live only on `Pack`. The `(ungrouped)` row
implements `SidebarSelection` and nothing else — there is no `UngroupedPack`
anywhere in the codebase.

**What breaks if the contract is violated:** Any function receiving a `Pack`
can call `packService.rename(pack.id, newName)` — which issues an IDB write to
that id. A sentinel `UngroupedPack` with `id = 'ungrouped'` would produce an
IDB put on a non-existent record, silently creating orphan data.

**Concrete example:** The sidebar renders pack rows via `PackSelection` objects.
`PackSelection` holds `packId` and `packName` but is not itself a `Pack` — it
exposes `get id()` as a convenience but cannot be passed to any service as a
`Pack`. The type system enforces this because services take `Pack`, not
`SidebarSelection`.

---

### Seam 3: StickerSort

**Interface:** `StickerSort` — `src/domain/sort/stickerSort.ts`

```typescript
interface StickerSort {
  readonly id: 'recent' | 'added' | 'name';
  compare(a: Sticker, b: Sticker): number;
}
```

**Concrete implementations:** `RecentSort` (by `lastUsedAt` desc), `AddedSort`
(by `createdAt` desc), `NameSort` (by `localeCompare` asc).

**Contract postconditions:** `compare` must be a strict weak ordering (reflexive
irreflexivity, asymmetry, transitivity). All three implementations append
`byId(a, b)` as a tiebreaker, which guarantees a total order — important because
`focusId` is identity-based (STATE.md decision E): if two stickers could be
equal under the sort, their relative position would be unstable, and focus would
jump unpredictably when the sort changes.

**What breaks if violated:** A sort that returned inconsistent results for equal
timestamps (no tiebreaker) would cause the focused sticker to appear at different
grid positions depending on insertion order of unrelated stickers, making the
keyboard cursor drift on every state update.

**Concrete example:** `RecentSort.compare` is `b.lastUsedAt - a.lastUsedAt || byId(a, b)`.
The `|| byId` clause is load-bearing — it is not a style choice. The engine
applies the same sort object whether stickers have identical or distinct
timestamps.

---

### Seam 4: Command

**Interface:** `Command` — `src/app/commands/command.ts`

```typescript
interface Command {
  readonly path: readonly string[];
  readonly arity: 'none' | 'one' | 'rest';
  run(args: string[], engine: Engine): CommandOutcome;
}
type CommandOutcome = { ok: true; flash?: string } | { ok: false; flash: string };
```

**Concrete implementations:** Pack commands (new, rename, delete, move),
tag commands (add, remove, rename, clear), sort commands, theme commands,
io commands (export, import), help command — all in `src/app/commands/`.

**Contract postconditions:** `run` is *total* — it always returns a
`CommandOutcome`, never throws. This means the engine's command dispatch needs
no try/catch for business-logic errors; errors are data in the `ok: false` branch.
The engine's outer try/catch handles truly unexpected exceptions (infra failures),
but `Command` authors are expected to validate and return `{ ok: false }` for
anything the user could have caused.

**What breaks if violated:** A command that threw on invalid input (e.g. `:pack
rename` with no args) would be caught by the engine's outer handler and shown as
an `E:` error flash — cosmetically similar, but with a different code path and no
opportunity to customize the error message.

**Concrete example:** `src/app/commands/packCommands.ts` — `:pack delete` checks
`args.length === 0` and returns `{ ok: false, flash: 'usage: :pack delete <name>' }`
rather than throwing. The command registry calls `run` without wrapping it.

---

### Seam 5: StickerCandidate

**Interface:** `StickerCandidate` — `src/app/upload/stickerCandidate.ts`

```typescript
interface StickerCandidate {
  defaultName: string;
  mimeType: SupportedMime;
  thumbnailUrl(): string;
  resolveBytes(): Promise<ArrayBuffer>;
}
```

**Concrete implementations:** `FileCandidate` (from file drop or the file picker
dialog), `ClipboardImageCandidate` (from Ctrl+V paste).

**Contract postconditions:** `resolveBytes` always resolves to an `ArrayBuffer`
(never a `Blob`). `thumbnailUrl` always returns a valid object URL (or data URL)
suitable for an `<img src>` — it never throws. The upload service consumes both
implementations identically; it doesn't ask which source a candidate came from.

**What breaks if violated:** A `ClipboardImageCandidate` that returned a `Blob`
from `resolveBytes` would pass through the upload service and be stored in IDB
as a `Blob`. The sticker would appear in the UI but fail on any operation that
expects `ArrayBuffer` (e.g. zip export), with an error only discoverable at
export time.

**Concrete example:** `FileCandidate.resolveBytes` calls `file.arrayBuffer()`.
`ClipboardImageCandidate.resolveBytes` also calls `blob.arrayBuffer()` — both
normalize their source format to `ArrayBuffer` before returning. The conversion
happens inside the candidate, not in the service.

---

## 4. Pitch Talking Points

- **The test suite exercises the real state machine, not mocks of it.** Because
  all nine modes and the engine run against in-memory fakes that satisfy the same
  port contracts as production infra, the tests cover actual mode transitions,
  actual keydown routing, and actual IDB-equivalent transaction discipline — not
  a simulation of those things. The 2019 architecture decision that drove this
  ("ports exist *because of* LSP, not as a pattern for its own sake") means the
  fakes are legally required to uphold the same error surface as the real
  adapters. A fake that swallows a missing-key error would be a substitution
  violation, not a test convenience.

- **The `(ungrouped)` sidebar row is the clearest worked example of LSP preventing
  silent data corruption.** `UngroupedPack extends Pack` would have compiled,
  passed type checking, and produced an IDB write to a phantom id the first time
  a user tried to rename it. The selection/entity axis split is the fix —
  `SidebarSelection` carries only `label()` and `matches()`, which is exactly what
  the sidebar needs and no more. The constraint "find behavior that is *genuinely*
  common and make only that the supertype" is the decision that avoided the bug.

- **The Mode FSM's single substitution site means all nine modes are independently
  testable and independently replaceable.** The engine's keydown path is
  `currentMode.handleKey(evt, engine)` — one call, one contract. Adding a tenth
  mode requires satisfying the five-method interface, nothing else. The engine
  code is byte-identical regardless of which mode is active, which is the
  mechanically checkable definition of LSP compliance for the FSM.

- **`StickerSort`'s `byId` tiebreaker is a real correctness requirement, not
  defensive coding.** Focus is tracked by sticker id (not grid index), so when
  the user switches sort order, the engine recomputes the visible array and finds
  the focused id at its new position. If two stickers could compare as equal
  (no tiebreaker), their order would be non-deterministic and focus would drift.
  The tiebreaker is the mechanism that makes focus-by-id work under sort changes.

- **One honest callout: the `downloadBlob` helper in `bootstrap/composition.ts`
  (line 39) uses raw `setTimeout` instead of the injected `Timer` port.** Every
  other time-dependent operation in the codebase — flash scheduling, the gg/yy
  key buffers, the digit accumulator in NormalMode — routes through the Timer
  port so tests can advance time deterministically. The 100ms `revokeObjectURL`
  call in `downloadBlob` does not. It's the only boundary violation in the
  codebase, and it means tests that trigger a yank or `:export` have a dangling
  real timer that fires 100ms after the test completes. The fix would be to
  accept `Timer` as an argument to `downloadBlob` and inject it from the engine
  via the same port — but it hasn't been done, so tests silently tolerate it.

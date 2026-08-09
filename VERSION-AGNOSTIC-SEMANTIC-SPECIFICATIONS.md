# Version-agnostic semantic specifications

**This is the contract every patch must satisfy, for every codex version.** It
describes *what* the patched binary must do, never *how* the current patch does
it. Function names, call sites, crate layout and file paths inside the codex
source are deliberately absent — those move between releases, and a new patch is
free to reach the same behaviour by a different route.

Per-version implementation notes live beside their patch, e.g.
[`patches/0.146.0-patch-details.md`](patches/0.146.0-patch-details.md).

Two goals, and everything here serves one or the other:

1. **Give the harness commands it can drive.** Settings changes should be one
   deterministic line, not a keyboard walk through an interactive picker.
2. **Stop the chat flow from being reshaped underneath the harness.** Minds
   watches a session's transcript; commands that silently start, switch, or
   destroy a thread make that view wrong.

## 0. Every command we add behaves like a message sent into the chat

**This applies to every command in this document that takes inline arguments —
`/model`, `/fast`, and any future addition.**

When the user submits one, it must behave exactly as a chat message does on
submit:

- **The composer is cleared.** The typed text disappears from the input box the
  moment it is submitted. It must not linger, and it must not be left behind for
  the user to delete by hand. This has been a real bug more than once; treat it
  as a first-class requirement, not a detail.
- **It leaves the composer clear on every entry path**, not just one. Typing the
  command in full and pressing Enter, and accepting it from the `/` popup, must
  both clear. A patch that clears on one path and not the other is incomplete.
- **The effect is applied once.** Submitting is not a toggle; see `/fast` below.

**The one deliberate exception:** a command that was *queued* mid-turn and later
drains must **not** clear the composer. By the time it drains the user may be
typing something new, and wiping that draft is data loss. Queued drain applies
the effect without touching the input box.

## 1. `/model <model> [effort]` — set model and reasoning effort in one line

```
/model gpt-5.4 high
• Model changed to gpt-5.4 high
```

Upstream, `/model` with arguments is a silent no-op that looks like it worked:
the args are sent to the model as chat and it replies *"Using gpt-5.4 with high
reasoning"* — a string that appears nowhere in the codex source — while the
status line still shows the old model. Upstream issue:
[openai/codex#32212](https://github.com/openai/codex/issues/32212).

Required behaviour:

- Both the model **and** the reasoning effort are applied when both are given.
- An unknown model reports an error and applies **nothing** — a typo must never
  silently half-apply.
- The composer clears on submit (see section 0).

## 2. `/fast on` and `/fast off` — set the service tier explicitly

| input | result |
|---|---|
| `/fast` | toggle — unchanged from upstream |
| `/fast on` | force the fast tier; repeating it is a no-op, not a flip back |
| `/fast off` | force the default tier |
| `/fast maybe` | error naming the valid values; nothing applied |

`/fast` is not a built-in command in codex — it is generated at runtime from the
model catalog the server sends. So this must work for **any tier the catalog
offers**: `/flex on` behaves identically, and nothing in the change may be
`fast`-specific.

Before this, `/fast on` failed the same way `/model gpt-5.4 high` did.

## 3. Session-reshaping commands are withheld

`/new` `/clear` `/fork` `/archive` `/delete` `/resume` `/side` `/btw` `/exit`
`/quit` `/keymap` `/vim` `/experimental` `/plan`

Each either starts, switches, or destroys a thread, or changes how the composer
reads input. Minds follows a session by reading its transcript, so a command
that swaps the thread out from under it leaves that view describing a
conversation the user is no longer in.

The subagent commands (`/agent` and its alias `/subagents`) are **not** withheld:
switching among the agents in a session is part of the flow Minds supports, so
they resolve and stay visible like any other command.

Aliases are blocked alongside their primaries — `/quit` with `/exit`, `/btw`
with `/side` — because each is a separate command and blocking one leaves the
other reachable.

> This is a predictability measure, **not a containment boundary.** `Ctrl-C` and
> `Ctrl-D` still exit the TUI.

Blocked commands must be hidden from the `/` popup **and**, if typed in full,
produce the stock `Unrecognized command` message. Both surfaces must agree —
hiding from one while leaving the other reachable is a bug.

Commands that are *not* on the block list must still resolve. A filter bug that
hides everything is worse than no filter.

## 4. Queued input gets a full lifecycle ledger, with an id that reaches the transcript

Submit while a turn is running and codex parks the message in its in-memory
steer queue ("Messages to be submitted after next tool call"). Upstream, nothing
outside the process can tell an accepted message from a dropped one until the
turn ends. The patch records the whole lifecycle in a sidecar at
`$CODEX_HOME/queued_input.jsonl`:

```json
{"type":"queued_input","queued_id":"…","thread_id":"…","timestamp":"…","content":"…"}
{"type":"queued_committed","queued_id":"…","timestamp":"…"}
{"type":"queued_retracted","queued_id":"…","timestamp":"…"}
```

- `queued_input` — the moment the steer is accepted.
- `queued_committed` — the steer became a real turn: core injected it, or Esc
  flushed the queue into one merged turn.
- `queued_retracted` — it never will as written: core bounced it, a plain
  interrupt drained it back into the composer, or the thread state was replaced
  or cleared.

Required properties of the ledger:

- **One record per line, always parseable.** A newline inside the user's message
  must not be able to forge a second record.
- **Terminal records carry the id and never re-emit content.**
- **Appends are ordered**, so enqueue-then-resolve lands as two lines rather
  than a clobber.
- **A failed write never stops the message being queued.** The ledger is
  best-effort observation; it must not become a failure mode of the chat.

The same `queued_id` is threaded into the turn's `client_user_message_id` — a
field codex already carries end to end but never populated from the TUI — so
the committed rollout `user_message` comes back with that id as `client_id`.
Finding the committed turn is a key lookup, not a text search. Claude Code's
equivalent records omit an id and leave readers matching on message text, which
is brittle enough that the Minds frontend carries a FIXME asking for exactly
this.

**codex's queue itself must stay untouched** — ordering, draining and the
slash-command paths behave exactly as before. This only observes branches that
were already there.

> **Why a sidecar and not the rollout.** The rollout is written by core, and
> reaching it from the TUI is a protocol change rather than a patch. The
> trade-off is that these records are not part of the durable session and do not
> survive `codex resume`. That is fine: they answer "what is happening right
> now", and the durable record of a message is the rollout turn it becomes —
> now carrying the same id.

## 5. The effective model is mirrored to disk

Every model or effort change, and every service-tier change, writes
`$CODEX_HOME/minds_model_state.json` **atomically**, in Minds'
harness-uniform schema (`effort` is null when the model has none; `fast` is
derived from the request service tier, `"priority"` == fast):

```json
{"model":"gpt-5.4","effort":"high","fast":true}
```

This must cover **framework-initiated changes, not just `/model` and `/fast`**:
session configure and resume, server-pushed thread-settings updates, thread
switches, the out-of-usage "switch model" prompt, and fast-mode feature toggles
all land in the file. So an external watcher can answer "what is codex actually
running right now" without scraping the status line — `config.toml` only knows
the launch values, not what changed mid-session.

- All three keys are always present: `effort` is `null` when the model has no
  reasoning effort, and `fast` is always a boolean.
- **The file exists as soon as the session opens, before any turn runs.**
- The model id and effort strings mirror codex's own thread-settings wire
  values; the tier-to-`fast` mapping happens here because only codex knows its
  tier semantics.
- The write is best-effort: a settings refresh must never fail on a bad
  filesystem.

## 6. Action-side: an atomic, ABA-gated shoulder-tap (interrupt-and-flush, and interrupt-and-retract)

Section 4 is the *observation* side — it lets an external watcher see what
happened to a queued message. This is the *action* side: a race-free way for
that watcher to make codex act on its already-queued steers **right now**. Two
intents share one channel:

- **Flush**: merge the queued steers into one fresh committed turn now, instead
  of waiting for the next tool-call boundary.
- **Retract**: interrupt the running turn and *take the queued input back out* —
  the stop-button semantics. The observer has already mirrored the queued text
  and returns it to the user in its own composer; codex must not also restore it
  into its own input box.

Upstream, the flush only happens when the user presses the interrupt key (Esc)
in the TUI while steers are parked: codex interrupts the running turn and
resubmits the parked steers as one merged, committed turn. A plain interrupt
drains parked steers back into codex's own composer. Neither can be triggered
from outside the process.

### The control file

The patched binary watches an append-only control file at
`$CODEX_HOME/shoulder_tap_atomic.jsonl`, one JSON object per line, in one of
two shapes:

```json
{"target_turn_id": "<id>"}
{"retract_turn_id": "<id>"}
```

- The id is the turn the observer saw running and wants flushed
  (`target_turn_id`) or aborted-and-retracted (`retract_turn_id`). Both carry
  **no message payload** — the user's messages are already in codex's native
  steer queue; the line only triggers the conditional action.
- Lines are appended by the external observer and consumed by codex.
- **Malformed or blank lines are skipped without effect, and a failed read never
  crashes the binary.** The watcher is best-effort observation of an intent
  file, exactly like the ledger in section 4 is best-effort emission.
- **The retract intent must be a distinct key, not a mode field on the flush
  line.** The parser tolerates extra fields, so a binary from before the
  retract existed would read a flush line with a mode marker as a plain flush —
  committing the very messages the observer asked back. A distinct key makes an
  old binary skip the line as malformed, which fails safe (the turn keeps
  running; the observer self-heals on the next process start). A line naming
  both keys is ambiguous and must be skipped.

### The turn-id gate (ABA safety) and atomicity

A bare "is a turn running?" check is not enough: turn N can end and turn N+1
begin between the observer's read and codex's action (the ABA problem), so a
stale poke would abort the wrong turn. The gate therefore compares a
**generation-stamped turn id**, not a boolean.

The turn id the observer writes — whichever intent carries it — **must be the
same id codex compares against internally**: the turn id codex already emits to
the rollout when a turn starts. (The observer reads that id from the
transcript; the patch compares against the same id, so no separate id-exchange
file is needed.)

Required behaviour when a control line is consumed:

- **Flush** — if `target_turn_id` equals the currently live turn id **and** a
  turn is running **and** at least one steer is parked → run the **same**
  interrupt-and-flush the Esc keypress runs: the parked steers merge into one
  fresh turn and each resolves to `queued_committed` in the section-4 ledger.
- **Retract** — if `retract_turn_id` equals the currently live turn id **and**
  a turn is running → interrupt the turn and **discard** every entry the
  interrupt would otherwise restore into codex's composer: parked steers (each
  still resolving to `queued_retracted` in the section-4 ledger), steers the
  core already bounced, and input queued behind a busy composer. Parked steers
  are **not** required — a matching live turn with an empty queue is a pure
  turn-abort, which is exactly what an empty-queue stop needs. The user's
  in-progress composer draft is left untouched, and the TUI's own interrupt
  paths (Esc, Ctrl-C) keep their upstream restore behaviour.
- Otherwise — id mismatch, idle, or (for the flush only) nothing parked — it is
  a **no-op**. The steers ride the next turn on their own; nothing is aborted.

**Atomicity is mandatory.** Reading the live turn id and acting on the comparison
must happen with nothing able to interleave between them — no turn can start or
complete in the gap. Concretely, the compare-and-trigger runs on the binary's own
single serial event stage with no suspension point between the read and the
action. This is the whole correctness guarantee; a design that reads the id, then
yields, then acts is wrong even if it usually works.

This is deliberately TUI-side only: it reuses the existing Esc interrupt path and
the section-4 ledger, and adds **no new protocol request or core change**.

## Testing requirement

Every behaviour above is guarded by a test named `minds_*` in the TUI crate, and
the build refuses to produce a binary if they fail.

**The upstream suite must stay as green as it was unpatched.** In particular, do
not rewrite upstream tests that happen to drive a blocked command — compile the
lockdown off under `cfg(test)` and let the few tests that assert it opt back in.
Flipping upstream assertions means flipping them again after every codex bump,
and deletes real upstream coverage in exchange for nothing.

## Caveat

**Patches are per-version.** A patch file is verified against one tag and
nothing else. A new codex release needs its own patch file — usually a straight
copy, since the touched code is stable, but it needs `git apply --check`
against the new tag rather than an assumption.

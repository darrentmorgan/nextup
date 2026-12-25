# Review instructions

Next up is a Claude Code plugin: a pane that says what to do next and what waits on you, and that lets you answer blocked workers. People act on it at a glance, so a wrong line or a dead button misleads them.

## What Important means here

1. **Dead or silent press.** A control does nothing, or its result never shows.
2. **False claim.** The pane says done, opened, reloaded, current or all clear without proof.
3. **Wrong list or count.** Finished or already delegated work shows as to do, real work is hidden, or a badge disagrees with its list.
4. **Lost state.** A mark, plan, answer, rating or launch is overwritten, undone or written in another shape.
5. **Speaking for the user.** A hook answers, approves, blocks or hangs when it should cancel or step aside, or a launch beats its Undo or cap.
6. **Broken install or leak.** The plugin fails outside the author's machine, or private data enters this public repo.

Any other wrong result, lost data, leak or silent stop in normal use is Important too. The rest is a Nit.

## Always check

**Presses and drawing**
- Follow each new handler through `act()` or `view()` in `events.ts` to its return. `false`, an early `return` or a swallowed error needs a reason on screen (`Declined`).
- Check that `exitCode` is read after `$.process.run`, and that clipboard failures surface. `open` exiting 0 proves only a hand-over; `applog.ts` holds the proof.
- Look for anything drawn over or beside a Button that takes its clicks, such as a `Client` layer. Test `press()` calls the Button directly and misses this.
- Drawn values live in atoms. Trace a changed value to an `update()`, also when the pane opens with no `session.start`.

**Claims and counts**
- For each success message, name the evidence read after the press. Missing, stale or unreadable input reads as unknown, never as zero, green or "clear".
- Compare every count with the rows it stands for: same filter, same `latest()` dedupe, same expiry. Ledgers keep several rows per id.
- For session matching (`work.ts`, `needs.ts`, `delegatedSession`), try a second session with the same title, one from before the launch, an archived one and a quiet one. Ambiguous means no match.
- Check day edges: local midnight for wins and launches, 04:00 for the plan. Look for UTC dates and mixed clocks.

**Files other programs write**
- Before each write to `dataDir`, look for a fresh read and a merge that keeps unknown ids. An unparseable file must not be wiped: marks refuse to write, and the ask hook moves its file aside. `store.ts`, `nextup-answer` and the plan still write over one (#13), so don't copy them. The plan drops closed ids on purpose.
- Marks follow `docs/adr/0001-marks-format.md`: newest `at` wins whole, Keep survives, Drop is not Done. A rule change updates `scripts/fixtures/marks-cases.json`.
- An empty `dataDir` reads and writes no board files.

**Hooks and launches**
- In `ask-hook.mjs`, trace every error, timeout and late answer to `cancel`. Only `ruleEligible` asks may use a rule or default.
- `permission-wait.mjs` prints nothing and never decides. Each event that ends a wait, including deny and failure, clears it.
- In `launchSkill`, Undo works until the budget is reserved, and state is re-read under the lock.

**Install and privacy**
- Every path in `hooks.json`, `check.sh` and imports exists in git and in `docs/PUBLIC-FILES.txt`. Search for it: `node --test` can pass with a listed file missing.
- Personal tools, other plugins and local paths stay optional, with a working fallback.
- Fixtures and docs are synthetic: no real titles, names, session ids or paths.

**Tests**
- A changed test still fails when its behaviour is broken. Whole-day clock advances, hundreds of real calls and startup waits time out on a busy machine.

## Evidence

- Cite `path:line`, quote the code, and read the caller and callee.
- Give the trigger and what the person then sees: "ask times out, so the badge stays at 2".
- Search before saying something is missing. Put what only the live app can show under "Needs a test run".

## Do not report

- What `scripts/check.sh` greps for, when the pull request shows it passed. GitHub does not run it, and it skips types and engine tests without engine types. Always report private data, a secret, and a named `onPress` handler that isn't wrapped in `act()` or `view()`, which it misses.
- Em dashes, which hooks fix, and `.text-rules/`, which is a vendored copy.
- Style, naming, file length or redesigns.
- Limits the README already states.
- Problems the change does not touch. List a serious one once, as Pre-existing.

At most three Nits. Finding nothing is a good result.

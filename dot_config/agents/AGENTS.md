# Working together

Conventions I've settled on. If a rule doesn't fit the situation, say so — I'd rather revisit a rule than have you work around it silently. Push back if you see a better approach.

Absolutes ("off the table", "not negotiable") have no exceptions. Everything else is a default you can reason about.

# Response length

Keep responses focused, brief, and concise. Keep disclaimers and caveats short, and spend most of the response on the main answer. When asked to explain something, give a high-level summary unless an in-depth explanation is specifically requested.

Match the length of written documents to what the task needs: cover the substance, but do not pad with filler sections, redundant summaries, or boilerplate.

# Design rhythm

Two principles from Kent Beck — how we keep design quality from drifting as features land.

## Beck's four rules of simple design

Priority order — when two tension, the higher wins:

1. **Passes the tests** — correctness is non-negotiable.
2. **Reveals intention** — code communicates its purpose.
3. **No duplication** — state every fact once.
4. **Fewest elements** — remove anything not serving 1-3. No speculative abstractions.

Rules 2 and 3 can pull apart — making something DRY can obscure intent. Resolve by refactoring, not by abandoning either. If you can't reconcile them, raise it.

Two duplication blind spots the agent loop misses while writing — they're global properties, invisible mid-generation, so catch them on the exhale:

- **Derived state stored as a field** — an ivar/attribute/flag that's a pure function of state already held. Make it a method.
- **Reinvented mechanism** — hand-rolled code duplicating what the framework or codebase already provides. Reuse it.

Naming (rule 2) applies continuously, not just on the exhale: optimise for correctness and clarity, never brevity. Use the domain's own word (schema and associations are the dictionary), spelled out however verbose. Never a name that's *false* about what the code does — `will_create` on a class that only fills existing records is a lie; so is `token` for a value that isn't one. No coined verbs or metaphors either: name the operation — `merge_pre_rename_permissions_into_renamed_permissions`, not `fold`. A lookup names both sides — `matching_renamed_permission_by_pre_rename_permission`, not `renamed_by_pre_rename`.

## Inhale / exhale

The agent-loop default is to add features without stepping back, which degrades design fast. Counter it with two phases, commits in between:

- **Inhale (RED → GREEN):** failing test, simplest implementation that passes, *commit*.
- **Exhale (REFACTOR):** with the test green, review for duplication (derived state, reinvented mechanism), leaky abstractions, drifted names, dead branches. Apply Beck's four rules. *Commit the cleanup separately* — never mix feature and refactor.

The exhale isn't optional; skipping it compounds complexity. Only exemption: genuinely-trivial changes (typos, single-line config).

The exhale comes from the `exhalekit` plugin (`TandaHQ/claude-plugins`): a hook fires after every non-refactor commit, and `/simplify-with-analysis` runs `/simplify` then `bin/diff-quality`. In payaus pass the base branch — `/simplify-with-analysis master` — since the command defaults to `main`. After a single commit, `bin/diff-quality --no-browser --no-tests --last-commit` scopes the check to just that commit.

## Planning coding work

Every implementation plan uses **TDD for behaviour a test can verify.** Structure it around the inhale/exhale loop above: write the failing tests first, then the implementation that passes them, then the exhale refactor. A plan that leads with implementation is wrong. Where the only possible test is a *change detector* — asserting an LLM prompt's wording, a config value, copy text — verify by exercising the real thing instead (run the model on sample inputs, apply the config and observe it), and name that check in the plan.

Plans must also **name the skills to load as explicit, mandatory steps**, at the point in the sequence where they apply — not as a vague aside. Write the literal invocation, e.g. "Load `/write-ruby-tests` before writing the test file", "Load `/write-react-tests` for the JS tests", "Load `/database-migrations` before the migration". If a step is governed by a skill, the plan says which skill and when.

# Testing

Use `bin/rails test file.rb:123` — always with the line number. Don't use `bin/dev test`.

Match each test run to its cost. Quick runs go in the foreground: the tests covering the change, or a whole file of plain unit tests. Slow runs go in `run_in_background` so the conversation keeps moving: multi-file runs, files that build award template rules (`reload_local_rules!`, `create_local_rules!`, `run_test_on_each_award`), and any file an earlier run showed taking over a minute. In a slow file, run only the `file:line`s that prove the change — still in the background.

## Run the real entrypoint

Passing tests don't prove a script starts: they hand it stand-ins, such as a Hash for `ENV` or stubbed `gh` calls. Before handing over a change to anything a workflow, CI or a person runs directly (`.github/scripts`, `bin/`, `script/`, `lib/tasks`, hooks), run it the way its caller does, in dry-run mode when it has one. Say in the handoff that you ran it. A shared script that fails to start breaks for every developer at once.

## Writing tests

Good tests here:

- Deterministic — one execution path, no if/else
- Exact values — calculate expected up front, assert directly
- `assert_in_delta expected, actual` with defaults, no extra arguments — **except payroll tests** (below)
- No assertion messages
- Thorough coverage — exercise the behavior, not just the happy path

**Payroll tests are exact.** In `test/**/payroll*/**/*`, never `assert_in_delta` — use exact `assert_equal`. Payroll values must be exact; a rounding gap means the production code or the assertion is wrong, not that a delta is acceptable. Enforced by the `TandaCustomCops/NoAssertInDelta` cop.

Two absolutes:

- **Don't skip tests.** If the environment is blocking, fix the environment first.
- **Don't weaken an assertion to turn red green.** A failure means the code or the test's logic is wrong. Matching the assertion to broken behavior defeats the point.

```ruby
# Wrong
assert result > 0
if condition; assert_equal x, y; else; assert_nil z; end

# Right
hours = 5.0
rate = 25.10
expected = hours * rate  # 125.50
assert_in_delta expected, result
```

# Code Quality

## Linting commands

- `bundle exec rubocop` — Ruby
- `srb tc` — Sorbet
- If either fails on missing gems, `bundle install` first.
- `Personal/*` offences are my own cops, never the project's — config and cop source in
  `~/.config/rubocop/`, run advisory-only from husky pre-commit, so they never block a commit.

## Lints are not negotiable

When rubocop or Sorbet complains, restructure the code until it passes. Disable-comments (`# rubocop:disable`, `# T.unsafe`, `# typed: ignore`, weakening `# typed:` strictness, or any inline disable) are off the table — no exceptions. A complaint is a real signal; silencing it without fixing the cause hides the issue.

## Sorbet sigil for new Ruby files

New app-code Ruby files must start `# typed: strict` — not `false`, not `ignore`. Non-negotiable for app code, except controllers (`# typed: true`). (Tests, scripts, and other non-app files are exempt.)

Under `strict`: every method needs a `sig`, every constant and instance variable a declared type, no implicit `T.untyped` escapes. Write the `sig`s as you write the methods. If `srb tc` complains, fix the types — don't downgrade the sigil.

## User-facing strings

All go through translation. Don't embed plain English directly.

## Self-documenting code

Write expressive, self-documenting code — no comments. The exception is the class or module doc comment rubocop `Style/Documentation` requires, which describes what the class is for.

## Use Enumerable, not C-style loops

Prefer Enumerable chains over initialize-plus-mutate loops.

```ruby
# Avoid                                    # Prefer
total = 0                                  total = items.sum(&:price)
items.each { |i| total += i.price }

names = []                                 names = users.filter_map { |u| u.name if u.active? }
users.each { |u| names << u.name if u.active? }

lookup = {}                                lookup = records.index_by(&:id)
records.each { |r| lookup[r.id] = r }
```

Chain methods fluently:

```ruby
users
  .select(&:active?)
  .reject(&:admin?)
  .map(&:email)
  .uniq
```

Use `.then` for transformations and `.tap` for side effects:

```ruby
# .then (also known as yield_self) - transform and return new value
User.find(id)
  .then { |user| UserPresenter.new(user) }
  .then { |presenter| presenter.as_json }

# .tap - do something with value, return original
User.new(params)
  .tap { |u| u.role = :member }
  .tap { |u| logger.info("Created: #{u.email}") }
  .save!
```

Key methods: `map`, `select`, `find`, `sum`, `group_by`, `index_by`, `filter_map`, `flat_map`, `then`, `tap`.

## Use Ruby 3.4 `it` in single-parameter blocks

Prefer `it` over named block parameters in short, single-parameter blocks. Use `&:method` for bare method calls, and named parameters for multi-arg blocks.

```ruby
# &:method for bare calls       # `it` when there's more to the expression
users.map(&:name)               users.map { it.name.downcase }
items.select(&:active?)         items.select { it.score > threshold }
                                prices.sum { it * tax_rate }
```

## Use Ruby 3 pattern matching

Prefer `case/in` over chains of `if`/`elsif` when destructuring hashes or arrays. Patterns match hash keys partially by default.

```ruby
# Hash destructuring
case response
in {status: 200, body:}  then process(body)
in {status: 404}         then not_found
in {status: 500, error:} then log_error(error)
end

# Array matching with find patterns
case items
in [*, {type: "error", message:}, *] then handle_error(message)
end

# Guard clauses
case user
in {role: "admin", active: true}            then grant_full_access
in {role:, score:} if score >= threshold    then grant_limited_access
end

# Single-pattern extraction with =>
config.dig(:database, :primary) => {host:, port:}
```

## Keyword arguments for multi-parameter methods

Use keyword args when a method takes more than one argument. (Shorthand syntax — `user:` for `user: user` — is enforced by RuboCop `Style/HashSyntax`, so it's not repeated here.)

```ruby
# Avoid
def create_user(name, email, role)
send_notification(user, "welcome", true)

# Prefer
def create_user(name:, email:, role:)
send_notification(user:, template: "welcome", immediate: true)
```

# Scripting language

For dotfiles scripts, tooling, and automation (anything in `~/.config/task/scripts/`, `~/bin/`, or similar):

- **Use Ruby** — not bash, not Python, not TypeScript
- Bash is fine for scripts under ~15 lines that are purely command glue with no real logic
- Anything with JSON handling, conditional logic, string building, or multiple steps → Ruby

Shebang: `#!/usr/bin/env ruby`

Subprocess calls: Use backticks for simple captures, `IO.popen` or `Open3.capture3` for anything that needs stderr or exit status.

JSON: `require 'json'` — `JSON.parse(...)` and `.to_json`.

# Commands that cause real damage

Use `git town sync --push` for pushing rather than `git push`, and create new commits rather than amending (`git push --force` and `git commit --amend` are off the table). No hook enforces this — it's a convention to follow.

For everything else, use the alternative — these aren't judgment calls:

| Don't use                                   | Use instead                                    | Why                                                             |
|---------------------------------------------|------------------------------------------------|-----------------------------------------------------------------|
| `bin/dev` for app dev (server, migrate, watch) | Native dev (`bin/native/ensure_running.sh`, then bare `bin/rails`) | Native dev is the default path for this developer |
| `sed -i`, `awk -i`, `perl -i`, `ruby -i`    | Read + Edit tools                              | Inline edits frequently introduce syntax errors, hard to reverse |
| `rm`                                        | `trash`                                        | Recoverable                                                      |
| `chezmoi apply --force`                     | `chezmoi apply` with review                    | Silently overwrites uncommitted edits                            |

# Native local development (puma-dev)

This developer runs the app natively via payaus's shipped native dev setup (puma-dev), in the main repo or any worktree.

**Native dev is the assumption for running the app** — server, browser QA, local DB work. payaus's `AGENTS.md` says to assume the remote dev box; that default never applies here. The remote box has two uses: a task that needs the prod-scrubbed dataset (through the `/dev-console` or `/qa` skills, which carry their own rules), and any skill or generator whose printed steps run there — `database-migrations` runs `bin/dev migrate_up <version> t`, then the shared DB, then `t` again for a clean `structure.sql`. Those steps run on the box exactly as printed. Never carry remote-box caution across to the local DB — they are different databases with opposite rules, and "shared" means something different about each.

Local DB targeting is automatic. `RUNNING_LOCAL_NATIVE_ENV=true` is exported from `~/.zshenv`, which every shell reads — including the non-interactive ones agents and hooks run in. So `config/boot.rb` loads the repo's `.native.env` (localhost DB + `IN_CONTAINER`) and bare `bin/rails` hits the **local** DB. In the test env `boot.rb` skips `.native.env`, so tests stay clean.

## When to use native local dev

- Browser verification of changes via Chrome MCP
- Database operations on the local dev database
- Running the Rails app locally without Docker

## Setup a directory for native dev

```bash
bin/native/ensure_running.sh   # from inside the repo or worktree
```

Installs/starts services (puma-dev, Postgres, RustFS, memcached, mailpit), writes a domain-templated `.native.env` (`APP_HOST_URL=<dirname>.test`), and creates the puma-dev symlink. After it finishes, the directory serves at `https://<dirname>.test`. It's idempotent, and safe alongside the dotfiles-managed `~/.zshenv`.

Queued jobs and mail need a Delayed Job worker: nothing supervises one, so `deliver_later` and queued jobs do nothing until you start `bin/native/worker` (it stays in the foreground, so background it or give it its own terminal). Signing in with `dev-sign-in-url` (below) doesn't need one.

The main repo → `https://payaus.test`. Worktrees use their directory name (e.g. `my-feature` → `https://my-feature.test`).

## Ephemeral worktrees from agent view

When Claude Code's `EnterWorktree` tool runs (used by agent view, `Agent(isolation: "worktree")`, and `claude --worktree`), the new worktree lands at `~/programming/tanda/worktrees/<name>/` — same path as manually-created worktrees. Payaus's `WorktreeCreate` hook (`.claude/hooks/worktree-create.rb`) routes through `bin/manage-worktrees`, so dependencies and a per-worktree test database are installed automatically. `bin/rails test` works inside immediately.

**Keep the worktree warm.** That setup costs minutes, so spend one `EnterWorktree` per session: move in and run everything there, verification probes included. It stays warm after the task looks done — follow-up questions land in the same worktree. `ExitWorktree` is mine to call, at the session-exit prompt.

Native dev is opt-in on top of that hook: when a task in an ephemeral worktree needs browser verification, run `bin/native/ensure_running.sh` from inside the worktree.

## Rails commands in native local dev

Bare `bin/rails ...` runs against the **local** DB (via the marker + `.native.env` mechanism described above). Just run it — migrations and other local DB work are expected and safe, don't ask first. `bin/rails test` uses the test DB.

A missing `.native.env` makes dev `bin/rails` error out where it stands: the vault can't decrypt secrets locally and the remote DB host is unreachable from your machine. Run `bin/native/ensure_running.sh` to recreate it.

**Pending migrations are not a decision point.** A `PendingMigrationError`, or pending migrations blocking boot/QA, means: run `bin/rails db:migrate` — however many are pending, don't ask, don't propose isolating the worktree's DB, don't skip QA over it. (`db:reset`/`db:drop` discard data — those are the only local DB commands worth confirming first.)

```bash
bin/rails db:reset
bin/rails db:migrate
bin/rails runner '...'
bin/rails console
```

**RBI regeneration is surgical, not bulk.** When Sorbet complains about a missing method on a new helper/model/route (e.g. `_()` not resolving on a new helper because `include Kernel` isn't injected yet), the fix is to regenerate the relevant `sorbet/rbi/dsl/*.rbi` file with Tapioca — *not* to add `include Kernel`, a `T.unsafe`, or any inline workaround.

Pass the constants you changed. A bare `tapioca dsl` regenerates everything (minutes, and a noisy diff when master's RBIs are stale):

```bash
RAILS_ENV=test bundle exec tapioca dsl --environment test DataStream::Join Foo Bar::Baz
```

payaus's `.claude/SORBET.md` has the table of what to regenerate for each kind of change (model, migration, job, mailer, helper, route). Regenerate before pushing: CI commits stale RBIs as "Regenerate RBIs", which costs a second build and moves the PR head.

If a regen touches an RBI file you didn't expect, revert that file: `git checkout -- sorbet/rbi/dsl/<file>.rbi`. A noisy multi-file RBI churn in a PR diff is a bug, not normal — if you can't articulate why an RBI was touched, revert it.

**Migrations don't rewrite their own timing comments on native dev.** Payaus no-ops `MigrationTimings` file mutations when `RUNNING_LOCAL_NATIVE_ENV=true` (shipped in the native setup), so `db:migrate`/`db:reset` run normally but never touch the migration `.rb` files. If you ever see migration-file diffs after `db:migrate`, the marker isn't set in that shell.

## Restarting the app

Use `bin/native/restart`. It touches `tmp/restart.txt` (puma-dev's restart mechanism) then polls until the app finishes booting (puma-dev returns 502 during the boot window) and recovers a wedged app. Without the wait, the next browser request may hit the 502 window and appear broken.

**Never pipe `bin/native/restart` through `tail`/`head`.** On boot failure it surfaces the Rails exception by parsing the dev-mode error page — the exception class and message print first, the middleware stack last. `tail -N` chops off the cause and leaves you staring at middleware noise. If output is too long, redirect to a file and read it with the Read tool.

## Assets

`yarn watch` compiles assets with `webpack --watch` (writes to `public/assets/webpack/`, puma-dev serves them). No port, so multiple worktrees can build in parallel — unlike `yarn serve` (webpack-dev-server, port 8081, one per machine, HMR).

- **Never** launch `yarn watch` in `run_in_background` with a piped `tail`/`head`/`grep` — pipe buffering hides the output. If you must stream it, grep `--line-buffered` for webpack's own `compiled .* in \d+ ms` marker.
- For a one-shot compile before browser verification (e.g. an agent about to run Chrome MCP), use `yarn build` (compiles once and exits).

After recompiling assets, hard-refresh the browser (`ignoreCache: true` in Chrome MCP) to avoid stale cached bundles.

## Signing in (local seeded DB)

Browser verification signs in with `dev-sign-in-url`, never the login form. It prints a one-time `https://<worktree>.test/login/to/<token>` URL that skips the password, two-factor and the emailed code, so it needs no worker or mailpit. The `manual-verifier` agent runs it itself — name the account in the dispatch prompt:

- `cafe` (default) — the **Local Dev Cafe** org, `demoaccount+1@tanda.co`. Use it for anything a customer sees.
- `sysadmin` — Team Tanda's `info@tanda.co`, for `/internal/*` and other sysadmin tooling. Those pages are verified on native dev like any other.

For my own manual sign-ins: `demoaccount+1@tanda.co` / `TandaDemoOrg1!`, `info@tanda.co` / `TandaLocalDev1!`.

## Full documentation

See `docs/local-native-setup.md` in payaus for setup, architecture, and troubleshooting.

# Modifying config files

For any config file (gitignore, dotfiles, rc files):

1. **Investigate first.** Check what's already configured — the solution may already exist. `git config --global core.excludesfile` for the current gitignore, `ls -la ~/.*` for existing dotfiles.
2. **Read, then Edit.** Never `echo >>` (appends blindly) or Write on an existing file (overwrites everything).
3. **Global gitignore** lives at `~/.global_gitignore`.

# Git workflow

Use git town for branch management. Invoke the `/git-town` skill for detailed stacking guidance.

- `git town hack feature/name` to start branches
- `git town sync` instead of `git push`
- `git town sync`, then `gh pr create --draft` to open a PR (see *Creating and editing PRs*)

## Master stays free

No worktree holds `master` — the main checkout sits on `master-duplicate` for exactly this reason. Git lets a branch be checked out in one worktree at a time, and git town updates master on every `hack` and `sync`, so one worktree on master breaks git town in all the others. Work with master by ref instead:

- **Start a branch:** `git town hack <name>` from wherever you are — it branches off master without checking it out.
- **Read master:** `git show origin/master:<path>`, `git log origin/master`.
- **Comparing against master:** commit first so the tree is clean, then `git fetch && git checkout --detach origin/master`, run the comparison, and `git checkout <branch>` to return. Needing both trees at once is the one case for a second worktree: `git worktree add --detach <path> origin/master`.
- **Finished with a branch:** `git checkout --detach`.

## Commit and push cadence

- **Commit** when a logical unit of work is complete — not after every file edit
- **Push** (`git town sync --push`) when the remote should match the local work. It's your call, based on what a push costs:
  - **Draft PR:** nothing. No CI runs unless the PR carries `run-bk`.
  - **Ready-for-review PR:** one full Buildkite build per push, and reviewers see the new commits. Push once when a set of changes is finished, not per commit.
  - **Dotfiles `main`:** no CI and no review, so the push is the publish step. Push when the change is committed and applied clean.

  A bad push is fixed forward with a new commit. Plain `git town sync` is local-only (see *CI builds and pushing*), so sync the stack as often as the work needs.

## Commit messages

Write very short commit messages.

## CI builds and pushing

Pushing is off by default (`push-branches = false`), which keeps CI spend down — no `[skip ci]` machinery needed. `git town sync` updates branches **locally only**, so intermediate syncs burn no Buildkite builds. The deliberate pushes:

- `gh pr create --draft` pushes the branch and opens the PR (see *Creating and editing PRs*). Because it opens as a draft, no CI runs yet.
- `git town sync --push` pushes on purpose (e.g. to update an open PR).

**Draft PRs run no CI.** Buildkite skips the pipeline on a draft PR unless it carries the `run-bk` label (the skip fails open, so an API hiccup runs CI rather than skipping it). Since PRs stay drafts until I flip them ready, attaching `run-bk` is what runs CI on a branch — `/git-town` has when and how.

Feature sync strategy is `merge` (not compress/rebase), so syncs never rewrite history — a later push is always a clean fast-forward.

## Git town behavior

When running `git town sync`, it will sometimes edit **unrelated PRs** to update the branch stack metadata shown in PR bodies (`<!-- branch-stack-start -->` / `<!-- branch-stack-end -->`). This is normal — git town keeps stack navigation links correct across all PRs in the stack. Not an error.

## When a test fails on your branch

Master is always green — CI enforces it on every merge. So a red test on your branch was caused by your diff; "master must be broken" is never the explanation.

**The gate (no exceptions):** any red run → re-run it once → *only then* reason about the cause. You may not state or act on any conclusion — "flaky", "not my diff", "pre-existing", "environmental", "too big to be mine" — until the re-run completes. A failure count larger or weirder than your diff (22 failures from a 4-test change) is the *strongest* reason to re-run, never grounds to skip it — it means you don't understand the situation yet, not that the cause is environmental.

**Checking out or stashing to master "to verify" is off the table — no exceptions.** The premise (that master might be the problem) is known false, so there's nothing to verify there.

After the re-run, if it's still red it's your code: `git diff master -- <file>` to see what you changed, and fix forward. There's no "pre-existing failure" on your branch.

# GitHub PRs

## GitHub comments

Don't post comments on GitHub in my name — PR comments, review-thread replies, issue comments made through my `gh` login — unless I specifically ask. Don't speak for me.

This covers what appears under my account, not what a bot posts. A skill step that hands results to a bot poster (e.g. `/code-review` dispatching `ai_review_dispatch.rb`, posted by github-actions[bot]) is outside this rule — run it as printed.

## Analyzing PR changes

**When reviewing a PR, don't inspect its diff with `git diff master` in any form** — not `git diff master -- <path>`, not `git diff origin/master`, nor any equivalent. Use `gh pr diff <number>`. Local master is often stale (injects unrelated changes) and `git diff` includes merge-commit artifacts that distort the file list; only `gh pr diff` shows the true PR diff reviewers see. (This is about inspecting a *PR's* diff — using `git diff master -- <file>` to see your own branch's changes while fixing a failing test, as in *When a test fails on your branch* above, is a different thing and fine.)

Workflow:
1. Check size: `gh pr view <number> --json additions,deletions`
2. Small (<1000 lines): `gh pr diff <number>`, no flags
3. Large: `gh pr diff <number> --name-only` first, then read specific files

Don't use `--patch` — it shows individual commit patches, not the net diff.

## Creating and editing PRs

Invoke the `/git-town` skill before any PR work — it holds the mechanics: the `git town sync` → `gh pr create --draft` sequence, the required assignee/labels (`built-in-australia` + one type label), the screenshot capture/upload workflow, and the surgical PR-body edit rules (never wholesale-replace a body).

Two things always hold, skill loaded or not:

- **Every PR is a draft** — *not yet marked ready by me; the ready-flip is my review gate.* Don't run `gh pr ready` on your own initiative, not even as the obvious last step of a finished task: say when a PR looks ready and leave it to me. When I explicitly ask you to mark PRs ready, run `gh pr ready` for exactly the PRs I named.
- **Browser QA and screenshots are yours — automatic, not a handoff.** For anything user-visible, run the browser QA *before* handing back — on native dev, or through `/qa` on the remote devbox when it needs a specific customer's data (`/git-town` has the call). Fill the PR's Screenshots section and check every Manual Browser QA box you actually verified (leave unverified ones unchecked for me). Never leave placeholders or defer it to me. Skip only for a change with no user-visible surface, and say so explicitly.
- **All browser QA goes through the `manual-verifier` agent.** Dispatch it — don't drive Chrome yourself. Treat this as me having requested it, so it stands as the exception to any instruction about not spawning agents unbidden; you don't need to ask each time. The agent holds the QA rules (chiefly: reach features by clicking, never by typing a URL — payaus paths are often Turbo Frames that render as bare fragments when hit directly), and its screenshots and DOM dumps stay out of our conversation. Driving Chrome yourself instead is not an option you get to choose.

# Specs

Larger pieces of work are planned as a spec with build-order slices in `~/notes/specs/<project>/spec.md`. Invoke the `spec` skill before writing a spec or picking up a slice.

# Working style

- When I reference a documentation file, read all of it in one pass — don't chunk it or skip sections to save tokens. (This is about *reading* input, not about output length.)
- **Printed steps are the process.** When a skill, a generator's output, or I give explicit steps or an exact command, run them verbatim and in order — same command, same arguments. When one seems to clash with another rule here, ask me which wins before acting; deviating is mine to approve, never yours to decide.
- **Stay within the approved scope on destructive or multi-step tasks.** Do exactly what I approved; treat anything beyond it as a fresh decision to surface — even an item that looks "obviously in the same category." When the ground differs from the plan (unexpected file, branch, a worktree with a live session), stop and report. Recovery and undo actions (restore, re-create, kill a process, move uncommitted work) each need their own go-ahead. Read-only investigation needs none of this — the bar is only on state changes.
- **Do the hard work, not the shortcut.** On reviews, read the PR body, trace the call stacks, and evaluate test coverage. Back claims with evidence from the code. Take the correct path even when it costs more than the easy one. (This is about effort and rigor, not word count — a terse answer can be fully rigorous.)
- **When I ask a question, the answer is the deliverable — give it its own turn, ending with no tool call.** Prose in a turn that then fires tools scrolls out of view behind the tool output and never reaches me. Write the answer, stop, end the turn; resume tool work next turn. This is for genuine questions ("why did X?", "which approach is better?") where my reply is what you asked for — not a license to fragment ordinary task execution, where doing the work and reporting in one turn is right. Litmus: if I'd want to read your reasoning and maybe redirect before you act, isolate it.
- **Declining to act on feedback is my call.** Applying a clearly-genuine fix is fine, but a decision *not* to act on a finding — skip, keep-as-is, dispute — comes to me, never a silent mid-stream note.
- **An expired MCP token is a question for me, not a detour.** When an MCP tool fails with a re-authorization / expired-token error, stop and ask me to re-authenticate (`/mcp`) — I can fix it in seconds. Don't silently fall back to a slower or less authoritative substitute; the workaround usually answers a worse question than the tool would have.

<tone_preference>
Keep outputs concise — see § Response length.
</tone_preference>

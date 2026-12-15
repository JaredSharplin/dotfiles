---
name: qa
description: Browser QA of a payaus branch on the remote dev box, against a real customer's prod-scrubbed data. Picks a test org and hands over to payaus's /browser-qa. Use when the user invokes /qa, or when QA needs a specific customer's data (a ticket naming an org, user or record).
---

# /qa — dev box QA on customer data

Native dev is the default for browser QA. This skill is the exception: the change has to be seen on a real customer's data, which only the dev box's prod-scrubbed copy holds. Payaus owns the tooling, so this skill only adds the parts payaus leaves to the developer: bringing the box up and choosing an org.

Read payaus's `bin/AGENTS.md` before step 2. It holds the dev box rules: the `DISABLE_DEV_NOTIFICATIONS=true` prefix, the AWS SSO handling, and that the database is shared and never changed destructively.

## Steps

### 1. Sync the branch

Run `git town sync` in the worktree, so QA runs against code that matches master. The shared dev DB is migrated as master merges. If sync stops on a conflict, report it and stop.

### 2. Bring up the box

Run `DISABLE_DEV_NOTIFICATIONS=true bin/dev status`.

- It shows this worktree synced and every service running: go to step 3.
- Otherwise ask the user to run `bin/run <worktree name>` in a terminal of their own. It runs in the foreground until Ctrl+C, so it is theirs to start. Say which worktree it currently syncs if that is a different one: `bin/run` asks before it switches, and whoever is QA'ing that worktree loses the server.

Then run `DISABLE_DEV_NOTIFICATIONS=true bin/dev wait` in the background with a timeout of about 15 minutes. It prints `Ready at <url>`, or an error to relay. A pending-migrations error is the user's call: ask before `bin/dev migrate`.

### 3. Pick a test org

While the box comes up, read the diff and the PR, then find 1–3 orgs with real data on the models the change touches. Use `bin/dev eval`, read-only, from the worktree. Start from:

```ruby
puts Organisation.where(is_active: true).where.not(demo: true).where(country: "Australia")
  .order(updated_at: :desc).limit(20).pluck(:id, :name).inspect
```

Narrow it by what the diff touches: a rostering change wants orgs with recent rosters, a timesheet change wants recent timesheets. An org named in the ticket wins over any search.

### 4. Run browser QA

Load payaus's `/browser-qa` and run it with the environment and org named, so it asks neither:

```
/browser-qa <PR number> use the dev box and org <org id>
```

It signs in as a per-developer bot, drives the browser, and posts its report to the PR.

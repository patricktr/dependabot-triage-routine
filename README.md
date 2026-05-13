# Dependabot Triage Routine

A GitHub-Actions template for **centrally tracking Dependabot security advisories
across every repo you own**. One tracking repo, weekly snapshot, optional auto-merge
dispatch — designed to be paired with an external scheduled agent that classifies each
advisory and opens a weekly triage issue.

## How it works

Every Monday at 12:00 UTC, a workflow in your fork:

1. Lists every non-archived, recently-pushed repo under your account
2. Pulls each repo's open Dependabot alerts
3. Writes the merged snapshot to `data/alerts.json` on a dedicated `state` branch

Your scheduled triage agent then:

4. Reads the snapshot from the `state` branch
5. Classifies each advisory (auto-merge / await approval / defer / skip)
6. Records decisions in `decisions.md` on the `state` branch
7. Opens a `triage`-labeled issue summarizing the week
8. For PRs classified as auto-merge eligible, invokes `auto-merge-dispatch.yml`, which
   re-checks CI and squash-merges across whichever repo the PR lives in

Every Thursday at 13:00 UTC, a watchdog workflow verifies Monday's triage issue exists.
If not, it opens a `routine-missed` alert so you notice.

## Architecture: the `state` branch

The default branch holds **code only** — workflows, templates, this README. The `state`
branch is an orphan branch (no shared history with `main`) and holds **runtime data
only** — `data/alerts.json` and your populated `decisions.md`.

This split lets you fork the repo and pull upstream fixes without ever hitting merge
conflicts on your snapshot files.

```
upstream/main  ──────►  your-fork/main      (code; PRs flow back upstream)
                        your-fork/state     (your snapshots; never pushed upstream)
```

---

## Setup

> Throughout, replace `<you>` with your GitHub username (or org name).

### 1. Fork this repo

Click **Fork** on the GitHub page. Forking is recommended over "Use this template" so
you can pull future upstream fixes.

If you want your snapshots to stay private, make the fork private — your `state`
branch inherits the fork's visibility.

### 2. Create a Personal Access Token

The fetch workflow needs read access to Dependabot alerts across all your repos, and
the auto-merge dispatcher needs to merge PRs in repos *other than* the tracking repo.
The default `GITHUB_TOKEN` is scoped to a single repo, so you need a PAT.

Create a classic PAT at https://github.com/settings/tokens/new with:

- `repo` — list repos, read alerts in private repos, merge PRs across your repos
- `security_events` — read Dependabot alerts

(Fine-grained PATs work too if you scope them to "all repositories" with read on
Dependabot alerts and write on PRs.)

### 3. Add the PAT as a repo secret

In your fork: **Settings → Secrets and variables → Actions → New repository secret**.

- Name: `DEPENDABOT_READ_PAT`
- Value: the token from step 2

### 4. Enable Actions on your fork

In your fork: **Settings → Actions → General → "Allow all actions and reusable
workflows"**. For forks, Actions are disabled by default — make sure they're on.

### 5. Enable Dependabot alerts on the repos you want scanned

For each repo you want covered: **Settings → Code security and analysis → Dependabot
alerts → Enable**. Repos without Dependabot are still scanned but record 0 alerts.

### 6. Run the fetch workflow once to bootstrap the `state` branch

```bash
gh workflow run fetch-dependabot-alerts.yml --repo <you>/dependabot-triage-routine
```

Or in the UI: **Actions → "Fetch Dependabot Alerts" → "Run workflow"**.

The first run takes 1–5 minutes depending on repo count. When it finishes, verify the
state branch was created:

```bash
gh api "/repos/<you>/dependabot-triage-routine/branches/state" --jq '.name'
# Should print: state
```

You can view the snapshot at:
```
https://github.com/<you>/dependabot-triage-routine/blob/state/data/alerts.json
```

### 7. Set up your triage agent

See [**Setting up the triage agent**](#setting-up-the-triage-agent) below.

### 8. (Optional) Tell the watchdog where your agent lives

In your fork: **Settings → Secrets and variables → Actions → Variables → New repository
variable**.

- Name: `CLAUDE_ROUTINE_URL`
- Value: the URL of your scheduled agent

This URL appears in any `routine-missed` watchdog alert, making it easy to jump
straight to the agent's status page when it misfires.

---

## Setting up the triage agent

The triage step lives outside this repo so you can plug in whichever scheduled-agent
system you already use. The most turnkey path is a **Claude routine** — a scheduled
Claude Code session with Bash + `gh` CLI access — but n8n + Anthropic API, a self-hosted
cron + your own LLM, or another GitHub Actions cron in this repo all work too.

**Schedule:** weekly, ~1 hour after Monday's fetch workflow completes (e.g., Monday
13:00 UTC).

### What the agent reads

From the `state` branch of your fork:

```bash
# All open advisories, keyed by repo name
gh api "/repos/<you>/dependabot-triage-routine/contents/data/alerts.json?ref=state" \
  --jq '.content' | base64 -d

# Manual ignores + prior run history
gh api "/repos/<you>/dependabot-triage-routine/contents/decisions.md?ref=state" \
  --jq '.content' | base64 -d
```

Or via raw URLs:
```
https://raw.githubusercontent.com/<you>/dependabot-triage-routine/state/data/alerts.json
https://raw.githubusercontent.com/<you>/dependabot-triage-routine/state/decisions.md
```

### What the agent writes

- A `triage`-labeled issue in your fork summarizing the week
- An updated `decisions.md` on the `state` branch with a new Run History row
- For each auto-merge-eligible PR, a `workflow_dispatch` call to `auto-merge-dispatch.yml`
- For any critical-severity advisories, a separate `urgent`-labeled issue (escalated
  above the weekly triage)

### Starter Claude routine prompt

This is the production logic used by the routine that built this template — copy,
paste, replace `{OWNER}` with your username/org, and adjust the sensitive-package list
and severity floor to match your stack:

```
You are a weekly Dependabot triage routine for {OWNER}. Run every Monday at 13:00 UTC.

1. Fetch the snapshot from the `state` branch of {OWNER}/dependabot-triage-routine:
   - data/alerts.json — open advisories keyed by repo
   - decisions.md — manual ignores and prior run history

   If alerts.json's `generated_at` is older than 2 hours, trigger
   fetch-dependabot-alerts.yml first and wait (up to 5 minutes) before continuing.
   If the refresh fails or times out, surface a "⚠️ workflow refresh failed" warning
   at the top of the tracking issue and continue with whatever data is in alerts.json.

2. Parse the Active Ignores table in decisions.md. Skip any advisory whose ghsa_id
   appears there.

3. Group remaining alerts by ghsa_id (one advisory = one decision, regardless of how
   many repos it appears in).

4. Apply severity floor: skip low-severity. Triage everything else.

5. For each remaining advisory, find any matching open Dependabot PRs:

     gh pr list --repo {OWNER}/<repo> --author "app/dependabot" --state open \
       --json number,title,headRefName,mergeable,statusCheckRollup,files

   With GitHub's grouped security updates, a PR may bundle multiple advisories — treat
   each grouped PR as a single auto-merge decision (if any bundled bump fails
   eligibility, the whole PR needs approval). Extract any preview URLs from
   statusCheckRollup entries where `context` or `name` contains "vercel", "preview",
   or "deploy" — surface them in the approval block so they can be tested in-browser.

6. Classify each advisory:

   AUTO_MERGE (dispatch the auto-merge workflow — never merge directly):
     - A Dependabot PR exists, AND
     - The PR's statusCheckRollup is all SUCCESS, AND
     - One of:
       a) dependency.scope == "development" (devDependency)
       b) PR diff is lockfile-only (no manifest change)
       c) Patch or minor bump on a non-sensitive package

   AWAITING_APPROVAL (surface in tracking issue, never merge):
     - Major version bump, OR
     - Any bump on a sensitive package, OR
     - severity == "critical" regardless of bump size, OR
     - manifest_path matches auth/, billing/, payment/, middleware/, or api/webhooks/, OR
     - statusCheckRollup is failing or pending

   DEFER:
     - No fix version is available yet for the advisory

   SKIP:
     - Listed in decisions.md Active Ignores

   Sensitive packages (any bump requires approval — edit this list to match your stack):
     - Framework / runtime: next, react, react-dom, @vercel/*, tailwindcss
     - Auth / sessions: next-auth, @auth/*, @clerk/*, jsonwebtoken, jose, cookie
     - Crypto: bcrypt, argon2
     - Payments: stripe, @stripe/*
     - Data layer: @supabase/*, drizzle-orm, prisma, zod
     - HTML sanitization: dompurify, isomorphic-dompurify, sanitize-html, xss
     - Security headers: helmet

7. CRITICAL ESCALATION (do this FIRST, before the regular tracking issue):
   If any advisory has severity == "critical", check for an already-open `urgent`
   issue covering the same week. If none, open one:

     gh issue create --repo {OWNER}/dependabot-triage-routine --label urgent \
       --title "🚨 [URGENT] N critical Dependabot advisor{y/ies} — YYYY-MM-DD" \
       --body "<one block per critical advisory: ghsa_id, package, fix version,
                affected repos, recommended action>"

   Reference this issue from the regular tracking issue header.

8. Dispatch auto-merges. For each AUTO_MERGE classification:

     gh workflow run auto-merge-dispatch.yml \
       --repo {OWNER}/dependabot-triage-routine \
       --field repo=<target-repo> --field pr_number=<pr-number>

   The workflow re-checks CI before merging — you don't need to. After dispatching,
   verify each PR's final state:

     gh pr view <pr> --repo {OWNER}/<repo> --json state,mergedAt

   Only list PRs as "Auto-merged" in the tracking issue if state == "MERGED". PRs
   where the workflow refused to merge (CI flipped non-green at dispatch time) go in
   a "Skipped at dispatch" section.

9. Open the weekly tracking issue with label `triage`:
   - Title: "Dependabot triage — YYYY-MM-DD"
   - Body sections (in order):
     - 🚨 N critical advisories — see #<urgent-issue> (if step 7 fired)
     - ⚠️ Per-repo fetch errors — list from alerts.json._errors (if non-empty)
     - 🆕 Repos missing dependabot.yml — list from alerts.json._unconfigured
     - Run summary: N repos · N advisories · N auto-merged · N awaiting · N deferred
     - Awaiting approval: one block per advisory, with affected repos, PR links,
       branch name, any preview URLs, and a `gh pr checkout` command
     - Auto-merged: PRs where state == MERGED
     - Skipped at dispatch (if any)
     - Deferred (no fix available)
     - Skipped repos: archived, stale (>12mo)

   If a tracking issue already exists for the current week, comment on it instead of
   opening a new one.

10. Prepend a Run History row to decisions.md on the `state` branch:
      | YYYY-MM-DD | summary | [#NN](issue-link) |
    Commit and push to `state` (not main).

Hard rules:
- Never merge a PR directly — only via auto-merge-dispatch.yml
- Never close a Dependabot PR; if you want to ignore an alert, add it to decisions.md
- Never open a duplicate tracking issue for the same week — comment on the existing one
- If `gh` hits rate limits, pause and continue rather than failing the run
- Critical-severity ALWAYS gets a separate urgent issue (step 7), no exceptions

All operations above use the `gh` CLI. Your routine needs Bash access and a GitHub
token (same scopes as DEPENDABOT_READ_PAT: `repo` + `security_events`) available as
`GH_TOKEN` or pre-authenticated via `gh auth login`.
```

### Adapting to other agents

- **n8n / Make / Zapier.** Cron trigger → HTTP fetch state-branch files → LLM step →
  GitHub API call to open issue + dispatch.
- **GitHub Actions cron + Anthropic API.** Add a third workflow to this repo with a
  Monday-13:00 cron that runs your triage logic. Keeps everything on one platform.
- **Self-hosted cron.** Anything that can read raw GitHub URLs and call `gh` works.

---

## Updating from upstream

If you forked this template, pull future fixes:

```bash
git remote add upstream https://github.com/patricktr/dependabot-triage-routine.git
git fetch upstream
git merge upstream/main
git push origin main
```

Because all runtime state lives on the `state` branch (never on `main`), merges should
be conflict-free for routine snapshots — you'll only see real conflicts when you've
genuinely modified workflow files on your fork.

## Customization

- **Scan only some repos.** Edit `fetch-dependabot-alerts.yml` and replace the
  `gh repo list "$OWNER"` line with a hardcoded list or a `--topic` filter.
- **Change the schedule.** Both crons live at the top of their respective workflows.
- **Change severity thresholds.** These live in your triage agent, not the workflows —
  the fetch step records all open advisories regardless of severity.
- **Auto-merge across multiple owners.** The dispatcher hardcodes
  `${{ github.repository_owner }}`. To target a different owner, add an `owner` input
  to `auto-merge-dispatch.yml` and a corresponding PAT with cross-org scope.

## Files

| File | Purpose |
|------|---------|
| `.github/workflows/fetch-dependabot-alerts.yml` | Weekly snapshot job. Writes to `state` branch. |
| `.github/workflows/auto-merge-dispatch.yml` | Cross-repo auto-merge dispatcher. Invoked by the triage agent. |
| `.github/workflows/watchdog-monday-triage.yml` | Thursday watchdog. Opens an alert issue if Monday's triage didn't happen. |
| `.github/dependabot.yml` | Dependabot config for this tracking repo itself. The grouped-security-updates pattern can be a template for your other repos. |
| `decisions.md.example` | Template for the decisions log. The fetch workflow seeds the live copy onto the `state` branch on first run. |

## Notes & gotchas

- **Privacy.** The fetch workflow lists every repo under the owner (including private
  ones, given a properly-scoped PAT). The snapshot lives on the `state` branch of
  this repo — so if your fork is public, your snapshot is public too. **Keep your
  fork private if you don't want repo names and advisory details exposed.**
- **Rate limits.** For accounts with many repos, the alert-fetch loop can hit the
  GitHub REST rate limit (5000/hr). Repos that couldn't be fetched land in `_errors`
  in the snapshot — your triage agent should surface these.
- **First-run bootstrap.** On a fresh fork the workflow detects no `state` branch and
  creates it as an orphan branch. Subsequent runs commit normally.
- **PAT expiration.** Classic PATs can expire. If your weekly run silently starts
  failing, check whether the PAT is still valid.

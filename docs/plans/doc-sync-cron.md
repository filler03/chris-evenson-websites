# Plan: Google Doc → opencode → Website PR (cron, every 10 min)

Status: **SAVED FOR LATER — not implemented.**
Owner: Chris. Proposed by opencode session.

## Goal

Poll a shared Google Doc every 10 minutes. If its content changed, feed the
change as a **prompt into opencode** (model `opencode/deepseek-v4.1-flash`),
have opencode update the property-management website, then open a **PR for
review** (nothing auto-merges to `main`).

## Feasibility (verified read-only on this machine)

| Need | Status |
|---|---|
| cron daemon | running as root (`/usr/sbin/cron -f`); per-minute jobs already used |
| opencode headless | `opencode run` (v1.18.35) supports `--model`, `--agent`, `--dir`, `--auto`, `-f/--file`, `--format json` |
| model | `opencode/deepseek-v4.1-flash` listed by `opencode models` |
| opencode auth | `~/.local/share/opencode/auth.json` present |
| git push | non-interactive (`credential.helper=store` + `~/.git-credentials`) |
| open PRs | `gh` 2.45 authed as `filler03`, token scopes include `repo` |
| fetch Google Doc | egress to `docs.google.com` works (public-link export) |
| runtimes | node v26 (nvm), python3, curl, jq |

Caveat: the loop only runs while this machine is up. The existing
`bot-watchdog.sh` cron job suggests the box is always-on, but this is
unconfirmed.

## Decisions (from user)

- **Publish mode:** open a **PR for review** (nothing goes live until merge).
- **What the doc does:** it is a **prompt** fed into opencode, which makes the
  website changes (open-ended, not field-mapped).
- **Engine:** **opencode with `deepseek-v4.1-flash`** — not a raw LLM API.
- **Doc access:** public link ("anyone with the link → Viewer").

## Architecture

```
cron (*/10) ──▶ sync-doc.sh
                  ├─ flock (no overlapping runs)
                  ├─ curl doc export → /tmp, sha256 vs stored state
                  ├─ if unchanged → exit quietly
                  ├─ opencode run --model opencode/deepseek-v4.1-flash --auto \
                  │     --dir /root/Users/Chris-websites \
                  │     "<instruction>" -f /tmp/doc.txt
                  ├─ git checkout -b doc-sync/<timestamp>; commit; push
                  └─ gh pr create ...    (human reviews before merge)
```

Pushing the branch does not deploy (GitHub Pages deploys from `main`), so the
live site is untouched until the PR is merged.

## Proposed files / steps (NOT YET CREATED)

- `/root/Users/Chris-websites/scripts/sync-doc.sh` — the cron script. Mirror the
  `flock` + explicit `PATH` conventions of
  `/root/git-repos/Personal-Notes-Repo/deploy-bot-jf/scripts/bot-watchdog.sh`.
- `/root/Users/Chris-websites/scripts/.doc-sync.state` — last content hash
  (gitignored).
- `/root/Users/Chris-websites/scripts/.doc-sync.log` — run log.
- Optional dedicated opencode agent (e.g. `.opencode/agent/doc-sync.md`) to
  restrict edits to `Chris-Evenson-property-services/` so `--auto` cannot
  wander. Create via the `customize-opencode` skill.
- Cron line (added with `crontab -e`):
  `*/10 * * * * /root/Users/Chris-websites/scripts/sync-doc.sh >/dev/null 2>&1`
  with the nvm node path exported (cron's PATH lacks it):
  `/root/.nvm/versions/node/v26.3.0/bin`.

## Behaviors to bake in

- **First run only establishes a baseline hash** — no edit, no PR. Avoids a
  huge spurious PR on setup.
- **One change = one PR**, branch `doc-sync/<timestamp>`. `main` is never written
  automatically.
- **Concurrency lock** (`flock`) so runs never overlap.
- **Log every run** to `.doc-sync.log` (cron discards stdout/stderr).
- Large docs: pass the doc via `-f /tmp/doc.txt` rather than a huge CLI arg.

## Remaining loose ends (needed before implementing)

1. **Google Doc link** (public, "anyone with link → Viewer"). Needed to extract
   the file ID and verify the export URL:
   `https://docs.google.com/document/d/<ID>/export?format=txt`.
2. **Scope:** which site/page should opencode edit — only
   `Chris-Evenson-property-services/`? Confirm.
3. **Prompt wording:** who writes the instruction text that wraps the doc
   content? (Draft needed, or user-supplied.)
4. **Auto-agent:** create a restricted opencode agent, or run `--auto` and rely
   on the prompt to stay in the property folder?
5. **Machine persistence:** confirm the box stays up; otherwise add a
   boot/startup check to reinstall the cron line.

## Verification plan (when implemented)

1. Run `sync-doc.sh` manually once → confirms baseline hash only, no commit.
2. Edit the doc, run manually again → confirms opencode edits + PR opens.
3. Confirm the PR diff only touches the intended site folder.
4. Confirm no cron overlap under a forced double-run.

---
name: thread-to-skill
description: "Turn Slack, Discord, WhatsApp, Telegram, JSONL, or Markdown conversations into reusable Agent Skills. Use when the user wants to preserve a team decision, incident fix, release checklist, onboarding procedure, or troubleshooting workflow from a chat export as a skill an agent can load later."
license: MIT
compatibility: "Agent Skills (Claude Code, Cursor, OpenClaw, Hermes Agent, DeepSeek Harness)"
metadata:
  category: "knowledge-management"
  tags: ["agent-skills", "conversation-mining", "slack", "discord", "whatsapp", "knowledge-management", "self-improvement"]
  confidence: 0.9
---

# Thread to Skills

## When to use

Use this skill when a conversation contains a procedure worth keeping: an incident fix, a release checklist, a debugging path, a customer-support runbook, or a decision with a rationale.

## Procedure

1. **Check for an existing skill first.** Run `t2s search "<topic>"` and `t2s list`. If a similar skill exists, prefer `t2s distill <thread> --on-duplicate merge` over creating a duplicate.
2. **Ingest the export.** Run `t2s ingest <path>`. Supported inputs: Slack workspace export, DiscordChatExporter JSON, WhatsApp `.txt`, Telegram JSON, JSONL, generic JSON, Markdown, plain text, and ZIPs. When the source is a generated HTML report, recover the JavaScript payload before ingesting: see `references/html-report-ingest.md`.
3. **Confirm redaction.** The CLI redacts tokens, keys, emails, phone numbers, private IPs, and credentials in URLs before storing the normalized thread. Review the reported redactions. Do not use `--no-redact` on real customer data.
4. **Distill.** Run `t2s distill <thread-id>`. Use the default `offline` provider for a deterministic draft, or configure an LLM provider for nuanced extraction. Read the result before installing it. The offline provider returns the same generic three-step template for any input, and it lifts tool-call echoes into numbered steps, so treat the draft as scaffolding and rewrite the body from the transcript.
5. **Validate.** Run `t2s validate <slug>` and fix any errors. Check that the procedure is specific, the pitfalls are real, and the verification steps are observable. `ok ... valid Agent Skill` does not mean warning-free: read the `warning` lines above it. Two of them name the literal headings the validator wants, `## When to use` and `## Procedure`. Two more name a `metadata.tags` that is not a list and a `metadata.confidence` that is not a number between 0 and 1. Add the headings and the fields: each warning costs one edit now and an indexer surprise later.
6. **Install.** Run `t2s install <slug> --harness <host>` for the agent host in use. Install into `agents` for the cross-agent root.
7. **Make it proactive.** Run `t2s hooks install --harness <host>` to suggest the skill before a matching prompt. Keep `t2s` on `PATH` or set `T2S_BIN`.
8. **Record outcomes.** After applying a skill, run `t2s feedback <slug> --outcome worked` or `--outcome failed --note "..."`. Repeated failures flag the skill for review.

## Verify the install

`t2s install` copies the whole skill directory. A skill that was edited after distillation
carries `.versions/vN/` snapshots, and the copy takes them along. A loader that walks the
root then finds two `SKILL.md` files with the same `name` and refuses both; Hermes reports
"Ambiguous skill name". Delete `.versions/` from the installed copy after installing an
edited skill. The workspace copy keeps the history. `t2s install --harness hermes,openclaw`
wrote no `.versions/` copy in 0.1.0: check for it anyway, because the loader failure it
causes is silent.

Check each host with its own loader, not with the install output:

- **Hermes** — load the skill by name and confirm that the body and the linked files resolve.
- **OpenClaw** — run `openclaw skills info <slug> --agent <id>`. With several agents configured, the command fails without `--agent` and reports the skill as missing.
- **Any host** — walk the skill roots for the slug. Two copies with one name is the ambiguity above.
- **Bundled scripts** — run each shipped script with `--self-test` from the installed directory. A path bug shows up there and nowhere else.

## Install pitfalls per host

`t2s install --harness openclaw` writes to `~/.openclaw/skills`, which the current OpenClaw
release does not scan for model-visible skills: `openclaw skills info` reports "not found"
while the file sits there. Install properly afterwards, once per agent workspace:

```bash
openclaw skills install "<abs path>/<slug>" --agent <id> --acknowledge-install-policy-warning
```

That copies the bundle into `<agent workspace>/skills/<slug>` and reports
`Source: openclaw-workspace`. Delete the stray `~/.openclaw/skills/<slug>` copy after the
real installs, then confirm with `openclaw skills lint --agent <id>`: no duplicate or
shadow line for the slug.

On Windows, `t2s` is a native binary. MSYS-style paths (`$TMPDIR/x`, `/tmp/x`) are not
translated, so pass `C:/...` paths to `t2s ingest`, `import`, and `install`.

## Re-index after a hand edit

`t2s edit` writes `SKILL.md`, `metadata.json`, the `skills` row, and the `skills_fts`
entry together, so it leaves nothing stale. Use `--field` for the frontmatter keys:

```bash
t2s edit <slug> --field description="Retries use a capped exponential backoff"
```

For a body change, run `t2s edit <slug>` with no `--field`. It opens the editor named by
`T2S_EDITOR`, `VISUAL`, or `EDITOR` and re-indexes the skill when the editor exits. A
shell with no terminal must still supply an editor command that exits, or the command
waits: with no `T2S_EDITOR` and no terminal it hangs instead of failing, so set the
variable or pass `--field` in any scripted run.

A file edit made outside `t2s edit` does not reach the index, so `t2s list` and
`t2s search` keep the old text and confidence. The registry has no in-place reindex;
rebuilding the full-text table by hand does not help, because `skills_fts` is not an
external-content table and `INSERT INTO skills_fts(skills_fts) VALUES('rebuild')` leaves
the old row in place. Re-import the bundle with `--force` instead, from a copy whose
directory name matches the slug:

```bash
cp -r .thread2skill/skills/<slug> /tmp/<slug>
t2s import /tmp/<slug> --force
```

## Rename a distilled slug

The generated slug is often clumsy (`wan-2-2-animate-character`). `t2s edit --field
name=<new>` cannot finish the job alone, because `t2s validate` fails while the
directory name, `frontmatter.name`, and `metadata.slug` disagree.

1. Copy the bundle into a directory named for the new slug.
2. Set `name` in the `SKILL.md` frontmatter and `slug` in `metadata.json`.
3. Run `t2s import <copy> --force` to index the new slug.
4. Run `t2s delete <old> --yes` to move the old bundle to the workspace trash and drop
   its row.
5. Run `t2s validate <new>`.

`t2s install` files the skill under the category held in the index row, so a row that
still says `data/analysis` lands it in `skills/data/<slug>` even when `SKILL.md` says
`research`; a skill with no category row falls back to `skills/uncategorized/<slug>`.
The row wins over the frontmatter at install time, and the loader reads the frontmatter
afterwards, so a mismatch is cosmetic but confusing. Move the installed directory into
the folder you want, and patch `metadata.category` in each installed copy.

The index `category` column rejects free-form values: `t2s edit --field category=gamedev`
(or `game-development`, `engineering/web`) silently keeps `uncategorized`, and `import`
rewrites `metadata.category` in `SKILL.md` to match the row. Set the category before
installing when the folder matters, and expect the frontmatter to be rewritten rather
than the other way round.

## Ingest an agent session store

Hermes records sessions in SQLite, not in an export. Read the live store instead of a request dump: a dump holds one request and can trail a long session by hours, so the later turns never reach the thread.

1. Open `$HERMES_HOME/state.db`, or `~/.hermes/state.db` when `HERMES_HOME` is unset; on Windows the store is usually `%LOCALAPPDATA%\hermes\state.db`. Both are SQLite with `sessions` and `messages` tables, and a host can hold both files: when the one you try returns no rows, open the other before you conclude the session is missing.
2. Select the session by a string that only that conversation contains. Do not take the newest row: a busy host writes cron sessions constantly.

```sql
SELECT session_id, count(*), min(timestamp), max(timestamp)
  FROM messages
 WHERE content LIKE '%<distinctive string>%'
 GROUP BY session_id
 ORDER BY max(timestamp) DESC
 LIMIT 3;
```

3. Export `role`, `content`, and `timestamp` for that `session_id`. `content` may be a JSON string or a list of parts: load the JSON, join the `text` fields, and keep plain strings as they are.
4. Keep `user` and `assistant` turns, cap long assistant messages near 2,500 characters, and write `# <title>` then `## <role>` blocks to a Markdown file.
5. Run `t2s ingest thread.md` and `t2s distill <thread-id>`.

A request dump is still usable when the exact tool-call payloads matter and the store is unavailable. Read `request.body` (it may be a JSON string); the turns are in `body["messages"]`.

The offline draft mines tool-call echoes as procedure, so a session transcript arrives with
lines like `Command: cd "..." && ... watch_prompt.py ...` and status banners promoted into
numbered steps. Rewrite the body from the turns and keep only the frontmatter and
`source_threads` from the draft.

## Publishing a distilled skill

A skill bundle carries local state that must not ship. Delete these before the first
commit:

- `metadata.json` — its `data.provenance` block records the absolute `raw_path` of the
  ingest source
- `.thread2skill-install.json` — written into every installed copy
- `.versions/` — the loader trap above
- `references/thread.md` — the redacted transcript, when `SKILL.md` already carries the
  procedure
- `source_threads` in the frontmatter — an internal thread id means nothing off this
  machine

Then grep the tree for the home directory, the ingest path, and the drive letter. The
directory name must equal `name` in the frontmatter, or a harness that copies the folder
silently drops the skill.

## Quality bar

- A skill is a procedure, not a meeting recap.
- Preserve the team's exact commands, versions, and constraints.
- Attribute disagreement instead of presenting it as consensus.
- Never invent a step that the thread does not support.
- Keep secrets out of `SKILL.md` and `references/thread.md`.

## Useful commands

```bash
t2s init --provider offline
t2s ingest ./slack-export
t2s distill latest
t2s list
t2s suggest "flaky integration tests"
t2s install <slug> --harness all
t2s hooks install --harness claude,cursor,openclaw,hermes,deepseek
t2s feedback <slug> --outcome worked
t2s validate --all
```
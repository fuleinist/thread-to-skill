---
name: thread-to-skill
description: "Turn Slack, Discord, WhatsApp, Telegram, JSONL, or Markdown conversations into reusable Agent Skills. Use when the user wants to preserve a team decision, incident fix, release checklist, onboarding procedure, or troubleshooting workflow from a chat export as a skill an agent can load later."
license: MIT
compatibility: "Agent Skills (Claude Code, Cursor, OpenClaw, Hermes Agent, DeepSeek Harness)"
metadata:
  category: "knowledge-management"
  tags: ["agent-skills", "conversation-mining", "slack", "discord", "whatsapp", "knowledge-management", "self-improvement"]
---

# Thread to Skills

Use this skill when a conversation contains a procedure worth keeping: an incident fix, a release checklist, a debugging path, a customer-support runbook, or a decision with a rationale.

## Procedure

1. **Check for an existing skill first.** Run `t2s search "<topic>"` and `t2s list`. If a similar skill exists, prefer `t2s distill <thread> --on-duplicate merge` over creating a duplicate.
2. **Ingest the export.** Run `t2s ingest <path>`. Supported inputs: Slack workspace export, DiscordChatExporter JSON, WhatsApp `.txt`, Telegram JSON, JSONL, generic JSON, Markdown, plain text, and ZIPs.
3. **Confirm redaction.** The CLI redacts tokens, keys, emails, phone numbers, private IPs, and credentials in URLs before storing the normalized thread. Review the reported redactions. Do not use `--no-redact` on real customer data.
4. **Distill.** Run `t2s distill <thread-id>`. Use the default `offline` provider for a deterministic draft, or configure an LLM provider for nuanced extraction. Read the result before installing it. The offline provider returns the same generic three-step template for any input, and it lifts tool-call echoes into numbered steps, so treat the draft as scaffolding and rewrite the body from the transcript.
5. **Validate.** Run `t2s validate <slug>` and fix any errors. Check that the procedure is specific, the pitfalls are real, and the verification steps are observable.
6. **Install.** Run `t2s install <slug> --harness <host>` for the agent host in use. Install into `agents` for the cross-agent root.
7. **Make it proactive.** Run `t2s hooks install --harness <host>` to suggest the skill before a matching prompt. Keep `t2s` on `PATH` or set `T2S_BIN`.
8. **Record outcomes.** After applying a skill, run `t2s feedback <slug> --outcome worked` or `--outcome failed --note "..."`. Repeated failures flag the skill for review.

## Verify the install

`t2s install` copies the whole skill directory. A skill that was edited after distillation carries `.versions/vN/` snapshots, and the copy takes them along. A loader that walks the root then finds two `SKILL.md` files with the same `name` and refuses both; Hermes reports "Ambiguous skill name". Delete `.versions/` from the installed copy after installing an edited skill. The workspace copy keeps the history.

Check each host with its own loader, not with the install output:

- **Hermes** — load the skill by name and confirm that the body and the linked files resolve.
- **OpenClaw** — run `openclaw skills info <slug> --agent <id>`. With several agents configured, the command fails without `--agent` and reports the skill as missing.
- **Any host** — walk the skill roots for the slug. Two copies with one name is the ambiguity above.

## Re-index after a hand edit

`t2s edit` writes `SKILL.md`, `metadata.json`, the `skills` row, and the `skills_fts`
entry together, so it leaves nothing stale. Use `--field` for the frontmatter keys:

```bash
t2s edit <slug> --field description="Retries use a capped exponential backoff"
```

For a body change, run `t2s edit <slug>` with no `--field`. It opens the editor named by
`T2S_EDITOR`, `VISUAL`, or `EDITOR` and re-indexes the skill when the editor exits. A
shell with no terminal must still supply an editor command that exits, or the command
waits.

A file edit made outside `t2s edit` does not reach the index, so `t2s list` and
`t2s search` keep the old text and confidence. The registry has no in-place reindex;
re-import the bundle with `--force` instead, from a copy whose directory name matches the
slug:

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

`t2s install` puts a skill with no category in `skills/uncategorized/<slug>`. Moving the
installed directory into a category folder is cosmetic: the loader reads the frontmatter
and `metadata.category`, not the path.

## Ingest an agent session store

Hermes records sessions in SQLite, not in an export. Read the live store instead of a request dump: a dump holds one request and can trail a long session by hours, so the later turns never reach the thread.

1. Open `$HERMES_HOME/state.db`, or `~/.hermes/state.db` when `HERMES_HOME` is unset; on Windows the store is usually `%LOCALAPPDATA%\hermes\state.db`. The `sessions` and `messages` tables hold the transcript.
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
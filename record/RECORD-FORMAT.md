# Record format

A record is one running document per subject. `/record` and `/take-note` both write to it, and both follow this file.

## Where records live

- Name a record `record-<slug>.md`, where the slug names the subject, not the date or the branch.
- Keep records in `workbench/records/` at the root of the main checkout, so every worktree shares them. `git rev-parse --path-format=absolute --git-common-dir` gives the main checkout's `.git`. When a subject already has its own folder in `workbench/`, keep its record there instead. Outside a repo, use `~/workbench/records/`.
- Records are local notes. Don't commit or post one unless the user asks.

To find the record, list `record-*.md` under `workbench/` and reuse the one whose subject fits. Create a new one only when none fits. Each subject's entries go in that subject's record.

## Skeleton

```markdown
# Record: <subject>

**Subject:** <what is being examined, with links to tickets or projects, and the user's role in it>
**Deadline:** <if any>

## Decisions

## Findings

## Corrections

## Open questions

## Notes

## Sources

## Artifacts

## Sessions
```

## Entries

Put each entry at the top of its section, so the newest comes first. Take the date from `date +%F`.

**Decision:**

```markdown
### <YYYY-MM-DD> · <the decision, stated as a sentence>

**Decided by:** <name or role> · **Context:** <ticket, PR, or branch>

<Why, in two to four sentences. Name the alternatives considered and why each lost.>
```

A decision comes only from the user or from a cited source such as a spec, ticket, or rule. Your own recommendation, or a subagent's, becomes a decision only once the user adopts it.

**Finding:**

```markdown
### <YYYY-MM-DD> · <what was learned, stated as a sentence>

**Asked:** "<the user's question, as they meant it>"   ← only when the finding answers one

<The answer, with file:line or link evidence. For prior art, say what the source does, and whether and how it applies here.> *Verified.* | *Inferred.* | *Unchecked.*
```

**Correction:**

```markdown
### <YYYY-MM-DD> · <old claim> → <new claim>

<Why it changed. If it corrects an earlier entry, name that entry's date and heading.>
```

**Open question:**

```markdown
### <YYYY-MM-DD> · <the question>

**Who:** <the person or read that can answer it>
```

**Note:**

```markdown
### <YYYY-MM-DD> · <title>

<The gotcha, idea, or side finding.>
```

**Sources** and **Artifacts** are bullet lists. An artifact bullet gives the file's path, what the file is, and whether it has been posted anywhere.

**Sessions** gets one line per `/record` run, newest first: `- <YYYY-MM-DD> · <branch> · <one line on what the session did>`. Only `/record` writes it.

## Additive rules

- **Never delete or reword an earlier entry.** The only edits allowed to an existing entry are these added lines:
  - `**Superseded by:** <date> · <heading>` when a newer decision or finding overturns it;
  - `**Answered:** <date> · <heading of the Finding>` when an open question gets answered.
- **Add new items to Sources and Artifacts.** Leave the existing ones in place.
- **Write this session's new entries in their final form.** Versions superseded within the session belong only under Corrections.

## Writing rules

- **The heading carries the point.** Someone reading only the headings should get the gist.
- **Label every finding.** *Verified* means you read it in code, docs, or a tool result this session. *Inferred* means reasoning from evidence. *Unchecked* means stated without looking. Mark claims that came from a subagent and that you didn't spot-check as *Inferred*.
- **Cite precisely.** Give a path with a line number, a repo name, or a ticket key. Leave out any line number you didn't see.
- **Refer to people by name or role, the way the session did.** Leave out credentials, tokens, and share or capability URLs, even when the session displayed them.

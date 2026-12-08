---
name: take-note
description: File one note, decision, or research finding (including prior art) into the subject's running record, the same document /record writes. Use when the user says "prior art", "note this", "file this", "write that down", "add to the record", or "/take-note"; when the user picks between options or settles an approach; or after research with sources the user will want again.
---

# Take Note

File a single entry into the subject's record during a session. `/record` files everything worth keeping at the end of the session, and you decide what qualifies. This skill makes sure one specific item gets kept now, the way the user framed it.

Where records live, their skeleton, entry formats, and rules are in `RECORD-FORMAT.md` in the `record` skill, installed next to this one (`../record/RECORD-FORMAT.md` from this file). Read it before filing and follow it exactly.

## When to file

**File without asking** when:

- the user asks for it: "note this", "file this", "write that down", "add to the record", `/take-note`;
- the user mentions **prior art**. File what was found, or what they pointed you to, as a Finding;
- the user makes or confirms a choice between options ("go with B", "let's not do X"). File it as a Decision.

**Offer in one line, and don't file yet,** when you find something the user will likely want later but didn't ask you to keep, such as research that took real effort, a non-obvious constraint or gotcha, or a dead end worth not repeating.

**Leave for `/record`** anything borderline. It will sweep the session at the end.

**Don't file:**

- routine progress;
- anything a commit, PR, ticket, or doc already records, unless it adds the *why*;
- your own recommendations the user hasn't adopted;
- speculation.

## Steps

1. Find the record. If the subject is ambiguous, pick the closest match and name the file in your confirmation, so the user can redirect you.
2. Read the whole record. If an entry already covers this item, either add lines to that entry or skip filing and tell the user the item is already there.
3. Write the entry at the top of its section. Don't add a Sessions line. `/record` adds it.

## Done when

Tell the user in one line which section the entry went in and the record's path. If you filed without being asked, keep it to that line. If the user says "undo" right away, remove the entry you just added. That is the only time this skill removes anything.

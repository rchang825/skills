---
name: record
description: Write the current session into the subject's running record (decisions, findings, corrections, open questions, and notes), adding to what earlier sessions and /take-note wrote and never removing any of it.
disable-model-invocation: true
---

# Record

At the end of a session, walk the whole conversation and file everything worth keeping into the subject's record. You decide what qualifies. `/take-note` files single entries into the same record during the session.

Where records live, their skeleton, entry formats, and rules are in [RECORD-FORMAT.md](RECORD-FORMAT.md). Read it first and follow it exactly.

Write for a reader weeks from now who has no transcript, no checkout, and no memory of the session. You hold the whole conversation in context right now. This is the only moment the detail is cheap. Spend it.

## 1. Find the record

Find or create the record as RECORD-FORMAT.md describes. If the session covered two subjects, write each subject's entries to its own record.

## 2. Preserve the artifacts

Any file the record points to that lives in the scratchpad or another temp directory gets wiped when the session ends. Copy each one into the record's folder, under a name that is clear without context, and point the record at the copy.

## 3. Inventory the session

Read the existing record first, including any entries `/take-note` filed this session, so that you don't file anything twice. Then walk the conversation from the first user message to the last and collect:

- **Decisions.** Each choice the user made or confirmed, in their words where possible, with who made it.
- **Findings.** The answer to every question the user asked, including follow-ups and "is this accurate?" checks that changed something, plus research and prior art worth keeping. Merge near-duplicates.
- **Corrections.** Each claim that was stated and later revised, during this session or in an earlier entry of the record, with the reason.
- **Open questions.** What is still unanswered, with the person or read that can answer it. Also check earlier open questions that this session answered.
- **Notes.** Gotchas, ideas, and findings outside the subject that deserve their own follow-up.
- **Sources.** The repos, files, docs, and tickets the entries rest on. For each repo, give the commit date that was read. Note when the local copy is behind the remote.

## 4. Write it

Before editing an existing record, copy it to the scratchpad. Then write the entries, and add this session's line under Sessions.

## 5. Check nothing was removed

Run `diff <copy> <record> | grep '^<'`. The output must be empty, because every change should be an added line. If it isn't empty, restore what you removed.

## Done when

- every user question in the session appears in a Finding's **Asked** line or is merged into one;
- every decision traces to a user message or a cited source;
- every Finding ends with a label;
- the diff check shows no removed lines;
- every referenced artifact is a file next to the record;
- this session has a line under Sessions.

Then tell the user the record's path, how many entries you added to each section, and any artifacts you copied, in two or three lines.

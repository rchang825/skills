# Grade

Grade the explanation saved from Listen against the code you gathered. The code is the truth, and the reader is a teammate who knows the repo but not this change.

Grade **substance**: what the speaker means, not how they typed it. Ignore filler and typos. Read a word that looks like a transcription error as the word they obviously meant. A wrong term counts only when the speaker seems to believe it is the right one. That belongs under Terminology, not under spelling.

## Tiers

Each plane gets one tier. The tiers are the same on every plane:

| Tier | Meaning |
| --- | --- |
| **S** | Nothing to correct. The reader could act on this as it stands. |
| **A** | Small slips. No misconception, and nothing the reader needs is missing. |
| **B** | Sound overall, with one meaningful error or gap. |
| **C** | Several errors or gaps. The reader would have to read the code to fill them in. |
| **D** | A core misconception, or the main path is missing or wrong. |
| **F** | Mostly wrong, or describes different code. |

There is no overall grade.

## Planes

1. **Accuracy:** statements that contradict the code. Quote the speaker, say what the code does, and cite `file:line`. Note that Pair checks each mismatch to see whether the speaker meant it as intent.
2. **Completeness:** what the reader needs but the speaker left out. Weight each gap by how much it matters, so a missing main path or failure path counts far more than a missing log line. List gaps from most to least important.
3. **Terminology:** jargon that was used wrongly, loosely, or vaguely. For each: what the speaker said, what that term actually means, and the precise term or phrasing to use instead. Also name terms that were used well, briefly, because fluency grows from both.
4. **Clarity and structure:** the order and framing. Did it start with what and why before how? Could the reader follow it from top to bottom? Show one rewritten passage that does it better, in the speaker's own voice.
5. **Depth:** whether the speaker explained *why*: the reasons behind choices, constraints, and trade-offs, not just what the code does.

Where the speaker asked a question mid-explanation, answer it here, under the plane it belongs to.

Every finding quotes or names the speaker's block, so the speaker can find it. Done when every block has been checked against the code, and every plane has a tier and at least one concrete reason for it.

## Fluency log

Before you write Terminology, read `~/.claude/rubber-duck/fluency.md` if it exists. When a logged term was misused again, say that it is a repeat. When the speaker used a logged term correctly this session, say so, and mark that entry as improving.

Afterward, update the log. Add each new misuse, increase the count on repeats, and set the latest date. Create the file if it does not exist:

```markdown
# Rubber duck fluency log

| Term as used | What it means | Say instead | Times | Last seen | Status |
| --- | --- | --- | --- | --- | --- |
| <term> | <its actual meaning> | <precise term or phrasing> | <n> | <YYYY-MM-DD> | repeating / improving |
```

## Report

Print the report, and append it to `duck-<target>.md`:

```markdown
## Grade — <YYYY-MM-DD>

| Plane | Tier |
| --- | --- |
| Accuracy | <tier> |
| Completeness | <tier> |
| Terminology | <tier> |
| Clarity and structure | <tier> |
| Depth | <tier> |

### Accuracy — <tier>
<findings>

### Completeness — <tier>
<gaps, most important first>

### Terminology — <tier>
<misuses with better terms, repeats from the log, terms used well>

### Clarity and structure — <tier>
<findings, plus one rewritten passage>

### Depth — <tier>
<findings>

### Sources
<the PR, files, docs, and tickets checked>
```

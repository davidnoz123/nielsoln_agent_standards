# Profile: inter-repo-minutes

Repos that hold obligations against each other in `inter_repo_minutes`, a
shared append-only record of what each repo owes the others.

**Repos using this profile:** declared per repo in `AGENTS.project.json`.

---

## Purpose

Work that one repo needs from another used to travel by hand: a paragraph
pasted into a Markdown file, or a sentence in a chat window that nobody could
later find.
`inter_repo_minutes` records it instead, so an obligation outlives the session
that noticed it and the person who raised it.

⚠️ **THIS BLOCK IS GENERATED. DO NOT PASTE IT INTO A REPO BY HAND.**
The first deployment spread by copying, and five repos ended up carrying four
different versions of the same paragraph: one documenting a workaround for a
defect already fixed, another naming a file path that never existed.
That is why it was withdrawn on 11 October 2026, and the withdrawal notice
said it returns as one generated block or not at all.
This is that block.

---

## What you are told and when

A `SessionStart` hook prints what this repo owes at the start of every
session, with the exact command to read and to discharge each obligation.

**It says nothing when nothing is owed.**
Silence means you owe nothing, not that the check failed.

That read is the only guarantee in the system.
Anything delivered mid-session is an acceleration of it: a monitor is killed
by its own timeout, by producing too many events, or by the session ending, so
nothing arriving during a session can be relied on.

---

## Rules

1. **Use the interpreter named under Python Environment in `AGENTS.base`.**
   `irm` imports from it.
   A bare `python` on `PATH` may be a different interpreter that cannot import
   it at all.

2. **Two marks discharge an obligation and both are honest:**

   | mark | means | evidence |
   |---|---|---|
   | `actioned` | work happened in THIS repo | cite the commit |
   | `unaffected` | nothing was ever needed from this repo | none to cite |

   `unaffected` is an answer rather than a failure.
   Never record `actioned` for work that was not done here.

3. **A reply discharges nothing.**
   Saying in prose that the work is done leaves the record saying it is not.

4. **If a discharge is refused because the commit you cited does not descend
   from where this repo was when it read the ask, cite a different commit.**
   ⚠️ Never rewrite history to satisfy the check.
   It is about which commit you name, and `git reset` loses work without
   changing the answer.

5. **To ask another repo for something**, a fix you need or a defect in it
   that affects this repo:

   ```
   <python> -c "import irm; irm.send(['<their-remote-url>'], '<subject>', '<what you need, and why it matters here>', needs_action=True)"
   ```

   Say what you need and what breaks without it.
   Do not raise one for something you can fix here: a request that the other
   repo reads as noise costs more than the fix would have.

6. **Convening a meeting is not yours to do.**
   A planning or call-to-action meeting is started by a human.
   Raise an ordinary request as above and let the operator promote it if it
   deserves a tracked one.

---

## What is open

```
<python> -c "import irm; print(chr(10).join(irm.meeting_lines()))"
```

Shows every meeting this workspace holds, in either direction, with who was
asked, who has read it, who still owes and what each discharge cited.

⚠️ The `live here` and `watching here` columns say `here` because presence is
machine-local: those rows are never exported, so one machine knows only its
own sessions.
Whether a repo has READ something does travel, being a mark rather than a
session.

---

## Anti-patterns

- Recording `actioned` with no evidence when a commit exists.
  It will appear in `unevidenced()` as exactly what it is.
- Raising a request for work you could do in this repo.
- Treating the absence of a session-start message as a broken check.
- Pasting any of this into a repo by hand.

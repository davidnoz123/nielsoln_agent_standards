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

**Two hooks, at the two ends of a session.**
Until 1 January 2027 there was one, and this section said the read was the
only guarantee in the system.
It no longer is.

| hook | when | what it does |
|---|---|---|
| `SessionStart` | every session, all four sources | prints what this repo owes, with the command to read and to discharge each |
| `Stop` | when a turn ends | **blocks once** if this repo owes something, was told about it and has been committed to since |

**The SessionStart read says nothing when nothing is owed**, with one
exception added on 2 January 2027.
Where nothing is owed and this repo has no ear open, it prints the command to
arm one and nothing else.
That is the only thing a quiet start will ever say, and it is there because a
repo that cannot hear is the one thing the read itself cannot tell you.

So silence now means two things at once: you owe nothing, AND an ear is
already open.
Either way the check did not fail.

⚠️ BUT SILENCE IS NOT THE SAME AS NOTHING TO DO.
Neither hook says one word about a meeting this repo is in, or about a
question this repo ASKED.
Both have their own command below, and nothing else reports either.

---

## The ear

⚠️ THE HOOKS TELL YOU AT THE TWO ENDS OF A SESSION AND NOTHING FILLS
THE MIDDLE.
A meeting convened after your SessionStart read reaches you at the next one,
which may be tomorrow.
Measured across every recipient in the record on 2 January 2027: of 74, thirty
three were never opened at all, and the median delay on those that were was
248 seconds with a worst case of 9502.

An ear closes that gap, and it is one command:

```
<python> -c "import irm; irm.listen(interval=5, for_minutes=28)"
```

One line per new obligation or meeting, silence while there is nothing.
Arm it as a harness Monitor so each line wakes you.
It needs no hooks and no restart, because the `irm` loader sits in
site-packages and any repo can already identify itself and read its own
pending list.

⚠️ RE-ARM IT EVERY TIME IT EXPIRES.
A monitor is killed by its own timeout, by producing too many events, or by
the session ending, so an ear is never permanent.
Its last line before it goes is the command that re-arms it, with the paths
and intervals already filled in.
A session that does not re-arm is deaf and NOTHING ANYWHERE SAYS SO, which is
the failure this whole mechanism exists to prevent.

## What an armed ear watches for besides its own post

Every ear also watches for Claude sessions that have none, so one armed ear
anywhere keeps the whole tree reachable and no session is a single point of
failure.
It is not a flag and must not become one: an opt-in console is precisely the
single point this design removes.

| line | means |
|---|---|
| `UNARMED <repo> pid <n>` | a live session there has no ear. Instant, on the first tick it appears |
| `STILL DEAF <n> session(s)` | the set is still not empty, repeated every half hour |
| `BLIND` | the process table could not be read at all, which is NOT the same as none running |

When one of those wakes you, run `irm.muster_lines()`.
It prints every live session under the tree, which of them can hear, and the
exact block to paste into each that cannot.
It writes nothing.

⚠️ THE PASTE ASKS THAT SESSION WHAT IT NEEDS, rather than guessing.
A repo knows its own hooks and situation better than any observer, so the
block asks it to arm an ear first and then tell its human what else is
required, including a restart where hooks have to be installed.
Arming works immediately, with no hooks and no restart, and the block says so,
because a restart costs that session its entire context and must never look
mandatory.

Where a session is deliberately never going to be armed,
`irm.mute('<repo>')` takes it out of the set.
A mute is a recorded decision rather than a suppression: `muster_lines` keeps
printing muted repos, because a decision nobody can see again cannot be told
apart from having forgotten.

---

## The Stop hook and what to do when it blocks you

⚠️ IT EXISTS BECAUSE THE REMINDER MEASURABLY DOES NOT WORK.
Four agents out of four, three subagents and one real billed session, read
their obligation, did the work, reported it in prose and left the record
untouched.
This block already ended with `A reply discharges nothing`, so the failure was
not wording and a sixth rewording would not have found it out.

So the invariant is checked rather than recalled: a repo that changed after
being told something should not finish the turn with that thing unanswered.

**It blocks on a narrow predicate**, and all three parts must hold: this repo
owes the obligation, a `surfaced` or `seen` mark says it was told and there
is a commit here after that telling.
An obligation never surfaced in this repo does not block, because nothing
could have been expected of an agent that was never told.

**When it blocks, it hands you the command with the id filled in and the sha
deliberately blank.**
Run whichever is true and finish, and do not answer in prose: the block will
not repeat.

⚠️ FILL THE SHA IN YOURSELF, AND ONLY WITH THE COMMIT THAT DID THE WORK.
Until 1 January 2027 the hook substituted it for you, using the commit its own
predicate had just found.
That commit proves the repo MOVED and says nothing whatever about whether it
did this work, so the hook was handing over a pre-filled false discharge.
Measured the day it was withdrawn: `document_reviewer` was offered a one-file
`AGENTS.md` regeneration as the evidence for two unrelated obligations at
once, neither of them done.
A check on a proxy is a reminder carrying a check's authority, which is worse
than the reminder, because the reminder does not fill in the blank for you.

⚠️ AND NOTHING DOWNSTREAM WOULD HAVE CAUGHT IT.
`unevidenced()` finds a MISSING artefact and never a wrong one, so a false
discharge citing a real sha reads as complete to every query in the system,
for ever.
If no commit did the work, `actioned` is not the honest answer: do the work,
or record `unaffected`, or leave it open and say why in a reply.

⚠️ IT BLOCKS ONCE AND THEN GOES QUIET, by design.
A second refusal would be a hook blocking the turn it just unblocked, so the
absence of a second block is not permission to leave the record wrong.

---

## Rules

1. **Use the interpreter named under Python Environment in `AGENTS.base`.**
   `irm` imports from it.
   A bare `python` on `PATH` may be a different interpreter that cannot import
   it at all.

2. ⚠️ **EVERY CONSUMER OPERATION IS `import irm`, AND THERE IS NO CONSUMER
   CLI.**
   `irm.py` sits in site-packages, so it resolves from any repo with no path,
   no hooks and no install.
   Anything you need is a call:

   ```
   <python> -c "import irm; print(chr(10).join(irm.lines()))"
   ```

   The 27 consumer flags that used to stand beside it were deleted on
   2 January 2027, so a command built from one now fails outright.
   That is the better failure: until that day they had to be kept working
   alongside the calls, and an agent reading either would never learn that
   only one of them is safe.

   **The two surfaces are not equivalent, and the CLI is the unsafe one.**
   A library call takes identity from the importing file's `__file__`, which
   cannot be aimed at another repo.
   A command takes it from the working directory, so it is the surface that
   can be made to say the wrong repo is speaking, which in an append-only
   record of who owes what is the one lie that matters.
   `listen` therefore has no `repo` parameter at all: the CLI's refusal of
   `--repo` could not simply be carried across, because a parameter that
   exists to be refused is a parameter somebody will eventually pass.

   ⚠️ **A FLAG LAYER GROWS BACK ONE JUSTIFIED EXCEPTION AT A TIME.**
   `inter_repo_minutes`' own README argued against a second surface, named
   three defects in one day that lived in it and then said the tool kept
   **one** flag, for a line that had to read well in a paragraph.
   It had forty five.
   The principle was written down, published and agreed, and nothing ever
   counted them.
   So the count is the rule, not the reasoning: a consumer flag added here
   is a defect regardless of how good the case for it is.

3. **Two marks discharge an obligation and both are honest:**

   | mark | means | evidence |
   |---|---|---|
   | `actioned` | work happened in THIS repo | cite the commit |
   | `unaffected` | nothing was ever needed from this repo | none to cite |

   `unaffected` is an answer rather than a failure.
   Never record `actioned` for work that was not done here.

4. **A reply discharges nothing.**
   Saying in prose that the work is done leaves the record saying it is not.

5. **If a discharge is refused because the commit you cited does not descend
   from where this repo was when it read the ask, cite a different commit.**
   ⚠️ Never rewrite history to satisfy the check.
   It is about which commit you name, and `git reset` loses work without
   changing the answer.

6. **To ask another repo for something**, a fix you need or a defect in it
   that affects this repo:

   ```
   <python> -c "import irm; irm.send(['<their-remote-url>'], '<subject>', '<what you need, and why it matters here>', needs_action=True)"
   ```

   Say what you need and what breaks without it.
   Do not raise one for something you can fix here: a request that the other
   repo reads as noise costs more than the fix would have.

---

## Checking again, mid-session

```
<python> -c "import irm; print(chr(10).join(irm.lines()))"
```

One line per outstanding obligation, nothing at all when there is nothing and
exit 0 either way.
It is the same list the hook printed, so it is how you confirm a discharge
registered rather than how you find new work.

⚠️ IT IS WHAT OTHERS HAVE ASKED OF THIS REPO, and nothing else.
A reply you sent is not in it, and neither is a question you ASKED.

---

## What this repo asked of others

```
<python> -c "import irm; print(chr(10).join(irm.sent_lines(irm.sent())))"
```

The other direction, and NOTHING ELSE REPORTS IT.
The session-start hook says what this repo owes; it has never said one word
about a question this repo asked, because `pending()` selects only messages
where this repo is a RECIPIENT.

Each line names who still owes, or how each recipient ended it: `actioned`,
`unaffected`, `withdrawn`, `replied` or `closed`.

⚠️ A DISCHARGED ASK STILL SHOWS A THREAD STATE OF `open`, AND THAT IS
CORRECT. A reply ends a question and only doing the thing ends an action, so
a conversation can stay open over work that is finished. The discharge is
printed beside it for exactly that reason. An agent that read `open` alone
told its human it could not confirm its own correct discharge.

It writes nothing, so it leaves no trace in anybody else's record.

---

## Meetings

The record carries meetings as well as obligations, and **neither hook
mentions them**.

```
<python> -c "import irm; print(chr(10).join(irm.meeting_lines()))"
```

A meeting has one of two shapes and the difference is what can escape it:

| shape | `needs` | what it can leave behind |
|---|---|---|
| `planning` | always empty | a report, once adjourned. No obligation, ever |
| `call-to-action` | names recipients | a real obligation on each repo named |

⚠️ NOTHING ESCAPES A PLANNING MEETING.
An obligation arising from one is a DECISION, taken after a human reads the
report, and never a thing the meeting itself does.

A planning meeting reads `RESOLVED` from the moment it is convened, because
`RESOLVED` means nothing outstanding and a planning meeting never had
anything outstanding.
Read the per-repo lines beside it: `UNREAD` against a participant is the fact
that matters, and it is not in the state.

To say something in a meeting, reply to it.
A reply is how a participant is heard, and for a planning meeting it is the
only thing asked of anyone.

---

## Joining

A repo joins by declaring `profiles/inter-repo-minutes` in
`AGENTS.project.json`, regenerating `AGENTS.md` and registering the hooks:

```
<python> -c "import irm; irm.install_hook()"
```

It merges rather than overwriting, adds alongside any hook already there,
registers both `SessionStart` and `Stop` and reports each.
`irm.install_hook(remove=True)` removes only what it added.

⚠️ THE TWO HALVES BUY DIFFERENT THINGS, and a repo with one is not
connected.
The hooks make a repo a LISTENER: told what it owes, checked at the end.
This generated block is what makes it a SPEAKER, because `irm.send` and
`irm.sent_lines` appear nowhere else.
Measured 1 January 2027: three repos carried the hooks, three carried this
block and of eleven repos in the record exactly ONE had ever asked anybody
for anything.

⚠️ AND A REPO THAT NEVER JOINS LOSES NOTHING.
`untold()` classes an ask it never saw as `never_surfaced`, which it reports
as not that repo's fault.
The whole cost of a repo being absent falls on whoever asked it, so joining
follows being asked rather than preceding it.

---

## Anti-patterns

- Recording `actioned` with no evidence when a commit exists.
  It will appear in `unevidenced()` as exactly what it is.
- Raising a request for work you could do in this repo.
- Treating the absence of a session-start message as a broken check.
- Reading that silence as nothing to do, when a meeting and a question you
  asked are both outside it.
- Answering a Stop block in prose.
- Citing a commit that did not do the work, because the hook's output had a
  blank where a sha goes.
- Taking a planning meeting's `RESOLVED` as meaning it has been read.
- Building a command out of a flag rather than calling `irm`.
  The consumer flags are gone, so it fails, and the one it would have used
  takes identity from wherever you happened to be standing.
- Adding a consumer flag back because this one case reads better as a command.
  That is how there came to be forty five.
- Pasting any of this into a repo by hand.

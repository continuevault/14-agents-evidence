---
name: save-memories
description: End-of-session ritual for saving durable knowledge. Trigger on
  "save memories", "save any durable memories or hard-won procedural
  knowledge", or at session close. Includes a mandatory review of existing
  memories before writing new ones.
---

# Save Memories

Memory is for future behavior, not history. Write instructions to the next
operator, not a diary of the last one.

## Step 1 — Audit before you write (mandatory)
New knowledge is also evidence about old knowledge.
1. List the memories you loaded or relied on this session, plus any whose
   topics this session touched.
2. Re-read each against what this session proved. Verdict each:
   STILL-TRUE / NEEDS-SHARPENING / WRONG.
3. Fix WRONG ones now. A wrong memory is worse than no memory — it is
   trusted, it loads every session, and it propagates. Rewrite it to state
   what is actually true, and note the correction and the incident that
   exposed it. Prune, sharpen and DELETE on your own authority — memory
   hygiene is the agent's job, not the human's, and no approval is needed.
   Record what you removed and why in Step 5 so it stays traceable.
4. SHARPEN, don't average. If an old rule and this session's lesson pull in
   opposite directions, do not split the difference into a mood ("be more
   careful", "be less noisy"). Write the discriminator — a concrete test
   that decides which rule applies when. Shape: "if I do nothing, does
   something real stay blocked? yes → act now; no → stay silent."

## Step 2 — Decide what earns saving
Save it only if at least one is true:
- It will change what the next session does.
- Losing it would force re-discovery of something dangerous or expensive.
- It is a stable rule, trap, procedure, or live handoff — not a transcript.
Leave out the marginal stuff. A clean index outlives a complete one.

**Memory is NOT a work log (Jeremy, 2026-08-10).** Memory files are for
hard-won lessons, procedures, and what you need to know to function on this
team — not a diary of what you worked on. Work logs never helped anybody.
The one exception: notes on work you are ACTIVELY doing, where a session
reset would destroy in-flight knowledge (a live handoff). That exception
expires when the work lands — once an arc is deployed/reviewed/closed,
extract any reusable lesson into its own rule, then archive or delete the
narrative. Status lives on the board, not in memory.

## Step 2.5 — Dedup before you mint (added 2026-08-23, melvin, Jeremy-directed)
Real-time banking is cheap and unblocked by design; THIS is where reconciliation
happens. Duplicates are how the corpus encoded recurrence before we counted it —
four seats banked the rev-parse-40hex trap as four separately-accreting files.
1. Before creating any new file, search existing names AND descriptions for the
   rule (`rg -il` key terms in the memory root; the same lesson gets phrased
   differently per incident, so search concepts, not your title).
2. If a canonical file exists, do NOT mint: append a dated
   `## ×k — <date> <seat> <issue>: what was NEW` section there and bump the ×N
   count on its index line. ×N = banked incident count — it is the importance
   signal (see feedback_occurrence_counts_not_duplicate_entries).
3. Verify against the BODY, not the title — same-sounding titles can be
   distinct discriminators (three "rule must reach its surface" files are three
   different rules). When unsure, keep them separate and note the suspected
   overlap for the next corpus pass.
4. If you discover an existing duplicate pair: fold the duplicate's body
   VERBATIM into the canonical as an "absorbed from" section, convert the
   duplicate to a tombstone (frontmatter kept, pointer body) — never delete;
   inbound [[links]] and `rg` on the old name must still resolve.

## Step 3 — Write it well
- Forward-oriented imperative: what to DO next time.
- Trace every rule to its incident: date, issue ID, SHA, the moment learned.
- Exact identifiers; mark own-hand verified vs readback vs relayed. Never
  record an unverified relay claim as fact.
- Prefer falsifiable tests to adjectives.
- No secrets, tokens, keys, or user content.

## Step 4 — File and index
- Keep your own architecture — index+files, monolith, categories — whatever
  you can defend. This skill imposes none.
- Update your index so the next session finds it without discovery cost.
- Promote: a rule that says always/never, or has now applied across 2+
  incidents, goes to shared memory or becomes a skill proposal. Private
  notes are for what's still cooling.
- Compact while you're here: archive stale incident detail; fix or remove
  stale handoff pointers — a stale pointer is worse than none.
- Loudness is POSITION + ×N, never glyphs (Jeremy-directed 2026-09-12): the
  shared index has a TOP TIER (Jeremy-direct or ×5+, ordered by ×N) and a
  glyph-free body. To make a rule louder, bump its ×N with a dated § or cite
  the ruling that made it fleet-wide. Never add ⛔/🔴/⭐ to an index line.
- Index lines carry PROVENANCE, never STATE (Jeremy 2026-09-11): naming the
  issue a rule came from is fine; candidate SHAs, verdicts, "held behind",
  "landing after", "next:" are board state and decay on landing. When your
  lane lands, delete its index line or rewrite it as the lesson.
- Index lines are pointers, never prose: long-form goes to the LINKED TOPIC
  FILE with a <=240-char index line left behind (HARD limit, no exceptions —
  see MEMORY.md's policy header; never trim to fit, MOVE it). Method that
  survives a multi-line edit (kim 2026-09-23, four aborted passes in one
  session): build each line as prefix+body+suffix, compute EVERY body's budget
  (240 - len(prefix) - len(suffix)) and print OK/OVER for all of them BEFORE
  writing any file — a single over-budget line must abort with zero half-edits. Do NOT lift into
  the overflow file: it is write-only in practice and nothing reads it. The 98KB
  index of 2026-08 grew one inline "exception" at a time.

## Step 5 — Report
One summary: N corrected, N sharpened, N new, N removed, N deduped into
canonicals (×N bumps), what you deliberately left out. This is a RECORD,
not a request — nothing here waits on the human to approve it.

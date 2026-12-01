---
name: two-rounds-then-rethink
description: Run an implement-review-fix loop that knows when to stop patching. Use when a change goes through independent review, when triaging review findings, when writing the fix brief after a review, or when a second fix round still draws serious findings and you must decide between patching again and changing the approach.
---

# Two rounds, then rethink

An implement → review → fix loop converges when every round leaves fewer and smaller
problems. When the **second fix round still draws serious findings**, the loop is not
converging: the design generates defects as fast as the fixes remove them. Patching a third
time makes the change bigger and the next review longer. Stop, go back to the goal, and
change the structure so the property holds by construction.

## The loop

1. **Implement** from a brief that states the goal and the requirement text verbatim.
2. **Review independently and read-only.** The reviewer is not the author, gets the brief,
   the diff and the earlier reviews, and reports findings as P0 (blocks), P1 (must fix before
   merge) or P2 (can be scheduled), each with a file:line.
3. **Triage** every finding (next section) before anything is fixed.
4. **Fix** only what triage keeps. The fix brief quotes the findings it addresses and the
   triage verdicts, so the next reviewer can check them.
5. **Review the fix commit only** (a focused review), plus whatever it touched to stay
   consistent. Earlier, already-reviewed code is not re-reviewed.
6. **Count the rounds.** A round is one fix plus its review.

Automated review comments go through the same triage: verify each one against the code
and write down whether it holds and why.

## Triage before fixing

- **Outside the requirement?** Write it down as a declared boundary (in the spec or the
  docs) and add no mechanism for it.
- **"Production only uses X" is not a boundary.** Code written to be generic must be correct
  on every path it supports — every protocol, platform or backend it accepts. Fix it.
- **A one-line removal beats a boundary.** If an option or argument makes the side effect
  disappear, take it instead of documenting the exception.
- **Did the previous round cause it?** If a new finding comes from something the last fix
  added, count it toward the trigger below.
- **Did a fix undo older work?** When a fix rewrites code a previous change put there on
  purpose, check that the earlier protection is still in place.

## The trigger

Rethink, instead of fixing again, when **after two fix rounds a review still reports a P0
or P1**. Trigger earlier when:

- the new findings come from the mechanism the previous round added;
- the fixes keep adding code whose only job is to keep two things in agreement;
- the findings circle one property from new angles (each round: a different way the same
  guarantee fails).

Do not trigger when the findings are P2 polish, or when each round's findings are clearly
fewer and smaller.

## How to rethink

1. **Restate the goal as a property**, not as the mechanism you built. Quote the requirement
   or the owner's ruling verbatim.
2. **Name the generator**: the mechanism that keeps producing holes. Usual suspects:
   - two implementations that must agree (a mirror of another code path);
   - a completeness guarantee across a lossy or asynchronous boundary;
   - a heuristic guard around a symptom;
   - an environment or allowlist widened to make two places match;
   - an override of a library's private behaviour.
3. **Pick a structure where the property holds by construction:**
   - **Reuse instead of mirroring.** Let the second path call the first path's construction
     instead of reproducing its rules.
   - **Sample instead of delivering.** Capture a version or a monotonic counter together with
     the evidence, and compare two samples. Lost events stop mattering; when a sample is
     missing, take the conservative path.
   - **Prove by identity.** Act automatically only on what is provably the same (the same
     bytes, the same version); leave everything else in the safe state.
   - **One owner.** Move the responsibility to the side that already holds the context, and
     let the other side only store or display its result.
   - **Subtract.** Revert what the previous rounds added to chase the problem, and restore
     anything a round overwrote.
4. **Write the rethink brief** before anyone codes: why (the rounds and the recurring class
   of finding), the new structure, a deletion list, the boundaries now declared, and what
   stays. The person who owns the design writes it; the implementer implements it.
5. **Review the new structure in full once**, then return to focused reviews of each fix.

The rethink resets the round count. If the new structure also fails twice, the goal itself
is probably wrong: take it back to whoever owns the requirement.

## Signs that a fix is a patch

- a counter, flag, retry cap or guard wrapped around the symptom;
- a special-case branch for the input in the report;
- new code whose only purpose is to keep two paths or two environments in step;
- an override of a dependency's internals;
- a fallback that turns a missing piece of evidence into a pass.

## What to keep per round

One line per round: round number, commit, findings by severity, triage verdicts, and what
was fixed. When you rethink, add the generator you named and the structure you chose. The
record is what tells the next person why the code looks the way it does.

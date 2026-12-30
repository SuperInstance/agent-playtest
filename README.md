# agent-playtest

**A reusable method for playtesting a build with cold visitors who are not humans.**

Cold-visitor personas that follow their *taste* rather than a checklist; one
mid-tier **canary seat** that plays the hardest persona and adjudicates every
session; adjudication against acceptance criteria derived from the build's own
manifest and a functional probe; a **chart of rocks** where every failure is
located by scene/tile/seat/conditions with the strike quoted verbatim and the
safe water named; and the **CAPTURE guardrail** — a warning when a visitor was
held but taught nothing.

The method is demonstrated on the Gettysburg Sim (2 July 1863, the afternoon
of the battle): a real build on a real renderer, visited by a script with a
hand on the controls, and judged by personas who know nothing about it.

## What is here

| File | What it is |
|---|---|
| [`gettysburg-playtest-methodology.md`](gettysburg-playtest-methodology.md) | the method: personas, the canary seat, adjudication, the chart of rocks, the CAPTURE guardrail, the scripted first visit, and the honest limits |
| [`ipad-voice-production-plan.md`](ipad-voice-production-plan.md) | companion: the production wiring proposal for the iPad — the systemd drop-in for the direct ElevenLabs path, the iOS autoplay-gesture fix for `/talk`, and the noVNC touch/resize changes for `/live` |

## The five instruments

1. **Cold-visitor personas, following taste not checklists.** Each persona is a
   disposition — a person with a taste and a suspicion, given a card that
   names no features and no acceptance criteria. It plays the build as it
   exists and reacts; the reaction is the sounding that charts the rock.
2. **The canary seat.** Cheap seats first; exactly one mid-tier canary per
   run. The canary plays the hardest persona and adjudicates every session.
   Where it diverges from the cheap bench, the chart believes the canary.
3. **Adjudication against acceptance criteria.** Statuses are *derived* from the
   manifest and a functional probe, so they move as lanes land; "not testable"
   is a valid status. The adjudicator emits exactly six machine-parsed lines.
4. **The chart of rocks.** Every adjudicated failure is located, conditioned,
   quoted and given a safe water. Clearing is earned by repeated passes under
   stated conditions; cleared rocks stay on the chart.
5. **The CAPTURE guardrail.** Held but empty is a failure: engagement without
   canon growth draws a WARNING, which is the failure mode no feature list
   would ever show.

## Why it is a trust instrument

The point is not "did it work" but "**did a stranger who did not know the rules
leave knowing anything, and if not, exactly where was the build lost.**" Every
finding is pointed at a screenshot or a log line that can be checked again by
the next reader, and personas' factual claims are checked against the record
before they are charted — personas are witnesses, and witnesses confabulate.

## A note on what is not claimed

The personas play the build's manifest and probe, not the live scene; their
"learning" is what they *state* they learned, checked by the adjudicator — a
proxy for canon growth, labelled as one, not a measurement of a human mind.
The scripted first visit plays the real build, but only sees what a script can
press. Both limits are stated in the method document.

---

*Ground truth for the Gettysburg case: `~/gettysburg-sim/playtest/` and
`~/fleet-handoff/mailbox/quests/assets/045-getty-playtest/`. Written
2026-12-29 AKST.*

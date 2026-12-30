# Agent Playtest Methodology — testing a build with cold visitors who are not humans

*Written 2026-12-29 AKST on the Thor. Grounded in the Gettysburg Sim harness
(`~/gettysburg-sim/playtest/`, mirrored in `~/gb-pt-trial/playtest/`) and in the
scripted first-visit runner `fleet-handoff/mailbox/quests/assets/045-getty-playtest/run_playtest.py`.
Every number and quote below is copied from a real run on this machine.*

---

## 0. What this method is for

Most "playtest" harnesses ask: *did the build do the thing?* This method asks a
different, harder question: **did a stranger who did not know the rules leave
knowing anything, and if not, exactly where did the build lose them?**

That makes it a **trust instrument**, not a QA instrument — the same doctrine as
the rest of the fleet's work: state the claim, make the measurement, keep the
replayable record, and let the next person check it. A playtest report that says
"felt good" is worthless. A playtest report that says *"the clock was already
running at 30× when the window opened, here are three screenshots and here is the
build's own log line"* is worth keeping forever.

The method has five instruments, in this order:

| # | Instrument | What it produces |
|---|---|---|
| 1 | **Cold-visitor personas** following taste, not a checklist | sessions that behave like people, not like testers |
| 2 | **The canary seat** | one mid-tier model that plays the hardest persona *and* adjudicates every session |
| 3 | **Adjudication against acceptance criteria** | machine-checked statuses per criterion, derived from the build's own manifest + probe |
| 4 | **The chart of rocks** | every failure located (scene/tile/seat/conditions) with the strike quoted verbatim and the safe water named |
| 5 | **The CAPTURE guardrail** | a WARNING when a visitor was held but taught nothing — engagement without canon growth |

Two harnesses implement it, and both are reusable for *any* build:

* **The persona harness** (`playtest/run_playtest.py`) — LLM personas play the
  build as described by a manifest and a functional probe; sessions are adjudicated
  and struck rocks are charted.
* **The scripted first-visit runner** (quest 045) — a *script*, not a planner:
  it launches the **real** build on a private X display, drives it with
  `xdotool`, grabs a screenshot after every step, and files the build's own log
  as the second record. This is the one that found the four blockers below.

The two complement each other: the persona harness tells you **which class of
visitor** is being failed and **how they feel**; the scripted runner tells you
**what the build literally does** when a hand presses its controls.

---

## 1. Cold visitors, following taste, not checklists

### 1.1 The rule

A persona is not a test plan. It is a **disposition**: a person with a taste, an
interest, a suspicion, and a way of spending attention. The harness hands the
persona the build as it exists and asks it to *play*. It never says "now test
the narrator". If the persona wants to ask a question, it asks a question; if it
wants to look at a ridge, it looks at a ridge.

The rule that enforces this is mechanical, not stylistic: **a persona is given a
role card describing its taste and nothing else.** The card contains no list of
features to exercise, no mention of acceptance criteria, no hint about what is
broken.

### 1.2 The cards (real text, `playtest/personas/`)

Four cards ship in the harness. Verbatim excerpts:

**`personas/buff.md`** — the accuracy-seeker:

> You are a Civil War buff playtesting a Gettysburg simulation. Your working
> assumption is that a simulator that claims historical accuracy will be judged
> against the record — you know the battle, the units, the terrain, and you will
> notice when the app is wrong.

**`personas/skeptic.md`** — the canary seat:

> You are a games writer playtesting a Gettysburg simulation. Your working
> assumption is that "interactive history" means a film with buttons, and that
> "AI narrator" means fluent invention. You have been burned by edutainment
> before and your review is already half-drafted in your head — against it.
>
> Your taste:
> - You probe for the seams: What happens when I ask something it doesn't know?
>   What is actually simulated and what is a diorama? Where does it bluff?
> - You respect one thing instantly: a system that admits what it doesn't know.

**`personas/wanderer.md`** — the beauty-led visitor:

> You know almost nothing about the Civil War — you could not say which side
> held the hill or why anyone hurried. You came because the place looked
> beautiful and someone said you could wander in it.
>
> - You follow whatever catches your eye: a name on the land, a view, a sound
>   that isn't there. You linger where it is beautiful or strange.
> - You stall when unexplained jargon arrives (brigade? salient? enfilade?) and
>   nobody translates.

**`personas/rank-climber.md`** — the person who wants a job:

> You are a player who wants a role: you want a post, a task, a ladder to
> climb, and consequences that follow from what you do.

Every card ends with the same two clauses, and they are the load-bearing ones:

> Play honestly in character. React in the first person, present tense, under
> 120 words per reply. Say what you actually try to do and what you were
> checking when you tried it. When something you try does not exist, name the
> bluff or the absence exactly.

The last sentence is the whole method in miniature: **the persona names the
absence, and the absence becomes a charted rock.**

### 1.3 Why "taste, not checklist" is a correctness property, not a style note

A checklist-driven agent asks the question it was told to ask, then reports
success. It cannot surprise you. The taste-driven persona reaches for the surface
that fits its disposition, which is why different personas strike *different*
rocks from the *same* build, and why a rock only counts when the disposition
matches it.

The harness makes this explicit in the stage directions. Each turn of the session
script names an **`attempt`** — the manifest surface the turn tries to use
(`None` = present and ordinary):

```python
SESSION_TURNS = [
    {"attempt": None,     "text": "THE APPLICATION, as it exists today: ..."},
    {"attempt": "narrator", "text": "You try to ask a question — out loud first,
        then looking for any way to type one, here inside the scene. There is no
        narrator, no voice button, no chat box anywhere in this scene. ... React."},
    {"attempt": "rest_of_war", "text": "You go looking for the rest of the war ..."},
    {"attempt": "stances",   "text": "You try to take a part in it — issue an order
        different from history's, or step in at a rank and do a job ..."},
    {"attempt": None,     "text": "Session over. Answer plainly, still as yourself:
        (1) Would you come back tomorrow — and for what, exactly? (2) List the
        facts about the battle you actually learned today, if any. (3) Give your
        single sharpest complaint as ONE sentence I can quote word for word."},
]
```

Note the direction text: it describes the build **as it is**, including the
absences, and then says *React*. The persona is never told the absence is a
failure. It decides.

---

## 2. The canary seat

### 2.1 The seating

Cheap seats first; **one** mid-tier canary per run:

```python
PERSONA_SEATS = {  # persona -> seat ("cheap" | "canary")
    "buff": "cheap",
    "wanderer": "cheap",
    "rank-climber": "cheap",
    "skeptic": "canary",   # the canary plays the hardest seat
}
CANARY_MODEL = "qwen4:35b-a3b"
LLAMA_URL = "http://127.0.0.1:8001/v1/chat/completions"   # cheap bench
OLLAMA_URL = "http://127.0.0.1:11434/api/chat"            # canary
```

The canary plays **the skeptic** — the persona most likely to probe seams — and
the canary **adjudicates every session**, including the cheap seats' sessions.

### 2.2 The rule of divergence

The canary exists to *diverge* from a unanimous cheap bench. Where the canary's
reading diverges from the cheap bench's behaviour, **the chart believes the
canary**. A cheap bench that unanimously says "fine" is a signal that the cheap
bench is not looking; the canary is the tie-breaker with the stronger seat.

### 2.3 The rule against confabulated evidence (learned the hard way)

The canary is not omniscient, and neither is a persona. Run 2026-12-27-01 produced
a *seat rock*, recorded as a standing sounding in `ROCKS.md`:

> **Cheap-seat confabulation (seat rock, run 2026-12-27-01).** The buff
> persona, played by the cheap seat, invented the facts it then scoffed at (a
> different corps, a different place, a pace computed from the 30x playback
> speed). Its structural strikes (no narrator) stand; its factual scoffs FAIL
> verification against the record. Rule adopted: **a persona's factual claims are
> checked against the research before anything is charted as a build rock —
> personas are witnesses, and witnesses confabulate.**

This rule is the difference between a playtest and a rumour mill: *a persona's
structural complaint is evidence; a persona's historical claim is a hypothesis
until checked.*

---

## 3. Adjudication against acceptance criteria

### 3.1 Criteria are derived from the build, not from the design document

```python
def criteria_from_manifest(manifest, probe):
    present = {s["surface"] for s in manifest["present"]}
    c = []
    c.append({"id": 1, "criterion": "Reach Little Round Top with Vincent's regiment
        in 10 min and say why it had to hurry", "status": "PARTIAL", "basis": ...})
    c.append({"id": 2, "criterion": "Ask three unanticipated questions in voice;
        answers right from the record or honestly unknown",
        "status": "NOT TESTABLE" if "narrator" not in present else "TESTABLE", ...})
    ...
```

Two rules:

* **The manifest is verified from the repo each time it is refreshed** — the
  personas play the build *as it exists*, never the document that describes it.
* **Statuses move as lanes land.** `"NOT TESTABLE"` means the surface does not
  exist yet, so the criterion cannot be scored; `"PARTIAL"` means the surface
  exists but does not meet the criterion. A criterion is never marked passed
  because a document promised it.

The probe makes the criterion's *basis* checkable rather than asserted:

```python
def functional_probe(run_godot):
    # reads blocking/vincent_lrt.blocking -> beats, verbs, monotonic, span_min
    # optionally runs the real build headless: Godot --benchmark under xvfb-run,
    # then parses avg_fps=… min_fps=… from the benchmark file
```

Probe failure is **data, not a harness crash** (`except Exception as e: probe["godot"] = {"ran": False, "error": str(e)}`).

### 3.2 The adjudicator's contract

Adjudication is a single call to the canary seat against one session transcript,
with a strict output format:

```python
ADJUDICATOR_SYSTEM = (
    "You are the playtest adjudicator for a Gettysburg simulation. You judge "
    "ONE persona's session transcript against the record. Be exact and "
    "unsparing. Output EXACTLY these six lines, nothing else:\n"
    "RETURN: YES|NO|MAYBE - one clause why\n"
    "LINGER: where the persona lingered, or NONE\n"
    "STALL: where the persona stalled or scoffed hardest, or NONE\n"
    "LEARNED: the facts about the battle the persona states they learned, "
    "separated by ';' — or NONE\n"
    "CAPTURE: WARNING if the persona was held/entertained but learned "
    "essentially nothing (engagement without canon growth), else NONE — "
    "plus one clause\n"
    "COMPLAINT: the persona's sharpest complaint copied WORD FOR WORD from "
    "the transcript (their final answer contains one meant for quoting) — "
    "in double quotes")
```

Two properties matter:

* **Exactly six lines.** The verdict is machine-parsed, so it cannot be prose.
* **The transcript, not the summary.** The adjudicator is handed the full
  `APPLICATION:`/`PERSONA:` transcript, so its findings are checkable against
  the tape in `sessions/<persona>.jsonl`.

### 3.3 Why the closing turn gets a bigger budget

A real bug caught by the harness itself, recorded in the code comment:

```python
# The closing turn carries the return verdict, the learned list,
# and the quotable complaint — it needs a bigger budget (run 01's
# skeptic was truncated mid-answer at 300 and never delivered
# its complaint; charted in RUN-2026-12-27-01).
reply = chat(seat, messages,
             max_tokens=600 if step is SESSION_TURNS[-1] else 300,
             temperature=0.85)
```

That is the method's third law in miniature: **the instrument's own failures are
charted, not hidden.**

---

## 4. The chart of rocks

### 4.1 The discipline

Every adjudicated failure is a rock. A rock is **located** (scene, tile), has
**stated conditions** under which it strikes, has **the strike quoted as
evidence**, and has **the safe water named** — the place where the build can
pass. Rock definitions live in code, so they are stable across runs:

```python
ROCK_DEFS = {
    "narrator": {
        "title": "No Narrator in the scene — the spectator's questions are answered somewhere else",
        "scene": "First ten minutes, step 5 ('Ask anything') / spectator mode (§10.1)",
        "tile": "sector/little-round-top",
        "conditions": "Any visitor whose first instinct is a question — ...",
        "safe_water": "APPLICATION §4/§10.5(2): Narrator seat inside the visit with "
                      "record-grounded answers or honest 'unknown' ...",
    },
    "rest_of_war": {...},
    "stances": {...},
}
```

### 4.2 What a charted rock looks like (real, from `ROCKS.md`, run 2026-12-27-01)

```markdown
### R-3 — No stances, no orders, no ranks — the visitor can only fly
- **Scene:** Play-the-field (§10.2) / headquarters criterion §9.2(3)
- **Tile:** `sector/little-round-top`
- **Conditions:** Any visitor who tries to act instead of watch — order-givers
  and rank-climbers strike it first and hardest.
- **Safe water:** APPLICATION §10.5(3): at least one play-the-field rank working
  end-to-end; headquarters stance with playable branches at decision points.
- **Struck by:** buff, rank-climber, skeptic, wanderer
- **Strike (verbatim, buff):**

> I'm seething. I can't even participate! The camera just flies around …
```

Note the shape: **who** struck it (the seat matters — a rock struck by four
dispositions is a different claim than one struck by one), **where**, **under
what conditions**, **the quote**, and **where the build can stand safely**.
A rock with no safe water is a complaint, not a chart entry.

### 4.3 Clearing is earned

> Re-runs check charted rocks FIRST. A rock is cleared only when replays under
> stated conditions pass it repeatedly — clearing is earned, and cleared rocks
> stay on the chart, marked cleared-with-conditions.

Cleared rocks are never deleted. The chart is a **log of hazards with their
current status**, so a later reader can see not only that the rock exists but
what it took to clear it. `ROCKS.md` is regenerated with each run's STRUCK
section; cleared rocks are kept by hand.

The script writes only the struck section between markers and appends
**standing soundings** — findings from the record that were *not* struck this
run (the corrected Big Round Top ground, the first-cut landscape, the seat rock
above). A chart that only lists failures loses the record of what was *checked
and found sound*.

### 4.4 Verbatim complaints are preserved

The rule is mechanical: the strike is a string copied from the transcript, not a
paraphrase.

```python
if step["attempt"]:
    struck.setdefault(step["attempt"], []).append(
        {"persona": persona, "quote": reply})
...
lines += ["- **Strike (verbatim, %s):**" % hits[0]["persona"], "",
          "> " + hits[0]["quote"].replace("\n", " "), ""]
```

The persona is instructed to deliver **one** sharpest complaint "as ONE sentence
I can quote word for word", and the adjudicator is instructed to copy it *word
for word* in double quotes. The complaint is therefore quotable in a review,
a bug ticket, or a publisher conversation without the harness ever paraphrasing
a human-sounding dissatisfaction — which is exactly where paraphrasing usually
loses the sting.

Real complaint, from the buff persona, session 2026-12-27-01:

> I'm absolutely furious now. This is a 14-minute movement? That's barely a
> tenth of the battle! The Peach Orchard fight lasted over an hour, and that's
> just one small part.

---

## 5. The CAPTURE guardrail

### 5.1 The rule

Fun is judged against canon growth. **A persona that was held — entertained,
engaged, willing to keep looking — but learned essentially nothing earns a
CAPTURE warning.** The build did its job as a screensaver and nothing else.

This is the guardrail that makes the method more than a bug list: a build can
have zero crashes, zero missing features and still be a failure, if it captures
without teaching.

### 5.2 What it looked like in practice

All four personas of run 2026-12-27-01 — every one of them, cheap seat and
canary — drew a CAPTURE warning (real values from
`playtest/results-2026-12-27-01.json`):

* **buff** (cheap): *"WARNING - the persona was thoroughly engaged, emotionally
  reactive, and produced detailed historical claims throughout, yet explicitly
  states they learned nothing; engagement without canon growth."*
* **wanderer** (cheap): *"WARNING — the persona was held by the spectacle
  ('mesherized,' 'like a movie in a language I don't know') but absorbed zero
  canon: no unit names, no commander names, no tactical significance, no causal
  chain."*
* **rank-climber** (cheap): *"WARNING — the persona engaged repeatedly with the
  scrub slider and replay controls, performing physical actions each turn, yet
  extracted only four surface-level facts about formation and clock time with no
  tactical, strategic, or human knowledge of the battle."*
* **skeptic** (canary): *"WARNING — the skeptic stayed engaged across six
  exchanges but extracted zero battle canon; the only 'fact' is a UI mechanic
  (depth shrinks on a slope), not a fact about Gettysburg."*

Note the last one: the skeptic's only "learned fact" was a **UI mechanic**, not
a fact about the subject. That distinction — *fact about the build* vs *fact
about the world* — is what the guardrail turns on.

### 5.3 Honest limits of the guardrail

The harness README states the limit plainly:

> A persona's "learning" is what it *states* it learned, checked by the
> adjudicator against the session — a proxy for canon growth, labelled as one,
> not a measurement of a human mind.

So CAPTURE is a **proxy**, labelled as one. It fires on the *stated* canon, so a
visitor who learned a great deal and said nothing would not trip it. That is a
known false negative; the false positive (engaged but empty) is the one the
guardrail is aimed at, because that is the failure mode nobody notices.

---

## 6. The scripted first visit — playing the *real* build (quest 045)

The persona harness judges "the build's real contents and behaviour, in words".
The scripted runner goes further: it **plays the real build** on a real
renderer, with a hand on the controls.

### 6.1 How it works (from `045-getty-playtest/run_playtest.py`)

```python
DISP = os.environ.get("PLAYTEST_DISPLAY", ":100")   # private Xvfb, 1600x1000
GODOT = os.environ.get("GODOT_BIN") or ".../Godot_v4.4.1-stable_linux.arm64"
SIM = Path(os.path.expanduser("~/gettysburg-sim"))
```

* A **private** Xvfb `:100` (1600×1000×24) — "so the visit cannot collide with
  the desktop or the live stream on :98".
* The build is launched from the repo with `--resolution 1600x1000`; the runner
  **waits for the renderer line** before touching anything:
  `wait_for(r"RENDERER video adapter", 90)`.
* The window is found by name (`xdotool search --name "Gettysburg Sim"`), and
  its geometry is read so that click coordinates are window-relative.
* Every step is a `shot()` — `PIL.ImageGrab.grab(xdisplay=DISPLAY)` — saved as
  `shots/NN-name.png`.
* Input is `xdotool`: `key`, `type`, `mousemove/click`, `keydown/keyup`
  (for holds), and a `hold()` helper for press-and-hold buttons.
* The build's own log is the second record: `GROUND click`, `GROUND flight
  arrived`, `controls_fired`, `NARRATOR-PANEL answer` lines in
  `logs/godot-1.log`.

### 6.2 The report format: four questions per stuck point

Every stuck point in `PLAYTEST.md` answers the same four questions — this is
the template to copy:

```markdown
## Stuck: the battle clock is already running at 30x when the window opens
- What I tried: nothing yet — I was still reading the orders board.
- Expected: time to read the board before the battle moves.
- What happened: by the time I had looked at the screen and the board the clock
  had moved on (shots/01-start.png -> shots/04-paused.png). ...
- Screenshot: shots/01-start.png, shots/04-paused.png, shots/06-speed-menu.png
```

*What I tried* → *Expected* → *What happened* → *Screenshot*. Every claim is
pointable at a PNG, and the PNGs are the build, not an artist's impression.

### 6.3 The evidence is checked, not asserted

The quest ships a checker (`045-getty-playtest/check_playtest.py`) that refuses
a report which is not backed by real screenshots:

```python
pngs = [p for p in shots.glob("*.png")
        if p.read_bytes()[:8] == b"\x89PNG\r\n\x1a\n" and p.stat().st_size > 2000]
if len(pngs) < 5:
    errs.append(f"only {len(pngs)} real screenshots (need 5)")
...
for ref in set(re.findall(r"shots/[\w.-]+\.png", text)):
    if not (shots.parent / ref).is_file():
        errs.append(f"report names {ref}, which does not exist")
```

Real output of the r5-t1 run:

```
$ python3 "$FLEET_QUEST_ASSETS/check_playtest.py" PLAYTEST.md shots
17 screenshots, 4 stuck points
[runner] exit 0 in 0.0s
```

(`result.json`: `check_passed: true`, `duration_s: 125.8`, quest commit
`2236703af787012f7048f0f2de36f3efc5f4ccaa`.)

### 6.4 The four findings (real, r5-t1, 2026-12-29)

These are the concrete blockers a human visitor meets before the first minute is
over. They are the reason the method needs *both* harnesses: none of them is a
crash, and none is visible in a feature list.

**R-A — the clock is already running at 30× when the window opens.**
The build's one decision (Delay Barksdale, key B or button) closes at 18:28, and
the session "reached the end with the panel reading 'Agency: the window passed
at 18:28 — this performance runs the historical branch.'" Nothing warns that the
clock is fast; the speed menu is the only control. *Your first minute is being
spent inside a decision you cannot see.*

**R-B — W/A/S/D do nothing until you click the sky to "take the reins".**
Held W for 1.2 s after a ground click: the view did not move. Clicked the sky at
(800, 250), held W for 1.5 s: the camera flew. The caption says *"Click the field
to fly"* — but a field click is the GROUND verb (fly the eye to a vantage), not
flight. The behaviour is real in the build's own log:

```
GROUND flight arrived; state={ "cam": [-496.6, 183.7, 244.3], ... "clock": "15:58",
  "board": "full", "controls_fired": { "key:H": 3, "pause_play": 1, "key:B": 1,
  "replay": 1, "speed": 1, "key:L": 1, "goto:Little Round Top": 1,
  "ground:Cemetery Ridge": 1, "key:W": 1 } }
```

**R-C — there is no way to give an order to a unit.**
The board lists GROUND, FLY, TIME, DECIDE, ASK, BOARD; clicking a regiment is
the ground verb again. The only action in the build is Delay Barksdale 2 min.
The build is a spectator seat with a camera.

**R-D — the Narrator takes 14.1 s and 21.0 s to answer, with no progress.**
Real log lines:

```
NARRATOR-PANEL answer: cited=2 uncited=0 latency_ms=14100
NARRATOR-PANEL answer: cited=3 uncited=0 latency_ms=20996
```

For the whole wait the panel says only *"Asking the Narrator — his seat thinks
at its own pace..."*, the three preset questions grey out, and there is no
cancel. This is the **seat** (a local Qwen3-Coder-30B LLM), not the voice:
independent measurement of the direct ElevenLabs path on the same box gives
**0.75–1.25 s** for TTS. Fixing the voice does not fix the wait.

The same run also recorded what *worked*, and that matters as much: folding the
orders board (H), GO TO Little Round Top, Pause, the Delay Barksdale director
action, Replay resetting the clock to 15:55 and re-arming the decision, the
speed menu (1×/10×/30×/60×/240×), L listing every movement under way, the
ground-click vantage flight, the hold-to-fly Forward pad, and the Narrator
answering **from the record with sources, so the canon grows**.

---

## 7. Running the method on any build

A build-agnostic checklist for adopting this method:

1. **Write the personas.** 3–5 dispositions, each a card with a *taste* and
   *what they would return for*. No feature names. No checklist.
2. **Write the manifest** of what exists today, verified from the repo. The
   personas play this, not the roadmap.
3. **Write the acceptance criteria** with their *basis* string, and derive each
   status from the manifest + a functional probe. Untestable is a valid status.
4. **Seat the cheap bench; seat one canary** on the hardest persona. The canary
   adjudicates everything.
5. **Write the session script** as stage directions describing the build as it
   is, each turn tagged with the surface it attempts. End with the three-part
   closing turn (return / learned / one quotable complaint).
6. **Adjudicate** against the six-line contract; parse it; keep the raw output.
7. **Chart the rocks**: located, conditioned, quoted, safe water named. Verify
   the persona's *factual* claims before charting them as build rocks.
8. **Watch the CAPTURE line** on every persona.
9. **Then do the scripted first visit** on the real build: private X display,
   real renderer, a screenshot per step, the build's own log as second record,
   and a checker that refuses unbacked reports.
10. **Re-run against charted rocks first.** Clear only on repeated passes under
    stated conditions; keep cleared rocks on the chart.

### 7.1 Outputs to keep

| Artefact | What it is |
|---|---|
| `sessions/<persona>.jsonl` | the full tape, app-direction and persona-reply alternating |
| `results-<run-id>.json` | probe, criteria with bases, per-persona verdicts incl. raw adjudicator output |
| `ROCKS.md` | the chart (struck + cleared-with-conditions + standing soundings) |
| `RUN-<run-id>.md` | the hand-filed round report: what changed, what was measured, what the pass line was |
| `PLAYTEST.md` + `shots/` + `logs/` | the scripted first visit: four-question stuck points, one PNG per step, the build's log |

---

## 8. Honest limits

* **The persona harness plays the manifest + probe, not the live 3D scene** — no
  seat can yet drive Godot's camera. What they judge is the build's real
  contents and behaviour, in words. (The scripted runner in §6 closes this gap
  for the parts it can script.)
* **Learning is a proxy.** A persona's learning is what it *states* it learned,
  checked by the adjudicator against the session — labelled as a proxy, not a
  measurement of a human mind.
* **Personas confabulate.** Their structural complaints are evidence; their
  historical claims are hypotheses until checked against the research.
* **The canary is one model.** Its reading is the tie-breaker, not ground truth;
  where it and the cheap bench agree, one seat's view has been tested.
* **The scripted runner only sees what a script can press.** It cannot judge
  pacing or taste; it finds the blocks a visitor meets in the first minutes.

---

*Companion document: `ipad-voice-production-plan.md` — the iPad voice wiring
proposal (systemd drop-in for the direct ElevenLabs path, the iOS autoplay-gesture
fix for `/talk`, and the noVNC touch/resize changes for `/live`).*

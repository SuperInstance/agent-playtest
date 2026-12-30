# iPad voice — production wiring proposal (Gettysburg)

*Written 2026-12-29 AKST on the Thor. Companion to `gettysburg-playtest-methodology.md`.
Evidence base: `~/gettysburg-sim/narrator/{voice.py,voice_elevenlabs.py,talk_page.py,service.py}`,
`~/gettysburg-sim/tools/elevenlabs_tts.py`, `~/gettysburg-gate/gate_proxy.py`,
`/etc/systemd/system/gettysburg-live.service`, `~/gettysburg-live/live_start.sh`,
`/usr/share/novnc` (noVNC 1.3.0), and the r5-t1 playtest report
(`~/fleet-handoff/mailbox/results/045-getty-playtest/r5-t1/`).

**STATUS: PROPOSAL. Nothing here has been applied.** The three changes below
change a *running* service or a *live* path, and the production switch was
explicitly left to Casey ("Do NOT apply the production service change yourself
(that is Casey's call)"). The running services `gettysburg-narrator`,
`gettysburg-gate`, `gettysburg-live` and `runner.env` were not touched.
No secret was printed.

---

## 0. The three doors, and which one carries audio

| Door | What it is | Audio on the iPad? | Touch? |
|---|---|---|---|
| `/live` | noVNC stream of the real Godot build: Xvfb `:98` (1600×1000) → x11vnc 5902 → websockify 6082 → gate `/live` → cloudflared | **No** — VNC carries pixels only | taps synthesise mouse events; drag-look does not |
| `/talk` | the narrator station page: hold-to-talk MediaRecorder → `POST /listen` → faster-whisper STT → `narrator.ask` → `voice.speak` → reply plays as `/voice/<file>` **in the iPad's browser** | **Yes** — the only door that plays voice on the iPad | button + pointer events; already touch-shaped |
| web Scene I.1 (`:8140`) | JS port of the Stage 5 engine, Lee's seat at Cashtown; `skins/1863/audio.js` is already iOS-Safari-safe | sound effects only, no narrator voice | touch-first |

**Consequence for the plan:** the iPad's voice door is `/talk`. The `/live`
canvas is the picture door. x11vnc/websockify carry no audio leg, so a
narrator spoken inside the Godot scene plays on the Thor's speakers, not the
iPad's. If the iPad visitor is to *hear* the battle while *watching* it, the
answer is either (a) two doors — watch on `/live`, talk on `/talk` — or (b) a
companion audio channel on the `/live` page fed by the same narrator service
(`POST /ask` with `voice:true`). Option (b) is listed at the end as optional
and unestimated.

---

## Part A — direct ElevenLabs in production (Casey's call)

### A.1 What already exists

```
~/gettysburg-sim/narrator/voice_elevenlabs.py   additive direct path (working copy)
~/gettysburg-sim/tools/elevenlabs_tts.py        standalone smoke-test CLI
~/.secrets/elevenlabs.env                       mode 600, contains ELEVENLABS_API_KEY
```

`voice_elevenlabs.py` is `voice.py` plus one step. The resolution order becomes:

1. **asset** — the pre-rendered pack in `narrator/assets/` (17 lines; the two
   pack voices George/JBFqnCBsd6RMkjVDRZzb and Bill/pqHfZKP75CvOlQylNhV4).
2. **elevenlabs-direct** — *new*: when `ELEVENLABS_API_KEY` is in the
   environment, the line is synthesised straight through the ElevenLabs API
   (model `eleven_multilingual_v2`, per-register voice ids overridable).
3. **bridge** — the unchanged SSH-forwarded Muse-VM bridge.
4. **piper** — the unchanged local Piper.
5. **none** — text only.

The key is read from the environment **only** (`ELEVENLABS_KEY =
os.environ.get("ELEVENLABS_API_KEY", "")`), never from a file, argv or log, and
the step is skipped entirely when the key is absent — so the fallback chain is
unchanged.

Two facts that matter for production:

* The key is read **at module import**. The process must be *restarted* after
  the key appears in its environment; a reload or an `exec` without a new
  environment is not enough.
* The **asset pack still wins** for the 17 pre-rendered lines: those will still
  report `source: "asset"`. Direct ElevenLabs applies to everything else. This
  is visible in the receipts and is not a fault.

Measured on this box (real output, key never printed):

```
POST .../v1/text-to-speech/JBFqnCBsd6RMkjVDRZzb (docent)  HTTP 200  1.29 s  82,798 bytes
POST .../v1/text-to-speech/pqHfZKP75CvOlQylNhV4 (period)  HTTP 200  0.75 s  53,959 bytes
```

```
{"register":"docent","chars":89,"source":"elevenlabs-direct",
 "file":"elevenlabs-docent-f3fb6898e61b.mp3","voice":"elevenlabs-direct","ms":1247}
{"register":"period","chars":56,"source":"elevenlabs-direct",
 "file":"elevenlabs-period-2670b2f4536b.mp3","voice":"elevenlabs-direct","ms":752}
```

And the fallback, with the key removed from the environment:

```
{"source":"piper","voice":"piper-local",
 "bridge_error":"<urlopen error [Errno 111] Connection refused>",
 "elevenlabs_error":null,"ms":1948}
```

### A.2 The change, step by step

**Step 1 — the systemd drop-in.** Create
`~/.config/systemd/user/gettysburg-narrator.service.d/override.conf` with
exactly this content (the unit is a *user* unit:
`~/.config/systemd/user/gettysburg-narrator.service`, currently
`ExecStart=/usr/bin/python3 service.py`, `WorkingDirectory=%h/gettysburg-sim/narrator`,
`Environment=NARRATOR_PORT=8101`):

```ini
# Gettysburg narrator — direct ElevenLabs voice.
# The key lives in a mode-600 file that is read into the unit's environment at
# start; it is never written into the unit, the repo, or a log.
[Service]
EnvironmentFile=/home/caseydigennaro/.secrets/elevenlabs.env
Environment=ELEVENLABS_MODEL=eleven_multilingual_v2
Environment=ELEVENLABS_VOICE_DOCENT=JBFqnCBsd6RMkjVDRZzb
Environment=ELEVENLABS_VOICE_PERIOD=pqHfZKP75CvOlQylNhV4
```

The absolute path is used rather than `%h` because `EnvironmentFile=` is
resolved by systemd before any user-unit path expansion guarantees; if Casey
prefers `%h`, it works on this host (`systemctl --user` expands it) but the
absolute path is the boring, portable choice.

**Step 2 — point the service at the new module.** `narrator/service.py` imports
the voice module by name:

```python
import narrator  # noqa: E402
import voice     # noqa: E402
import stt      # noqa: E402
```

Change one line:

```python
import narrator            # noqa: E402
import voice_elevenlabs as voice   # noqa: E402  <- direct ElevenLabs path
import stt                 # noqa: E402
```

`voice_elevenlabs.py` exports the same API as `voice.py` (`speak(text,
register="docent") -> dict`, `resolve_file(name)`), so nothing else changes.
The alternative, if Casey prefers not to edit `service.py`, is to copy the
module over the original and keep the old one:

```sh
cp narrator/voice.py narrator/voice.py.bak-pre-elevenlabs
cp narrator/voice_elevenlabs.py narrator/voice.py
```

Either way, keep the original. The drop-in alone is not enough — with the key
present but the old module imported, the service would keep answering
`source: "piper"`.

**Step 3 — restart, with the change in one command.**

```sh
systemctl --user daemon-reload
systemctl --user restart gettysburg-narrator
```

**Step 4 — verify.** These four checks print no secret:

```sh
# 1. the drop-in is merged into the unit
systemctl --user cat gettysburg-narrator

# 2. the environment FILE is picked up (shows the path, not the value)
systemctl --user show gettysburg-narrator -p EnvironmentFiles

# 3. the service is up
curl -sS http://127.0.0.1:8101/health

# 4. the receipts say elevenlabs-direct, not piper-local
curl -sS -X POST http://127.0.0.1:8101/speak   -H 'Content-Type: application/json'   -d '{"text":"A line the asset pack does not contain.","register":"docent"}'
```

Expected for (4): `"source": "elevenlabs-direct"`, `"voice":
"elevenlabs-direct"`, a `"url": "/voice/elevenlabs-docent-<digest>.mp3"`, and
`ms` around 800–1500. If it says `"source": "piper"` with
`"elevenlabs_error": null`, the key did not reach the process (drop-in not
merged, or the module was not swapped).

**Do not run** `systemctl --user show gettysburg-narrator -p Environment` as a
verification step: it prints the resolved environment, key included, into the
terminal and the scrollback.

**Step 5 — rollback.** Remove the drop-in directory and revert the one import
line, then restart:

```sh
rm -f ~/.config/systemd/user/gettysburg-narrator.service.d/override.conf
systemctl --user daemon-reload && systemctl --user restart gettysburg-narrator
```

With the key gone from the environment, the direct step is skipped and the
chain falls back to asset → bridge → piper → none, exactly as before.

### A.3 What this does **not** fix

The r5-t1 playtest measured the Narrator at **14.1 s and 21.0 s**
(`NARRATOR-PANEL answer: cited=2 uncited=0 latency_ms=14100`). That latency is
the LLM seat (`Qwen3-Coder-30B` on `:8001`), not the voice: the direct
ElevenLabs path costs **0.75–1.25 s** on the same box. Wiring ElevenLabs
improves the *sound*; it does not improve the *wait*. The wait is a separate
problem (see §D).

---

## Part B — the iOS autoplay-gesture fix for `/talk`

### B.1 The defect, in code

`narrator/talk_page.py` plays the reply like this, in two places (the
voice-to-voice path and the typed path):

```javascript
if(d.voice && d.voice.url){ const a = new Audio(d.voice.url); a.play().catch(()=>{}); }
```

The call sits inside an `async` continuation **after** `await fetch(...)`, so
it is outside the user-gesture stack. iOS Safari blocks it; the `.catch(()=>{})`
swallows the rejection, so the page looks like it simply went quiet. On an iPad
this is the difference between "the Narrator answered" and "nothing happened".

### B.2 The fix

The build already contains the correct pattern — `skins/1863/audio.js` in the
web Scene I.1 asset — and it is the one to copy:

> The context is made and unlocked inside the first tap (Safari will not start
> sound any other way), resumed after a call, a lock or a switch of app (iOS
> "interrupted"), and suspended while the page is hidden. Where Safari offers
> `navigator.audioSession` it is set to "ambient".

Concretely, in `narrator/talk_page.py`:

**B.2.1 — add the unlock block and an audio context, near the top of the
`<script>`:**

```javascript
// --- iOS audio unlock (Safari will not start sound outside a gesture) -------
let actx=null, unlocked=false;
function unlockAudio(){
  if(unlocked) return;
  try{
    if(navigator.audioSession) navigator.audioSession.type='ambient';
    actx = actx || new (window.AudioContext||window.webkitAudioContext)();
    const u=actx.createBufferSource(); u.buffer=actx.createBuffer(1,1,22050);
    u.connect(actx.destination); u.start(0);          // one silent buffer, in the gesture
    actx.resume?.().catch(()=>{});
    document.addEventListener('visibilitychange',()=>{
      if(!actx) return;
      if(document.visibilityState==='hidden') actx.suspend().catch(()=>{});
      else actx.resume().catch(()=>{});
    });
    for(const ev of ['pointerdown','keydown']) addEventListener(ev,()=>{
      if(actx && actx.state!=='running') actx.resume().catch(()=>{});
    },{passive:true});
    actx.onstatechange=()=>{ if(actx.state==='interrupted') setTimeout(()=>actx.resume().catch(()=>{}),400); };
    unlocked=true;
  }catch(e){ /* audio stays text-only */ }
}
for(const ev of ['pointerdown','keydown','touchstart'])
  addEventListener(ev, unlockAudio, {once:true, passive:true});
```

**B.2.2 — replace both playback sites with a helper that plays *inside the
unlocked context* and falls back to a media element:**

```javascript
async function playReply(url){
  // Preferred: decode into the (unlocked) AudioContext and play it there.
  try{
    const buf = await (await fetch(url)).arrayBuffer();
    const audio = await actx.decodeAudioData(buf);
    const src = actx.createBufferSource();
    src.buffer = audio; src.connect(actx.destination); src.start(0);
    await actx.resume();
    return 'audio-context';
  }catch(e){
    // Fallback: a media element, which is unlocked only if it was played
    // inside a gesture — keep one element for the page's life.
    try{
      if(!window.__gbAudio) window.__gbAudio = new Audio();
      const a = window.__gbAudio; a.src = url;
      await a.play();
      return 'media-element';
    }catch(e2){ return 'silent ('+String(e2).slice(0,80)+')'; }
  }
}
```

**B.2.3 — call it where the old line was:**

```javascript
if(d.voice&&d.voice.url){ const how = await playReply(d.voice.url);
  statusEl.textContent='Answered in '+(wall/1000).toFixed(1)+' s ('+how+'). Hold to talk again.'; }
```

The two call sites are the one inside `send()` (the hold-to-talk path) and the
one inside `askText()` (the typed path). Both currently set `statusEl` before
the play call; keep the timing line and append the playback mode so a silent
failure is visible in the UI instead of invisible.

**B.2.4 — one more iOS rule to respect:** the reply must be fetched and played
in the same turn as a gesture **or** the page must have been unlocked already.
Unlocking happens on the first `pointerdown`/`keydown`/`touchstart` on the
page — which for this UI is the hold-to-talk button, so the user's first touch
unlocks the audio for the rest of the session. If a visitor arrives, types a
question without ever touching the button, and the page has not been touched,
the typed path may still be silent; the fix for that case is to call
`unlockAudio()` at the top of `askText()` as well (a click on the Ask button is
itself a gesture, so this works).

### B.3 How to verify on an iPad (needs hardware — none on this box)

1. Open `https://gettysburg.cocapn.ai/talk` on the iPad Safari, add to Home
   Screen, launch full-screen.
2. Hold the talk button, say a question, release.
3. Expect: the answer text appears, **and the voice is heard on the iPad** —
   currently silent. On the iPad's Safari *Web Inspector* (Mac), the console
   shows `NotAllowedError` from the media element; after the fix it shows
   `audio-context`.
4. Then type a question without touching the mic: the reply must also be heard.
5. Check the status line: it should name the playback mode.

Not verified on hardware from this box — reasoned from the code and the
`audio.js` precedent, as stated.

---

## Part C — `/live`: touch and resize for the iPad

### C.1 What is there now

```
/etc/systemd/system/gettysburg-live.service  -> ExecStart=/home/caseydigennaro/gettysburg-live/live_start.sh
~/gettysburg-live/live_start.sh                -> Xvfb :98 1600x1000x24 -ac
                                                  x11vnc -display :98 -rfbport 5902 -forever -shared -nopw
                                                  websockify --web /usr/share/novnc 6082 localhost:5902
                                                  godot --path ~/gettysburg-sim --resolution 1600x1000  (watchdog loop)
~/gettysburg-gate/gate_proxy.py               -> /live 302 -> /live/vnc.html?path=live/websockify&autoconnect=true&resize=scale
```

### C.2 The touch defect, precisely

noVNC **1.3.0** (`dpkg -l novnc` → `1:1.3.0-2`) binds only *mouse* events to
the canvas (`/usr/share/novnc/core/rfb.js`, lines 498–517):

```
this._canvas.addEventListener('mousedown',  this._eventHandlers.handleMouse);
this._canvas.addEventListener('mouseup',    this._eventHandlers.handleMouse);
this._canvas.addEventListener('mousemove',  this._eventHandlers.handleMouse);
this._canvas.addEventListener('click',      this._eventHandlers.handleMouse);
this._canvas.addEventListener('contextmenu',this._eventHandlers.handleMouse);
this._canvas.addEventListener('wheel',      this._eventHandlers.handleWheel);
this._canvas.addEventListener('gesturestart', ...)   // pinch-zoom only
this._canvas.addEventListener('touchstart', this._eventHandlers.focusCanvas);  // focus, NOT input
```

Two consequences on an iPad:

* A **tap** does work — iOS Safari synthesises `mousedown`/`mouseup` for a
  tap, and the handler turns them into a real VFB button press. (`click` is
  ignored for input: `_handleMouse` returns early for `'click'` and
  `'contextmenu'` — the synthesised mousedown/mouseup pair does the work.)
* A **drag** does not work — `touchmove` produces no `mousemove`, so
  mouse-look (and the "take the reins" look) is unreachable by touch.

So: the iPad visitor can press buttons but cannot look around, and the build's
flight model needs exactly that (r5-t1 R-B: click the sky to take the reins,
then W/A/S/D; the hold-to-fly pad button at `shots/17-hold-to-fly-button.png`
is the touch-friendly alternative that already exists).

### C.3 The touch fix — patch noVNC locally, do not touch the system copy

`/usr/share/novnc` is root-owned; a user-level copy avoids root and keeps the
change reviewable:

```sh
cp -r /usr/share/novnc ~/gettysburg-live/novnc
chmod -R u+w ~/gettysburg-live/novnc
```

Then edit `~/gettysburg-live/novnc/core/rfb.js` and add, immediately after the
existing `mousemove` listener (around line 504), a touch→mouse bridge:

```javascript
// --- touch bridge (iPad/iOS): translate touch events into mouse events so the
// canvas can be looked around with a finger. Added for the Gettysburg iPad
// visit; noVNC 1.3.0 binds only mouse events to the canvas.
if (window.matchMedia && window.matchMedia('(pointer: coarse)').matches) {
    const send = (type, touch) => {
        const t = touch.changedTouches[0];
        this._canvas.dispatchEvent(new MouseEvent(type, {
            bubbles: true, cancelable: true, view: window,
            clientX: t.clientX, clientY: t.clientY,
            button: 0, buttons: (type === 'mouseup' || type === 'touchcancel') ? 0 : 1
        }));
    };
    const opts = { passive: false };
    this._canvas.addEventListener('touchstart', e => { e.preventDefault(); send('mousedown', e); }, opts);
    this._canvas.addEventListener('touchmove',  e => { e.preventDefault(); send('mousemove', e); }, opts);
    this._canvas.addEventListener('touchend',   e => { e.preventDefault(); send('mouseup', e); }, opts);
    this._canvas.addEventListener('touchcancel',e => { e.preventDefault(); send('mouseup', e); }, opts);
}
```

And in `~/gettysburg-live/novnc/app/styles/base.css` (or the canvas rule in
`app/ui.js`'s injected styles) make sure the canvas does not scroll or zoom:

```css
#noVNC_canvas { touch-action: none; }
```

Finally, point websockify at the patched copy in `live_start.sh`:

```sh
websockify --web /home/caseydigennaro/gettysburg-live/novnc 6082 localhost:5902
```

(The line is guarded by `pgrep -f "websockify.*6082"`, so an already-running
websockify must be stopped for the new `--web` path to take effect — that is a
service restart, which is Casey's call.)

### C.4 The resize problem and the two ways out

The iPad screen is 4:3-ish (1024×768 CSS px on a classic iPad; ~4:3 on the
10.9" models), and the rig is 1600×1000 = 16:10. With `resize=scale` noVNC
scales the 1600×1000 frame down into the viewport, so everything (the orders
board at top-right, the fly pad, the narrator panel) is small and the HUD's
top-right content is at the far edge of a scaled image.

**Option 1 — make the X display 4:3 and let noVNC scale 1:1 (recommended).**
Change the Xvfb and Godot resolution to match the iPad's aspect, so the scale
factor is ~1 and the text is crisp:

```sh
Xvfb :98 -screen 0 1024x768x24 -ac
"$GODOT" --path "$SIM" --resolution 1024x768
```

Trade-off, stated plainly: the build's UI was laid out for 1600×1000, so the
HUD layout will need a look, and the r5-t1 playtest's pixel coordinates
(`click(1175, 121)` for GO TO, `hold(1320, 174)` for the fly pad) will all
move — the scripted runner would have to be re-pointed. 1280×960 is the
compromise (4:3, a bit more room than 1024×768, and even numbers).

**Option 2 — let noVNC resize the remote session (`resize=remote`).**
The `:98` display already reports RandR 1.6 (`xdpyinfo :98 | grep RANDR` →
`Server reports RandR version 1.6`), and noVNC 1.3.0 supports it
(`UI.rfb.resizeSession = UI.getSetting('resize') === 'remote'`), so the
client can drive the remote screen size. Change the gate's redirect from
`...&resize=scale` to `...&resize=remote` in `gate_proxy.py`. Trade-off: the
Godot window is created at a fixed 1600×1000, so a resized X screen letterboxes
it unless the Godot window is also resized — i.e. Option 2 alone does not fix
the layout, it only changes the frame. It composes with Option 1: set the X
display to 4:3 *and* allow remote resize.

**Recommendation:** Option 1 with 1280×960, keeping `resize=scale` (so the
frame always fits and never letterboxes), plus the touch bridge from §C.3. Then
re-point the scripted playtest runner's coordinates at the new resolution and
re-run it — the runner is the instrument that will tell you whether the HUD
survived the resize.

### C.5 A note on what the iPad visitor can already do

The build's HUD already contains touch-friendly affordances (r5-t1
`shots/17-hold-to-fly-button.png`): the **hold-to-fly Forward (W) pad** flies
the camera without capturing the mouse, the **GO TO** buttons move the view,
and **H** folds the orders board. So the iPad is not blocked on new UI — it is
blocked on (i) the mouse-look gesture and (ii) the scaled-down frame.

---

## Part D — the two blockers the voice work does not touch

Straight from r5-t1 `PLAYTEST.md`, because an iPad visitor meets them within
the first minute:

1. **The clock is already running at 30× when the window opens.** The one
   decision (Delay Barksdale, key B) closes at 18:28. Fix: open paused (or at
   1×), with the speed control visible.
2. **No unit orders.** The board lists GROUND, FLY, TIME, DECIDE, ASK, BOARD;
   the only action is Delay Barksdale. This is the *stance* rock (R-3) and it is
   the substance of the CAPTURE warning: a visitor can watch a battle but not
   change it, and learns no tactics.
3. **The Narrator takes 14.1 s / 21.0 s with no progress and no cancel.** The
   panel shows *"Asking the Narrator — his seat thinks at its own pace..."* and
   the preset questions grey out. On a touch device this is worse: a tap with no
   feedback reads as a broken app. The fix is a progress indicator plus a
   cancel, and it belongs to the seat (streaming the answer) — the voice path is
   0.75–1.25 s and is not the problem.

---

## Part E — optional: audio on the `/live` page

If the iPad is to hear the battle while watching the canvas, the cheapest honest
route is a companion element on the `/live` page: a "Ask the Narrator" button
that POSTs to the same narrator service (`POST /ask` with `voice:true`) and
plays the reply through the §B.2 audio context. No audio leg is needed in
x11vnc/websockify. This is not estimated here and was not prototyped.

---

## Appendix — the exact artefacts this plan refers to

| Path | What |
|---|---|
| `~/.config/systemd/user/gettysburg-narrator.service` | the unit to drop into (user unit) |
| `~/.config/systemd/user/gettysburg-narrator.service.d/override.conf` | the proposed drop-in (Part A.2, step 1) |
| `~/.secrets/elevenlabs.env` | mode 600; `ELEVENLABS_API_KEY=` only; never printed |
| `~/gettysburg-sim/narrator/voice_elevenlabs.py` | the module to import (direct path) |
| `~/gettysburg-sim/narrator/voice.py` | the original; keep as `.bak` |
| `~/gettysburg-sim/narrator/service.py` | line 33 (`import voice`): the one import to change |
| `~/gettysburg-sim/narrator/talk_page.py` | the page to patch (Part B); the two playback sites are lines 121 and 143 |
| `~/gettysburg-live/live_start.sh` | the rig script to change (Parts A/C) |
| `~/gettysburg-gate/gate_proxy.py` | the `/live` redirect (Part C.4) |
| `/usr/share/novnc` → `~/gettysburg-live/novnc` | the noVNC copy to patch (Part C.3) |
| `~/gettysburg-sim/tools/elevenlabs_tts.py` | CLI smoke test: `--probe`, `"text" docent|period` |

**Safety rules honoured while writing this plan:** no secret printed, no
`~/.secrets/*` contents echoed (only the *variable name* `ELEVENLABS_API_KEY`
was listed); the running services were not modified; `runner.env` was not
touched; `~/fleet-handoff/work` was not touched.

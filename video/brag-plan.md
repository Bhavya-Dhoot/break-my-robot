# Video plan: Break My Robot (QNX Global Hackathon 2026)

Made with `/brag-slim` (brag-scaled). Narration on (`narrate`, voice `am_michael`), landscape 1080p, 30 fps.
About 1:40 at 100 BPM; must stay under 3:00. Look: the dashboard's own UI (dark, `--ok` green / `--bad` red,
system-ui + monospace); no brag-styles set.

## Angle
Same binary, same CPU, only the priority differs. Anyone can attack it, and the safety loop holds.

## Footage source (important)
The real, unmodified `docs/index.html` playing `docs/replay.json`, driven by a **virtual clock** so every
frame is a pure function of t: `video/video.html` fetches `docs/index.html`, injects a script that replaces
`performance.now`, `setTimeout`, `requestAnimationFrame` and `fetch("replay.json")`, and loads it as an
iframe `srcdoc` with `<base href="../docs/">`. `render(t)` maps scene time to replay time and steps the
iframe's timers forward in fixed 1/60 s steps from replay 0 (reset when t goes backwards), so parallel
browsers get identical frames. A virtual camera (CSS transform on the iframe) flies between cards.

Every number on screen comes from `replay.json`. The narration has **no numbers that depend on the
platform**, so re-recording the replay on QNX and re-rendering keeps it truthful. A small chip shows
`replay.platform` the whole time. The current file is the **Linux dev build**: do not ship it as QNX.

## Replay moments (current Linux recording, seconds from the first frame; re-extract after re-recording)
| Event | t |
|---|---|
| flood 1 | 6.0 to 11.0 |
| kill planner, restarted in 201 us | 16.0 |
| freeze (SIGSTOP 3 s), both arms SAFE_STOP | 24.0 to 27.0 |
| poison, both HOLD, planner HALLUCINATING | 34.0 to 36.0 |
| flood 2 (safety +0 missed, twin about +2,900) | 42.0 to 47.0 |

Extract them again from a new recording with the snippet in `HANDOFF.md`.

## Storyboard (times from `fit_scenes.py`; re-run it after measuring the voice)
| Scene | Time | Picture | Line(s) |
|---|---|---|---|
| hook | 0.0 to 8.4 | Dashboard, replay 41.6 onward: flood hits, red flood wash, twin card goes STARVED. Big type over it: "Attack a robot arm from your phone." | built for QNX 8.0, anyone can attack it |
| why | 8.4 to 15.6 | AI planner card pulses; label "untrusted" stamps on it; arrows to motors cut by a gate | AI planners are untrusted, motors can't depend on it |
| ladder | 15.6 to 25.2 | Priority ladder (60 safety, 50 supervisor, 40 web, 30 flood, 10 twin + planner); both loop blocks drop onto their rungs | same 1 kHz loop twice, FIFO 60 vs default 10 |
| flood | 25.2 to 42.0 | Replay 41.5 to 48: camera on the safety card (missed counter stays put), then the twin card (STARVED overlay, counter racing, "unsupervised motion") | flood every core at 30; safety stops the arm; twin coasts |
| kill | 42.0 to 50.4 | Replay 15.5 to 19: camera on the supervisor log line "restarted as pid ... in N us", planner pid changes | supervisor restarts it in microseconds |
| freeze | 50.4 to 56.4 | Replay 23.6 to 27.5: both mode chips SAFE_STOP, heartbeat age climbing | stale heartbeat, safe stop |
| poison | 56.4 to 63.6 | Replay 33.6 to 36.5: HOLD chips, HALLUCINATING planner, gate rejects count up | gate rejects hallucinated targets |
| code | 63.6 to 86.4 | Real source, typed and highlighted: `tick_init()`/`tick_wait()` in `src/control.c`, `commands()` and `reaper()` in `src/supervisor.c`, the seqlock in `src/planner.c` | QNX APIs (MsgReceivePulse, ClockCycles, name_attach, MsgSend, posix_spawn, seqlock) |
| score | 86.4 to 91.2 | Two counters computed from replay: missed deadlines **during the floods**, safety vs twin; "recorded on: {platform}" | same binary, same CPU, only the priority differs |
| end | 91.2 to 100.8 | Title, `bhavya-dhoot.github.io/break-my-robot`, `github.com/Bhavya-Dhoot/break-my-robot`, MIT, honest limits line; held 3.5 s | try to break it yourself |

Captions burned in for every line (use each line's `cap`), bottom 130 px clear.

## Sound
`soundkit.py` bed `pulse` at 100 BPM, cues: whoosh/slam on each attack, ticks on counters, a chime on the
score. Mix under the narration with `narrate.py script.json --music score.wav --mix final.wav`.

## Checks before delivering
`fastrender.py video/video.html --audit` and `--readcheck`, stills of every scene and mid-transition,
`timeline_view.py` at every cut, a critic sub-agent roast. Then `brag.mp4`, `brag.jpg` (poster baked in as
frame 0), `share-copy.txt`.

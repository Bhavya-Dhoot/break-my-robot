# Handoff: finish the submission on the Windows laptop

Deadline: **Devpost, 2:00 PM EST = 19:00 UTC, 2026-12-15.**

## Done (on the Mac, 2026-12-15)
- **GitHub Pages** is on: `main` / `/docs`. The replay should be at https://bhavya-dhoot.github.io/break-my-robot/
  Check that it loads before relying on it.
- **brag-scaled** (`Bhavya-Dhoot/brag-scaled`, main at `e1249bf`):
  - `fastrender.py --tune` measured the idle check wrongly on macOS. It read 32% busy on an idle machine, so it
    refused to calibrate. It now reads the kernel's CPU ticks.
  - `--tune` now tries up to 4/3 of the core count in browsers.
  - `narrate.py` couldn't download the voice model while the repo is private (404). It now falls back to `gh release download`.
  - The plugin is installed globally on the Mac and the Mac is calibrated (16 browsers, VideoToolbox).
- **Video plan:** `video/brag-plan.md` (storyboard, footage method, honesty rules) and `video/scenes.json`
  (narration lines with on-screen captions). It has **not** been built or rendered.

## Not done (all of it is for Windows)
1. **QNX build and deploy.** `make qnx` has never run against the real SDP: the QNX code paths were only
   compile-checked against stub headers. Expect fixes.
2. **Re-record `docs/replay.json` on QNX.** The committed one is from the Linux dev build. On it the safety loop
   misses 221 deadlines in total (worst 4 ms), against the twin's 5,989 (worst 986 ms). On QNX, safety should be at or near 0.
3. **Build and render the video** from `video/brag-plan.md` with `/brag-slim`, using the QNX replay.
4. **Temporary live link:** `./scripts/tunnel.sh <vm-ip>`.
5. **YouTube upload (public) and Devpost submission** with the text in `DEVPOST.md`. Add the video and live links,
   and get the user's yes before each upload or submit.

## Windows notes
- QNX SDP 8.0 supports Windows 10/11 hosts. Source `qnxsdp-env.bat` in cmd, or `qnxsdp-env.sh` in Git Bash.
- The repo scripts are POSIX `sh` scripts: run them from **Git Bash** (or WSL with the SDP installed there).
- `mkqnximage --type=qemu` may not be available on a Windows host. If it isn't, use `--type=vbox` or `--type=vmware`.
  Then `mkqnximage --getip`.
- Windows needs `scp`/`ssh` (built-in OpenSSH), `make` (Git Bash doesn't ship it: the SDP's `make`, or
  `choco install make`), Python 3, and `cloudflared` (`winget install Cloudflare.cloudflared`).
- brag-scaled on Windows:
  - Update the plugin: `npx github:Bhavya-Dhoot/brag-scaled`, or `node bin/brag-scaled.mjs` from a checkout.
  - Pull `E:/oss/brag-scaled`.
  - Re-sync `~/.claude/tools/fastrender/fastrender.py` from it. That copy deliberately keeps its own 60 fps and
    12-encoder-session defaults, so carry over only the two changes in `e1249bf`.
  - Then run `fastrender.py --doctor`. The renderer line must say NVIDIA.

## Replay moments: extract again after re-recording
```sh
python3 -c "
import json;d=json.load(open('docs/replay.json'));fr=d['frames'];t0=fr[0]['t'];seen=set()
for f in fr:
  for e in f['s']['supervisor']['events']:
    k=(e['t'],e['text'])
    if k not in seen: seen.add(k); print(f\"{e['t']-t0:7.2f}  {e['text']}\")"
```

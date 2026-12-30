<p align="center">
  <img src="web/readme-cover.svg" width="100%" alt="TermRex — A terminal cursor and a setting sun made of dot cells above a desert horizon." />
</p>

<!-- project:start -->
<div align="center">

<h1>🦖 TermRex</h1>

<p><strong>The Chromium offline dinosaur, in your terminal.</strong></p>

<p>
  A zero-dependency native Rust executable that turns the original desert sprites into 2×4 Unicode Braille dots.<br>
  The playable website runs the exact same simulation and pixel renderer through WebAssembly.
</p>

<p>
  <img src="https://img.shields.io/badge/Rust-zero%20deps-d9e54a?style=flat-square&amp;labelColor=242620" alt="Zero-dependency Rust">
  <img src="https://img.shields.io/badge/size-~255%20KB%20exe%20%C2%B7%20~49%20KB%20wasm-86b865?style=flat-square&amp;labelColor=242620" alt="About 255 KB native executable and 49 KB WebAssembly module">
  <img src="https://img.shields.io/badge/display-2%C3%974%20Braille-e7e8dd?style=flat-square&amp;labelColor=242620" alt="2 by 4 Braille dot cells">
  <a href="https://github.com/seiya058904/TermRex/actions/workflows/pages.yml"><img src="https://github.com/seiya058904/TermRex/actions/workflows/pages.yml/badge.svg" alt="Build, verify and publish"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-BSD--3--Clause-a9ae9b?style=flat-square&amp;labelColor=242620" alt="BSD 3-Clause"></a>
</p>

<p>
  <a href="https://seiya058904.github.io/TermRex/"><strong>▶ Play Live Demo</strong></a>
  &nbsp;·&nbsp;
  <a href="#run-locally">⬇ Run Locally</a>
  &nbsp;·&nbsp;
  <a href="#highlights">✨ Highlights</a>
  &nbsp;·&nbsp;
  <a href="#controls">⌨️ Controls</a>
  &nbsp;·&nbsp;
  <a href="#inside-the-runner">⚙️ Inside the Runner</a>
  &nbsp;·&nbsp;
  <a href="#development">🛠️ Development</a>
</p>

<p><sub>PURE RUST &nbsp;·&nbsp; ZERO CRATE DEPENDENCIES &nbsp;·&nbsp; ~255 KB WINDOWS EXE / ~49 KB WASM &nbsp;·&nbsp; 60 HZ FIXED TICK &nbsp;·&nbsp; WINDOWS · LINUX · MACOS · BROWSER</sub></p>

</div>
<!-- project:end -->

<p align="center">
  <a href="https://seiya058904.github.io/TermRex/">
    <img src="web/terminal.gif" width="952" alt="A real TermRex Windows console run. A Braille dinosaur jumps over a cactus as the ground scrolls and the score advances.">
  </a>
  <br>
  <sub>Live Windows console capture (Cascadia Mono). Select <strong>Play Demo</strong> in the browser to take over from autopilot.</sub>
</p>

No game engine, no external crates, and no separate runtime. TermRex compiles with LTO, stripped symbols, and 1-bit sprite masks into a **~255 KB** portable Windows binary (and a **~49 KB** WebAssembly engine), rendering the 600 × 150 desert scene straight into terminal Braille cells at 60 Hz. The exact same Rust logic powers the [browser demo](https://seiya058904.github.io/TermRex/).

> [!NOTE]
> TermRex is an independent port of the Chromium offline runner (**90.0.4430.212**). Visual atlas, geometry, and movement rules are adapted from Chromium's pinned `offline.js` and 1× sprite sheet, with upstream notices preserved in [assets/LICENSE.chromium](assets/LICENSE.chromium).

<a id="highlights"></a>
## Highlights

- **2×4 Braille pixel engine.** Projects the original 1× sprite sheet (idle blink, run, duck, jump, crash, cacti, birds, clouds, terrain, and 7 moon phases) from a `600×150` logical frame onto Unicode Braille cells. Wider terminals preserve finer detail.
- **Chromium-faithful physics.** Fixed 60 Hz tick, speed `6 → 13` (`+0.001/tick`), early key release cap (`-5`), `3×` midair dive, and overlapping head/body/leg hitboxes for close passes.
- **Safe terminal lifecycle.** Batches only changed rows per frame and pauses cleanly if resized below `81 × 14`. RAII `Drop` guards restore cursor, alt-screen, and console/termios state on exit, I/O error, or panic unwinding.
- **Native + WebAssembly parity.** One `termrex_core` crate targets both native terminals and `wasm32-unknown-unknown`, including autopilot takeover and touch controls in the browser.

<a id="run-locally"></a>
## Run locally

Download a portable binary and run it in a UTF-8 terminal with a Braille-capable monospace font (`>= 81 × 14`):

| Platform | Binary | Command |
| --- | --- | --- |
| Windows x64 | [termrex.exe](https://seiya058904.github.io/TermRex/downloads/termrex.exe) | `.\termrex.exe` |
| Linux x64 (glibc, Ubuntu 22.04+) | [termrex-linux-x64](https://seiya058904.github.io/TermRex/downloads/termrex-linux-x64) | `chmod +x termrex-linux-x64 && ./termrex-linux-x64` |
| macOS Apple silicon | [termrex-macos-arm64](https://seiya058904.github.io/TermRex/downloads/termrex-macos-arm64) | `chmod +x termrex-macos-arm64 && ./termrex-macos-arm64` |
| macOS Intel | [termrex-macos-x64](https://seiya058904.github.io/TermRex/downloads/termrex-macos-x64) | `chmod +x termrex-macos-x64 && ./termrex-macos-x64` |

The binaries are unsigned. Every Pages deployment builds them from the same commit as the browser demo and publishes [SHA256SUMS.txt](https://seiya058904.github.io/TermRex/downloads/SHA256SUMS.txt).

Or install from source with Rust 1.89+ (`--locked`):

```sh
cargo install --locked --git https://github.com/seiya058904/TermRex
termrex
```

<a id="controls"></a>
## Controls & CLI

| Key | Action |
| --- | --- |
| `Space`, `↑`, `W` | Start or jump; release early for a shorter arc |
| `↓`, `S` | Duck while grounded; press in midair to dive |
| `P` | Pause or resume |
| `R` | Start a fresh run |
| `M` | Toggle milestone bell (or pass `--mute`) |
| `Q`, `Ctrl+C` | Quit and restore terminal state |

```sh
termrex --demo        # watch the built-in autopilot
termrex --mute        # start without the milestone bell
termrex --benchmark   # real keystrokes to 1001 pts; prints FPS, p99/max, missed deadlines
termrex --license     # print BSD 3-Clause and Chromium notices
```

<details>
<summary>Key-release behavior across terminals</summary>

Windows uses native console key events. On macOS and Linux, terminals supporting the kitty keyboard protocol report press, repeat, and release. On press-only terminals, `Space` performs a short jump, `↑`/`W` performs a full jump, and repeated down events renew a short duck timeout.

</details>

<a id="inside-the-runner"></a>
## Inside the runner

| Component | Details |
| --- | :--- |
| Movement | 60 Hz fixed tick; speed `6 → 13` (`+0.001/tick`); jump `-10` with speed adjustment; gravity `0.6`; early-release cap `-5`; `3×` dive multiplier. |
| Milestones | Every `100` points flashes the score 3×. Every `700` points triggers a fading night cycle (~`200` displayed points). Birds spawn from speed `8.5`. |
| Best score | Locked, atomically replaced file at `%LOCALAPPDATA%\termrex\best` or `$XDG_STATE_HOME/termrex/best` (default `~/.local/state/termrex/best`). Browser scores stay local; autopilot runs are unsaved. |

<a id="development"></a>
## Development

```sh
cargo test --locked
cargo run --release -- --demo
cargo run --release -- --benchmark
```

Build and serve the WebAssembly demo locally:

```sh
rustup target add wasm32-unknown-unknown
cargo build --locked --release --lib --target wasm32-unknown-unknown
cp target/wasm32-unknown-unknown/release/termrex_core.wasm web/termrex.wasm
python -m http.server --directory web
```

## Credits & license

- **Upstream source:** Chromium **90.0.4430.212** ([offline.js](https://github.com/chromium/chromium/blob/90.0.4430.212/components/neterror/resources/offline.js) and [1× sprite sheet](https://github.com/chromium/chromium/blob/90.0.4430.212/components/neterror/resources/images/default_100_percent/offline/100-offline-sprite.png)).
- **Licenses:** Original project code is licensed under [BSD 3-Clause](LICENSE); Chromium assets retain their [upstream notice](assets/LICENSE.chromium). Run `termrex --license` to view both.

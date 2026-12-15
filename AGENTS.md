# TermRex

Keep the WASM exports in `src/lib.rs` compatible with `web/app.js`. Preserve locked, atomic best-score writes on native platforms.
- Keep zero external crate dependencies; keep `game.rs` and `render.rs` identical across native and `wasm32`.
- Preserve Chromium 90.0.4430.212 physics/geometry and keep `LICENSE` (BSD-3-Clause) + `assets/LICENSE.chromium` intact (`--license` embeds both; CI copies both to `web/`).
- Minimum terminal viewport is `81×14`; `Screen` and `Terminal` `Drop` guards must always restore cursor, alt-screen, and console/termios state.
- If `assets/chromium.png` changes, regenerate `assets/chromium.bits` with `python tools/atlas.py` (requires Pillow).
- Local browser testing requires building and copying the ignored `web/termrex.wasm` as in `.github/workflows/pages.yml`.
- Native console lifecycle: `python tests/windows_console.py target/release/termrex.exe` (Windows) or `python3 tests/posix_console.py target/release/termrex` (POSIX).
- `cargo run --release -- --benchmark`: real terminal run to 1001 points reporting FPS and frame intervals.

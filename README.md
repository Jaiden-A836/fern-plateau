# Fern Plateau

Fern Plateau is a platformer with Classic Jump movement, Swooping Bats as hazards and Coin Rush rules. It gets harder as you play, keeps your best score and has sound synthesized in code. Rust, browser window; covered by tests, no extra dependencies.

**Works on:** Windows, macOS and Linux. **Edition:** Rust, browser window.

## How it plays

| Part | Choice | What it does |
| --- | --- | --- |
| Movement | Classic Jump | A fixed arc, like the old console platformers |
| Rules | Coin Rush | Take every coin to reveal the exit |
| Hazards | Swooping Bats | Flying enemies that bob through the air |
| Look | Pixel Art | Hard-edged blocks like an old console |
| Theme | Solar Pop | Accent colour #FA861A |

Take every coin to make the exit flag appear, then run for it. The field is 35 by 15 cells. The game gets faster with every
level, your best score is kept in the browser, and a game ends when you lose or after at most
702 ticks. Games are deterministic: the same `--seed` always plays out the same way.
All sounds and the music are synthesized by the program at start-up; no audio files are shipped.

## Play

You need [Rust](https://rustup.rs). Then, in this folder:

```bash
cargo run --release
```

Your browser opens the game. Left and Right to run, Up or W to jump. Hold a direction while jumping to leap forward. Press `Space` to pause and `M` to
mute. On-screen buttons work too. If the browser does not open, copy the address printed in the
terminal. Press `Ctrl+C` in the terminal to quit.

Options: `--seed N` replays a game, `--port N` fixes the port, `--no-open` only prints the address,
`--smoke` runs a quick self check and prints a JSON summary.

The window listens on `127.0.0.1` only and every request needs a random token printed in the address.

## Development

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

## License

MIT, see [LICENSE](LICENSE).

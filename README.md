# elite-rematch

> **Disclaimer:** this project was developed with the assistance of AI
> (Claude, Codex and other coding agents) under the operator's direction and
> review. Nothing is claimed beyond the dated tests cited below.

Skyline plugin for Super Smash Bros. Ultimate 13.0.5 that keeps the online
rematch when you enter or leave Elite Smash. The game normally replaces
"Rematch?" with an Elite Smash notice that has no buttons, so the rematch is
gone even if both players want one. With the plugin you get both: the notice
and "Rematch?", with No and Yes.

| | Without the plugin | With elite-rematch |
|---|---|---|
| **Entering Elite Smash** | <video src="https://git.syntaxbyexample.com/intpa/elite-rematch/media/blob/94d4b38bc7ec6b010d8af824304b269e108bd775" aria-label="Entering, without the plugin: the notice has no buttons" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/before-entered.mp4) | <video src="https://git.syntaxbyexample.com/intpa/elite-rematch/media/blob/3cd7f63e6dd9b5e40fbf4bc04f2d05c39659196c" aria-label="Entering, with the plugin: notice and Rematch? with No and Yes" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/entered.mp4) |
| **Leaving Elite Smash** | <video src="https://git.syntaxbyexample.com/intpa/elite-rematch/media/blob/3c9bde58a0c5e7cd0c641733f0e0958b0f0a0e75" aria-label="Leaving, without the plugin: the notice has no buttons" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/before-left.mp4) | <video src="https://git.syntaxbyexample.com/intpa/elite-rematch/media/blob/7fc6cecf9f34ba8e639ca07288de7af59af5714b" aria-label="Leaving, with the plugin: notice and Rematch? with No and Yes" autoplay muted loop playsinline controls></video> [Open the clip](docs/media/left.mp4) |

*Eden, 2026-10-31 (runs e27, e28, e29, e31), the same route each time: a
real Elite Smash change, against a console without the plugin. Without it,
the notice closes by itself and the game goes back to the Quickplay menu.
With 0.4.0 (`4f13fd14…`), the notice asks "Rematch?" too; both choose Yes
and meet in the rematch room.*

## How it works

- The notice shows once per lobby; later rematches show the plain
  "Rematch?".
- Yes is the game's own rematch. No leaves, and the game then moves you into
  or out of Elite Smash as usual.
- The opponent does not need the plugin. UI only: no random draws, no match,
  rating or network changes. Tested in Eden in all four Elite / non-Elite
  combinations, rematches played to the end, no desync
  ([docs/SAFETY.md](docs/SAFETY.md)).
- Plays well with other plugins: it shares its hook spots through
  inline-hook sharing v1 (one hook, every plugin's callback), and chains
  onto hooks from plugins that do not share instead of replacing them.

On a Switch: 0.4.0 has been on the operator's card since 2026-10-31. On
2026-11-03 the operator reported rematches working online in both
directions, entering and leaving Elite Smash
([details](docs/SAFETY.md#on-a-switch)).

## Install

Tested on: Super Smash Bros. Ultimate 13.0.5 · Switch firmware 23.5.0 · Atmosphère 1.12.2

Copy `libelite_rematch.nro` to
`sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/`. It
writes one install line to `sd:/ultimate/elite-rematch/events.log` (each
hook and how it went in); on any other game version it installs nothing.
Like the other plugins it keeps no thread and makes no heap allocation.

## More

- [docs/SAFETY.md](docs/SAFETY.md): what changes, what does not, Eden tests.
- [docs/EDEN-GAPS.md](docs/EDEN-GAPS.md): what Eden LAN Online needed for
  Elite Smash testing.

## Build

```text
cargo test
cargo skyline build --release
```

## License

MIT; see [LICENSE](LICENSE).

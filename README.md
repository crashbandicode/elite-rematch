# elite-rematch

> **Disclaimer:** this project was developed with the assistance of AI
> (Claude, Codex and other coding agents) under the operator's direction and
> review.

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

## Current release

**v0.4.1** (2026-12-29) is the current release. Maintenance release: rebuilt with a repaired Switch toolchain. It fixes a memory error that could cause crashes; nothing else changed. It behaves as v0.4.0, described below. Tested in Eden, not yet on a Switch. [Download](https://git.syntaxbyexample.com/intpa/elite-rematch/releases/tag/v0.4.1)

elite-rematch v0.4.0 · 2026-11-18. For Quickplay players who want a rematch after entering or leaving Elite Smash.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [23.5.0](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Atmosphère | [1.12.2](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [Patched Atmosphère](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Releases resources when a plugin fails to load. |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [Patched Skyline](https://git.syntaxbyexample.com/intpa/skyline) | Protects the log queue when multiple threads write to it. |

### Install

1. Fully close Smash. Open [the v0.4.1 downloads](https://git.syntaxbyexample.com/intpa/elite-rematch/releases/tag/v0.4.1).
2. Copy `libelite_rematch.nro` to `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libelite_rematch.nro`, replacing the previous file.
3. Start Smash.

Keep `manifest.json` and `SHA256SUMS.txt` on your computer for file verification.

**Update** Close Smash and replace the existing NRO at the same path.

**Uninstall** Close Smash, delete `libelite_rematch.nro` from the plugins folder and restart Smash.

### What changed

| Feature | Change |
| --- | --- |
| [Elite Smash notice](https://git.syntaxbyexample.com/intpa/elite-rematch/src/tag/v0.4.0/docs/SAFETY.md) | Adds Yes and No to the notice so both players can choose a rematch. |
| [Opponent compatibility](https://git.syntaxbyexample.com/intpa/elite-rematch/src/tag/v0.4.0/docs/SAFETY.md) | Works when only one player has installed the plugin. |

### Tested on

**Hardware tested:** The release ran on a Nintendo Switch across four boots in an 8.5-hour session on December 5, 2026, with no crash or hang.

<details>
<summary>Test results</summary>

| Feature | Hardware | Eden |
| --- | --- | --- |
| Elite Smash notice | Operator confirmed rematches entering and leaving Elite Smash | yes |
| Opponent compatibility | no | yes |

“No” marks an unrecorded feature check.

</details>

### Known limits

Both players must choose Yes. The notice appears once per lobby. [Details](https://git.syntaxbyexample.com/intpa/elite-rematch/src/tag/v0.4.0/docs/SAFETY.md).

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

{% raw %}
# Why the plugin is safe online (13.0.5)

Static study of the 13.0.5 image, 2026-10-30. Eden results are added below
as they are measured.

## What it changes

One thing: the text and buttons of the popup shown after an online match,
before it is displayed.

- The result component (`.text+0x147f960`) asks whether the local fighter
  just entered (`+0x180`, `.16ba170`) or left (`+0x188`, `.16ba360`) Elite
  Smash and picks one of three popup records. When it picked an Elite Smash
  record, the plugin parses the ordinary (rematch) record into the same
  descriptor with the game's own parser (`.32edf70`), the call the game
  makes for every popup, then puts the Elite Smash text back. The descriptor
  is the game's reusable popup descriptor, reparsed before every popup.
- The choice is handled by the game: button 2 is the rematch (code 7), any
  other button leaves (code 1), the same mapping for all three records
  (`.147f4d0..147f508`).

- The text: while such a popup is up (from that parse until a button is
  chosen), the game's message lookup (`.37a4450`) is answered, for the Elite
  Smash notice's label only, with that notice, a line break and the game's
  own "Rematch?" (`pop_result_battle_again`), both looked up through the
  same function so they are in the console's language. Every other lookup
  returns the game's own text unchanged.

## What it does not change

- No random draw, no match simulation: the popup runs after the match's
  lockstep has ended, and nothing in the match is read or written
  (`ssbu-desync-detector` `WHAT-IS-CHECKED.md`, "UI and HUD that write no
  battle state").
- Not the rating (GSP), its upload (DataStore 0x73/82) or the cache, not
  the Elite Smash classification (`.17049d0`), not the old tier
  (snapshot `+0x57`), not the network messages, timers or masks.
- Not the mode switch: when the player stops rematching (any choice but the
  rematch), the game re-classifies the fighter and moves between Quickplay
  and Elite Smash as usual (`.2316538..65c4`). A rematch (code 7) skips that
  step in the unmodified game too, which is why the next match keeps the
  current mode.

## Both consoles

With the plugin, a console whose fighter changed tier takes the same path
as a console whose fighter did not: the ordinary rematch popup and, on Yes,
the game's own rematch preparation (`.169edd0`, peer messages). So:

- Opponent without the plugin and no tier change: it sees the ordinary
  popup; two Yes answers give the normal rematch.
- Opponent without the plugin whose own tier changed: it sees the game's
  Elite Smash popup without a rematch and leaves; this console's Yes ends
  as any declined rematch does.
- Mixed tiers in one session already happen without the plugin: a player
  waiting in Elite Smash is matched with non-Elite players after a while
  (search widening, `.16963d0` / parameter 1199) and can rematch them.

## Eden results (2026-10-30)

Two consoles (Surface and Yoga) over Eden LAN Online, Quickplay 1v1, the
Eden-only diagnostic build on both. Eden can not produce a real tier change
(see `EDEN-GAPS.md`), so one console was forced to show an Elite Smash
record.

| Record (logged by the plugin) | Style | Text | Buttons |
|---|---|---|---|
| ordinary | 2 | `pop_result_battle_again` ("Rematch?") | No, Yes (default) |
| entered Elite Smash | 0 | `pop_online_vip_start` ("You can now participate in Elite Smash.") | none |
| left Elite Smash | 0 | `pop_online_vip_end` ("The Elite Smash battle has been canceled.") | none |

- Plugin off, Elite Smash record forced: the notice closed by itself after
  about 1.5 s (button 0) and that console left; the other console's
  "Rematch?" ended with No. This is the behaviour the plugin changes.
- Plugin on, the same forced record: the console showed "You can now
  participate in Elite Smash." with No and Yes and the usual countdown; both
  consoles chose Yes, met in the rematch waiting room (both "Ready!") and
  played the rematch to its end; after it, both chose No and left (twice,
  14:30Z and 14:54Z).
- Plugin on, "left" record forced: "The Elite Smash battle has been
  canceled." with No and Yes. This console chose Yes and the other No: the
  Yes side waited in the rematch room and then got Eden's communication
  error, Eden's known decline gap (`EDEN-GAPS.md` item 4), not the plugin.
- `ssbu-desync-detector` on both consoles: no check mismatch in any of these
  sessions, the rematch matches included.
- Mixed install, combined text (15:22-15:33Z): the console with the plugin
  showed "You can now participate in Elite Smash. Rematch?" with No and Yes;
  the other console ran no elite-rematch plugin at all. Two rematches in a
  row (three matches), the detector on both: every session ended with
  `desync_seen=0` and the same frame counts on both consoles.
- Release build on both consoles (15:36-15:43Z): installed with all hooks;
  a match, a rematch (Yes on both), then No on both; the plugin left both
  ordinary popups as they were, and the detector saw no mismatch.

## Real Elite Smash changes (Eden, 2026-10-30, 19:08-19:56Z)

Same-PC pair on one host, the Eden agent's rating server (v8) with seeded
Lucario ratings, no forced popup. The game's own values, logged by the
diagnostic build: Elite Smash at rating >= 1642, Elite searches widen to
non-Elite players after 120 s. The modded console ran this plugin; the
vanilla console ran no elite-rematch plugin (desync detector only). The
loser ran off the stage once at the start; each run was a match, Yes on
both, the full rematch, No on both.

| Run | Vanilla | Modded | Popup on the modded console | Rematch | Detector |
|---|---|---|---|---|---|
| 1 | non-Elite (1500), wins | Elite (1645), loses: bumped out | "The Elite Smash battle has been canceled. Rematch?" | played to the end | no mismatch |
| 2 | Elite (1800), wins | Elite (1645), loses: bumped out | same | played to the end | no mismatch |
| 3 | non-Elite (1500), loses | non-Elite (1641), wins: enters | "You can now participate in Elite Smash. Rematch?" | played to the end | no mismatch |
| 4 | Elite (1800), loses | non-Elite (1641), wins: enters | same | played to the end | no mismatch |

In runs 4 and 1 (repeated) the Elite console searched alone first and was
paired with the non-Elite one when its search widened (about 124 s), as on
Nintendo's servers. The game chose the notice again after the rematch: the
rematch stays in the session of the first match, so the game compares
against that tier. Since 2026-10-30 ~20:10Z the plugin shows the notice once
per lobby and the plain "Rematch?" after later rematches; a new search
(`.168a5b8`, which runs for a new search but not for a rematch) or any
answer but Yes starts over. Release build (sha256 a85435fc...) in Eden,
20:17-20:34Z: entering, three popups "notice + Rematch?", "Rematch?",
"Rematch?"; leaving, "notice + Rematch?" then "Rematch?"; all rematches
played to the end, no desync.

## Other plugins on the same sites (2026-10-30)

Since 0.3.0 the three inline sites use inline-hook sharing v1
(`src/share.rs`, the same file as in gsp-visualizer): each exports
`ssbu_inline_site_<offset>_v1`, and the plugin whose export
`nn::ro::LookupSymbol` finds first hooks the site and calls every other
plugin's callback after its own; the others register with it and patch
nothing. Ownership is decided before any byte check, since a guest that
loads after its owner finds the owner's hook already on the site.

A site hooked by a plugin that does not share is read before it is hooked
(`model::entry`, 0.2.0):

- the 13.0.5 instructions: hooked as usual;
- another plugin's Skyline far jump: the plugin chains onto it. The message
  lookup calls that plugin's hook as its original; an inline hook goes on a
  small stub that then jumps to that plugin's handler. Both hooks run, and
  the jump's address word is never relocated as code;
- another plugin's one-word branch: Skyline relocates it, and this hook must
  come out as a one-word branch too, or the site is put back as it was;
- other plugins' hooks further on in the 64 checked bytes are accepted;
  anything else leaves that one site alone.

Only the popup hook is required. Without the message lookup the notice shows
alone, still with No and Yes; without both the choice and the search hook it
shows on every popup.

Eden, with the 14 other plugins on the test Switch's card
(arcropolis, css_preserve, elite_stages_counterpick, gsp_visualizer,
imgui_smash, nro_hook, param_hook, smash_gamepad_overlay,
smash_replay_to_mp4, ssbu_desync_detector, ssbu_online_deluxe_rewrite,
ssbu_refresh_clock, ssbu_shaderdb_probe, training_modpack):

- 22:16Z, offline: every site stock and hooked (Skyline wrote a one-word branch for
  the inline hooks, a far jump for the lookup); boot and main menu normal.
- 22:19Z, offline, diagnostic build hooking each site first as another plugin would:
  `branch/near` on the three inline sites, `chain/far` on the lookup; the
  menu text, which reaches the game only through the other hook, was normal.
- 22:44-22:57Z, online (same-PC pair, real entering, the other console
  without the plugin), 0.2.0 with the same 14 plugins: "notice +
  Rematch?", Yes on both, rematch to the end, plain "Rematch?", Yes, rematch,
  then No on both; desync detector `desync_seen=0` on both consoles in all
  four sessions.
- 23:02-23:03Z, offline, 0.3.0 with a test plugin that shares `.147fb64`
  (`test-plugins/share-probe`): loaded after elite-rematch it registered as
  a guest; loaded first it owned the site and elite-rematch registered
  (`popup_parsed=guest`). Eden loads plugins in name order.
- 23:11-23:27Z, online, 0.3.0 with the 14 plugins and that test plugin, a
  real entering each time, then Yes on both, the rematch, No on both. Test
  plugin owning `.147fb64`: elite-rematch's popups ("notice + Rematch?", then
  "Rematch?") came from its hook, and its callback ran once per popup.
  elite-rematch owning it: the same popups, and the test plugin's callback
  ran once per popup from elite-rematch's hook. `desync_seen=0` on both
  consoles in every session.

## Memory (0.3.1, 2026-10-30)

As in the other plugins, the shipped build holds only the hooks' state: no
heap allocation (`heap_allocations=0`), no thread, and only its install line
in `events.log`. The event ring and its writer thread are in the Eden-only
diagnostic build; release builds before 0.3.1 also logged each popup, which
the release-build results above come from. Release sections, 0.3.0 → 0.3.1:
`.text` 333968 → 332128, `.rodata` 87080 → 86776, `.data` 18384 → 18304,
`.bss` 45480 → 1448 B (about 46 KB less resident); NRO 479232 B.

0.4.0 (2026-10-31) builds the library as a cdylib only. Cargo skips LTO for
a library that is also an rlib, so `lto = true` had never applied. Resident
size (`.text` + `.rodata` + `.data` + `.bss` from the NRO header) 472 → 40
KiB, with the same exported symbols; the code is 0.3.1's.

Eden, 2026-10-31 03:33-03:38Z, 0.4.0 with the card's 15 other plugins:
install line `popup_parsed=stock/near popup_choice=stock/near
search_delay=stock/near message_lookup=stock/far result=installed
heap_allocations=0`; an offline 1v1 ran to the results (no Elite pop-up
offline). Installed on the Switch at 03:52:53Z over DBI and read back,
replacing 0.3.1 (`689c423f…`); rollback copy
`ultimate/elite-rematch/backups/pre-4f13fd146a0b87a2.nro`.

Eden, 2026-10-30 23:57Z to 10-31 00:05Z, 0.3.1 with the 14 plugins, a real
entering against a console without the plugin: install line as before;
"You can now participate in Elite Smash. Rematch?" with No and Yes, Yes on
both, the rematch to the end, then "Rematch?", No on both; `desync_seen=0`
in both sessions on both consoles. (An earlier try answered with 3 s left on
the popup's countdown: both consoles reached the rematch room, then Eden's
communication error.)

## README clips (Eden, 2026-10-31, 15:46-18:24Z)

Same-PC pair, the rating runtime with seeded Lucario ratings (this console
1641 to enter, 1645 to leave; the other 1500), a real Elite Smash change on
this console each time, the other console without the plugin, the detector
on both. Recorded on this console at 1280 × 720, 10 fps.

| Run | elite-rematch | Change | Pop-up | Then | Detector |
|---|---|---|---|---|---|
| e27 | none | entered | "You can now participate in Elite Smash.", no buttons, about 1.5 s | Quickplay menu, Elite Smash | no mismatch |
| e28 | none | left | "The Elite Smash battle has been canceled.", no buttons | Quickplay menu, Solo | no mismatch |
| e29 | 0.4.0 (`4f13fd14…`) | entered | notice + "Rematch?", No and Yes | Yes on both, rematch room, the rematch to the end, then No on both | no mismatch (2 sessions) |
| e31 | 0.4.0 | left | notice + "Rematch?", No and Yes | same as e29 | no mismatch (2 sessions) |

0.4.0's install line in e29 and e31: every site `stock`, `result=installed
heap_allocations=0`. e30 (0.4.0, leaving) is void: both consoles showed
Eden's error 2306-0332 at the character select before any search, the
console without the plugin included.

## On a Switch

Added 2026-11-13. Until then this section read "Not verified yet: the Switch,
and Nintendo's servers."

- 0.4.0 (`4f13fd14…`) has been on the operator's Switch card since
  2026-10-31 03:52:53Z (install receipt above); the latest card install
  records (2026-11-12) still list it.
- The card's `events.log`, read back on 2026-11-02, has the same install line
  on four boots: every site `stock`, `result=installed heap_allocations=0`.
- On 2026-11-03 the operator reported testing on the Switch online in both
  directions (Elite Smash, then non-Elite, then Elite Smash again), with the
  rematch working each time. No console desync-detector results were
  collected.

{% endraw %}

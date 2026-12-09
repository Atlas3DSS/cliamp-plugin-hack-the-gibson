# cliamp-plugin-hack-the-gibson

## What We Cannot Say

- `certifies_zero_unknowns: false`
- **Fork custody and zero Atlas verification:** `Atlas3DSS/cliamp-plugin-hack-the-gibson` is a fork of [`konstantindenerz/cliamp-plugin-hack-the-gibson`](https://github.com/konstantindenerz/cliamp-plugin-hack-the-gibson) from upstream commit `c049ac1c2b90ad9fe64f42daf466a4ab4fa9d1b0` (`v0.2.0`). All plugin code, tests, assets, CI files, and upstream documentation below originate from upstream author Konstantin Denerz; Atlas3DSS authored zero code modifications in this repository (only this README adds the Atlas epistemic header). Atlas3DSS has not audited `hack-the-gibson.lua`, has executed `0` GitHub Actions workflows on this fork, and has not independently run `luacheck`, `go test ./...`, `BenchmarkFullScreen`, or `test/probe`.
- **Unverified live runtime and terminal compatibility:** `test/hack_the_gibson_test.go` exercises `hack-the-gibson.lua` inside `gopher-lua v1.1.2` against a fake `cliamp` API rather than a live `cliamp` binary or terminal emulator. Behavior on live `cliamp >= 1.56` releases, across terminal emulators, without 24-bit color support, or without Unicode Braille (`U+2800`–`U+28FF`) font coverage is unverified by CI and unverified by Atlas.
- **Unverified upstream audio-detection and timing claims:** Upstream notes report `56–83%` synthetic kick detection (`~150 ms` early) without `bjarneo/cliamp#738`, `95–100%` (`40 ms` late) with it, and `140x40` full-screen rendering in about one-third of `cliamp`'s `50 ms` frame budget on an Apple M-series CPU. `.github/workflows/ci.yml` executes neither `BenchmarkFullScreen` nor `test/probe`, and performance on non-synthetic commercial audio or other CPUs/architectures is unverified here.
- **Architecture and external-checkout limits:** Golden frame hash checks (`TestFrames` against `test/testdata/frames_arm64.txt`) run only on `arm64` and skip on `amd64` (including `ubuntu-24.04` CI) because cross-architecture floating-point rounding shifts Braille dots. `test/probe/go.mod` points to a local external checkout (`../../../cliamp-audible-tap`), so probe reproduction is not self-contained inside this repository.
- **No security or maintenance warranty:** This fork provides no security review, fuzzing, or guarantee of ongoing synchronization with future upstream commits or `cliamp` API changes.

## What We Can Falsify

| # | Falsifiable claim | Binary kill condition | Status | Basis |
|---|---|---|---|---|
| 1 | Every non-README file in this fork (`hack-the-gibson.lua`, `.luacheckrc`, `LICENSE`, `.github/workflows/ci.yml`, `assets/**`, `test/**`) is byte-identical to `konstantindenerz/cliamp-plugin-hack-the-gibson@c049ac1c2b90ad9fe64f42daf466a4ab4fa9d1b0`. | `git diff c049ac1c2b90ad9fe64f42daf466a4ab4fa9d1b0 -- ':!README.md'` produces non-empty output. | `not yet falsified` | Inspected via GitHub compare API at `c049ac1c2b90ad9fe64f42daf466a4ab4fa9d1b0` (`0` ahead, `0` behind). |
| 2 | `hack-the-gibson.lua` registers `name = "Hack the Gibson"`, `type = "visualizer"`, `version = "0.2.0"`, and requests only `permissions = { "keymap" }`. | `plugin.register` in `hack-the-gibson.lua` (or `TestRegisters` in `test/hack_the_gibson_test.go`) exposes any extra permission or mismatched metadata field. | `not yet falsified` | Source-inspected (`hack-the-gibson.lua` lines 6–12); runtime execution of `TestRegisters` on this fork is `untested`. |
| 3 | `hack-the-gibson.lua` passes `luacheck hack-the-gibson.lua` under `.luacheckrc` (`std = "lua51"`, `max_line_length = 120`, globals `plugin`, `cliamp`, ignoring `212/self`, `581`). | `luacheck hack-the-gibson.lua` exits non-zero or emits any warning/error. | `untested` | `0` CI runs on this fork; upstream workflow run `45420079258` on `c049ac1c2b90ad9fe64f42daf466a4ab4fa9d1b0` reported `success`. |
| 4 | `cd test && go test ./...` passes all non-skipped tests in `test/hack_the_gibson_test.go` (including `TestHearsTheDrums` over the 10 fixtures in `test/testdata/bands/*.txt`: per-fixture recall floors `0.50–0.95` within `[-30 ms, +160 ms]`, beat period error `<= 4%`, mean confidence `>= 0.75`). | `cd test && go test ./...` exits non-zero or fails any non-skipped test. | `untested` | `0` CI runs on this fork; upstream workflow run `45420079258` on `ubuntu-24.04` `amd64` reported `success` (skipping `TestFrames`, `TestGallery`, `TestShots`). |
| 5 | On an `arm64` host, `cd test && go test -run TestFrames ./...` matches all 16 frame hashes (`breaks`, `drop`, `music`, `silence` × `13x3`, `40x1`, `76x7`, `140x40`) in `test/testdata/frames_arm64.txt`. | `TestFrames` on `arm64` fails or reports any hash mismatch. | `untested` | Skipped on `amd64` CI runners; not run by Atlas on `arm64`. |
| 6 | A `140x40` full-screen frame renders within `cliamp`'s `50 ms` budget (and near one-third of `50 ms` on an Apple M-series CPU). | `cd test && go test -bench=BenchmarkFullScreen -benchmem ./...` or live `cliamp` profiling at `140x40` measures frame time `>= 50 ms` on the tested host. | `untested` | Not executed by `.github/workflows/ci.yml` and not run by Atlas. |
| 7 | On a live `cliamp >= 1.56` binary containing `bjarneo/cliamp#738`, the plugin loads, renders Braille frames, and achieves upstream-reported `95–100%` kick detection (`~40 ms` late) under `cd test/probe && go run . ../../hack-the-gibson.lua`. | Live `cliamp >= 1.56` logs a load or render error in `~/.config/cliamp/plugins.log`, or `test/probe` measures `< 95%` kick detection on the synthetic tracks. | `untested` | Requires external `cliamp` binary and `../../../cliamp-audible-tap` checkout; not run by Atlas. |

## What We Cannot Falsify

The following are chosen human design, scope, and legal commitments quarantined outside empirical or formal verdicts (zero evidentiary weight):

- **Visual aesthetic and theme choices:** Modeling the default `hackers` palette on *Hackers* (1995) film stills, drawing geometry in Unicode Braille with tinted background glass, shipping the seven palettes (`hackers`, `mechanoonna`, `tokyonight`, `catppuccin`, `gruvbox`, `kode`, `terminal`), and treating full-screen mode as visually preferable ("looks best in full screen").
- **Audio-visual mapping heuristics:** Turning at crossings once per two beats, mapping kicks/snares/hi-hats/drops to street pulses/tower frames/lit code/camera lifts, and folding tempo into `85–170 BPM` (`55–110 BPM` for calm tracks).
- **Licensing and fork scope:** Upstream's selection of the MIT License (`Copyright (c) 2026 Konstantin Denerz`, `LICENSE`) and Atlas3DSS's choice to maintain this repository as a non-invasive public fork without code modifications.

---

> Upstream documentation below is preserved verbatim from [`konstantindenerz/cliamp-plugin-hack-the-gibson`](https://github.com/konstantindenerz/cliamp-plugin-hack-the-gibson) at commit `c049ac1c2b90ad9fe64f42daf466a4ab4fa9d1b0` (`v0.2.0`, MIT License, Copyright (c) 2026 Konstantin Denerz).

https://github.com/user-attachments/assets/e8818aa9-448f-46e8-b510-f18d3923c872

A music visualizer plugin for [cliamp](https://github.com/bjarneo/cliamp): a flight through a city of glass towers, like the Gibson in Hackers (1995). Edges and code are drawn with Braille dots, the glass is a background tint behind them. All colors are configurable.

The camera flies low through the streets of an endless city and turns at crossings, one block per two beats (it just cruises when there is no beat). The city pulses with the music: on every beat the glass gets denser, the edges brighter, the towers jump and the picture zooms in a bit. The plugin tracks the tempo, so the pulse is on time even where it didn't catch the kick. On top of that:

- a kick sends a pulse of light down a street
- a snare runs a frame of light up or down the towers and lights the roof edges
- a hi-hat lights up lines of code
- a drop lifts the camera above the roofs for a moment
- every tower follows one band of the spectrum: it grows a bit and its glass gets denser while that band is loud

The scene is based on my CSS demo [Hack The Gibson](https://codepen.io/konstantindenerz/pen/poYmNxw).

## Install

```sh
cliamp plugins install konstantindenerz/cliamp-plugin-hack-the-gibson
```

Start cliamp and press `v` until you get to `Hack the Gibson`, or pick it with `Ctrl+V`. `V` toggles full screen. To start with it, set `visualizer = "Hack the Gibson"` in `config.toml`.

Needs cliamp 1.56 or newer. To uninstall:

```sh
cliamp plugins remove hack-the-gibson
```

## Themes

Terminal colors have no shades, and the towers need them: far ones fade out and the glass is a tint. So the plugin brings its own themes.

`Ctrl+T` switches to the next theme. The status bar shows its name and the choice is remembered. The key also shows up in the `Ctrl+K` list. It only works while the Gibson is on screen, so other visualizers can use the same key.

| Theme         |                                               |
| ------------- | --------------------------------------------- |
| `hackers`     | ![hackers](assets/themes/hackers.png)         |
| `mechanoonna` | ![mechanoonna](assets/themes/mechanoonna.png) |
| `tokyo-night` | ![tokyo-night](assets/themes/tokyo-night.png) |
| `catppuccin`  | ![catppuccin](assets/themes/catppuccin.png)   |
| `gruvbox`     | ![gruvbox](assets/themes/gruvbox.png)         |
| `kode`        | ![kode](assets/themes/kode.png)               |

`hackers` is the default. It is modeled on the Gibson from the film, which was a physical model: perspex blocks with text on cels, shot with a motion control camera at Pinewood. Pale cyan text on teal glass, blue-violet traces on the ground, violet bars, white pulses, and the towers turn red when the virus hits (that's the drop here). The colors are sampled from film stills, so they are close but not exact.

`mechanoonna` has the amber and red of the Ghostty theme [Mechanoonna](https://github.com/HANCORE-linux/omarchy-mechanoonna-theme). `catppuccin` is Mocha, `gruvbox` is the dark variant, `kode` has the colors of the CSS demo. There is a seventh theme, `terminal`, which uses cyan, blue, red and yellow of the terminal palette. See [Configuration](#configuration) for what you lose with that.

You can also set the theme in `~/.config/cliamp/config.toml`:

```toml
[plugins.hack-the-gibson]
theme = "tokyo-night"
```

Spelling is flexible: `Tokyo Night`, `tokyo_night` and `tokyonight` all work, as do `catppuccin-mocha` and `gruvbox-dark`. An unknown name gives you the default theme and a warning in `~/.config/cliamp/plugins.log`. Between the key and the config, whichever you changed last wins: a theme picked with the key sticks until you edit `theme` in the config.

From a shell, `cliamp plugins call "Hack the Gibson" theme tokyo-night` switches the theme in the running player. Without a name it lists the themes.

The key needs the `keymap` permission, which `cliamp plugins install` and `cliamp plugins trust` show you. It is the only permission the plugin asks for.

## Configuration

Nothing is required. These are the optional keys with their defaults:

```toml
[plugins.hack-the-gibson]
theme = "hackers"
# Key that switches the theme, "off" for none.
theme_key = "ctrl+t"
# Flight speed: 0.5 is half, 2 is double. Range 0.25 to 2.
speed = 1
# How strongly the city pulses on the beat: 0 is off, 2 is double.
pulse = 1
```

To build your own theme, override any of these. Each key replaces that color of the theme; the values here are the ones of `hackers`. A theme without `drop` or `glass` uses `beat` and `tower` for them.

```toml
[plugins.hack-the-gibson]
tower = "#81e3e8" # towers and their code
floor = "#6a66b7" # grid on the ground
beat = "#a054e2"  # frames of light on a snare
hot = "#e6fdff"   # heads of the kick pulses
back = "#00020f"  # terminal background
drop = "#b75049"  # towers and glass during a drop
glass = "#50c3bc" # the glass
```

Set `back` to your terminal background. Far towers fade into it, and the glass is a background color somewhere between it and the tower color. If it doesn't match, the far towers and the thin glass stand out as dark or bright cells. The shades need a terminal with 24-bit color.

The `#` of a color may be left out. A color can also be a palette index (0-255) instead of `#rrggbb`. That's what the `terminal` theme uses. Such a color follows your terminal theme, but it can't be shaded: towers are faint in the distance and switch to the bright variant up close (14 for 6), and their glass is a dot pattern.

`glass` takes a few more values: `"dots"` forces the dot pattern for any tower color, `"off"` turns the glass off, `"#rrggbb"` gives the glass a different color than the towers, and a palette index gives one flat background color.

## Notes

- The tempo comes from how the whole spectrum rises and falls, not only from the kicks, so it also works for breakbeats and tracks without drums. The bands can't tell a beat from half or double of it, so the plugin picks the one between 85 and 170 BPM. For calm music (next to nothing above 6 kHz, like lo-fi) it picks the one between 55 and 110 BPM, so lo-fi flies slowly. `speed` scales the flight for all music.
- Kick, snare and hi-hat are detected from 10 bands at 20 Hz. That's not enough to separate everything: the body of a snare looks like a kick, so a snare also sends a pulse down the street, and a track without a snare still gets a frame of light now and then from whatever else moves in the mids.
- Drum detection needs a cliamp with [bjarneo/cliamp#738](https://github.com/bjarneo/cliamp/pull/738), which hands plugins the audio as it plays. Without it, plugins get the audio in bursts and ahead of the sound. With synthetic drum tracks the plugin then finds 56 to 83% of the kicks, about 150 ms early. With the change it finds 95 to 100%, 40 ms late. The tempo works either way.
- Your terminal font needs the Braille block (U+2800 to U+28FF).
- cliamp gives a plugin 50 ms per frame. A full-screen frame at 140x40 takes about a third of that on an Apple M-series CPU. If frames get slow, the plugin draws less of the distance to keep up.
- A low panel only shows the nearby towers. It looks best in full screen.
- When playback is paused the camera eases to a stop. Silence stops it too.

## Development

```sh
cp hack-the-gibson.lua ~/.config/cliamp/plugins/
cliamp plugins trust hack-the-gibson
```

cliamp loads plugins on startup and wants the trust step again after every edit. Errors end up in `~/.config/cliamp/plugins.log`.

The tests run the plugin in gopher-lua, the Lua VM cliamp uses, against a fake of the cliamp API:

```sh
cd test && go test ./...
```

`test/testdata/bands` contains what cliamp's spectrum analysis makes of synthetic drum tracks: the bands for each tick and the times of the drum hits. The tests check that the plugin finds the drums and the tempo in them. `test/probe` recorded them. It mixes the tracks, runs them through cliamp's analysis and into the plugin, and prints how many hits the plugin finds. It needs a checkout of cliamp with the change above next to this repo (see its `go.mod`):

```sh
cd test/probe
go run . ../../hack-the-gibson.lua                            # print the report
go run . -record ../testdata/bands ../../hack-the-gibson.lua  # re-record the bands
go run . -pcm dir ../../hack-the-gibson.lua                   # your own music: *.f32, mono, 44.1 kHz
```

After a change that is supposed to alter the picture, `go test -update` re-records the frame hashes in `test/testdata/frames_arm64.txt`. That test only runs on arm64: floating point results differ in the last bit between architectures, which can move a dot into the next cell, so CI on amd64 skips it. `go test -run TestShots -shots=/tmp/shots` writes a few frames as PNGs so you can look at them without cliamp. `go test -run TestGallery -themes=../assets/themes` regenerates the theme screenshots.

## License

MIT

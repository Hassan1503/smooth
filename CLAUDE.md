# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Smooth takes the place of the Windows 11 taskbar, Start, Alt+Tab and quick settings: one native Rust program, `smooth.exe`. It builds and runs on Windows only (x64 and ARM64) and needs Rust 1.90 or newer and the Visual Studio C++ build tools.

- [docs/DESIGN.md](docs/DESIGN.md) has a section for each subsystem, with reasons that the code does not show. Read the section before you change that part.
- [CONTRIBUTING.md](CONTRIBUTING.md) has the checks for a change, the format of the language files and the steps of a release.

## Commands

```
cargo build -p smooth-shell --profile fast      # seconds, runs like the release
target/fast/smooth.exe --try                    # beside the Windows taskbar, no keys taken
target/fast/smooth.exe --quit                   # ends the running copy
target/fast/smooth.exe --restore                # brings the Windows taskbar back

cargo fmt --all                                 # rustfmt.toml allows 200 columns, so long lines are right; do not wrap by hand
cargo clippy --workspace --all-targets
cargo test --workspace                          # with --profile fast it shares what the fast build has built

cargo test -p smooth-core usage::               # one module
cargo test -p smooth-core catalogs_are_whole    # one test
cargo test -p smooth-core --test garbage        # damaged input for the parsers
```

Always use `--try` while working. Without it the program hides the real taskbar and takes the Windows key.

`--render` paints a view with made-up data into a file, without a window, and names the texts that did not fit. Look at a changed view dark, light, and once in `de` or `ru`, whose texts are longer. The names of the views are in `pick` in `crates/shell/src/render.rs`.

```
target/fast/smooth.exe --render home out.png [light] [de] [scale=1.5] [set=status.seconds=true]
cargo run -p smooth-platform --example probe -- wins apps    # what the platform layer sees
```

Environment variables for a copy under test:

- `SMOOTH_HOME`: its data folder, normally `%LOCALAPPDATA%\Smooth`, with `config.toml` and, after a panic, `crash.txt`. Copies with different folders run at once.
- `SMOOTH_SCREEN=1`: uses that monitor only, counted from 0.
- `SMOOTH_TEST=1`: takes neither the focus nor the clipboard.

`--install` and `--uninstall` change the real computer like an installer (Start entry, installed apps, autostart). `--guard`, `--watch` and `--handover` are the program starting itself again, for the guard process and for updates: never run them by hand.

CI (`.github/workflows/ci.yml`) runs `cargo fmt --all --check`, clippy and the tests with `--locked` and `RUSTFLAGS=-Dwarnings -Ctarget-feature=+crt-static`, then builds the release for x64 and ARM64. A `RUSTFLAGS` variable replaces the flags in `.cargo/config.toml`, so it has to repeat `-Ctarget-feature=+crt-static`; a `smooth.exe` that mentions `vcruntime140` fails the build. Tests marked `#[ignore]` measure or touch the real computer.

## Architecture

### Crates

| Crate | Depends on | Holds |
|---|---|---|
| `motion` | | springs |
| `shapes` | | colours, rectangles |
| `compose` | `shapes`, `motion` | glass, text and moving parts on the Windows compositor |
| `core` | `shapes` | every decision that needs no Windows: no `windows` crate, no `unsafe` |
| `platform` | `core` | what is asked of Windows; knows nothing about the interface |
| `shell` | all of them | the program: state, views, input, the loop |

Many features are two files of the same name, the decision or the parser in `core` and the calls to Windows in `platform`: `calendars`, `downloads`, `gpu`, `night`, `stats` and more. `motion`, `shapes` and `compose` are MIT or Apache-2.0 and the rest is GPL-3.0-only; mind that before you move code into those three.

### One thread, one `App`

`App` (`shell/src/app.rs`) lives on the main thread and is changed without locks. `App::main_loop` sleeps in `GetMessageW` and hands on what arrives:

| | From | Defined in | Handled by |
|---|---|---|---|
| `Ev` | window procedures, which only queue it | `win.rs` | `App::event` |
| `Msg` | other threads, through a `Link` | `jobs.rs` | `App::message` |
| `Tick` | appointments made with `at`, `after`, `later` | `app.rs` | `App::tick` |
| `Act` | a click or a key on something a view declared | `state.rs` | `App::act` in `acts.rs` |

A handler changes `State` and sets bits of `views::topic` in `self.dirty`. `App::settle` then repaints the surfaces whose `views::topics` have one of those bits; without the bit a change is not seen. So when a view starts to read another part of `State`, add the topic of every place that changes it to that view's arm in `topics`: a missing one is not an error, the view just stays old (the settings pages once missed `LIMITS`, `NOTES` and what measuring found). After that `App::demand` starts and stops everything that costs something (measuring, sound levels, watchers) by what is on show. New periodic work belongs there.

Slow work runs on a thread and answers with a `Msg`. Where a late answer could be wrong, it carries the number of its question (`jobs::Turn`).

`State::now` is written by more than one timer (`Tick::Minute`, `Tick::Clock` while the clock shows seconds) and when a panel opens. Whatever needs "since last time", such as the reminders, keeps a time of its own (`App::minute`); reading the difference from `State::now` finds nothing.

### What is on the screen

`What` (`state.rs`) names everything a piece of glass can show. `views/mod.rs` has one match for each question about it: title, topics, size, radius, what cross-fades (`key`), `draw`, and `body` for the scrolled part. A new view is a variant of `What`, its arms there, and a name in `pick` so that `--render` can paint it.

A view is a `fn(&mut Ui)` that only reads the state. It paints, and in the same pass records in `Out` what can be clicked, typed into, scrolled or moved. Hit testing, focus and screen readers use that record. `Surface` is one piece of glass and the only place that paints; `Overlay` is one monitor with its two windows. Movement is given to the compositor as a spring, never as frames.

Three things are solved once, below the views:

- Right to left: the painter and `Ui::done` mirror everything. `Ui::fixed` is for what stays, such as the keys of a player.
- Contrast themes: `Ui::plate` and `Ui::chosen` draw shapes that have an outline then.
- The edge the bar is at: only `core/src/layout.rs` knows which way the bar runs. Everything else says along it and across it (`Seat`).

### Settings and texts

- `Config` (`core/src/config.rs`) is `config.toml`. A value that does not parse falls back alone, and in a `choice!` enum the first variant is the default. Change settings through `App::set` or `Act::Set`, which save them and do what follows. A new key goes into `keys_of` in `views/settings.rs`, or into the list in the test there if no page shows it.
- Texts go through `tr("…")` with the English text as the key, numbers of things through `i18n::plural`. A sentence with a value is one text with `{}`. A new text needs a line in every file of `core/src/lang/` except `en.txt`, which has only `@` lines. `catalogs_are_whole` in `core` compares the files, and `everything_has_a_translation` in `shell` reads the sources for `tr("…")`.

## Rules that are easy to break

- Anything near the taskbar must survive `taskkill /F` at any moment: what is changed is written down first, and the guard process (`guard.rs`) puts it back.
- Nothing runs while nothing happens. After a change to timers or animations, look at the processor time of an idle copy.
- No injection, no hooks inside other processes, no changed system files.
- Start threads with `util::thread("name", …)`. After a panic a thread with a name ends alone; one without takes the program with it (`panicked` in `main.rs`).
- `unsafe` stays in `platform`, `compose` and the few window files of `shell`.
- A bug that can be tested gets a test in `core` that failed before. A parser of foreign data also gets a case in `core/tests/garbage.rs`.
- The `windows` crate is pinned. A new API needs its feature in the list in the root `Cargo.toml`.
- Older versions update themselves by the file names `smooth.exe` and `smooth-arm64.exe` in a release and by the answer `Smooth x.y.z` to `--version`. Neither may change.
- What users will notice goes into `CHANGELOG.md` under `## Not released yet`, in plain words for them: it becomes the text of the release and what the program shows before it updates.
- Commit messages are one plain sentence in the imperative, with the issue behind it: `Add Arabic (#1630)`. In this fork a short body after a blank line may say why.
- This checkout is a fork: `origin` is `Hassan1503/smooth`, `upstream` is the original `fursonek/smooth`, and the updater (`REPO` in `core/src/release.rs`) still asks the original. Pushing a tag `v*` starts the release workflow, so never push one by accident.

# Working on Superview

Superview converts 4:3 video to 16:9 by dynamic distortion: the edges are
stretched, the centre keeps its ratio. It generates two PGM remap maps and hands
them to FFmpeg's `remap` filter. Rust, Slint, **GUI-only**, Windows and Linux. (It was
Go and Fyne until v0.2.9; Go was removed in DEC-49. `git show v0.2.9:<path>` reads the old code.)

A second deliverable, shipped with each release as a separate Windows archive (DEC-69), is
`crates/superview-ofx`: an OpenFX plugin for DaVinci Resolve that applies the same warp inside
the editor (DEC-65). It is not a command line
and opens no window.

**MP4 in, MP4 out.** The file pickers offer nothing else and the output
extension is enforced. This is a product constraint, not an oversight.

Read [`docs/contrats.md`](docs/contrats.md) before editing a Rust file: it holds
the pipeline invariants and the FFmpeg facts established by measurement. This
file is the short version — what bites first.

## Verifying a change

`scripts/check.sh` runs the recipe below in one command (`--fast` stops before
the tests). It is what the git pre-commit hook, the Claude hooks in `.claude/`
and `make check` call. Enable the git hook once per clone:
`git config core.hooksPath .githooks`. The gate-by-gate form below is what
`/verify` reports.

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
SUPERVIEW_REQUIRE_FFMPEG=1 cargo test --workspace --locked
```

Two things about that:

- **`SUPERVIEW_REQUIRE_FFMPEG=1` is not optional.** Without it, every test that
  needs ffmpeg skips silently: the integration tests and the remap
  equivalence test, which together are the whole of what checks a real
  conversion. A green suite can mean nothing was encoded. CI sets it.
- **The workspace is the suite.** `cargo test -p superview-core` alone skips the
  window tests of `superview-app`.
- **The CUDA kernel of `superview-ofx` is tested only on an NVIDIA machine.** CI
  has no GPU, so `tests/cuda.rs` skips there. On a machine with one, add
  `SUPERVIEW_REQUIRE_CUDA=1`, or a green run can mean the kernel never ran (DEC-66).
- **The OpenCL kernel is tested only where a GPU has an OpenCL driver**, on every such GPU
  (`tests/opencl.rs`); CI skips it too. Locally, add `SUPERVIEW_REQUIRE_OPENCL=1`.

**Every test is proved by counter-proof**: reintroduce the defect it guards and
confirm the test reddens. Tests here have passed vacuously before. And check the
counter-proof itself is valid — an environment can make it mute.

### The Rust workspace

The root is a Cargo workspace (`superview-core`, `superview-harness`, `superview-app`) and the
whole product. `scripts/checks/rust.sh` is the Rust half of `scripts/check.sh`, so the
pre-commit hook needs cargo for every commit. Install with rustup into `~/.cargo` (no sudo,
`docs/environnement.md`); the toolchain is pinned by `rust-toolchain.toml`.
`make coverage-audit` runs what the CI job *Rust coverage and audit* runs (a 50 % line floor
with `cargo llvm-cov`, then `cargo audit` and `cargo deny`); it needs the three tools installed.

- **No test modifies the process environment.** Tests run in parallel in one process and
  `std::env::set_var` is `unsafe` in edition 2024; tool lookup takes the environment as a
  parameter (L-117).
- **No `unsafe` outside the Resolve plugin.** The workspace denies `unsafe_code`; `superview-ofx`
  lifts it in its `lib.rs` and in the tests that call the GPU drivers, because OpenFX, CUDA and
  OpenCL are C interfaces (DEC-65, DEC-70).
- **`powi(2)`, never `powf(2.0)`**, where the old code had `math.Pow(x, 2)`: `powf` depends
  on the platform's libm and would break the golden fingerprints
  (`superview-core/tests/pgm_golden.rs`).
- The recorded fixtures under `superview-core/tests/fixtures/` (`recorded/*.json`, `ffprobe/`) were
  recorded by the Go oracle (`internal/common/parity_test.go`, #101, on code identical to v0.2.9; read it with `git show 915dc2c^:<path>`) and are now frozen: they are the specification, not output to
  regenerate. A failing test on them means the Rust changed, not that the fixture is stale.
- `superview-harness` is a test bench, not a CLI, and is never shipped (DEC-44). It stays for the tests that run a real conversion in a
  separate process and send it SIGINT/SIGTERM (`superview-harness/tests/harness.rs`).

## Decisions that look like defects

Do not "fix" these. Each was measured or argued, and reverting one costs more
than it looks.

| What you'll see | Why it is that way |
| --- | --- |
| No real version in any committed file (`0.0.0` placeholders in `Cargo.toml` and `packaging/windows/superview.iss` only); `build.rs` reads `SUPERVIEW_VERSION` and a plain `cargo build` reports `dev` | The version comes from the tag (the release workflow sets the variable), so a published binary cannot claim a number a committed file drifted away from. **Do not add a version constant back** (DEC-22, DEC-47). |
| `.github/release.yml` has no catch-all section, and the `pr-label` check fails a pull request without exactly one `RN:` label | GitHub drops a pull request matching no section. The check makes a forgotten label a red pull request instead of a line missing from the notes; a catch-all would hide it. `RN: ignore` is for CI, tooling, plans and registers (DEC-72, which replaced the old `"*"`). |
| The bundled FFmpeg is **8.1.1 on Windows** (gyan.dev) and **n8.1.2 on Linux** (BtbN autobuild 2026-08-31), neither the newest | What is pinned is the NVENC driver floor, 570.0 on both, not a version. gyan.dev's 8.1.2 is compiled against newer NVIDIA headers and demands driver 610.00, which a professional card cannot reach — its driver branch stops at 597.06. Bumping a pin to "the current release" silently takes hardware encoding away from those machines. `.github/scripts/nvenc-driver-floor.sh` fails the release if the floor moves; read [`RELEASING.md`](RELEASING.md) before touching either. |
| The release ships `…-setup.exe` and `….AppImage`, not archives; the one archive is the Resolve plugin | One ready-to-run file per platform (`cargo build --release`, version from `SUPERVIEW_VERSION`). Each package is installed or launched in CI (installer silently, AppImage under `xvfb`), because a package that builds is not one that starts. The installer's `AppId` in `packaging/windows/superview.iss` must never change. The release *build* jobs do not cache `target/`: the build marker must describe that build. See DEC-41, DEC-47. The plugin is the exception because an OpenFX bundle is a folder Resolve reads, not something to run (DEC-69). |
| The plugin ships as `superview-ofx-<tag>-windows-x86_64.zip` and `-linux-x86_64.zip`, not in the installer nor the AppImage, and CI never loads it | A separate download was chosen over an optional installer component (2026-10-28); the user unzips it into `C:\Program Files\Common Files\OFX\Plugins` or `/usr/OFX/Plugins`. A runner has no Resolve, so `check_bundle_zip.sh` reads the layout, the exported `OfxGetPlugin` and, on Linux, a glibc floor of 2.34 that a toolchain bump must not raise; loading is tried by hand. Its version is a fixed `PluginVersion(1, 0)`, not the release's (DEC-69). |
| The AppImage carries `libxkbcommon`, `libxkbcommon-x11` and `libxcb-xkb`, found through a `DT_RPATH` set in `build.rs`, with no `LD_LIBRARY_PATH` in `AppRun` | An `LD_LIBRARY_PATH` would be inherited by ffmpeg, zenity and kdialog; a `RUNPATH` (the default) does not reach the dependencies of a `dlopen`ed library; two of the three libraries without the third crash at start-up on a newer host. CI cannot see that last failure: test by hand (DEC-47). |
| The French README is `README_FR.md`, but the English one is not `README_EN.md` | GitHub renders a repository's landing page from `README.md` and no other name. Renaming the English half to `README_EN.md` for symmetry leaves the repository front page with no README at all — a visitor sees the file tree and nothing else. The asymmetry is the cost of the landing page. |
| Progress events log at debug level | They fire several times a second. Raising them drowns the log the README asks users to attach to bug reports. |
| `superview-harness` has `convert` and `probe` subcommands | A test bench, never packaged or mentioned in a README. It is not the command line DEC-02 forbids; referencing it from a README or a package would make it one (DEC-44). |
| A VAAPI driver that only offers CQP is driven with `-rc_mode CQP -qp N` and no `-b:v`; the bitrate field then has no effect on it | Measured on a Tiger Lake: such a driver rejects every bitrate. It is detected by the probe's own error text (`supported modes: CQP)`), only for `h264_vaapi` and `hevc_vaapi`. QSV is not concerned (its failure is missing HuC firmware). Do not "fix" it back to a refusal (DEC-48). |
| A probe that fails with `out of memory` is not remembered, the encoder stays in the codec list, and the window turns the Hardware line amber | A device that was full at that instant says nothing lasting about the driver, unlike `MFX session: -9` or a frame size the driver caps. Remembering it left an RTX 4070 unused for the rest of the session and a 4K conversion ten times slower (3.5 fps against 35), with nothing but a `WARN` line to explain it. The cost is one 0.02 s probe per question on a card that really is full (DEC-76). |
| The probe's failure summary skips `libva info:` lines | libva prints three information lines before any VAAPI or QSV session; kept, they pushed the real error out of the Diagnostic. A `libva error:` line stays (DEC-48, amended 2026-10-20). |
| `h264_d3d12va` and `hevc_d3d12va` get `-bf 0`, and the probe encodes eight frames where v0.2.9 encoded one | Measured on an RTX 3050 Ti: with B-frames, D3D12 encodes two frames and fails on the third. A one-frame probe passed it, and every conversion then fell back to the CPU. Restoring B-frames or a one-frame probe brings that back (DEC-67). |
| On `PATH` under Windows, only `.com` and `.exe` count as `ffmpeg`/`ffprobe`; `.bat` and `.cmd` are refused | A batch file runs through `cmd.exe`, and cancelling kills `cmd.exe` but leaves ffmpeg running. Only the test doubles are batch files (`ToolResolver::with_batch_stand_ins`); a user with a wrapper points `SUPERVIEW_FFMPEG_DIR` at a real `ffmpeg.exe` (DEC-45). |
| On Linux, the file pickers treat a `None` returned in under 300 ms as "no picker could open" and fall back to zenity, kdialog, then a text field; on Windows there is no fallback, rfd's native box alone, and `None` is a cancel | rfd cannot tell a cancellation from a missing portal, and a human does not cancel in 300 ms. The clock is injected; never add a `sleep` to a test (DEC-43, phase 6.4). |
| The Diagnostic shows `[OK]` / `[FAIL]` in its text form, and an input or output path that is not UTF-8 is refused | Slint's software renderer draws no colour emoji; `check_video` takes a `&str`. Both are accepted costs, not oversights (DEC-43). |
| The source is read with `-f mov` by ffprobe and ffmpeg, so `encode_args.json` (frozen) is compared with `-f mov` added before its first `-i`, not as recorded; a non-MP4 file is refused whatever its extension | A text file named `.mp4` was read by ffmpeg as a concat script and led to other local files. The gap with the recorded fixture is written in `with_forced_demuxer`, not hidden in a regenerated fixture (DEC-52). |
| A duration of `inf` or `nan` is refused although the `<= 0` check inherited from v0.2.9 let it through | `inf` demanded 8 TB of free space and `NaN` zeroed the disk check (DEC-53). |
| Preferences live in a new `preferences.json`; nothing is read from the old Fyne preferences | Their format was never a contract, and Fyne is gone (DEC-46). |
| The YAML is read with `serde-saphyr`, not `serde_yaml_ng`; removed keys are not migrated and `SUPERVIEW_*` variables other than `SUPERVIEW_FFMPEG_DIR` are not read | `serde_yaml_ng` rests on `unsafe-libyaml` (RUSTSEC-2024-0449). The migration and the variables belonged to the Go program, v0.2.9 and earlier (DEC-43). |
| The Resolve plugin declares `FullySafe` although the `ofx-rs` fork hands images out through `Rc` | Measured in Resolve 21: with `InstanceSafe` playback stays at about 8 fps in 4K even on the CUDA path; with `FullySafe`, 29.97, and Resolve never ran two renders at once. Gyroflow's plugin, on the same fork, declares the same. Going back to `InstanceSafe` brings the slow playback back (DEC-66). |
| The Resolve plugin offers both CUDA and OpenCL, and its `Render` glue has no automated test | Resolve proposes one of the two, from the mode set in its preferences; offering only CUDA left OpenCL hosts (AMD, Intel, or NVIDIA set to OpenCL) on the CPU at a third of the speed. The kernels are tested against the CPU warp, but only on a machine with a GPU (`SUPERVIEW_REQUIRE_CUDA=1`, `SUPERVIEW_REQUIRE_OPENCL=1`); CI has none, and without a host nothing hands over a stream, a queue or buffers, so the glue is checked in Resolve (DEC-68). |
| A workflow with a new trigger (`workflow_run`, `release`, `issue_comment`…) ends in *startup failure*, no job, no log | A repository Actions policy allows only the five events the workflows use, `pull_request_target` included, which GitHub blocks by default on public repositories. Add the event to the policy (*Settings → Actions → Policies*) rather than rewriting the workflow; the run's web page, not the API, names the cause (DEC-75). |
| The coverage floor is 50 % of lines although the measured figure is about 95 % | It is a floor against collapse, raised when someone decides to, not when a number allows it (DEC-47). |
| `crates/chrono-shim` is a crate named `chrono`, put in place of the real one by `[patch.crates-io]` | `chrono` is unmaintained (RUSTSEC-2026-0543) and Slint still pulls it in, for a date picker Superview does not use. The crate offers only what Slint calls, on `jiff`, with chrono's results (tested). Removing the patch line brings the real one back and turns `cargo deny` red; delete both when Slint drops `chrono` (DEC-74). |

## Contracts you must not break

- **Configuration is passed explicitly.** `check_ffmpeg(cfg, resolver)`,
  `EncodingSession::new(cfg)`, `perform_encoding(cfg, …)`. There is no config
  global; do not reintroduce one. The same goes for the tool resolver, the
  prober and the injected clocks, environments and memory readers: a global
  makes a test depend on the machine.
- **Session lifecycle**: `EncodingSession` (`superview-core/src/session.rs`) owns
  an isolated temporary directory and removes it on `Drop` (`close()` reports a
  failure). Temporary files live there — never the working directory, never a
  hardcoded path.
- **Any widget update from another thread goes through
  `upgrade_in_event_loop`** (Slint). The conversion runs on its own thread; the
  UI must stay responsive, and a panic on a worker thread must become a displayed
  error, never a locked window.
- **Bitrates are bits per second**, everywhere, including logs and comments.
  They were documented as bytes for a long time, off by a factor of eight.
- **`std::process::Command` with arguments, never a shell string**, for ffmpeg
  and ffprobe. Paths from file pickers are untrusted: validate before use
  (`security.rs`).
- **Cancellation must leave nothing behind** — no orphan ffmpeg process, no
  partial output file, no temp directory. Tests pin all three: the pipeline tests
  in `superview-core` check the files and the directory, and `superview-harness`'s
  signal tests (Unix only) check them on a real signal.
- **Check every error return.** Domain errors are typed in
  `superview-core/src/error.rs`: `InvalidVideoError`, `EncoderError`,
  `SessionError`, and the `Error` variants `Cancelled`, `StoppedBySignal` and
  `FailedAfterOutput` that the fallback cascade reads. A cancellation is never a
  string.

## Changing the code

- **Build the workspace through cargo**: `cargo build -p superview-app --locked`
  (`make build` for the release binary). The window needs no system GUI headers beyond
  `libfontconfig1-dev` (`docs/environnement.md`).
- Keep user-facing strings stable unless the task is about them.
- **`README.md` and `README_FR.md` are one document in two languages.** Any
  user-visible change goes into both, in the same pull request. CI enforces it
  (`readme-parity` in `lint.yml`): it fails when one moves without the other,
  and when their heading structures diverge. In the French file, **GUI labels
  stay in English** and in their exact case -- translating *Choose input file*
  sends the reader looking for a button that does not exist -- while Windows'
  own strings are the French ones a French Windows shows (*Informations
  complémentaires*, *Exécuter quand même*).
- **The repository's language split**, until now unwritten: internal audit
  journals (`docs/lecons.md`, `docs/analyse.md`, `docs/contrats.md`,
  `docs/environnement.md`) are in French; everything an outsider reads -- both
  READMEs' English half, `RELEASING.md`, `AGENTS.md`, `SECURITY.md`,
  `docs/hardware-support.md`, the GUI, error strings, commit and pull request
  titles -- is in English.
- After changing a public signature, sweep the prose:
  `grep -rn "function_name" --include='*.md' .` — Markdown is not compiled, and a
  stale example in the README survived five audit passes here.

## Landing a change

- **Every change goes through a pull request, however small.** Release notes
  are generated from merged pull requests; a ruleset refuses direct pushes to
  `master`.
- **The pull request title is what users read in the release**: a sentence
  about what changed, not *fix bug*.
- **Give it exactly one `RN:` label**; it picks the section of the release notes
  (table in [`CONTRIBUTING.md`](CONTRIBUTING.md)). The `pr-label` check stays red
  without one, and a title that looks like a branch name fails it too.
- **Put the `merge` label on it, and stop there**: the workflow picks squash or
  merge commit and merges once checks pass. From a terminal, label with
  `gh api -X POST "repos/$REPO/issues/<NN>/labels" -f "labels[]=merge"` (the
  same for `RN: …`) — `gh pr edit` fails on this repository, silently with
  stderr redirected.
- Releases are one button ([`RELEASING.md`](RELEASING.md)). Never tag by hand
  unless the intent is explicitly to release. **An agent publishes only when the
  user asks for a release in the conversation, and only through `/publier`**: it
  checks the preconditions, proposes the version, waits for the user's yes to that
  exact number, dispatches the Release workflow and verifies the published files.
  A merged pull request or a green CI is not a request.

Branches, labels, merging by hand, stacked pull requests, the repository
settings behind all this: [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Recording what you learn

[`docs/README.md`](docs/README.md) indexes every document under `docs/`, who it is for and what it
holds; a new document gets a line there. Two journals, and they are how this repository keeps from
repeating itself:

- [`docs/lecons.md`](docs/lecons.md) — a numbered lesson per generalisable rule.
  **Read § 2 before correcting anything**: the correction may have been tried and
  rejected. [`docs/pieges-par-domaine.md`](docs/pieges-par-domaine.md) gives each
  lesson's short rule, sorted by domain: read the section of the domain you touch.
  The fix log is [`docs/corrections.md`](docs/corrections.md), where new entries go.
- [`docs/analyse.md`](docs/analyse.md) — the numbered findings and their state.
  Its § 4 status table is the one that counts. When a finding turns out to be
  wrong, mark it invalid and say why rather than deleting it. Passes 3 to 13
  live in `docs/archives/` (sections left as pointers); find a finding with
  `grep -rn "U-03" docs/`.
- [`docs/plan.md`](docs/plan.md) — **the only plan**: where things stand, what is
  left, what was set aside, and one history line per finished batch; the
  session-start hook prints its first lines. Never open a second plan document:
  new work becomes a section of this one, and a finished plan's detail goes to
  `docs/archives/`. [`docs/architecture.md`](docs/architecture.md) is the map.

And one register, [`docs/decisions.md`](docs/decisions.md): every choice that
looks like a defect, with its reason and the condition that would reopen it.
The table above is its short version. A new decision gets an entry; a reversed
one is marked *Remplacée*, never deleted.

After a correction, add the entry. A lesson whose remedy is a command ends by
running the command, not by fixing the one occurrence that inspired it.

The documentation follows each change in the same pull request.
[`.claude/skills/docs-sync/SKILL.md`](.claude/skills/docs-sync/SKILL.md) says which documents to
reread for each kind of change; any agent can read it. What a test can check — links and their
headings, cited paths, the index of `docs/`, register numbers given once and cited only if they
exist — `crates/superview-app/src/docs_guards.rs` checks with the workspace suite. A failure there
means a document to fix, not a check to weaken.

`.claude/` (skills, hooks, permissions) is the Claude Code side of all this; `CLAUDE.md`
describes it.

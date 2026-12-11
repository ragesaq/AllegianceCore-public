# Upstream submission: what the upstream author asks of the VR and HOTAS pull requests

**Owner:** ragesaq · **Started:** 2026-11-26 · **Last reviewed:** 2026-12-10 · **Review by:** 2027-02-26

**Status:** in progress (the VR and HOTAS work reached the upstream repository by import; see "The import into the
upstream repository")

## What this answers

What the upstream project's author requires before the VR client and the HOTAS bindings can be taken into the
upstream repository, where this fork does not meet it yet, and how the work is split into pull requests there.

## Current state

- ragesaq plans to send this fork's work to the upstream repository, and then to work from it directly without this
  fork. The upstream author wants to test with a Quest 3 *(ragesaq, Port's working session 2026-11-26)*.
- ragesaq wants this fork's open pull requests merged first, before the upstream pull requests are made *(ragesaq,
  same session)*.
- The upstream author's requirements are listed below, as ragesaq relayed them *(the upstream author, relayed by
  ragesaq 2026-11-26)*. Where the fork does not meet one yet is marked "gap".
- The work did not go upstream as pull requests from this fork. The upstream author imported it, with its history,
  into the upstream `master` in two merges, on 2026-11-29 and 2026-11-30. Together they bring in this fork's pull
  requests #7 to #18, #22 and #23 *(observed 2026-12-10 from the merge titles and commit messages; the VR folders
  were compared file by file, the rest was not; details below)*. Whether that completes the submission, or the
  requirements below still call for follow-up work here, is ragesaq's decision.

## Requirements and where the fork stands

### Tests

| Requirement | Fork now | |
|---|---|---|
| VR math and plumbing that does not touch OpenXR (`VrEyeCamera`, `VrFrameSinkHost`, `VrScenePass`, from `src/Allegiance.ClientCore.Game/Vr/`) is tested in `tests/Allegiance.ClientCore.MonoGame.Tests/Vr/` | The VR tests sit at the top of `tests/Allegiance.ClientCore.MonoGame.Tests/` *(read, branch `port/vr-recenter` at `7d3b45f`)* | gap |
| Anything using Silk.NET OpenXR (`OpenXrPresenter`, `VrSessionLifecycle`, `VrOptions`) is tested in a new project `tests/Allegiance.ClientCore.Vr.Tests/` that references `src/Allegiance.ClientCore.Vr` | `VrPresenterTests.cs` and `VrRecenterTests.cs` use `OpenXrPresenter` from the MonoGame test project *(read, same branch)* | gap |
| The MonoGame test project does not reference the `.Vr` project, so that suite does not depend on OpenXR | It does: `Allegiance.ClientCore.MonoGame.Tests.csproj` line 52 *(read, same branch)* | gap |
| Tests that need a real OpenXR runtime or headset skip cleanly without one, through a `Require.OpenXrRuntime()` guard beside `Require.Artwork()` in `tests/_shared/TestRequire.cs`, and carry `[Trait("Tier", "Live")]`; option parsing, the no-loader failure path and the eye and camera math stay in the fast tier | No `Require.OpenXrRuntime()` exists *(read, same branch)* | gap |
| The new test project is added to `AllegianceCore.slnx` | Not created yet | gap |

### VR off by default

- VR stays opt-in. With it off, the desktop client must behave and render exactly as today, with no OpenXR loader
  probing.
- The fork's switch is `--vr` or `ALLEGIANCE_VR=1` (`src/Allegiance.ClientCore.Vr/VrOptions.cs`) *(read, same
  branch)*. Flat replay frames have been byte-identical with VR off in the fork's reviews *(PR #14 and PR #15
  bodies)*. That no loader is probed with VR off is not yet checked: to be verified before the upstream pull request.

### General

- Build with 0 warnings and 0 errors; the upstream CI must pass.
- No machine paths, IP addresses or secrets in committed files. The fork's `GROUND_RULES.md` and
  `tools/check_data_boundary.py` already enforce this here.
- Large media (screenshots, captures) only when really needed; link to them otherwise.
- Smaller pull requests: ideally one per milestone. The upstream author named: M1, the flat frame in the headset;
  M2, the per-eye pose with the HUD on a quad; and the HOTAS separately.

### Known issues to fix or note as follow-ups

Seen by the upstream author in a SteamVR screenshot:

1. The HUD layers are drawn twice.
2. The HUD quad clips into the station geometry.
3. The "Coming home empty" chat message repeats.

Not yet checked against the fork's current branches. The HUD quad of M2 is gone in PR #15, which draws the HUD into
the eye images, so items 1 and 2 may describe the M2 build only *(derived, from the PR #15 body)*.

## How it applies here

- The upstream split does not match the fork's pull requests one to one. The fork has: M1 (merged), M2 (merged),
  the HUD in the eye images (PR #15) and its follow-up (PR #17), the VR recenter button (PR #18), the HOTAS bindings
  (PR #8, PR #14) and the native target-center rule (PR #16, not VR). Mapping these onto the upstream author's
  M1, M2 and HOTAS pull requests is ragesaq's decision.
- ragesaq proposes two upstream collections, one for inputs and one for VR, made after the fork's pull requests
  merge *(proposed 2026-11-26 by ragesaq, Port's working session: "group our changes into two large collections. One
  for inputs, and one for VR")*. Not decided. Inputs would hold the HOTAS bindings (PR #14) and the native
  target-center rule (PR #16); VR would hold M1, M2, the HUD in the eyes (PR #15, PR #17) and the recenter (PR #18).
  The recenter's joystick command joins the command list the HOTAS bindings add, so the VR collection builds on the
  inputs one, or that command moves to inputs *(derived, PR #18 is stacked on PR #14)*. The upstream author asked for
  smaller pull requests, one per milestone; a VR collection kept as one commit series per milestone would fit both
  *(derived)*.
- HyperBench files (`AGENTS.md`, `DAG.json`, `LEDGER.md`, `memory/`, `knowledge/`, `.hyperreview/`, `tools/`
  checks) stay out of any upstream pull request *(`AGENTS.md`, prime rule 3)*.
- Upstream pull requests go out under ragesaq's GitHub identity, not an agent's *(operator rule for public
  upstream repositories)*.

## The import into the upstream repository

### What landed

- **2026-11-29, merge `580b213a`** in `dominusbelial/AllegianceCore-public`: "Merge ragesaq's VR client and HOTAS
  work (fork PRs #7-#18)". The upstream author filtered this fork's history to `src/`, `tests/`, the solution file
  and some docs, leaving out the HyperBench files, and kept the commits with their authors *(observed 2026-12-10,
  `git log --merges` of the upstream `master`)*.
- **2026-11-30, merge `66856f1f`**: "Merge import/ragesaq-vr: ragesaq's VR HUD zones + P1115 Touch controllers". It
  adds this fork's PR #22 and PR #23 commits, the upstream author's Quest work (P1113 to P1115) and the credit
  below *(observed 2026-12-10)*.
- Filtering rewrites every commit, so the upstream copies have new SHAs, and this fork's `master` shares no history
  with them after the filter. A later import of new fork work only lines up if the same filter is run again
  *(derived, from how history filtering works; the PR #22 and #23 heads `601a46a` and `44b880c` are not ancestors
  of the upstream `master`, observed 2026-12-10)*.
- This fork has no source or test change after PR #23's merge `1d507fb`. In the VR folders, the upstream import's
  head `5b7f08cd` differs from this fork's `master` in three files: `GlContextBinding.cs` (new, below),
  `OpenXrPresenter.cs` (its WGL code moved into that class) and `HudRenderer.cs`, which also carries the upstream
  project's own later HUD work *(observed 2026-12-10, `git diff --stat`; `HudRenderer.cs` not compared line by
  line)*.

### What Port's review of the first import found (2026-11-29)

Reviewed at the import branch head `2fb8edf6`, in a clone on the operator's host, nothing posted *(observed
2026-11-29)*:

- Every path the import kept was byte-identical to this fork's `master` at `f362cdf2`. It built with 0 warnings and
  passed 183 more tests than the upstream `master`, with the same 8 known Windows failures.
- **Linux support added upstream (`38678ca6`).** `GlContextBinding` in `src/Allegiance.ClientCore.Vr` takes the
  WGL context capture out of `OpenXrPresenter`, unchanged, and adds GLX and EGL versions for Linux. On Windows with
  SteamVR the moved WGL path still reached a focused stereo session with the HUD in the eyes. The GLX and EGL code
  was read against the specifications, not run; the upstream author reports a Quest 3 over WiVRn on Linux reaching
  a focused session at 90 Hz. The EGL path is untested, by the upstream author's account too.
- **Trap: the radar lists at the next upstream sync (`2fb8edf6`).** In this fork `DrawRadar` clears the contact
  lists itself. The upstream change P1100 moved that clear to the start of `Draw`, so the wide VR radar pass adds
  its contacts to the game camera's and the HUD shows extra target brackets. The sign: brackets that point at
  nothing, easy to see when switching the HUD level. The upstream fix clears the lists before the VR pass. This
  fork needs the same fix when it takes P1100 from upstream *(observed in the review; the fix is on the upstream
  `master`)*.
- **The milestone 2 doubling is a different problem.** At milestone 2 the whole flat HUD sat on one quad, before the
  world markers existed, so the radar fix does not explain it. It is still unexplained (known issue 1 above).
- **The upstream publish guard (`44ea4131`)** allows the `psiclawops-port` account's own, non-noreply address (the
  one GitHub stamped on PR #1's merge, `mem-005`) in every future commit, and accepts GitHub's address as an author,
  where this fork's guard accepts it only as a committer. The review's suggestion was to map that address during the
  filter and drop the allowance. Still in the upstream guard on 2026-12-10 *(observed)*.

### Attribution

- ragesaq decided on 2026-11-29 that anything that goes upstream carries ragesaq's name *(decided 2026-11 by
  ragesaq; `memory/mem-011`)*. The options were: rewrite authors in the filter with a mailmap; add a `.mailmap` file
  to the upstream repository, which changes what `git log` shows without rewriting; or leave Port as author, which
  ragesaq declined.
- The upstream author added a `.mailmap` file and a `CREDITS.md` entry naming ragesaq for the VR client and the HOTAS
  bindings (`5b7f08cd`, 2026-11-30). That `.mailmap` mapped both Port addresses to ragesaq's GitHub noreply address,
  as the rule asks.
- **Open question for ragesaq.** A later upstream commit the same day (`96473f83`) maps both Port addresses, and
  ragesaq's own noreply address, to a different address that the commit names as ragesaq's canonical one. The
  2026-11-29 rule says the noreply address, never a personal one. Whether ragesaq asked for the change is not
  recorded here *(observed 2026-12-10)*.

## Timeline

- 2026-11-25 — ragesaq raises sending the VR client upstream (DAG node `ragesaq-012`).
- 2026-11-26 — ragesaq relays the upstream author's requirements; this note records them and the gaps.
- 2026-11-29 — the upstream author imports fork PRs #7 to #18 (`580b213a`); Port reviews the import branch; ragesaq
  decides the attribution rule (`mem-011`).
- 2026-11-30 — the upstream author imports PRs #22 and #23 (`66856f1f`) and adds the credit and `.mailmap`
  (`5b7f08cd`), then changes the `.mailmap` address (`96473f83`).
- 2026-12-10 — this note records the import, from the upstream repository's history.

## Sources

- The upstream author's message, relayed by ragesaq in Port's working session, 2026-11-26.
- Fork code at branch `port/vr-recenter`, commit `7d3b45f`.
- The upstream author's messages about the import, pasted by ragesaq into Port's working session, 2026-11-29.
- The upstream repository's history, `dominusbelial/AllegianceCore-public` `master` at `add2ce19`, read 2026-12-10.

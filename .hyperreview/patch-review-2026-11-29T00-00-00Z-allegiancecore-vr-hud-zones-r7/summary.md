# PR #23 - VR HUD zones - patch review round 7 (delta)

Reviewed head: `d829885381d01dcffb795df5e8230820b5a4af57`
Reviewed tree: `22e18f6f04fe9ab93bc50a80a8847bb763dfaf2e` (`git write-tree`; `git status --short` clean)
Change: `6472e52c..d8298853`, one commit (round 6 F1 fix: `HudRenderer.NoticesAbovePane(model, zoned)`).
Base: PR #22 at `601a46ae29fc497c94312e3a459d0add446e0654`.
Reviewer: DeepSeek family, `deepseek-v4.1-flash` through OpenCode Go, effort `high` (parity matrix 4.14.0, sha256 74618f22fd72f6a27ed86db1298fd387068118d3faab415a79604b60c8a63267, standing at high; explicit selection, the route declared in the repository AGENTS.md "Cross-family review route").
Author family: Anthropic/Claude (Claude Code, Claude Opus 5.5, seat Port). Relation: cross-family.

Verdict: **PASS-WITH-CONDITIONS**
nextAction: fix F1's counts (or re-date that sentence), then the operator's merge approval; the headset look remains the downstream acceptance step.

## What I verified

Ordering and currency of the flag (traced in source):
- `Game1.Rendering.cs:265` BeginVrFrame -> `:1762` EndVrScenePasses (sets `_vrEyesDrawn`, creates and clears the HUD image) -> `:1796` DrawHud -> `:3385` sets the flag -> `:3386` `ActiveHud.Draw`. In a VR eye frame the image and the flag are current before the read at `HudRenderer.cs:212`.
- The only production read path is `ActiveHud.Draw` (3386). Classic's adapter wraps that same `_hudRenderer` instance (`Game1.GpuBudget.cs:51`, `HudSkinRenderer.cs`); Modern's wraps `_modernHudRenderer` and calls `base.Draw` (`ModernHudRenderer.cs:123`). No other call site of `HudRenderer.Draw` exists in `src/`. The hangar branch skips DrawHud and calls only DrawCommand (`Game1.Rendering.cs:1793-1797`), so it never reads the flag.
- `_vrEyesDrawn` resets at BeginVrFrame and the assignment is unconditional on every DrawHud frame, so no stale true after leaving VR or switching skin. The proof tools (hud2, p1075, p982) never set `flightReferenceInWorld` nor the flag, so their output is unchanged (false before and after).
- Zones and cut-outs agree vertically. With `s = TargetPaneLayout.Scale`, the enlarged preview's top is `TopY - 10s`, so the notices cut-out runs from `TopY - max(144,144s)` to `TopY - 10s`. The four placements (`TopY - 140/-96/-90/-70`) are single text lines except the mouse-stick indicator, a 38 px-radius circle with a caption reaching about `TopY - 32`; all stay above the cut-out's bottom (at worst `TopY - 21`) and below its top (at least `TopY - 144`) for s in 0.9..2.1. With no pane, `TargetPaneTopPixels` gives the same bottom, so the notices stay in zone B.
- One-panel semantics: with `zoned = false` the four lines take the flat placement (`h - 140` and so on), which is the layout the flat game already ships; with a pane they stay above it and the main pass draws the pane (`TargetPaneOnMainPass(model, apart: false)`), so no new overlap.
- `TargetPaneVisible` already implies `Context.TargetPane is { Present: true }` (`HudModel.cs:404-407`), so the predicate cannot put the notices above an absent pane.
- Nothing else depends on the old VR-eye-frame test for these lines. The other `FlightReferenceInWorld` gates (centre group, ROLL, preview enlargement, indicators, hint width) are unrelated and untouched.

Read-only gates I ran: `git write-tree` matched `22e18f6f...` with a clean status; `scripts/publish-guard.sh 601a46ae HEAD` -> OK (9 commits); `tools/check_data_boundary.py` -> OK; `git ls-files --eol` shows index LF for all five files, with CRLF only in the working tree for the two C# files, as for untouched files; the diff has no machine path, host name or IP.

Not run: build, tests, the game; those results are the author's. I did check the mutant shapes: "zoned ignored" (`=> TargetPaneVisible`), "any VR eye frame taken as zoned" (`=> TargetPaneVisible || FlightReferenceInWorld`, caught because the test model keeps `flightReferenceInWorld` true), and "always above" (`=> true`) each fail at least one case as written.

## Findings

### F1 - Low - two counts in the evidence block do not match the run the commit describes
`knowledge/vr-hud-design.md:701` states "The whole suite: 8 failures ... the same 8 as before layer 4", but the commit reports the same 8 **plus 8 `P897ClientTransportTests` failures** on this host (SocketException "access forbidden", in code this change does not touch). `:704-710` counts 33 mutants and names two for round 6, while the commit and the README round-6 entry name three run ("zoned ignored", "any VR eye frame taken as zoned", "always above").
Failure scenario: the operator or a later reviewer treats that bullet as the suite's state before merging; a run on this host reports 16 failures, which the note cannot explain, and the mutant total cannot be reconciled with the three the commit says were run.
Suggested fix: add one clause at `:701` naming the 8 transport failures as host/socket-related and outside the VR HUD code, and at `:704-710` either say "zoned ignored" is the round-5 foot mutant re-run or raise the total. I could not verify how the note's group totals were derived, so I make no claim about them.

### F2 - Low - the flag is written on the Classic renderer only (latent, not reachable today)
`Game1.Rendering.cs:3385` sets `_hudRenderer.TargetPaneApart`, but `ModernHudRenderer` is a separate `HudRenderer` instance (`Game1.Lifecycle.cs:321,335`) and `base.Draw` (`ModernHudRenderer.cs:123`) reads its own property, which nothing writes (`HudRenderer.cs:622`).
Failure scenario: if the zones are ever enabled for Modern, or another `HudRenderer` instance draws the HUD, the pane stays in the HUD image while the compose step draws zone C from the dense image (the pane drawn twice), and the notices take the one-panel placement in a frame that has cut-outs.
Today `VrHudZoned` requires Classic, so nothing is wrong yet; round 6 already records this wiring as untested. Suggested fix: carry the flag through the active renderer (`HudDrawFrame` or `IHudSkinRenderer`), or assert at 3385 that zoned implies the active skin is Classic. No action needed for this commit; a line beside the known wiring gap would do.

## Tests and records, checked
- The doc comment, the README disposition, the cut-out table (`:617`), the timeline entry (`:822`) and the DAG `next` describe the shipped predicate and the one-panel behaviour; the removed gap bullet matches the removed path.
- `VrTargetPaneImageTests` is now 15 cases (counted rows). The three placement tests are a truth table for a one-line function: they pin the function, not the call site. That is the same accepted gap as round 6 F2, now disclosed at `:698-700`.
- No source-text contract test covers the call site; `P804ClientLeadTests` asserts only the following `ActiveHud.Draw` line.

## Limits
Not run: dotnet build and tests, the game, the headset look. I did not measure the horizontal fit of the three notice strings inside the 300*s wide cut-out (unchanged by this commit, and no cut-out applies on one panel).
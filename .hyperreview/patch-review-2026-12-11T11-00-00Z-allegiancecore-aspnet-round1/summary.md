**Question:** Does PR #26 at the reviewed head remove every ASP.NET Core or .NET 10 runtime version below 10.0.16 from the packages, SDK pins and container images this repository builds and ships, without breaking the build or the tests?

**charterVerdict: insufficient-evidence. Verdict: WARN.** `blocksStage: true`; `nextAction: operator-review`.

The frozen head, index tree and charter digest match. The earlier Lobby finding is resolved at source: the final stage now selects `aspnet:10.0.16`. The tracked CI, release and production Docker pins are updated. The documented public browser publisher is a separate build path, and the round lacks evidence about the published outputs and the exact-tree evaluation gate.

- Head: `8582b2f616ba55df36c45aa751cdb636309f6d95`
- Tree: `91b022709016c346cc8324d2abe2a78ad3c73b64`
- Charter: `.hyperreview/charters/aspnet-10.0.16.md`, SHA-256 `c27ed89b6c9aec3a171eaf0d4e2bc621b647afe3b03aff9127f456d5925202ec`
- Target: ragesaq/AllegianceCore-public PR #26, `port/aspnet-10.0.16`, base `f110c8fdb58787ec5b3fef5306aa3e9f7524db67`, detached in `<review-clone>`.
- Effective reviewer: OpenAI / `gpt-6.2-sol` / high, cross-family against author-declared Anthropic / `claude-opus-5.5` / Port. Verified standing in matrix 4.15.0, SHA-256 `f6907704cc6e65583c227e224340c4164019f6b56a45e67caeb710de0fb84c17`. ragesaq selected this route for PR #26 only after the default route in `AGENTS.md`, “Cross-family review route,” could not launch.

## Finding

**Medium, HR-26-01, OPERATOR DECISION (§9.2.5): The charter omits the documented build of the public browser generation.** `docs/BROWSER_HOSTING.md:154` names the workstation build, `:160` selects its local SDK, and `:169`–`:177` builds and copies a generation. `scripts/publish-browser-generation.sh:14` delegates to this path in `scripts/publish-browser-flight.sh:16`:

```bash
"${DOTNET:-$HOME/.dotnet/dotnet}" publish src/Allegiance.ClientCore.Browser -c Release -o "$stage/publish" \
  --no-restore --disable-build-servers -nodeReuse:false -p:UseSharedCompilation=false
```

An operator can restore this head under SDK 10.0.404, then follow the current hosting recipe with that same SDK and stage a browser generation built from 10.0.15 runtime inputs, even if CI and all three image pins are patched. The script does not check its SDK or restored WebAssembly pack. This concerns what the repository builds, not whether a live host is upgraded. Recommend including this path in the charter, requiring 10.0.405 or a verified patched successor in the hosting recipe, and checking both the selected SDK and the restored pack before reusing assets with `--no-restore`. Verify the old SDK or pack is refused and a fresh patched restore publishes patched WASM files. This scenario was traced, not executed. No implementation charter blocker was established within the frozen input domain.

## Claim checks

- **C1 and C2:** The Browser project pins WebAssembly and DevServer to 10.0.16, with `GeneratePathProperty` and DevServer's `PrivateAssets="all"` intact (`src/Allegiance.ClientCore.Browser/Allegiance.ClientCore.Browser.csproj:34`). The author-reported build before/after supports removal of NU1903. A resolved graph for all projects was not supplied.
- **C3:** The direct Components.Web 10.0.16 reference is in the project that requests KNI 4.3.9001 (`src/Allegiance.ClientCore.Game.Browser/Allegiance.ClientCore.Game.Browser.csproj:22`). It should win over the lower transitive request for the same package ID; the reported clean build supports no NU1605. The resolved graph and published assembly set were not inspected.
- **C4 and C5:** CI, the three release SDK setup steps, and all three production Docker SDK stages name 10.0.405. The Server restores and publishes self-contained Native AOT for Linux x64, including a reference to `Microsoft.AspNetCore.App`; its final `runtime-deps:10.0` is not a managed runtime image. The Lobby final stage is `aspnet:10.0.16` (`src/Allegiance.Lobby/Dockerfile:35`), resolving the uncounted review's high finding at source. The Browser Docker path exports static WASM assets; the release path packages self-contained player and bot runtimes (`packaging/package.py:300`). The supplied SDK/runtime mapping supports the intended update, but no publish graph or output establishes the actual embedded packs. The release diff changes only three SDK values; `v*` pushes and manual dispatch stay the only triggers. The publish job still requires an upstream tag push (`.github/workflows/release.yml:273`).
- **C6 and C7:** All four named setup documents now say 10.0.405. The last commit touches only `.hyperreview/` and `DAG.json`. The charter's nine sections are in §9.2 order. I checked the new record text for private machine paths, machine names and email, and verified the earlier summary digest against its receipt.

Tracked searches covered project files, properties, targets, JSON, YAML, Dockerfiles, Markdown (excluding `docs/reports/`), and publish inputs. The base search found the old pins as a positive control. At HEAD, remaining old pins in those searches were historical notes, unrelated packages, or the excluded `tools/vizfight` Docker builder. Neither Compose nor the player release builds that tool image; the CI tool build uses its host SDK. The public browser generation is distinct from that exclusion.

## Evidence and handoff

- **Executed:** commit, index tree and charter hash checks; scoped searches and diffs; publish guard (3 commits) and data-boundary checker, both passed. No workflows were run.
- **Author-reported only:** SDK 10.0.404 Windows build: three NU1903 errors before, zero warnings/errors after. Browser tests 52/52; game browser tests 321/325, with the same two P1047 and two P1083 failures before and after. Linux build-and-test and both guards passed on the reviewed head; mirror skipped. Full fast tier was not run locally. No independent CI, package metadata, restore, publish, image, or deployment verification.
- **Prerequisite and next step:** §9.9 requires green evaluator evidence for the exact tree; no matching report was supplied or found among the tracked artifacts. Reported CI is not that report and does not run the Docker or release publish paths. ragesaq should decide the browser scope; Port should attach the bound evaluation and resolved package/runtime-pack evidence before a passing gate result. No release workflow dispatch or tag is needed to collect that evidence. The PR comment, review index and work item `ragesaq-015` remain pending with Port; only this artifact directory was authorized for writes.

## Tier

Full: directed PR review with operational impact. Changed surface, contract correctness, test evidence, judge, operational impact, authority/provenance and finding ledger were covered. No new trust crossing or migration and no code map needed. Round 1 baseline: 215 non-test changed lines in scope, zero test lines, no outside-scope edits; one open operator decision, zero established charter blockers. The local [structured result](result.json) passed offline schema validation after correcting `cleanResult` from a boolean to the required object. Skill upstream freshness was not checked offline. The requested review is recorded locally, not a passing gate or a repair round. `cleanResult: false`.

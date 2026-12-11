# HyperReview patch-review, PR #26

**Verdict: WARN** · **nextAction: operator-review** · `charterVerdict: insufficient-evidence` · `blocksStage: true`

The patch addresses the reported browser NuGet audit failure for GHSA-rqwp-67g9-2w53 (CVE-2026-136568). The supplied advisory range is 10.0.0 through versions below 10.0.16 for Validation and the ASP.NET Core runtime packs. The patch does not fully remediate deployments. This is the response to the requested round 1, not a counted PR-gate round. HyperReview's charter contract (§§9.1, 9.2, 9.5) requires a committed charter and a request bound to its path and SHA-256. Neither a charter in the prescribed locations at this head nor a binding in the request was available. Port should supply the bound charter before counting a gate result.

- Target: PR #26, `port/aspnet-10.0.16`, detached in `<review-clone>`. Base `f110c8fdb58787ec5b3fef5306aa3e9f7524db67`.
- Reviewed HEAD: `f2f485452c7f944e6c94edb73be07df4d7a5e130`. Index and commit tree: `80e5becd3e38212b687a841456b56a0f70c074c3`.
- Effective reviewer: OpenAI / `gpt-6.2-sol` / high, cross-family against Anthropic Claude Opus 5.5 (Port). Standing checked against parity matrix 4.15.0, SHA-256 `f6907704cc6e65583c227e224340c4164019f6b56a45e67caeb710de0fb84c17`. The operator explicitly selected this route for PR #26 after the provider for the default route in `AGENTS.md:128` was unavailable.

## Findings

**High, HR-01 (pre-existing, deployment scope): The Lobby image still pins an affected shared-framework version.** `src/Allegiance.Lobby/Dockerfile:34`:

```dockerfile
# runtime. Pinned to the 10.0.x patch shipping with the SDK above.
FROM mcr.microsoft.com/dotnet/aspnet:10.0.14 AS final
```

`docker-compose.yml:16` uses this Dockerfile. A rebuild still runs the framework-dependent Lobby on the 10.0.14 image, in the stated affected range, even when the browser bundle and solution build are green. The image pin is confirmed; live deployments and vulnerable code-path reachability were not checked. For deployment remediation, change the Lobby final stage to `FROM mcr.microsoft.com/dotnet/aspnet:10.0.16 AS final` or a later patched tag, rebuild, and verify `dotnet --list-runtimes` in the new image shows the patched `Microsoft.AspNetCore.App`. Track this separately if #26 is limited to unblocking the build. Do not call the deployment remediated on the strength of this patch.

## Dependency and publish checks

- The two-file diff is three additions and two deletions. `src/Allegiance.ClientCore.Browser/Allegiance.ClientCore.Browser.csproj:34` raises WebAssembly and DevServer from 10.0.10 to 10.0.16, retaining `GeneratePathProperty` and DevServer's `PrivateAssets="all"`. DevServer remains the development server package and does not flow to consumers.
- `src/Allegiance.ClientCore.Game.Browser/Allegiance.ClientCore.Game.Browser.csproj:23` pins Components.Web where the reported nkast chain enters. The browser app, Game.Browser.Tests and four proof tools reference that project. Browser.Tests links source instead. A higher direct version is the smallest appropriate override for the reported lower dependency. NuGet selects one version per package ID per target graph; the lower nkast request does not by itself cause NU1605 or ship duplicate Components.Web versions. Verify resolved Forms/Validation and published browser resources to rule out other package IDs or stale output. Central transitive pinning would expand scope without an existing central file; reconsider the local override when a compatible nkast upgrade is verified.
- A tracked search of project, props, targets, JSON and workflow inputs found no remaining explicit older Components or Validation pin, NuGet lockfile, central package file, or `global.json`. The base's two 10.0.10 references were the positive control. Google authentication and MVC testing still pin 10.0.11; they are not packages named by the supplied advisory.
- CI (`.github/workflows/ci.yml:40`), release and the browser and Server Docker builds still select SDK 10.0.403. SDK selection matters for runtime packs independently of the NuGet pins. The browser Dockerfile exports static `wwwroot` from a standalone WebAssembly publish, whose browser runtime is `Microsoft.NETCore.App`, not the server's `Microsoft.AspNetCore.App`. The Server explicitly references `Microsoft.AspNetCore.App` (`src/Allegiance.Server/Allegiance.Server.csproj:30`) and publishes self-contained Native AOT (`src/Allegiance.Server/Dockerfile:65`, `:77`). Inspect the actual Server publish restore graph for the ASP.NET Core runtime pack version and update the SDK pin if it resolves below 10.0.16. The final `runtime-deps` image cannot patch dependencies compiled into the binary.

## Evidence and limits

- **Executed:** Git identity, index tree, status, diff and scoped searches; `git diff --check`; publish guard and data-boundary checker passed. No machine path, host name or private email in the changed file lines.
- **Read:** The commit message matches the package edits and unchanged warnings-as-errors setting (`Directory.Build.props:6`). The exact advisory metadata, external nuspec chain and CI history were not independently checked offline. The supplied build and CI results are author evidence: Windows SDK 10.0.404, three NU1903 errors before, zero warnings or errors after, Browser.Tests 52/52, Game.Browser.Tests 321/325 with the same four failures before and after, Linux build-and-test and guard green. Full fast tier not run locally by the author. No reviewer restore, build, tests, publish, or artifact/assembly inspection. The reported green build is not runtime-pack evidence.

## Tier

Full: directed PR review, operational runtime check, and a high-severity existing pin. Changed-surface, contract-correctness, test-evidence, operational-impact, finding-ledger and judge were covered in the bounded preflight. No new trust boundary, authority transition, or data migration. No code map was needed for the traced references.

`cleanResult: false`. Local review output only. The PR record and review index remain pending with Port; this frozen clone was not authorized for those writes. Skill upstream freshness was not checked offline.

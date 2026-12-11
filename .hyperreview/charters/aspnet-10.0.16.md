# Review charter: PR #26, ASP.NET Core 10.0.16 for GHSA-rqwp-67g9-2w53

## goal

Remove the high-severity ASP.NET Core advisory GHSA-rqwp-67g9-2w53 (CVE-2026-136568) from what this repository
builds and ships, which also makes master's build pass again.

## requirementsRef

No upstream artifact in this repository, so the goal is repeated here: remove GHSA-rqwp-67g9-2w53 from what this
repository builds and ships. Failing behavior the change removes:

1. Since 2026-12-10, `dotnet build AllegianceCore.slnx` fails on master. NuGet audit raises NU1903 for
   Microsoft.Extensions.Validation 10.0.10 in three browser projects, and `Directory.Build.props` sets
   TreatWarningsAsErrors.
2. The build pins SDK 10.0.403 (CI, release and three Dockerfiles), which bundles the 10.0.14 runtime, and the
   Lobby image pins `aspnet:10.0.14`. Both are in the advisory's affected range, below 10.0.16.

External facts the claims rely on: the advisory names 10.0.16 as the first patched version, and Microsoft's .NET 10
release metadata lists CVE-2026-136568 as fixed in 10.0.16 (2026-12-08), shipped with SDK 10.0.405.

## question

Does PR #26 at the reviewed head remove every ASP.NET Core or .NET 10 runtime version below 10.0.16 from the
packages, SDK pins and container images this repository builds and ships, without breaking the build or the tests?

## claims

- C1. No project restores Microsoft.Extensions.Validation, Microsoft.AspNetCore.Components.Web,
  Components.WebAssembly or Components.WebAssembly.DevServer below 10.0.16, and the NU1903 errors are gone.
- C2. `src/Allegiance.ClientCore.Browser/Allegiance.ClientCore.Browser.csproj` references Components.WebAssembly and
  its DevServer at 10.0.16, and DevServer stays `PrivateAssets="all"`.
- C3. The direct Components.Web 10.0.16 reference in
  `src/Allegiance.ClientCore.Game.Browser/Allegiance.ClientCore.Game.Browser.csproj` overrides the 10.0.10 that
  nkast.Kni.Platform.Blazor.GL 4.3.9001 requests, without NU1605 and without mixed 10.0.10 and 10.0.16 assemblies.
- C4. Every SDK pin that builds shipped output names 10.0.405: `.github/workflows/ci.yml`, the three jobs in
  `.github/workflows/release.yml`, and the Browser, Lobby and Server Dockerfiles. SDK 10.0.405 bundles the 10.0.16
  runtime, so the Server's self-contained native AOT binary compiles in the 10.0.16 runtime packs.
- C5. The Lobby final image is `aspnet:10.0.16`. The Server final image stays `runtime-deps:10.0`, which carries no
  managed runtime.
- C6. The current setup documents (`README.md`, `QUICKSTART.md`, `docs/GUIDE.md`, `packaging/README.md`) name SDK
  10.0.405.
- C7. No machine path, host name or private email address enters a committed file, and the records change only
  `.hyperreview/` and `DAG.json`.

## inputDomain

- The restore graphs of the solution's projects on net10.0.
- CI build-and-test on Linux, and the release workflow's jobs.
- Docker builds of the Browser, Lobby and Server images.
- A developer following `README.md` with SDK 10.0.405.

## scope

in_scope:

- `src/Allegiance.ClientCore.Browser/Allegiance.ClientCore.Browser.csproj`
- `src/Allegiance.ClientCore.Game.Browser/Allegiance.ClientCore.Game.Browser.csproj`
- `.github/workflows/ci.yml`, `.github/workflows/release.yml`
- `src/Allegiance.ClientCore.Browser/Dockerfile`, `src/Allegiance.Lobby/Dockerfile`, `src/Allegiance.Server/Dockerfile`
- `README.md`, `QUICKSTART.md`, `docs/GUIDE.md`, `packaging/README.md`
- Records: `.hyperreview/`, `DAG.json`

out_of_scope:

- `tools/vizfight`: a developer tool that the release workflow does not build. Its final image `aspnet:10.0` floats
  to the patched runtime.
- Reports and design notes under `docs/` that record the SDK used at the time.
- ASP.NET Core packages the advisory does not name (Google authentication and MVC testing at 10.0.11).
- Live deployments, which this repository does not control.

## blockingRule

The blocking rule of the HyperReview review charter contract 0.2.0, section 9.3, with no stricter local rule.

## roundBudget

3 repair rounds (the contract default).

## charterAuthor

Port: provider anthropic, model claude-opus-5.5, family anthropic, effort not set by the session (Claude Code
default), harness Claude Code.

# PR #26: restore evidence for claims C1 to C5, SDK 10.0.404

Gathered by Port on 2026-12-11 for the recheck that chartered round 2 asked for. ragesaq chose this route in Port's
working session ("No, use 10.0.404"): no SDK 10.0.405 download, so the evidence uses the SDK already installed on
the author's Windows host. Data: [`pr26-restore-evidence-sdk10.0.404.json`](pr26-restore-evidence-sdk10.0.404.json),
sha256 `71dc209fa2a275b9036d00486088a0c71abaa80cab8224a351d6bfbf112d0cc6`.

## Method

Two clean clones, at head `f6c04ff55a449afe78d77392821155ee2e3b837c` (its source and build files equal round 2's `acc31c9a`) and at base
`f110c8fdb58787ec5b3fef5306aa3e9f7524db67` as the control. In each, with SDK `10.0.404`:

1. `dotnet restore AllegianceCore.slnx --force`, counting NU1903, NU1605, NU1608 and NU1603 in the output.
2. `dotnet restore src/Allegiance.ClientCore.Browser/Allegiance.ClientCore.Browser.csproj -r browser-wasm --force`.
3. `dotnet restore src/Allegiance.Server/Allegiance.Server.csproj -r linux-x64 -p:PublishAot=true --force`.
4. The solution restore again, then every `obj/project.assets.json` is read: the resolved version of each
   `Microsoft.AspNetCore.*`, `Microsoft.JSInterop*` and `Microsoft.Extensions.Validation` package per project and
   target, and the runtime packs each restore downloads.

A project fails the check when one of the four named packages resolves below 10.0.16, or when the Components
family (`Microsoft.AspNetCore.Components*`, `Microsoft.JSInterop`, `Microsoft.Extensions.Validation`) resolves to
more than one version in one target.

## Results

| | Head | Base (control) |
|---|---|---|
| Solution restore exit code | 0 | 1 |
| NU1903 / NU1605 lines | 0 / 0 | 3 / 0 |
| Named packages below 10.0.16, or mixed family versions | 0 | 12 |
| Browser `browser-wasm` runtime pack | Microsoft.NETCore.App.Runtime.Mono.browser-wasm [10.0.15, 10.0.15] | Microsoft.NETCore.App.Runtime.Mono.browser-wasm [10.0.15, 10.0.15] |
| Server `linux-x64` native AOT packs | Microsoft.AspNetCore.App.Runtime.linux-x64 [10.0.15, 10.0.15], Microsoft.NETCore.App.Runtime.NativeAOT.linux-x64 [10.0.15, 10.0.15], Microsoft.NETCore.App.Runtime.linux-x64 [10.0.15, 10.0.15], runtime.win-x64.Microsoft.DotNet.ILCompiler [10.0.15, 10.0.15] | same as head |

- **C1:** at head, the four named packages resolve to 10.0.16 in every project that has them: the Browser
  (`net10.0` and `net10.0/browser-wasm`), Game.Browser and its tests. No NU1903. The control finds 10.0.10 in 12
  places and three NU1903 lines, so the method detects the defect.
- **C2:** the Browser restores Components.WebAssembly and its DevServer at 10.0.16. The `PrivateAssets` setting is a
  project-file fact. Restore does not show it.
- **C3:** Game.Browser and its tests restore Components.Web at 10.0.16, as do Components, Forms, JSInterop and
  Validation. The family has one version per target, and there is no NU1605.
- **Outside the advisory's named packages:** Lobby and the tests keep Authentication.Google, Mvc.Testing and
  TestHost at 10.0.11, as the charter's out_of_scope says.

## What this does not show (C4 and C5)

- With SDK 10.0.404, every runtime pack is 10.0.15, at head and at base alike:
  - the WebAssembly runtime;
  - the Linux runtime packs, ASP.NET Core included;
  - the native AOT runtime and the ILCompiler.
- The Browser's SDK-implicit `Microsoft.AspNetCore.App.Internal.Assets` is also 10.0.15.
- This confirms the mechanism behind C4: the SDK pin, not a package reference, decides these packs. It does not
  show which packs SDK 10.0.405 selects.
- That 10.0.405 selects 10.0.16 rests on two things:
  - Microsoft's .NET 10 release metadata, which pairs SDK 10.0.405 with runtime 10.0.16;
  - CI build-and-test, which passed on SDK 10.0.405 at `acc31c9a`. It does not run these publish paths.
- No container image, native AOT binary or release package was built.
- C5's image tags (`aspnet:10.0.16`, `runtime-deps:10.0`) are Dockerfile facts. No image was pulled.

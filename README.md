# KTC-PharaohLands-BepInEx-Fix
Unofficial Cpp2IL compatibility fix for Kingdom Two Crowns – Pharaoh Lands
Kingdom Two Crowns – Pharaoh Lands BepInEx Fix
Unofficial compatibility patch for Kingdom Two Crowns following the Pharaoh Lands update.
Overview
The Pharaoh Lands update uses Unity `6000.3.8f1` and IL2CPP metadata version `39`.
BepInEx `6.0.0-be.793` recognizes this metadata version, but its Cpp2IL assembly generator can fail with a `NullReferenceException` in `Il2CppPropertyDefinition.get_RawPropertyType()`. This prevents IL2CPP interop assemblies from being generated and stops plugins from loading.
This patch modifies Cpp2IL to:
Skip property definitions that trigger a `NullReferenceException` during type signature generation.
Skip custom attribute copying for properties that were not generated.
The patch does not add metadata version 39 support itself; it relies on the support already present in the upstream Cpp2IL version.
Tested configuration
Component	Version / result
Operating system	Windows, x64
Game	Kingdom Two Crowns – Pharaoh Lands
Unity	6000.3.8f1
BepInEx	6.0.0-be.793 (commit `dbc82f0`)
Cpp2IL source	Commit `558ddd9`
Interop generation	139 DLLs generated successfully
BepInEx chainloader	Startup completed successfully
Stamina Bar	Working in-game
Overlay Map	Working in-game only with a separate compatibility patch
Tested on December 2, 2026. Other mods and game versions have not been comprehensively tested.
Source code and build instructions
These instructions are provided for source review and reproducibility. This repository does not provide end-user installation instructions or technical support.
Requirements
Git
.NET 9 SDK (tested with SDK `9.0.321`)
PowerShell
`PharaohLands-Fix.patch` from this repository
Build
Download `PharaohLands-Fix.patch` from this repository and place it in your current working directory. Then run:
```powershell
$patch = (Resolve-Path .\PharaohLands-Fix.patch).Path

git clone https://github.com/SamboyCoding/Cpp2IL.git Cpp2IL-Fix
cd Cpp2IL-Fix

git checkout 558ddd9

git apply --check "$patch"
git apply "$patch"

dotnet build .\Cpp2IL.Core\Cpp2IL.Core.csproj -c Release -f net6.0 -p:GeneratePackageOnBuild=false -o .\Build
```
Stop if any command fails. The patched assembly is generated at:
```text
Build/Cpp2IL.Core.dll
```
The original test build completed successfully with 38 compiler warnings and no errors. Only `Cpp2IL.Core.dll` was replaced in the tested BepInEx installation; the other BepInEx dependencies were left unchanged.
Limitations
This is an experimental compatibility workaround, not an official release of BepInEx or Cpp2IL. Skipping invalid property definitions may affect plugins that depend on those properties. Some older mods may require additional updates to work with Pharaoh Lands.
I am simply sharing the patched file and source changes with the community. No installation guide or ongoing technical support is provided. Back up your original files and use this patch at your own risk.
Credits and license
All credit for the original software goes to its respective developers and contributors:
Cpp2IL – Sam Byass and contributors
BepInEx – BepInEx contributors
KingdomMod – Abevol, for the earlier compatibility work that inspired this workaround.
The Cpp2IL source changes are distributed under the MIT license. The original Cpp2IL copyright notice and full license must be retained with redistributed copies of the patched assembly and source changes. See the upstream Cpp2IL source at commit 558ddd9 for the original license.
BepInEx and its dependencies remain subject to their own respective licenses. This patch is not affiliated with or endorsed by the developers of Kingdom Two Crowns, BepInEx or Cpp2IL.

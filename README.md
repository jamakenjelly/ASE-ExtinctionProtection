# ASE ExtinctionProtection

An ARK: Survival Evolved (ArkApi 3.56) server plugin that stops tamed creatures from damaging Extinction's
Orbital Supply Drop crates and shields, Element Walls and Element Nodes.

## What it does
- No tamed creature can damage an OSD, an Element Wall or an Element Node, during or after the defence, so players
  can't break them early with dinos.
- Gatherers listed in `AllowedDinoClasses` (Mantis, Doedicurus and Ankylosaurus variants by default) are still allowed,
  so harvesting element keeps working. Add any others your players use by their full Blueprint path.

## Commands (admin)
- `extinctionprotection.reload` (console) - reload `config.json`

## Install
1. Copy the files in the [`release`](release) folder into your server's `ShooterGame/Binaries/Win64/ArkApi/Plugins/ExtinctionProtection/` folder (create it if needed).
2. Start the server, or run `plugins.load ExtinctionProtection` in the console.

[`release/config-commented.jsonc`](release/config-commented.jsonc) explains every setting. It is documentation only; the plugin reads `config.json`.

## Build from source

1. Get the ARK Server API 3.56 (ArkApi) source. The plugin includes its headers and links `ArkApi.lib`.
2. Set the `ARK_API_ROOT` environment variable to that folder, or pass `-p:ArkApiRoot=<folder>` to MSBuild. The folder must contain `version\Core\Public\API\ARK\Ark.h`; the build stops with a message if it doesn't.
3. Open `source\ExtinctionProtection.vcxproj` in Visual Studio, or build it from a command prompt:
   ```
   msbuild ExtinctionProtection.vcxproj -p:Configuration=Release -p:Platform=x64
   ```
   The DLL is written to `source\build\out`.
4. Copy the DLL into the plugin folder with the files from `release`.

## Source code

The source code is kept private. This repo holds the release only.

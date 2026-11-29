# Changelog

## 1.0.9

### PBO Builder

- Local Server resolves `!Workshop` links to the actual Steam mod folders and checks Steam libraries directly if no linked mods are usable.
- Added a folder picker to the Workshop mods tab. Builder remembers the selected folder, and **Use Default** restores automatic detection.

## 1.0.8

### PBO Builder

- Added a Local Server window with a blue toolbar button. DayZ Diag is the default, with a custom launcher option. Builder can start, join, and stop the server. Optional post-build launch loads the new mod on both server and client.
- Local Server detects DayZ installations and supports custom missions. Official Chernarus, Livonia, Sakhal, and Nasdara missions are available from Bohemia Interactive. Each setup has its own mission copy, profiles, and server config, accessible from the Local Server window.
- The Workshop mod list detects mods in `!Workshop` and includes search, a selected-only filter, Select All, and Clear Selection. Local mods have their own tab.
- COT and VPP Admin Tools appear in the mod list when detected. Builder can grant admin access by SteamID64 and load Community Framework automatically when installed. The local VPP admin password prompt is disabled.
- Damaged cached builds are rebuilt after PBO and signature checks. Builder detects source changes during packing, preserves previous output if publishing fails, and waits for build cancellation before closing.

### Game Data Extractor

- Fixed a Scripts only cleanup bug that could remove existing `DZ` data when DayZ-Misc assets were enabled.
- Added Configs only, Textures only, Models only, and Materials only profiles. Extraction can also be limited to selected archives or folders.
- Update-only mode skips verified unchanged files and regenerates missing or edited output. Rescans can run manually or automatically when source archives change.
- The cleanup preview lists affected folders, file counts, and sizes. Extraction checks free space first and rolls back on failure or cancellation. Backups are retained if rollback fails.
- The progress display now shows transfer speed, elapsed time, and estimated time remaining. Exported logs include conversion failures.

### PBO Inspector

- Fixed the `config.bin` preview error. Inspector skips `texheaders.bin` during config conversion.
- PAA, PAC, PNG, TGA, and JPEG textures can open in TexView. Inspector detects the executable and supports manual selection.
- Text previews and diffs now have line numbers and use bundled JetBrains Mono.
- Extraction and CfgConvert run in the background, with cancellation and rollback. The Browse button works if drag and drop fails to initialize.

### Mod Relocator

- Scans, copies, and relocations can be cancelled. Restore Backup saves a copy of the current files before restoring older versions. Relocator skips linked paths and rolls back interrupted changes.

### Workshop Publisher

- Publisher checks file hashes before upload to catch changes made after preflight. Failed publishes save a transcript when logging is enabled.

### Tools Updater

- Downloads can be cancelled or retried. Updater rejects unrelated or conflicting checksums and verifies each download before replacing an existing installer.

## 1.0.7

- Added Nasdara road parts and HV3/VHV powerline source assets from DayZ-Misc, with correct virtual paths and updated extraction estimates.
- Made the DayZ subfolder in extracted script modules optional, disabled by default, and saved the setting.
- Fixed Binarize access-violation detection for decimal, signed, and hexadecimal exit codes, and removed false signing diagnoses caused by normal key/signature log messages.
- Limited the default Binarize config scan to DZ under Project root when present; explicit scan folders replace the default, invalid folders stop the build, and scope changes invalidate the build cache.
- Added the --binarize-addon-folders CLI option and updated the GUI's scan-folder guidance.

## 1.0.6

- Added optional DayZ 1.30 `fsShadowing=1` PBO header support to PBO Builder, with a profile-backed checkbox, CLI switches, and a tooltip explaining when to use it.
- Included PBO shadowing in build-cache validation and made post-pack verification fail if the prefix or requested header properties are missing or incorrect.
- Updated Game Data Extractor to merge `fsShadowing` archives with same-prefix archives at file level instead of discarding them; extraction logs report overlay and overridden-path counts.
- Excluded generated `.p3dcache` files from PBOs, including builds using older saved exclusion settings.
- Expanded Preflight reference checks and Mod Relocator text handling for DayZ 1.30 animation and Enfusion formats (`.agr`, `.agf`, `.asi`, `.ast`, `.asy`, `.ragdoll`, `.emat`); Preflight also recognizes `.anm` and `.xob` references.
- Added a Preflight warning that older navmesh data is incompatible with DayZ 1.30 and must be regenerated and tested for terrain releases.
- Displayed all PBO header properties in PBO Inspector's log.

## 1.0.5

- Added drag-and-drop ordering for PBO Builder profiles and Project Source and Build Output presets, while preserving existing saved order.
- New profile and preset lists use case-insensitive alphabetical order until manually reordered.
- Grouped installed tools under RaG DayZ Tools in the Windows Start Menu.

## 1.0.4

- Fixed Binarize summary severity parsing so identifiers containing words such as `failed` no longer create false errors.
- Replaced temporary staging paths in Binarize diagnostics with real addon source paths.
- Filtered valid empty `model.cfg` messages, related error cascades, and orphan `Warnings in` headers.
- Reclassified detailed-shadow messages as info and kept concrete geometry diagnostics visible as warnings.
- Added MLOD face-geometry matching so convex warnings caused by proxy triangles are suppressed without hiding non-proxy components.
- Changed INFO, WARNING, and ERROR source links to use the Windows default app, while P3D links open directly in DayZ Tools Object Builder.

## 1.0.3

- Added a Preflight option to disable referenced-file path checks while keeping structural and script validation active.

## 1.0.2

- Installer now lets users choose every optional tool, keeps the updater required, and offers unchecked desktop shortcuts for all installed tools.
- Added profile-backed mod package generation for `mod.cpp`, PAA branding, README copying, built-in or custom licenses, and one-shot semantic version bumps.
- Added preflight errors for duplicate attribute assignments within the same config class.
- Added preflight validation for missing `CfgSoundShaders` sample paths, missing sound files, and undefined sound shaders referenced by `CfgSoundSets`, including DayZ's extensionless sound sample syntax, required-addon-first shader lookup with project-drive fallback, and double-click source navigation using unambiguous absolute paths and line-aware editor support.
- Split exclusions into file-extension and recursive folder-name settings, with `source` and `temp` excluded as folders by default.
- Kept extension-excluded build inputs available during Binarize and CfgConvert while excluding them from the final PBO.
- Made excluded build-input changes invalidate the build cache.
- Added `--exclude-extensions` and `--exclude-folders` CLI options plus automatic migration of legacy exclusion settings.

## 1.0.0

- Promoted RaG DayZ Tools to its first stable release.
- Added the dedicated RaG Tools Updater and routed every tool's update button through it.
- Added RaG Game Data Extractor to the suite.
- Renamed the project and repository to RaG DayZ Tools.

## 0.9.3 Beta

- Added format-aware variable-length path rewriting for editable MLOD P3D files.
- Copy mode now copies and verifies every source file, including PAA textures, and reports copied file totals.
- Copy mode now works even when no path replacements are found.
- Reduced MLOD scan time through cached repeated-string processing.

## 0.9.2 Beta

- Added RaG Workshop Publisher, a standalone PBO Tools GUI for updating existing DayZ Workshop mods as their author or an authorized contributor.
- Added reusable publishing profiles, Workshop URL/ID parsing, optional preview selection, change notes, direct Workshop page access, and upload preflight.
- Added exact manifest preview, private signing-key and development-file exclusions, and last-moment manifest revalidation.
- Implemented publishing through a native C++17 Steamworks `ISteamUGC` bridge.
- Added signed-in desktop Steam status, SteamID64 display, DayZ license/context checks, query-by-ID validation, contributor item support, real byte/stage progress, and exact Steam result reporting.
- Proved contributor publishing end-to-end against a non-owned DayZ Workshop item with `SubmitItemUpdateResult_t = k_EResultOK`.
- No Steam username, password, Steam Guard, SteamCMD, VDF generation, console parsing, or upload cancellation controls are used.
- Added content-only metadata preservation plus opt-in title, description, tags, visibility, and preview changes.
- Added NDJSON communication, safe DayZ Tools Publisher context discovery, native bridge packaging, mockable Python backend, and Publisher regression tests.
- DayZ Tools is now required at runtime for its official installed DayZ App ID context; `steam_appid.txt` is never copied or redistributed.
- Enlarged the Workshop Publisher window, added vertical scrolling, and collapsed unused metadata fields so all controls remain reachable without forced maximization.
- Removed the preflight warning for optional missing `mod.cpp`.
- Workshop Publisher now reads the same shared version as PBO Builder.
- Added Workshop Publisher to standalone builds and RaG PBO Tools installer components.
- Fixed Mod Relocator corruption of MLOD P3D files by allowing binary string rewrites only when replacement byte length is identical; different-length binary paths are now previewed and left unchanged.

## 0.9.1 Beta

- Added RaG Mod Relocator, a standalone PBO Tools GUI for previewing and safely rewriting mod path references across configs, scripts, materials, and other text source files.
- Added automatic `$PBOPREFIX$` path detection, separator-aware replacement, ZIP backups, atomic writes, rollback, and binary-file warnings to Mod Relocator.
- Added nested prefix discovery, source-backed path inference, size-preserving binary string relocation, and compressed PBO entry rewriting to Mod Relocator.
- Reduced Mod Relocator scan time by ignoring textures, media, signatures, archives, executables, and other formats that cannot contain usable path references; added live scan progress and binary/PBO scan toggles.
- Redesigned Mod Relocator path selection with asynchronous config/script/material detection, an editable candidate dropdown, Explorer-based destination selection, and a current-to-new path mapping preview.
- Added optional copy mode that creates a new mod folder, copies the complete source tree, applies relocation only to the copy, and skips ZIP backup because the source remains untouched.
- Increased Mod Relocator's default and minimum window sizes for a larger preview and added graphite tooltips to path controls, options, action buttons, mapping cards, progress, and results.
- Changed Windows tool builds to self-contained application folders so bundled Tcl/Tk resources load reliably.

## 0.9.0 Beta

- Filtered routine Binarize preload, terrain, UV, component, and LOD warning noise while preserving actionable warnings and errors.

## 0.8.9 Beta

- Added named build profiles containing build settings, path presets, addon selections, and preflight options, with import and export support.
- Added `Build All Presets` to build every Project Source preset in the active profile sequentially.
- Added safe-point build cancellation through the `Stop` button.
- Added optional post-build launch of a configured local `.bat`, `.cmd`, or `.exe` server launcher after successful single or batch builds.
- Fixed batch launcher execution for Windows paths containing spaces and parentheses.
- Increased the default and minimum window sizes so all main controls remain visible.

## 0.8.8 Beta

- Added dedicated MLOD proxy parsing for paths stored as `proxy:\path\model.001`, resolving them to their actual `.p3d` targets.
- Missing or excluded MLOD proxy targets now fail preflight instead of being missed by the generic internal P3D reference scanner.
- Added mandatory build-time MLOD proxy validation so invalid proxy paths abort packing even when Preflight before build and Binarize are disabled.

## 0.8.7 Beta

- Added a headless Builder CLI with `build` and `preflight` commands, saved-setting defaults, option overrides, JSON output, log files, and automation-friendly exit codes.
- Added clickable Builder warning/error diagnostics that open resolved source files and use exact line navigation when Visual Studio Code is available.
- Renamed the `Binarize P3D` Builder option to `Binarize` because the pipeline also processes terrain WRP files.
- Added Inspector archive-wide filename and content search without extraction.
- Added direct PBO-to-PBO comparison using SHA-256 content hashes, sizes, packing methods, timestamps, filename case, and header properties.
- Added a dark side-by-side comparison viewer for readable files with aligned line numbers and added, changed, and removed highlighting.
- Added synchronized comparison scrolling from either pane scrollbar or the mouse wheel.
- Added previous/next changed-block navigation with wraparound and current-change highlighting.
- Sorted comparison files by Added, Changed, Removed, Metadata, then Unchanged, with alphabetical paths inside each group.
- Added direct binary-entry comparison details without extracting files.
- Moved large PBO comparison hashing to a background worker so the Inspector remains responsive.

## 0.8.6 Beta

- Installer now installs RaG PBO Inspector as an optional selected-by-default component.
- Switched app/build icon references to the smaller installer icon so Inno Setup can build successfully.

## 0.8.5 Beta

- Removed GitHub Actions workflows and the tracked test suite from the project.
- Removed release-publish test execution hooks.
- Added an Inno Setup installer for RaG PBO Builder and RaG PBO Inspector.
- Changed the Builder update button to download a SHA-256 verified installer from GitHub Releases and launch it directly.
- Switched release packaging to installer-only output with a checksum asset.
- Fixed temp directory safety validation so normal workspace paths containing a `DayZ` folder are no longer incorrectly blocked.
- Kept temp directory protection active for real game/tool install folders such as `steamapps\common\DayZ`, `steamapps\common\DayZ Tools`, Windows, and Program Files paths.
- Updated script reference preflight checks to ignore runtime format placeholders such as `%1.rvmat`, avoiding false missing-file errors for paths built with `string.Format`.
- Static asset references are still checked normally.

## 0.8.4 Beta

- Changed default PBO prefix handling so selected addon folders inside the configured Project root use their project-relative path when no explicit `$PBOPREFIX$` file exists.
- Packed a generated `$PBOPREFIX$` file into every PBO that has an effective prefix, matching the PBO header prefix and making extracted/modular workflows easier to inspect.
- Updated preflight prefix reporting to show the project-relative prefix the build will actually use.

## 0.8.3 Beta

- Ignored dynamically concatenated script asset path fragments during reference preflight checks, avoiding false errors for runtime-built paths such as `name + "_rvmatname.rvmat"`.
- Summarized TerrainBuilder layer RVMAT/source-texture `.png/.tga/.psd` warnings into one TerrainBuilder-focused warning instead of flooding logs with thousands of repeated entries.

## 0.8.2 Beta

- Added a manual Check for Update button that compares the installed version with the newest GitHub release, including beta prereleases.

## 0.8.1 Beta

- Cleaned per-addon output work folders after failed builds so `_rag_build_tmp` is not left behind.
- Improved DayZ Tools auto-detection by reading Steam library folders instead of only checking the default C-drive install path.
- Fixed external tool output decoding so Binarize/CfgConvert logs with non-standard Windows bytes no longer crash the Builder.
- Added build diagnostics that translate common Binarize, CfgConvert, WRP, signing, and path failures into likely causes and suggested fixes.

## 0.8.0 Beta

- Promoted the current Builder and Inspector release line to `0.8.0 Beta`.
- Added config include staging for `CfgConvert`, so excluded `.hpp` include files can still be used to build `config.bin` without being packed as source.
- Staged config `#include` files before Binarize as well, preventing terrain builds from failing when Binarize parses staged configs with excluded `.hpp` includes.
- Updated preflight reference scanning so config `#include` files are treated as build-time inputs instead of packed runtime references.
- Added terrain WRP Binarize output verification so suspicious tiny WRP files fail the build instead of being packed.
- Added configurable Binarize addon scan folders for terrain builds that need object/config folders outside the project root.
- Added `publish_release.ps1` to push the current version tag.
- Kept the `0.7.20 Beta` terrain `worldName` prefix handling and ODOL `.p3d` Binarize protection in this release.

## 0.7.20 Beta

- Added support for common project-relative terrain `worldName` paths, allowing layouts like `outpost\world\outpost.wrp` to imply the packed PBO prefix when no `$PBOPREFIX$` file exists.
- Skipped already-binarized ODOL `.p3d` files from Binarize input to avoid DayZ Tools access violations, then restored them unchanged before packing.
- Added a preflight warning for ODOL `.p3d` files so unpacked-from-PBO source trees are easier to audit before building.

## 0.7.19 Beta

- Added a scrollable Builder Options window so all settings remain reachable on smaller screens.
- Added one master preflight Script checks toggle covering modded-class inheritance, duplicate script classes, SetActions super-call warnings, and lightweight script sanity checks.
- Improved Inspector action layout by making Extract all the primary action and increasing the Inspector log area.
- Improved P3D info safety wording and added actions for viewing/extracting loose model.cfg/model.bin entries that already exist in the PBO.
- Centralized the app version in rag_version.py and added release readiness validation for version, changelog, release zip, and checksum contents.

## 0.7.18 Beta

- Split Builder helper, preflight, and build pipeline code into dedicated modules for safer maintenance.
- Added a preflight warning for DayZ script `modded class` declarations that incorrectly use `extends` or `:` to declare a base class.
- Rebuilt release packaging from the refactored source layout.

## 0.7.17 Beta

- Terrain `.wrp` files now trigger the Binarize step even when the addon contains no `.p3d` files.
- Binarize overlay now allows processed `.wrp` output so terrain worlds can be converted into the engine-ready format expected by DayZ.
- Post-pack WRP verification now compares packed WRP entries against the processed staging WRP and logs when Binarize changed the WRP from the original source.

## 0.7.16 Beta

- Improved config.cpp syntax error reporting so failed CfgConvert checks show the exact relative config path and the full source/staged path.
- Build-time CPP to BIN failures now identify which nested `config.cpp` failed instead of only reporting a generic CfgConvert failure.

## 0.7.15 Beta

- Fixed preflight scans reading references, `worldName`, terrain shapes, map image hints, and `#include` lines from commented-out config code.
- Fixed C-style comment handling so commented includes are not resolved into active validation content.
- Added post-pack WRP verification for terrain PBOs to confirm packed `.wrp` entries exist and match the staged source bytes.
- Added post-pack `worldName` to PBO-entry checks for terrain PBOs so obvious prefix/path mismatches are caught before publishing.

## 0.7.14 Beta

- Reduced false-positive terrain warnings for modular DayZ map PBO layouts such as separate `world`, `data`, `terrain`, `roads`, `nature`, `navmesh`, `city`, and `military` addons.
- Terrain structure checks now report classic-layout differences as info notes instead of warnings, while keeping real source/export packing risks as warnings.
- Broadened terrain layer folder detection beyond only `data\layers` and root `layers`.
- Improved modular config handling so nested `config.cpp` fragments are not treated as broken addon root configs unless they declare their own `CfgPatches`.
- Improved CfgMods selection so the preflight prefers the config that actually contains the best CfgMods/script-module definition instead of stopping on a weaker nested match.

## 0.7.13 Beta

- Fixed addon target detection for map projects so terrain source/export work folders such as `source`, `exports`, `terrainbuilder`, and `tb` are not offered as build targets.
- Addon discovery now uses the same exclude patterns as packing, keeping the visible build target list aligned with what the builder will actually pack.

## 0.7.12 Beta

- Added optional `Update PAA` build step using DayZ Tools `ImageToPAA.exe`.
- The builder can now convert missing or stale staged `.paa` files from newer `.png`/`.tga` source textures before Binarize and packing.
- Conversion writes only to the staging folder; source textures and source `.paa` files are not overwritten.
- Source `.png`/`.tga` fingerprints now participate in the build cache when `Update PAA` is enabled, so changed source textures trigger rebuilds.

## 0.7.11 Beta

- Added release packaging support with `package_release.ps1` for producing a GitHub Release zip containing both EXEs, docs, licence, changelog, and SHA256 checksums.
- Tightened preflight scope so the broad file/reference scan ignores files excluded from the packed PBO, preventing unrelated source files from blocking selected addon builds.

## 0.7.10 Beta

- Added `raP` detection for material-style files such as `.rvmat`, `.bisurf`, `.surface`, and `.mat`.
- `View selected` now derapifies rapified material files with `CfgConvert.exe` before showing them, so PboProject-packed `.rvmat` files preview as readable text.
- Extraction now converts rapified material files back to readable text in place when the conversion option and `CfgConvert.exe` are configured.

## 0.7.9 Beta

- Added BI LZSS `Cprs` decompression for compressed PBO entries, including PboProject-packed `.rvmat` files.
- Compressed entries can now be previewed and extracted in decompressed form instead of being treated as unsupported.
- Skipped `texHeaders.bin` during `.bin` to `.cpp` conversion because it is not a config bin and CfgConvert errors on it.

## 0.7.8 Beta

- Removed the misleading generated baked config hints/model.cfg output from P3D inspection.
- P3D inspection now focuses on defensible metadata only: format/version, ODOL resolution-array LODs, resources, proxies, RTMs, and related loose config entries when present.
- P3D reports now point users to Mikero DeP3d/ExtractModelCfg for real model.cfg recovery from supported ODOL versions.

## 0.7.7 Beta

- Reworked P3D LOD reporting to use the ODOL resolution array when it can be read safely instead of categorizing random embedded strings.
- Deprecated the earlier generated `model.cfg` experiment after it proved too noisy for real ODOL files.
- This version is superseded by 0.7.8, which removes the baked config-hints UI entirely.

## 0.7.6 Beta

- P3D info now groups exposed LOD markers into practical categories such as visual, geometry/collision, view, fire/hit, memory, shadow, and crew/cargo.
- Added an experimental baked-metadata model.cfg summary for selected `.p3d` files.
- This experiment is superseded by 0.7.8 because string-scanned ODOL metadata is not reliable enough to present as recovered config.

## 0.7.5 Beta

- Added best-effort P3D metadata inspection from `View selected` for `.p3d` entries.
- P3D info reports now show format/version, expected model.cfg class, related model.cfg/model.bin entries, exposed LOD markers, model.cfg/skeleton markers, textures, materials, proxies, RTMs, and likely named selections/bones.
- P3D inspection reads metadata only and does not debinarize ODOL models.

## 0.7.4 Beta

- Replaced the flat inspector contents list with an expandable folder tree.
- Added syntax highlighting for C/config-style preview files such as `.cpp`, `.c`, `.hpp`, `.rvmat`, `.sqf`, and converted `.bin` previews.
- Folder rows can now be selected for extraction; extracting a selected folder extracts all files underneath it.
- The inspector `.bin` conversion toggle now uses the same checkmark button style as the builder options.

## 0.7.3 Beta

- Replaced the redundant primary `Inspect` button with `View selected`.
- Added `Reload PBO` for manually typed paths or refreshing a PBO after it changes on disk.
- Pressing Enter in the PBO path field now reloads the PBO.

## 0.7.2 Beta

- Added Windows drag/drop support for dropping `.pbo` files directly into `RaG_PBO_Inspector.exe`.
- Fixed the inspector drag/drop hook to avoid hard-closing the EXE when a file is dropped.
- Switched inspector drag/drop to `tkinterdnd2` / `tkdnd` instead of a hand-rolled Win32 message hook.
- Added a built-in read-only text viewer for configs, scripts, RVMATs, and other text-like PBO entries.
- Double-clicking a PBO entry now opens the text viewer when the entry can be previewed.
- Added optional extracted `.bin` to `.cpp` conversion using DayZ Tools `CfgConvert.exe`.
- Inspector now saves the selected `CfgConvert.exe` path and conversion preference.
- `pbo_core.py` now reports extracted file paths so post-extract tooling can process them.

## 0.7.0 Beta

- Split PBO inspection/extraction into standalone `RaG_PBO_Inspector.exe`.
- Added shared `pbo_core.py` for PBO parsing and safe extraction.
- Added PBO header parsing with prefix, file count, size, timestamp, and packing method display.
- Added selected-file and full-archive extraction for stored/uncompressed PBO entries.
- Added safe extraction path checks to prevent absolute paths and parent-folder traversal.
- Removed inspector UI from the builder so `RaG_PBO_Builder.exe` stays focused on builds.
- Added a separate inspector PyInstaller build script.

## 0.6.10 Beta

- Improved config `#include` resolution across local, addon, prefix, and project-root paths.
- Improved preflight detection for included `CfgMods`, `CfgWorlds`, terrain `worldName`, and terrain road shape references.
- Made config collection respect excluded folders during preflight and post-conversion verification.
- Fixed temp cleanup log wording and small UI text issues.

## 0.6.9 Beta

- Added named Project Source and Build Output path presets.
- Added Preflight v2 with configurable DayZ-focused checks.
- Added terrain/WRP mapper checks and automatic preflight report export.

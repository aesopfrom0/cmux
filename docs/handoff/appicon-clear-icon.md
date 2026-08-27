# AppIcon: compile the layered icon (work in progress)

Status: pbxproj wiring done, actool-level verification done, Release build not run yet.
Branches: `fix/appicon-target-membership` (PR candidate, pbxproj only), `handoff/appicon-clear-icon` (same commit plus this note).
Upstream issues: manaflow-ai/cmux#8517, manaflow-ai/cmux#2873.

## Problem

macOS 26 icon appearance modes (Dark, Tinted, Clear) never apply to cmux. Two independent causes.

**1. The bundle ships no layered icon.** `AppIcon.icon` (Icon Composer, identical copy of `design/cmux.icon`) sits at the repo root but is only a `PBXFileReference` inside a group. There is no matching `PBXBuildFile`, so it belongs to no target's Resources phase, and the only compiled resource is `Assets.xcassets`. The app icon therefore comes from `Assets.xcassets/AppIcon.appiconset`, a legacy flat set of light and dark PNGs produced by `scripts/generate_dark_icon.py`. Confirmed against the shipped build 0.64.22:

```
assetutil --info /Applications/cmux.app/Contents/Resources/Assets.car
# AppIcon -> Icon Image x10, MultiSized Image x1, IconImageStack x0
```

Issue #8517 attributes the flattening to the Xcode toolchain. The shipped bundle reports `DTXcode = 2650` and `DTSDKName = macosx26.5`, so the toolchain is current and the cause is target membership.

**2. The running app overwrites the Dock icon.** `AppIconMode` (`Sources/cmuxApp.swift`) applies `AppIconLight` / `AppIconDark` bitmaps through `NSApplication.shared.applicationIconImage`, in all three modes: `light` and `dark` directly, `automatic` through `AppIconAppearanceObserver`. `CmuxDockTilePlugin` (`Sources/AppIconDockTilePlugin.swift`) keeps doing the same after the app quits, and calls `NSWorkspace.setIcon` on the app bundle when `AppBundleIconPersistencePolicy.shouldPersist` allows it. macOS only applies appearance treatment to the bundle's layered icon, never to a runtime-assigned `NSImage`. This is issue #2873 and it is out of scope for this branch.

## What this branch changes

Three lines in `cmux.xcodeproj/project.pbxproj`:

- `IC000002` file reference type: `folder` to `folder.iconcomposer.icon`
- new `IC000003` `PBXBuildFile` pointing at `IC000002`
- `IC000003` added to `A5001102`, the `cmux` target Resources phase

`folder.iconcomposer.icon` is the type string Xcode writes for `.icon` files; project files in Maccy, AltStore, iTerm2 and hiddify-app use it. `scripts/normalize-pbxproj.py` and `scripts/check-pbxproj.sh` both pass.

## Evidence collected so far

Asset compilation in isolation, without building the app:

```
xcrun actool --compile /tmp/ic_base --platform macosx --minimum-deployment-target 14.0 \
  --app-icon AppIcon --output-partial-info-plist /tmp/ic_base/partial.plist Assets.xcassets

xcrun actool --compile /tmp/ic_with --platform macosx --minimum-deployment-target 14.0 \
  --app-icon AppIcon --output-partial-info-plist /tmp/ic_with/partial.plist AppIcon.icon Assets.xcassets
```

`AppIcon` entries in the resulting `Assets.car`:

| asset type | baseline (today's release) | with `AppIcon.icon` |
|---|---|---|
| `IconImageStack` | 0 | 3 |
| `IconGroup` | 0 | 3 |
| `Named Gradient` | 0 | 2 |
| `Color` | 0 | 5 |
| `Icon Image` | 10 | 7 |
| `MultiSized Image` | 1 | 1 |

Three appearance stacks appear, which is what the system needs for Dark, Tinted and Clear.

Other findings from the same run:

- actool emits no diagnostic about the name collision between `AppIcon.icon` and `Assets.xcassets/AppIcon.appiconset`. Both compile, `AppIcon` resolves to the layered icon, and the appiconset still contributes flat sizes.
- The `--output-partial-info-plist` output is identical in both runs, so no `Info.plist` change is needed.
- `AppIcon.icns` is still emitted and its contents change (43640 to 44796 bytes). Extracted both with `iconutil --convert iconset`: same chevron, marginally different background gradient. Pre-26 systems keep an equivalent flat icon.

`sudo xcodebuild -runFirstLaunch` was required before `actool` would run at all on a fresh Xcode 26.6 install; without it every invocation fails with `ibtoold failed IDE initialization`.

## Remaining work

1. Build Release and confirm the wiring feeds actool. Debug sets `ASSETCATALOG_COMPILER_APPICON_NAME = "AppIcon-Debug"` and does not exercise this change, so use `scripts/reloadp.sh`, not `scripts/reload.sh`.
2. Check the built bundle: `assetutil --info "<app>/Contents/Resources/Assets.car" | grep -c IconImageStack` should be non-zero.
3. Set System Settings > Appearance > app icon style to Clear and capture the Dock both while cmux runs and after it quits. While it runs the icon stays full colour because of cause 2; that screenshot is the argument for the follow-up.
4. Open the PR from `fix/appicon-target-membership`, then comment the target-membership finding on #8517 and #2873 with a link. Post the PR first: three maintainers self-merge roughly twenty PRs a day, so an issue comment alone invites someone else to land the fix.

## Resume on the other Mac

```
git clone --filter=blob:none https://github.com/manaflow-ai/cmux.git
cd cmux
git remote add fork git@github-personal:aesopfrom0/cmux.git
git fetch fork
git switch -c handoff/appicon-clear-icon fork/handoff/appicon-clear-icon
git config user.name "Aesop"
git config user.email "72098049+aesopfrom0@users.noreply.github.com"

sudo xcodebuild -runFirstLaunch          # once per Xcode install
git submodule update --init --recursive  # ghostty, homebrew-cmux, vendor/bonsplit
scripts/setup.sh                         # needs rustup; downloads prebuilt GhosttyKit
scripts/reloadp.sh                       # Release build
```

The prebuilt GhosttyKit for the pinned ghostty commit `5045df3f2072` is listed in `scripts/ghosttykit-checksums.txt`, so `scripts/ensure-ghosttykit.sh` downloads it and zig is not needed.

## Follow-up shape for #2873

Add a `system` case to `AppIconMode`, make it the default, and skip `setApplicationIconImage` entirely in that mode so the system treatment survives. `light` and `dark` stay as explicit overrides that forfeit the glass appearance. The Dock badge work that motivates the override should move to `NSApp.dockTile.badgeLabel` or `dockTile.contentView`. Touching four places: the app target, the dock tile plugin target, `Packages/macOS/CmuxSettings` plus `CmuxSettingsUI`, and `Resources/Localizable.xcstrings`. `cmuxTests/AppIconAppearanceObserverTests.swift` already counts `setApplicationIconImage` calls, so the regression test is cheap. PR #10849 (custom app icon images) extends the same override path, so reconcile with it first.

## Before opening the PR

`CONTRIBUTING.md` asks contributors to license contributions under GPL-3.0-or-later and, separately, to grant Manaflow, Inc. a perpetual irrevocable right to relicense them, including under a commercial licence.

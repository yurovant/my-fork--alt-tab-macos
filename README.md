# AltTab (personal fork)

Brings the power of Windows Alt-Tab to macOS.

Fork of [lwouis/alt-tab-macos](https://github.com/lwouis/alt-tab-macos), based on upstream **v11.12.0**.

For personal use, not distributed.

## Differences from upstream

Every fork edit to upstream files is explained by a `fork:` comment, next to it or at the top of the same function. To list them, run:

```sh
grep -rn "fork:" src config scripts ai .gitignore
```

| Area                                                                                                 | Upstream                  | This fork                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Pro features: shortcuts 2–9, search, App Icons and Titles styles, Auto size, "Search" release action | Paid after a 14-day trial | Always unlocked                                                                                                                              |
| Pro UI: trial prompts, "Get Pro", "My Account", Pro badges, Settings upgrade button                  | Shown                     | Hidden                                                                                                                                       |
| Network: update checks, license server, feedback form (alt-tab.app)                                  | On                        | Off. The updater never starts, the license client is offline, and "Check for updates", "About" and "Send feedback" are removed from the menu |
| Languages                                                                                            | 21                        | English only, set in `config/base.xcconfig`                                                                                                  |
| Screen Recording                                                                                     | Asked during setup        | Skipped by default, with no menu-bar reminder while skipped                                                                                  |
| "Hide app badges", "Align windows" settings                                                          | Removed                   | Restored from v10                                                                                                                            |
| Space number labels                                                                                  | Hidden by default         | Shown by default, as in v10                                                                                                                  |
| Lock search                                                                                          | Removed                   | Not restored, see below                                                                                                                      |
| Release signing                                                                                      | Developer ID, notarized   | Local self-signed certificate, not notarized, set in `config/release.xcconfig`                                                               |

### Lock search (removed upstream, not restored)

v10 had a third search state. While searching, **Space** locked the results: typing stopped, and the single-key shortcuts acted on the filtered windows. Those are `W` close, `M` minimize, `F` fullscreen, `Q` quit, `H` hide. Space again resumed typing, so a search query could not contain a space.

Upstream removed it in commit `47fd455a`. Now, while searching:

- Letters and Space always type into the search field.
- Esc, Return and the arrow keys work as before.
- To use a single-key shortcut, also hold the switcher's hold key (`⌥` by default). For example, `⌥W` closes the selected window.

It is not restored because doing so would change search code that upstream keeps editing, causing conflicts on every update.

## Prerequisites

Do these once per Mac, in order.

1. macOS 12 or later, with the full Xcode app installed from the App Store or [developer.apple.com](https://developer.apple.com/xcode/). The Command Line Tools alone are not enough. This fork is built with Xcode 27.3.

2. Point the Command Line Tools at Xcode. Check the active developer directory:

```sh
xcode-select -p
```

It must print `/Applications/Xcode.app/Contents/Developer`. If it prints `/Library/Developer/CommandLineTools`, or fails, switch it to Xcode:

```sh
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```

If Xcode is not in `/Applications`, or has a different name such as `Xcode-beta.app`, use its actual path.

3. Accept the Xcode license and install Xcode's additional components:

```sh
sudo xcodebuild -license accept
```

```sh
sudo xcodebuild -runFirstLaunch
```

Repeat this step **after every Xcode update**. Otherwise the build log fills with `CoreSimulator is out of date` and `DVTCoreDeviceCore` errors.

To check it worked, run `xcodebuild -version`. It should print the Xcode version with no license prompt. If it says _requires Xcode, but active developer directory … is a command line tools instance_, do step 2 again.

4. Python 3 on `PATH`. The build uses it to check the illustrations:

```sh
python3 --version
```

5. Git must not convert line endings. Converting them changes the bytes of the prebuilt, Apple-signed Sparkle `Updater.app` and breaks its signature.

```sh
git config --global core.autocrlf false
```

## Building from source

Run every command from the repository root.

1. Check that no tracked file has CRLF line endings. This must print `0`:

```sh
git ls-files --eol | awk '$1=="i/lf" && $2=="w/crlf"' | wc -l
```

If it prints more, see [Troubleshooting](#troubleshooting).

2. Clean up generated and downloaded files. This deletes `DerivedData`, which otherwise keeps stale build output across branch switches and failed builds.

```sh
scripts/cleanup_generated_and_downloaded.sh
```

3. Create the local code-signing certificate. Do this only when the check below finds no `Local Self-Signed` identity. A certificate lasts 10 years. macOS asks for your password.

```sh
security find-identity -v -p codesigning | grep "Local Self-Signed"
```

```sh
scripts/codesign/setup_local.sh
```

Run it only once: every run adds another identity with the same name. Step 2 removes the `codesign.*` files this step leaves in the repository root.

Keep exactly one `Local Self-Signed` identity. If the check lists more, delete the extras in Keychain Access (login keychain, My Certificates). Every new certificate changes the app's signature, and then you must grant Accessibility again (see [Permissions](#permissions)).

4. Build the Release version:

```sh
python3 scripts/assets/compile_illustrations.py --check
```

```sh
xcodebuild -project alt-tab-macos.xcodeproj -scheme Release -configuration Release -derivedDataPath DerivedData
```

It must end with `** BUILD SUCCEEDED **`. `xcodebuild`'s summary line, such as `SwiftCompile normal arm64 … (5 failures)`, does not name the cause. To see the real errors, run:

```sh
xcodebuild -project alt-tab-macos.xcodeproj -scheme Release -configuration Release -derivedDataPath DerivedData 2>&1 | grep -E "error:|BUILD"
```

Use Release day to day. `bash ai/build.sh` builds Debug, which is for development only: it opens a QA panel at every launch, and its test scenarios can fake an expired trial and show "Get Pro" prompts until the app quits.

5. Check the signature. This must print nothing:

```sh
codesign --verify --deep --strict DerivedData/Build/Products/Release/AltTab.app
```

6. Quit every running AltTab, replace the copy in `/Applications` with the new build, then launch it:

```sh
pkill -x AltTab
```

```sh
rm -rf /Applications/AltTab.app
```

```sh
cp -R DerivedData/Build/Products/Release/AltTab.app /Applications/
```

```sh
open /Applications/AltTab.app
```

Run only this copy. Every AltTab build, the official app included, uses the bundle ID `com.lwouis.alt-tab-macos`, so all copies share the same settings and the same Accessibility permission. Two copies signed with different certificates make the permission prompt keep coming back (see [Permissions](#permissions)).

7. Run the unit tests:

```sh
bash ai/test.sh
```

### Permissions

AltTab needs Accessibility to switch windows, so the "AltTab requires some permissions" window stays open until it has it. It can't be turned off. Screen Recording is optional and skipped by default.

macOS ties the Accessibility permission to the bundle ID **and** the signing certificate. The prompt keeps coming back after you grant it when:

- Another copy of AltTab, signed with a different certificate, is running or was granted permission last. For example an older build in `/Applications`, the DerivedData build, or the official app.
- The app was rebuilt with a new `Local Self-Signed` certificate.

List the running and installed copies:

```sh
pgrep -fl AltTab.app
```

```sh
mdfind "kMDItemCFBundleIdentifier == 'com.lwouis.alt-tab-macos'"
```

Check which certificate signed a copy. The `certificate leaf` hash must be the same for the copy you run every time:

```sh
codesign -dr - /Applications/AltTab.app
```

To fix it, keep only the `/Applications` copy (build step 6), then reset the permission, relaunch, and grant it when asked:

```sh
pkill -x AltTab
```

```sh
tccutil reset Accessibility com.lwouis.alt-tab-macos
```

```sh
tccutil reset ScreenCapture com.lwouis.alt-tab-macos # only if you use Screen Recording
```

```sh
open /Applications/AltTab.app
```

### Debug build and QA panel

The Debug build is for development. Build it, then quit the Release app and launch Debug in its place:

```sh
bash ai/build.sh
pkill -x AltTab
open DerivedData/Build/Products/Debug/AltTab.app
```

Debug adds a QA panel, with test controls for the trial journey, Pro prompts and the clock. Release compiles all of it out.

- It opens at every launch. After closing it, middle-click the AltTab menu-bar icon to show or hide it again.
- It does not open when the app is launched with `--qa-no-menu` or `--qa-lifecycle-session=<UUID>`.
- Debug and Release share the bundle ID, so they share settings and permissions. Run only one at a time.

The trial scenarios fake a trial day in memory. That overrides the fork's Pro unlock, so trial prompts and "Get Pro" windows come back, with made-up usage numbers such as "Extra shortcut uses during your trial: 12".

- Quitting the app clears the faked trial. "Reset trial state and clock" in the panel does not: it only resets the prompt flags and the clock.
- The scenarios also write `proTransition.*` flags to the `com.lwouis.alt-tab-macos.license` defaults. They are harmless, since the fork always reports Pro, and the panel's reset clears them.

Debug is signed with the same certificate, so switching between Debug and Release keeps the permission. If the prompt comes back anyway, see [Permissions](#permissions).

To go back to the Release app:

```sh
pkill -x AltTab
open /Applications/AltTab.app
```

### Settings backup

```sh
defaults export com.lwouis.alt-tab-macos ~/alttab-prefs-backup.plist # back up
defaults import com.lwouis.alt-tab-macos ~/alttab-prefs-backup.plist # restore; quit AltTab first
```

## Troubleshooting

| Symptom                                                                                                              | Cause                                                                                  | Fix                                                                                                                                                                     |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SwiftCompile … (N failures)`, with `error:` lines in fork-edited files such as `Menubar.swift` or `TilesView.swift` | A fork edit still calls upstream code that the new upstream version changed or removed | Run the `grep -E "error:"` command from build step 4. Rewrite the `fork:` edit against the current upstream code. See [Updating from upstream](#updating-from-upstream) |
| `Updater.app: invalid Info.plist (plist or signature have been modified)`                                            | Git checked files out with CRLF line endings                                           | See [Fixing CRLF line endings](#fixing-crlf-line-endings)                                                                                                               |
| `CodeSign … invalid or unsupported format for signature`, or a `*.cstemp` file named in the error                    | A previous build failed partway through and left a partly signed file                  | Clean (build step 2), then build again                                                                                                                                  |
| `CoreSimulator is out of date`, `DVTCoreDeviceCore` errors                                                           | Xcode was updated without installing its components                                    | Prerequisites step 3                                                                                                                                                    |
| `Command CodeSign failed`, with no `Local Self-Signed` identity                                                      | No local certificate                                                                   | Build step 3                                                                                                                                                            |
| "AltTab requires some permissions" keeps coming back after granting Accessibility                                  | Another AltTab copy signed with a different certificate, or a new certificate           | See [Permissions](#permissions)                                                                                                                                         |

### Fixing CRLF line endings

Set `core.autocrlf` to `false` (Prerequisites step 5). Then check out every affected file again, with no uncommitted changes in it. Git skips files it considers unchanged, so delete each file first:

```sh
git ls-files --eol | awk '$1=="i/lf" && $2=="w/crlf"{print $NF}' > /tmp/crlf-files.txt
while read -r f; do rm -f "$f" && git checkout -- "$f"; done < /tmp/crlf-files.txt
```

Then repeat build step 1. It must print `0`.

## Updating from upstream

Each upstream release gets a new fork branch, `my-fork--from-tag-<tag>`, made from the previous fork branch.

1. Fetch the latest upstream release:

```sh
git remote add upstream https://github.com/lwouis/alt-tab-macos.git # once per clone
git fetch upstream --tags
git tag --sort=-v:refname | head -3
```

2. Create the new branch from the previous fork branch, then squash-merge the new tag. For example, for `v11.12.0`:

```sh
git switch -c my-fork--from-tag-v11.12.0 my-fork--from-tag-v11.10.1
git merge --squash v11.12.0
```

3. Resolve each conflict, starting from upstream's side, then re-apply the `fork:` edit on top of it. Don't keep the fork's side as it is: it can still call functions or use signatures that upstream has since changed, and then the build fails.

4. Set `CURRENT_PROJECT_VERSION` in `config/base.xcconfig` to the new tag. Without it, the app crashes at launch. Update the version at the top of this README too.

5. Build, check the signature, launch the app and run the tests: build steps 1–7. Passing the build and tests is not enough. Always launch the app as well.

6. Commit the squash merge.

## Licence

GPL-3.0, see [LICENCE.md](LICENCE.md).

# Phases

Twinbar is built in phases. Each phase ends with working, tested code on
`main` and a line in [CHANGELOG.md](../CHANGELOG.md).

| Phase | What you get | Status |
|---|---|---|
| 1 | Core command line: profiles with their own sign-in, from the Start menu | Done (0.1.0) |
| 2 | Own icon and own taskbar button | Done (0.2.0) |
| 3 | Change and repair profiles; light/dark; Microsoft Store apps | Done (0.3.0) |
| 4 | The Twinbar app: windows and forms, no terminal needed | Done (0.4.0) |
| 5 | CI, signed releases, Scoop, docs | Done (0.5.0, the first release) |
| 6 | Updates from inside Twinbar; finding the proxy on this computer | Done (0.7.0) |
| 7 | An icon in the notification area, starting with Windows, and a jump list | Done (0.8.0) |
| 8 | Storage and cache, advanced options, backup and restore | Done (0.9.0) |

## Phase 1: core command line

Goal: a second, separately signed-in copy of an Electron app, started from its
own Start menu entry, without touching the original app.

- `twinbar new -App <exe | install folder | Start menu shortcut> -Name <name>`
  finds the app, makes a data folder for the profile and adds
  "&lt;App&gt; &lt;Name&gt;" to the Start menu. The shortcut starts the app with
  `--user-data-dir=<data folder>`.
- Works with normal installs (Program Files, `%LOCALAPPDATA%\Programs`) and with
  Squirrel per-user installs (Slack, Discord, Postman...). For Squirrel apps the
  shortcut goes through the launcher in the install root, so app updates are
  followed automatically.
- Each profile's shortcut carries its own AppUserModelID (`Twinbar.<app>.<name>`),
  the groundwork for phase 2.
- `list [-Json]`, `open`, `remove [-DeleteData]`. Removing moves things to the
  Recycle Bin, keeps the sign-in unless `-DeleteData` is given, and only ever
  deletes a data folder that carries this profile's Twinbar marker.
- Tests: `tests/smoke.ps1` runs static checks, unit checks and end-to-end
  checks against a fake Electron app, and optionally against a real app.

Done when: the tests pass and a real app opens signed out from its new
Start menu entry while the original keeps its sign-in.

## Phase 2: own icon and own taskbar button

- Recoloured icon and/or a letter badge (`-Color`, `-Badge`, `-Style`), drawn
  with System.Drawing into a multi-size `.ico` (16 to 256 pixels) kept with the
  profile. Below 24 pixels the badge is a plain dot.
- A separate taskbar button, through a launcher (see below).

What was measured first, reading each taskbar button's AppUserModelID through
UI Automation, with Bruno 4.3 and Postman 12.33:

| How the profile was started | Taskbar button |
|---|---|
| From a shortcut that has the profile's ID | The app's own (`com.usebruno.bruno`, `com.squirrel.Postman.Postman`) |
| With the profile's ID passed in the start-up information | The app's own |
| Then the profile's ID set on its windows from another process | **Its own**, straight away, no hide/show needed |

So the apps' own process-wide ID wins over anything given at start-up, and an
ID on the window wins over that. The profile's shortcut now starts
`twinbar-launcher.exe <profile id>`: a small C# program whose source is inside
`twinbar.ps1` and which is compiled on the user's computer. It starts the app
with the profile's data folder, finds the app's main process (our executable,
our `--user-data-dir`, no `--type=`, not Squirrel's launcher), and puts the
profile's relaunch name, command and icon and then its ID on every top-level
window of that process. It catches new windows with a WinEvent hook on that
process plus a check every 0.4 s, gives the app 2 minutes to start and
10 seconds to come back after it quits (apps restart to finish updates), and
lets only one launcher look after a profile at a time (a named mutex).

Done: the tests check the window's ID and the taskbar button (fake app, Bruno
and Postman); a screenshot of Bruno's button shows the recoloured, badged icon.
Not checked by hand yet: pinning the button and starting the profile from the
pin (the relaunch command and icon are set for it).

## Phase 3: change and repair profiles, more apps

- `change PROFILE` (colour, badge, style, appearance; the name and data folder
  stay). Icon files are named after their look (`<id>-<hash>.ico`) so Windows'
  icon cache can't show the old one, and taskbar pins with the profile's ID
  are pointed at the new icon.
- `rebuild PROFILE [-App APP]` and `rebuild -All`: the shortcut, icon, pins,
  launcher and record again, from the record. Follows Squirrel updates, moves
  a profile to the app's new place (only the same app: the id comes from the
  exe's name), and brings 0.1.0 and 0.2.0 profiles up to date.
- `doctor [PROFILE]`: app, shortcut, icon, data folder, launcher, taskbar
  button (through UI Automation) and the last log lines, each with what to run
  to fix it. Fails (exit code 1) when it finds a problem.
- `-Appearance system|light|dark`: the same Chromium switches DoppelDock uses,
  `--blink-settings=preferredColorScheme=1` and `--force-dark-mode`.
- The launcher gives the app's windows the profile's icon too (`WM_SETICON`,
  sized for each window's DPI), checked again every 0.4 s.
- Microsoft Store (MSIX) apps. Measured with Claude 6.28 first:
  `IApplicationActivationManager::ActivateApplication("<family>!<app>", args)`
  starts a second copy with the arguments, like any desktop app; its window
  joins the package's taskbar button, and the window property moves it to its
  own, as for other apps. Claude's package has file-system write virtualization
  on, so what it writes under AppData lands in the package's `LocalCache`;
  Store profiles therefore keep their data in `%USERPROFILE%\Twinbar`, and
  `new` refuses a `-DataDir` under AppData for them. Apps are found by package
  name (`-App Claude`), app id, exe under WindowsApps, or execution alias, from
  each package's `AppxManifest.xml`.

Done: 212 checks with the fake app (227 with a real one), and Bruno, Postman and
Claude each opened through their profiles with their own taskbar button, and
closed again without touching the copy already open. Checked on a real Bruno
window: title bar and Alt+Tab icons in the profile's colour.

Still not checked by hand: pinning a profile's button and opening it from the
pin.

## Phase 4: the Twinbar app

- The window, in WinForms, built in code inside `twinbar.ps1`: the profiles
  with icons and status (refreshed every 4 s); New and Edit with a live
  preview (`IconMaker.Preview`), colour swatches and any custom colour, the
  colour following the name as on the command line until picked by hand;
  Open; Remove, asking about the sign-in; Repair, asking where a moved app
  went; Check all (`doctor`). Every button calls the same `Invoke-*` function
  as the command line. Sized for the screen's DPI.
- `Twinbar.exe`: a small C# host, compiled by `install` like the launcher, that
  runs `twinbar.ps1 gui` in a PowerShell runspace, so there's no console. It
  sets its own AppUserModelID (`Twinbar.App`, matching its Start menu entry),
  is DPI-aware, opens only once (a second start brings the window forward) and
  has Twinbar's own icon (two overlapping windows, drawn like the profile icons).
- `install [-Dir] [-AddToPath]` / `uninstall`: `%LOCALAPPDATA%\Programs\Twinbar`
  by default, no admin rights; the user PATH entry is added and removed only if
  asked, with a settings-changed broadcast so new terminals see it. Uninstall
  leaves the profiles working (their launcher lives in `%APPDATA%\Twinbar`).
- `apps [-Json]`: Electron apps from the Start menu (a cheap look at each
  shortcut's folder first) and from the Store packages' manifests. Found 10 on
  the development machine, including Cursor, pgAdmin and two Store apps.

Measured: normal start of the window 1.5 s; the very first start of a freshly
compiled `Twinbar.exe` took over 20 s, most likely Windows checking the new
program. Windows PowerShell's UI Automation client sees the window's controls
only as plain panes, so the tests read the list's row count with
`LVM_GETITEMCOUNT` instead.

Done: 276 checks (289 with a real app), including the dialogs filled in and
submitted, and the installed `Twinbar.exe` opening, listing, staying single and
closing.

## Phase 5: CI, releases and docs

- CI (`.github/workflows/ci.yml`): the tests with PSScriptAnalyzer 1.25.0
  (`PSScriptAnalyzerSettings.psd1`) on `windows-latest`, for every push and
  pull request. A failed check also becomes an error annotation on the run.
- Release (`.github/workflows/release.yml`): on every push to `main`, a quick
  job reads `$script:TwinbarVersion`; if `v<version>` has no tag yet, a Windows
  job runs the tests, builds the files with `tools/make-release.ps1` (zip, Scoop
  manifest, `SHA256SUMS`, notes from the CHANGELOG section), records signed
  build provenance for the zip and manifest, and creates the tag and the
  release. Releasing is: raise the version, add its CHANGELOG section, push.
- Actions pinned to commit hashes (checkout v7.0.1, attest-build-provenance
  v4.2.2), the least permissions per job, `persist-credentials: false`;
  Dependabot keeps them current, waiting 14 days for new releases.
- CONTRIBUTING.md, SECURITY.md, and the README's download section and badges.

Added after 0.5.0 (0.5.1): a Windows installer, `Twinbar-Setup-<version>.exe`,
built with Inno Setup 6 (on GitHub's Windows runners already). It installs per
user with no admin rights, copies the files and then runs `twinbar install` in
that folder, so `Twinbar.exe` is still compiled on the user's computer; it adds
an uninstall entry to Settings > Apps (which runs `twinbar uninstall`), offers
the PATH option, waits for an open Twinbar window to close (`AppMutex`), and
after an upgrade runs `rebuild -All`. CI and Release test it on a clean
machine: silent install, the window, the installed `twinbar.cmd`, silent
uninstall. Not code-signed: a certificate costs money, so for now Windows
SmartScreen asks once ("More info", "Run anyway"). A double-click on
`twinbar.cmd` now opens the window too.

Added in 0.6.0: a proxy per profile (`-Proxy`, the window's Proxy field) and
`twinbar ip` / Check IP. The proxy is passed as Chromium switches, strict so it
doubles as a kill switch for the app's web traffic: `--proxy-server` (no fallback
to direct), `--host-resolver-rules=MAP * ~NOTFOUND , EXCLUDE <proxy> , EXCLUDE
localhost` (no local DNS) and `--force-webrtc-ip-handling-policy=disable_non_proxied_udp`;
plus `HTTPS_PROXY`/`HTTP_PROXY`/`ALL_PROXY` from the launcher where Windows allows
it (not for Store apps). The IP check uses its own small client (SOCKS5 with the
name, or HTTP CONNECT, then TLS) so it goes the same way as the profile. Measured
with a logging SOCKS5 proxy and every TCP connection of the app for 30 s:
Postman all through it, nothing around it, nothing out with the proxy down;
Bruno's web traffic through it, but one connection from its Node.js main process
goes around it (and out, with the proxy down); Claude (Store) doesn't start with
the DNS rule, so Store apps go without it, and then all through it, nothing
around it, nothing out with the proxy down. Also measured, for a slow Claude
profile: Twinbar's launcher used 0.5% of one core; the second Claude itself
collides with the first over its global shortcut, its service and shared folders.

Left out, on purpose: winget. Its manifests live in Microsoft's
`winget-pkgs` repository, so publishing there means a pull request there from
the owner's account; the zip and its hash are what it would need.
The tests against Electron from npm were left out too: the tests use a fake
Electron app, plus the real installed apps when run by hand.

## Phase 6: updates, and finding the proxy (0.7.0)

- The window checks GitHub's API for the newest release once a day while it's
  open (a setting under More...), shows Twinbar's version at the bottom right,
  and turns it into an "Update to x.y.z" link when there's a newer one, asking
  once per version with what's new. Update now downloads the release's
  `SHA256SUMS` and installer (only from this repository's release downloads),
  checks the SHA-256, and hands over to a hidden PowerShell that waits for
  Twinbar to close, runs the installer with `/SILENT` and opens Twinbar again.
  The network work runs as .NET tasks that a WinForms timer looks at, so the
  window doesn't wait and no script runs off the window's thread.
- `twinbar update [-Check]` does the same from a terminal and waits for the
  installer. A Twinbar from Scoop is pointed at `scoop update`; one installed
  from the zip gets the installer's window.
- `twinbar proxies` and Find... next to Proxy: the usual ports of v2rayN, Clash,
  Clash Verge, NekoRay, sing-box, Hiddify, Shadowsocks and Tor, plus Windows'
  proxy setting, each tried at once as HTTP (CONNECT) and SOCKS5 and asked to
  connect to the IP check service: works, can't get out, or wants a password.
- Tests: a local stand-in for GitHub (the API answer, `SHA256SUMS`, a redirect
  to the file like GitHub's CDN) and a fake installer that writes down how it
  was started; a matching download is installed quietly, a mismatched one or
  one from another server is refused and deleted.

## Phase 7: notification area and jump list (0.8.0)

- A `NotifyIcon` while Twinbar runs: click for the window; its menu is built
  each time it opens, with the profiles (running or not, and a quick TCP check
  of each proxy, half a second at most), an update if there is one, the
  switches, and Quit. Closing the window hides it (`FormClosing` cancelled for
  `UserClosing` only, so Windows shutting down still ends it); the app now runs
  on an `ApplicationContext`, so it lives on without the window.
- `Twinbar.exe --tray` starts with just the icon; `--quit` ends a running one.
  A second `Twinbar.exe` signals the first through named events
  (`Local\Twinbar.App.Show`, `Local\Twinbar.App.Quit`), which a 300 ms timer
  looks at, after `AllowSetForegroundWindow` so the window can come forward.
- Start with Windows: `"<dir>\Twinbar.exe" --tray` in
  `HKCU\...\CurrentVersion\Run`, only for an installed Twinbar; `uninstall`
  removes it, and the jump list.
- The jump list: `ICustomDestinationList` tasks (an `IShellLink` per profile:
  the launcher, the profile id, its icon, and `PKEY_Title`) under
  `Twinbar.App`. Tasks, not a custom category, because users can't remove
  tasks one by one, which would make the next update of the list fail.
- Tests use their own jump list ID and Run key; they check the list's file
  under `Recent\CustomDestinations` for the title, `--tray`, showing, hiding
  and `--quit` end to end, and the installer test closes to the tray.

## Phase 8: storage, advanced options, backup (0.9.0)

- `storage` sums each profile's data folder and its caches with a small C#
  walker (`Files.Size`) that skips links (junctions) and what it can't read.
  The caches are Chromium's own folders, at the top and in each session
  partition: `Cache`, `Code Cache`, `GPUCache`, the Dawn and shader caches,
  `Service Worker\CacheStorage` and `ScriptCache`, `Crashpad\reports`.
  `clean` deletes just those, only in a data folder with the profile's marker
  and only while the profile isn't running.
- `-AppArgs` and `-Environment` are kept in the record (`userArgs`,
  `userEnv`). The arguments go after Twinbar's own switches, and
  `--user-data-dir` is refused; the launcher sets the variables when it starts
  a normal or Squirrel app. Store apps start through Windows' package
  activation, which takes no environment.
- `backup` writes a zip: `twinbar-backup.json` (format 1: the record, the
  Twinbar version, the time, and a hash of the Windows account and computer)
  and `data/` (the data folder without caches, lock files and the marker).
  `restore` unpacks it into a new data folder, checking that every path stays
  inside it, then makes the profile as `new -AdoptDataDir` would, with the
  backup's look, proxy and options; if anything fails, the unpacked folder
  goes again. A backup from another account says the sign-in will likely need
  doing again: Chromium encrypts cookies with a key that DPAPI ties to the
  Windows account.
- The window: right-click a profile for Open, Edit, Check IP, Clear cache,
  Back up, Repair, Remove; More... has Storage of the profiles and Restore a
  backup (which picks the next free name, "Work 2", while the original is
  still there); the New/Edit window has Arguments and Environment.

## Phase 9: Telegram Desktop (0.10.0)

Researched first, from Telegram Desktop's source (7.4.5) and on Windows 11
with the installed Telegram:

- `-workdir <dir>` moves everything Telegram keeps (`tdata`, logs, updates)
  into that folder, and the one-copy check is a local server named after
  the MD5 of the folder's path, so a second folder runs alongside the first.
  `-many` was removed in 3.4 and is never passed.
- The installed Telegram sets the fixed process AppUserModelID
  `Telegram.TelegramDesktop` whatever the folder, and sets no window-level
  ID, so the launcher's window-level ID gives the twin its own button.
  Changing the process ID would stop its notifications, so it's left alone.
- On its first start and after each update, Telegram registers `tg://`,
  `tonsite://` and `ton://` with `-workdir` and its own folder, which would
  send the main Telegram's links to the twin. Its `skip-url-scheme-register`
  option (`tdata\experimental_options.json`, read at start) stops that; both
  `twinbar.ps1` and the launcher turn it on before every start.
- After its own restart Telegram passes `-workdir "C:/.../dir/"` (forward
  slashes, a slash at the end), so finding a profile's processes normalises
  the path; the launcher compares the parsed argument, not text.
- It's recognised as `Telegram.exe` whose product name is "Telegram
  Desktop". `Updater.exe` and the uninstaller next to it are skipped when
  looking in its folder. The Store edition is refused: it can't be given a
  folder.
- Proxy, theme and cache are Telegram's own settings in each profile, so
  `-Proxy`, `-Appearance` and `clean` say where to find them instead.
- Other apps that can't be twinned get a reason: CEF (`libcef.dll`),
  Chromium browsers (`chrome.dll`, `msedge.dll`), other Qt apps.
- Tests: the fake app built as `Telegram.exe` with Telegram's product name,
  accepting `-workdir`; `-RealApp` with the real Telegram checks that the
  `tg://` handler is the same afterwards.
- 0.10.1: updating Twinbar while a profile was open left the 0.9.0 launcher
  in place (Windows won't overwrite a running program's file), and it started
  Telegram with `--user-data-dir`, which Telegram passed to the running main
  copy. The launcher's file is now renamed aside while it runs (Windows
  allows that) and deleted once it quits; `open` checks the launcher first,
  and a launcher refuses a profile kind it doesn't know.

## Phase 10: VS Code's new layout, and apps that share their sign-in (0.11.0)

- VS Code 1.10x and later keep `Code.exe` in the install folder and Electron's
  files in a version folder beside it (`<commit>\resources\app`, with
  `resources.pak` and a `version` file holding Electron's version). Twinbar
  looks there when there's nothing next to the `.exe`; a Squirrel install
  (`Update.exe`) is left to its own rules. The look uses .NET calls, since it
  runs for every Start menu shortcut: finding apps went from 1.0 s to
  1.3 s on the test PC, rather than 3.5 s with cmdlets.
- Editors built on VS Code keep extensions in `%USERPROFILE%\<dataFolderName>`
  from `product.json`, whatever the data folder; `new` says so.
- Antigravity 2.34 stores the Google sign-in with its Go language server in
  Windows Credential Manager (`danieljoos/wincred`, target
  `gemini:antigravity`) and its agent's data in `%USERPROFILE%\.gemini\antigravity`;
  a twin with its own `--user-data-dir` came up signed in to the same
  account. No setting moves either, so it's refused by its product name.

## Phase 11: what a VS Code twin still shared (0.12.0)

Found from a real VS Code 1.147 twin's logs:

- GitHub and Microsoft sign-ins were the twin's own (0 sessions; Microsoft
  goes through the Windows broker, which offers the accounts Windows knows).
- Claude Code found the main account's tokens: it keeps them in
  `%USERPROFILE%\.claude`, and Codex in `%USERPROFILE%\.codex`. Both honour an
  environment variable (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`), which VS Code
  passes to its extension host and terminals. The record's new `appEnv`
  field holds them, pointing into the data folder; the launcher makes the
  folders (Codex wants its folder to exist) and sets them before the
  profile's own variables, which can override them.
- VS Code 1.14x opens "application shared storage" in
  `%USERPROFILE%\<sharedDataFolderName>` (`.vscode-shared`) for every data
  folder: recent folders, workspace trust, chat usage, and secrets encrypted
  with the main copy's key (the twin logged a safeStorage decrypt error).
  VS Code reads `--shared-data-dir`; Twinbar passes one in the data folder
  when `product.json` has `sharedDataFolderName`.
- Antigravity IDE 2.8's built-in agy extension starts `agy.exe --hub
  --app_data_dir=antigravity`, with `HOME` set to the user folder: its agent
  uses Antigravity's Credential Manager entry and folder. Refused too.
- VS Code's Git extension makes `User\globalStorage\vscode.git\askpass\<id>`
  with a protected DACL granting one SID that isn't the user's, so the user
  (its owner) can't list or delete it. Before recycling a data folder, Twinbar
  walks it and runs `icacls /reset /T` on any folder it can't open; owners
  may always rewrite a DACL. Backups and sizes already skipped such folders.

## Phase 12: the Codex app's sign-in (0.13.0)

- The Codex app (Store package `OpenAI.Codex`, Electron) resolves its home as
  `process.env.CODEX_HOME ?? ~/.codex` and passes it to its codex.exe
  app-server, which keeps `auth.json` there: a twin shared the sign-in.
- Package activation (`IApplicationActivationManager`) passes arguments but no
  environment. Starting `ChatGPT.exe` from WindowsApps directly does pass it,
  but the process has no package identity (its updater and Windows runtime
  framework complain). Starting it through its execution alias
  (`%LOCALAPPDATA%\Microsoft\WindowsApps\chatgpt-desktop.exe`) with
  CreateProcess kept the identity (`GetPackageFullName`) and the environment:
  codex.exe ran with the twin's `CODEX_HOME`, signed out.
- So a Store profile with environment to pass records its alias
  (`launchAlias`, from the manifest's `ExecutionAlias`); the launcher starts
  it through the alias when it's there and falls back to activation.
- `install` (and so every update) rebuilds profiles made by an older
  Twinbar that aren't open.

## Not planned

- macOS or Linux. On a Mac, use [DoppelDock](https://github.com/ZarinLab/doppeldock),
  which inspired this project.
- Apps that aren't built on Electron, apart from Telegram Desktop: most have
  no way to be given a second data folder.
- Patching, injecting into or re-signing apps, or bypassing licence checks.
- Analytics, or any network connection beyond the update check, the IP check
  and finding proxies (see SECURITY.md).

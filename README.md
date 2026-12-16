# ShareX for macOS (this repository)

This repository (`roanh47/ShareX-MacOS`) builds **ShareX for macOS** from the original ShareX codebase with GitHub Actions. The
`macos` branch is upstream [`ShareX/ShareX`](https://github.com/ShareX/ShareX)
[`cross-platform`](https://github.com/ShareX/ShareX/tree/cross-platform) (commit `640199c`, 2026-12-12) plus the macOS workflow
and this section. Upstream's README, history, `LICENSE.txt` (GPL-3.0) and attribution to the ShareX Team are kept below/alongside.

- **Version:** 22.5.0 — upstream ShareX's current non-prerelease release ([`v22.5.0`](https://github.com/ShareX/ShareX/releases/tag/v22.5.0))
  and `<Version>` in `Directory.Build.props`. The same version goes into `CFBundleShortVersionString` / `CFBundleVersion`, the
  artifact names (`ShareX-22.5.0-macos-<arch>`), the files (`ShareX-22.5.0-macos-<arch>.zip` / `.dmg`) and the git tag `v22.5.0`.
- **License:** GPL-3.0, see [`LICENSE.txt`](LICENSE.txt).

## Approach

This is **not** a stub, a slimmed-down clone or a Wine wrapper. Upstream ShareX's `cross-platform` branch replaces WinForms/GDI+
with an Avalonia UI and moves every operating-system call behind `ShareX.Platform`; it includes a full `ShareX.Platform.MacOS`
implementation (AppKit, CoreGraphics, Carbon hot keys, Keychain, LaunchAgents, Finder Quick Actions, Vision OCR on Intel, FFmpeg
`avfoundation` recording). This repository compiles that same original ShareX application natively for macOS through
`Scripts/package-macos.sh`, which produces a self-contained .NET 11 `ShareX.app` (with icon, `Info.plist`, `.sxcu`/`.sxie`
document types and "Open With" uploads), signs it ad hoc and builds a compressed `.dmg` with an Applications link. No
functionality is stripped: all capture modes, region annotation tools, image/photo/pixel editors, image effects, screen and GIF
recording, OCR, QR tools, colour picker, history, watch folders, uploaders/custom uploaders, CLI, browser native-messaging host,
hotkeys and automation are the upstream application. Platform services report `FeatureSupport.NotSupported` with a reason only
where macOS itself forbids an operation.

### Workflow

[`.github/workflows/macos.yml`](.github/workflows/macos.yml) runs on `workflow_dispatch` or a pushed tag `v*.*.*`:

1. Builds the `ShareX/Avalonia` fork's native macOS library and NuGet packages (upstream does not publish these to nuget.org;
   same steps as upstream `.github/workflows/platform.yml`).
2. On `macos-latest` (arm64) and `macos-15-intel` (x64): runs `Scripts/package-macos.sh`, lints `Info.plist`, checks
   `CFBundleShortVersionString` equals the upstream version, runs `codesign --verify --strict --deep`, `hdiutil verify`, starts
   `ShareX.app` headless (`-silent`) against a clean home, and checks its log for `Startup time`, `ShareX closed` and no
   `Unhandled exception`.
3. Uploads the `.zip` (contains `ShareX.app`) and `.dmg` as artifacts `ShareX-22.5.0-macos-arm64` and `ShareX-22.5.0-macos-x64`.

```sh
gh workflow run macos.yml --ref macos       # or: git tag v22.5.0 && git push origin v22.5.0
gh run list --workflow macos.yml            # then: gh run download <run-id> -R roanh47/ShareX-MacOS
```

## Installing and using on macOS

1. Download `ShareX-22.5.0-macos-arm64.dmg` (Apple Silicon) or `ShareX-22.5.0-macos-x64.dmg` (Intel), or unzip
   `ShareX-22.5.0-macos-<arch>.zip`.
2. Open the `.dmg`, drag **ShareX** to **Applications**, eject the disk image.
3. The build is **ad-hoc signed, not Developer ID signed/notarized** (no Apple signing secrets are configured here). macOS
   quarantines it on first launch: right-click `ShareX.app` > **Open** > **Open**, or run
   `xattr -dr com.apple.quarantine /Applications/ShareX.app`.
4. Start ShareX from **Applications** or the Dock (not a terminal), so permissions attach to the app bundle.
5. Grant permissions in **System Settings > Privacy & Security**: **Screen & System Audio Recording** (capture/recording —
   remove and re-add ShareX after an update), **Accessibility** (global hotkeys, scrolling capture), and **Microphone** if asked.
6. ShareX lives in the menu bar. Left-click opens ShareX by default; right-click opens the ShareX menu. Settings, logs and
   history are in `~/Documents/ShareX` (`ApplicationConfig.json`, `Logs/ShareX-Log-*.txt`, `History.db`).
7. Screen/GIF recording and video conversion need **FFmpeg** (`brew install ffmpeg`) or its path in ShareX's FFmpeg settings;
   ShareX reports a clear reason when it is missing.

## Hotkeys

Defaults come from upstream `ShareX/HotkeyManager.cs` (`GetDefaultHotkeyList`). Windows uses the `PrintScreen` key. Mac keyboards
have no Print Screen key, so the macOS platform service reports `KeyboardHasPrintScreen = false` and upstream assigns the same
tasks to `Option+Shift+3`/`4`/`5`/`6`/`7` — macOS's own screenshot shortcuts with **Option instead of Command**, avoiding
`⌘⇧3`/`4`/`5`. These are upstream defaults, not invented mappings, and all are editable in **ShareX Settings > Hotkeys** (shown
in macOS modifier order, e.g. `⌥ + ⇧ + 4`).

| Task | ShareX default on Windows | ShareX default on macOS |
| --- | --- | --- |
| Region capture (rectangle) | `Ctrl + PrintScreen` | `⌥⇧4` (Option+Shift+4) |
| Fullscreen capture | `PrintScreen` | `⌥⇧3` (Option+Shift+3) |
| Active window capture | `Alt + PrintScreen` | `⌥⇧7` (Option+Shift+7) |
| Screen recording | `Shift + PrintScreen` | `⌥⇧5` (Option+Shift+5) |
| Screen recording (GIF) | `Ctrl + Shift + PrintScreen` | `⌥⇧6` (Option+Shift+6) |

## Building locally

Requirements: macOS 13+, .NET 11 SDK, Xcode command-line tools (`codesign`, `hdiutil`, `ditto`, `plutil`). Clone this repository
and the `ShareX/Avalonia` fork as siblings, since `NuGet.config` restores from `../Avalonia/artifacts/nuget`:

```sh
git clone --branch macos https://github.com/roanh47/ShareX-MacOS.git ShareX
git clone --recursive https://github.com/ShareX/Avalonia.git ../Avalonia
cd ../Avalonia && git checkout 44a2cafd2b033bcecf4446307cb3c409949adfad
./build.sh --target CompileNative --configuration Release
./build.sh --target CreateNugetPackages --skip Clean --configuration Release \
  --pack-desktop-only --skip-tests --force-nuget-version 12.2.1-sharex.1
cd ../ShareX
Scripts/package-macos.sh arm64        # or x64; outputs artifacts/ShareX-22.5.0-macos-<arch>.{zip,dmg}
dotnet build ShareX.sln -c Release -p:Platform=ARM64   # plain build (x64 on Intel)
```

The GitHub Actions workflow automates these steps (and caches the Avalonia packages) and is the recommended way to produce
artifacts. Architecture/platform-service details and upstream real-Mac test procedures are in `docs/cross-platform.md` and
`docs/2026100*-macos-*-procedure.md`.

## Known limitations and what CI verified

- **Unsigned for distribution:** no Developer ID certificate/notarization secrets are configured in this repository, so the
  workflow signs ad hoc (`codesign --force --deep --sign -`). Gatekeeper rejects downloaded copies until the user right-click
  opens the app or removes quarantine. Ad-hoc signatures change each build, so macOS may re-ask for permissions after updates.
  The workflow honours upstream's `MACOS_CERTIFICATE*` / `MACOS_NOTARY_*` secrets if they are added later.
- **Verified by this CI:** the solution builds natively on macOS for arm64 and x64; `Info.plist` is valid and
  `CFBundleShortVersionString` equals 22.5.0; `codesign --verify --strict --deep` passes; `hdiutil verify` passes; the app
  launches headless with a clean home, logs `Startup time` and `ShareX closed`, and logs no `Unhandled exception`; the zip
  contains `ShareX.app` and the dmg contains `ShareX.app` plus an Applications link.
- **Not verified by this CI:** the runner has no interactive display session, so actual region/window/fullscreen capture,
  overlays, recording, hotkey firing, clipboard, editors, uploads and permission prompts are **not** exercised here. Upstream
  recorded real-Mac verification rounds in `docs/20261004-macos-test-procedure.md`,
  `docs/20261007-macos-retest-procedure.md` and `docs/20261008-macos-retest-round3-procedure.md`; this repository did not repeat
  those interactive checks.
- **macOS platform limits** (reported by `ShareX.Platform.MacOS`): hiding desktop icons, Explorer's "Send to" menu and changing
  other apps' windows are Windows-only (`NotSupported`); file-type associations only work from `ShareX.app`; scrolling capture
  requires Accessibility and cannot drive another app's scroll bars directly; OCR uses PaddleOCR with Apple Vision on Intel Macs
  where ONNX Runtime has no x64 build; FFmpeg `avfoundation` recording is video-only (no audio input source is exposed by this
  branch's macOS service); some integrations use macOS equivalents (Finder Quick Actions, Keychain, LaunchAgent, Notification
  Center). UI chrome follows macOS/Avalonia conventions and is not pixel-identical to the WinForms Windows build.

---

The remainder of this file is upstream ShareX's README.

<p align="center"><a href="https://getsharex.com"><img src="https://getsharex.com/img/ShareX_Banner.png" alt="ShareX Banner"/></a></p>
<h3 align="center">Screen capture, file sharing and productivity tool</h3>
<br>
<div align="center">
  <a href="https://github.com/ShareX/ShareX/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/ShareX/ShareX/build.yml?branch=develop&label=Build&cacheSeconds=3600" alt="GitHub Workflow Status"/></a>
  <a href="./LICENSE.txt"><img src="https://img.shields.io/github/license/ShareX/ShareX?label=License&color=brightgreen&cacheSeconds=3600" alt="License"/></a>
  <a href="https://github.com/ShareX/ShareX/releases/latest"><img src="https://img.shields.io/github/v/release/ShareX/ShareX?label=Release&color=brightgreen&cacheSeconds=3600" alt="Release"/></a>
  <a href="https://getsharex.com/downloads"><img src="https://img.shields.io/github/downloads/ShareX/ShareX/total?label=Downloads&cacheSeconds=3600" alt="Downloads"/></a>
  <a href="https://discord.gg/ShareX"><img src="https://img.shields.io/discord/194170124859736065?label=Discord&cacheSeconds=3600" alt="Discord"/></a>
  <a href="https://twitter.com/intent/follow?screen_name=ShareX"><img src="https://img.shields.io/twitter/follow/ShareX?cacheSeconds=3600" alt="Twitter"/></a>
</div>
<br>
<p align="center"><a href="https://getsharex.com"><img src="https://getsharex.com/img/ShareX_Screenshot.png" alt="ShareX Screenshot"/></a></p>
<p align="center">For further information please check our <a href="https://getsharex.com">website</a></p>

# ShareX - Free Screen Capture, Screenshot, File Sharing and Productivity Tool

ShareX is a free and open source screenshot tool, screen recorder, file sharing tool and productivity application for Windows. It is designed for users who need fast screen capture, powerful screenshot editing, automated sharing, custom upload destinations and practical utilities in one lightweight desktop app.

With ShareX, you can capture any area of your screen, record video or GIFs, annotate screenshots, upload files, copy shareable links, extract text with OCR, scan QR codes, pick colors and run custom workflows from hotkeys. ShareX is built for speed and control: capture a screenshot, edit it, save it, copy it, upload it or pass it through your own task chain with minimal manual work.

## Why ShareX?

ShareX combines screen capture, screen recording, image editing, file uploading and automation features that are often split across multiple applications. It is completely free, open source, lightweight, privacy focused and has no advertisements. No account is required to use ShareX.

ShareX is especially useful for developers, designers, support teams, content creators, technical writers, QA testers and power users who frequently create screenshots, record short clips, share files or document workflows. It can be used as a simple screenshot app, but it also supports advanced workflows for users who want precise control over capture methods, after-capture tasks, upload destinations and hotkeys.

## Screenshot and Screen Recording Features

ShareX supports many ways to capture your screen:

* Fullscreen capture
* Active window capture
* Active monitor capture
* Region capture
* Scrolling screenshot capture
* Last region capture
* Custom region capture
* Screen recording
* GIF screen recording
* Auto capture

After capturing a screenshot or recording, ShareX can automatically copy the result to the clipboard, save it to a file, open it in the image editor or photo editor, upload it, print it, show it in Windows Explorer, run an action, scan a QR code or recognize text with OCR. These after-capture tasks make ShareX a flexible screenshot workflow tool instead of only a basic snipping utility.

## Region Capture and Annotation

ShareX region capture includes tools for selecting exactly what you want to capture and marking it before saving, copying or uploading. You can draw rectangles, ellipses, lines, arrows, freehand lines, text, speech balloons and step numbers, insert images, emojis and cursors, clone parts of the screenshot, and add highlights, blur effects, pixelation, magnification and spotlight effects.

These annotation tools help create clear screenshots for bug reports, documentation, tutorials, support replies, pull requests and release notes. Sensitive information can be hidden with blur, pixelate or smart eraser tools before a screenshot is shared.

## Built-in Image Editor

The ShareX image editor lets you crop, annotate, redact, highlight and prepare screenshots after capture. It includes common editing tools such as shapes, arrows, text, freehand drawing, image, emoji and cursor insertion, clone, smart eraser, blur, pixelate, magnify, spotlight, crop, cut out, background editing and image effects.

Because the editor is part of the capture workflow, you can take a screenshot, mark the important area, hide private details and then copy, save or upload the edited image without switching between separate apps.

## Photo Editor

For edits that go beyond annotation, the ShareX [photo editor](https://getsharex.com/docs/photo-editor) is a layer-based editor with selection tools, retouching brushes, adjustment layers, masks, filters, layer styles and editable project files. Edited images can be sent straight back to ShareX to run after-capture tasks, upload or pin to screen.

## File Sharing and Upload Automation

ShareX can upload images, text, files, folders, clipboard content and URLs to many different destinations. After uploading, it can automatically copy the URL to the clipboard, open the URL, shorten the URL, show a QR code or run other configured tasks.

Advanced users can create custom uploaders for services that are not built in. ShareX also provides guides for destinations such as Amazon S3, Google Cloud Storage and Cloudflare R2, making it suitable for both personal screenshot sharing and team workflows where files need to be uploaded to controlled storage.

## Productivity Tools

ShareX includes many utilities that support everyday desktop work:

### Screen & color

* [Color picker](https://getsharex.com/docs/color-picker)
* [Mouse highlighter](https://getsharex.com/docs/mouse-highlighter)
* [Pin to screen](https://getsharex.com/docs/pin-to-screen)
* [Ruler](https://getsharex.com/docs/ruler)
* [Screen color picker](https://getsharex.com/docs/screen-color-picker)

### Images

* [Background remover](https://getsharex.com/docs/background-remover)
* [Icon converter](https://getsharex.com/docs/icon-converter)
* [Image beautifier](https://getsharex.com/docs/image-beautifier)
* [Image combiner](https://getsharex.com/docs/image-combiner)
* [Image comparer](https://getsharex.com/docs/image-comparer)
* [Image converter](https://getsharex.com/docs/image-converter)
* [Image editor](https://getsharex.com/docs/image-editor)
* [Image effects](https://getsharex.com/docs/image-effects)
* [Image resizer](https://getsharex.com/docs/image-resizer)
* [Image splitter](https://getsharex.com/docs/image-splitter)
* [Image thumbnailer](https://getsharex.com/docs/image-thumbnailer)
* [Image viewer](https://getsharex.com/docs/image-viewer)
* [Image watermark](https://getsharex.com/docs/image-watermark)
* [Photo editor](https://getsharex.com/docs/photo-editor)

### Video

* [Animated GIF maker](https://getsharex.com/docs/animated-gif-maker)
* [Animated GIF trimmer](https://getsharex.com/docs/animated-gif-trimmer)
* [Video converter](https://getsharex.com/docs/video-converter)
* [Video player](https://getsharex.com/docs/video-player)
* [Video thumbnailer](https://getsharex.com/docs/video-thumbnailer)
* [Video trimmer](https://getsharex.com/docs/video-trimmer)

### Data & text

* [Analyze image](https://getsharex.com/docs/analyze-image)
* [Hash checker](https://getsharex.com/docs/hash-checker)
* [Index folder](https://getsharex.com/docs/index-folder)
* [Metadata](https://getsharex.com/docs/metadata)
* [OCR](https://getsharex.com/docs/ocr)
* [QR code](https://getsharex.com/docs/qr-code)
* [Remote storage browser](https://getsharex.com/docs/remote-storage-browser)

### System

* [Borderless window](https://getsharex.com/docs/borderless-window)
* [Clipboard viewer](https://getsharex.com/docs/clipboard-viewer)
* [Inspect window](https://getsharex.com/docs/inspect-window)
* [Monitor test](https://getsharex.com/docs/monitor-test)
* [Network monitor](https://getsharex.com/docs/network-monitor)

These tools make ShareX useful beyond screenshots. It can help inspect images, prepare assets, extract information, verify files and speed up repetitive tasks.

## Custom Workflows and Hotkeys

ShareX is built around configurable workflows. You can assign hotkeys to capture methods, choose what happens after capture, decide what happens after upload and create actions that run external tools or scripts. This makes it possible to build a workflow such as capture region, annotate image, save locally, upload to a destination, shorten the URL and copy the final link to the clipboard.

The workflow system is one of the main reasons ShareX is popular with power users. Simple tasks can stay simple, while advanced users can automate detailed screenshot, screen recording and file sharing processes.

## Download ShareX

ShareX is available from the official website, GitHub releases, Microsoft Store and Steam. You can install the regular setup version, use a portable version or try development builds if you want the newest changes before a stable release.

For the safest download options, use the official links below.

## Windows, Linux and macOS (cross-platform branch)

The `cross-platform` branch makes ShareX run on Windows, Linux and macOS from one code base: .NET 11 and Avalonia, with each operating system behind a platform layer (`ShareX.Platform.Windows`, `.Linux`, `.MacOS`). Architecture, building and per-desktop notes are in [docs/cross-platform.md](docs/cross-platform.md); detailed progress is in [docs/cross-platform-roadmap.md](docs/cross-platform-roadmap.md).

Progress as of 4 November 2026:

| System | Status | Packaging |
| --- | --- | --- |
| Windows | Complete; behaves as ShareX v22. | Existing setup, portable, Store and Steam builds. |
| Linux | Complete for X11, Hyprland, sway, GNOME and KDE (OCR with PaddleOCR, recording with FFmpeg, portals on Wayland). Verified end to end on Hyprland, X11 and KDE. | Self-contained `ShareX-<version>-linux-<arch>.tar.gz` with installer (`Scripts/install-linux.sh`). |
| macOS 13+ (Apple silicon and Intel) | Feature complete (Vision OCR, Carbon hotkeys, Finder Quick Actions, Keychain, menu bar icon). Two rounds of testing on a real Mac; the round 2 findings are fixed in code and wait for a third round. | `ShareX.app` as `.zip` and `.dmg` (`Scripts/package-macos.sh`); Developer ID signing and notarization when the signing secrets are set. |

CI (`.github/workflows/platform.yml`) runs only when started by hand, usually through the `publish-release` skill. It builds and tests on all three systems, packages and launches the Linux and macOS applications, and keeps the packages as run artifacts for 90 days.

What is left before a cross-platform release:

1. Keep `develop` merged in. Done on 4 November 2026 for v22.0.0, v22.1.0, the Photo Editor, the native Windows recorder and the video player; their Windows-only parts are behind platform services. Linux plays videos in the video player and trimmer through the distribution's GStreamer; macOS still previews frames with FFmpeg. Linux and macOS record with FFmpeg rather than the native recorder, and have no Photo Editor TIFF yet.
2. Third round of macOS testing: [docs/20261008-macos-retest-round3-procedure.md](docs/20261008-macos-retest-round3-procedure.md).
3. Apple Developer ID certificate and notarization key as repository secrets, so CI signs and notarizes `ShareX.app`.
4. Desktop checks still open on Linux: sway and GNOME end-to-end flows (see the verification list in the roadmap).
5. Decide the release: when `cross-platform` merges into `develop`, the version number, and attaching the `.dmg` and `.tar.gz` files that the update checker looks for.

## Links
* Official website: https://getsharex.com
* Downloads: https://getsharex.com/downloads
* GitHub: https://github.com/ShareX/ShareX
* Changelog: https://getsharex.com/changelog
* Screenshots: https://getsharex.com/screenshots
* Privacy policy: https://getsharex.com/privacy-policy
* Donate: https://getsharex.com/donate
* X: https://x.com/ShareX
* Discord: https://discord.gg/ShareX
* Reddit: https://www.reddit.com/r/sharex
* Steam page: https://store.steampowered.com/app/400040/ShareX/
* Microsoft Store page: https://apps.microsoft.com/detail/9nblggh4z1sp
* ShareX related projects on GitHub: https://github.com/topics/sharex

## Documents
* Image effects: https://getsharex.com/image-effects
* Actions: https://getsharex.com/actions
* Dev builds: https://getsharex.com/docs/dev-builds
* Keybinds: https://getsharex.com/docs/keybinds
* Region capture: https://getsharex.com/docs/region-capture
* Image editor: https://getsharex.com/docs/image-editor
* Photo editor: https://getsharex.com/docs/photo-editor
* Background remover: https://getsharex.com/docs/background-remover
* Pin to screen: https://getsharex.com/docs/pin-to-screen
* Scrolling screenshot: https://getsharex.com/docs/scrolling-screenshot
* Command line arguments: https://getsharex.com/docs/command-line-arguments
* OCR: https://getsharex.com/docs/ocr
* Custom uploader: https://getsharex.com/docs/custom-uploader
* Amazon S3 guide: https://getsharex.com/docs/amazon-s3
* Google Cloud Storage guide: https://getsharex.com/docs/google-cloud-storage
* Cloudflare R2 guide: https://getsharex.com/docs/cloudflare-r2
* Brand assets: https://getsharex.com/brand-assets

## Star History

<a href="https://www.star-history.com/?repos=sharex%2Fsharex&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=sharex/sharex&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=sharex/sharex&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=sharex/sharex&type=date&legend=top-left" />
 </picture>
</a>

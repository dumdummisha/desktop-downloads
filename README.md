<img src="https://docs.dumdummisha.ai/app-icon-512.png" alt="The Misha app icon" width="96" height="96">

# desktop-downloads

**Misha for Mac: downloads and updates.**

Misha is a Mac app whose AI clone answers Slack for you, on the AI app you already use. Download it here, then follow [Get started](https://docs.dumdummisha.ai/start/get-started) to your clone's first reply.

## Download

Download `Misha-<version>-darwin-arm64.zip` from [the latest release](https://github.com/dumdummisha/desktop-downloads/releases/latest). The release page lists the ZIP's SHA-256. To check your download, run this in Terminal and compare the result with the release:

```sh
shasum -a 256 Misha-<version>-darwin-arm64.zip
```

Each release also carries `update-darwin-arm64.json`, which Misha reads to update itself. You don't need to download it.

## Requirements

- A Mac with Apple silicon.
- Chrome or Brave, with Slack signed in there. Misha reads and writes Slack through its extension in that browser.
- One of four AI apps, installed and signed in on this Mac: Claude Code, OpenCode, Codex or Antigravity. Your clone runs on the app you pick.

## Install

1. Open the ZIP and move `Misha.app` to your Applications folder.
2. Open Misha. The first time, macOS asks whether you're sure you want to open an app downloaded from the Internet. Click **Open**. Misha is signed with an Apple Developer ID and notarized by Apple, so after this it opens normally.
3. Misha's window takes you through setup: your AI app, the Misha Browser extension in Chrome or Brave, your Slack account and, if you want one, a project. [Get started](https://docs.dumdummisha.ai/start/get-started) covers each step and your first request.

If you run Misha 0.1, [uninstall it first](https://docs.dumdummisha.ai/start/get-started#from-misha-0-1).

## Updates

Misha updates itself from this repository's releases. It checks GitHub at launch and once a day, downloads a new version in the background and installs it when Misha restarts. To install it at once, choose **Restart to update** in the menu bar's Misha menu. Restarting tries to stop the workers Misha started, so restart when none is running. [Updates](https://docs.dumdummisha.ai/operate/manage#updates) has the details.

## Remove

Turn off **Open at login**, then pause and quit Misha. A worker's unpushed or uncommitted changes can sit in `~/.misha/app/work` and `~/.misha/app/workers/worktrees`, so copy out what you want to keep. Then move `Misha.app` and `~/.misha/app` to the Trash.

The browser extension and its helper come off separately. Other programs that use the helper can lose Slack access once the app is gone, so decide about them before you trash it. [Remove Misha](https://docs.dumdummisha.ai/operate/manage#remove) has every step.

## Privacy and support

Misha runs on your Mac and has no Misha server or account. [Privacy](https://docs.dumdummisha.ai/privacy) says where your data goes, and the [terms of use](https://docs.dumdummisha.ai/terms) govern using Misha. [Troubleshooting](https://docs.dumdummisha.ai/operate/troubleshooting) explains what Misha's messages mean. For anything else, email [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai).

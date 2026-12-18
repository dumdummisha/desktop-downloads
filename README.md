<img src="https://docs.dumdummisha.ai/app-icon-512.png" alt="The Misha app icon" width="96" height="96">

# desktop-downloads

**Misha for Mac: downloads and updates.**

Misha is a Mac app whose AI clone answers Slack for you, on the AI app you already use. Download it here, then follow [Get started](https://docs.dumdummisha.ai/start/get-started) to your clone's first reply.

## Download

Download `Misha-<version>-darwin-arm64.zip` from [the latest release](https://github.com/dumdummisha/desktop-downloads/releases/latest). You need only the ZIP.

The release page lists the ZIP's SHA-256. To check your download, open Terminal, type `shasum -a 256` followed by a space, drag the ZIP from Finder into the Terminal window and press Return. Compare the result with the release page.

## Requirements

- A Mac with Apple silicon.
- Chrome or Brave, with Slack signed in there. Misha reads and writes Slack through its extension in that browser.
- One of four AI apps, installed and signed in on this Mac: Claude Code, OpenCode, Codex or Antigravity. Your clone runs on the app you pick.

## Install

If you run Misha 0.1, [uninstall it from within 0.1](https://docs.dumdummisha.ai/start/get-started#from-misha-0-1) before you replace it with this version.

1. Open the ZIP and move `Misha.app` to your Applications folder.
2. Open Misha. The first time, macOS asks whether you're sure you want to open an app downloaded from the Internet. Click **Open**. Misha is signed with an Apple Developer ID and notarized by Apple, so after this it opens normally.
3. Misha's window takes you through setup: your AI app, the Misha Browser extension in Chrome or Brave, your Slack account and, if you want one, a project. [Get started](https://docs.dumdummisha.ai/start/get-started) covers each step and your first request.

## Updates

Misha updates itself from this repository's releases. It checks GitHub at launch and once a day, downloads a new version in the background and installs it when Misha restarts. To install it at once, choose **Restart to update** in the menu bar's Misha menu. Restarting tries to stop the workers Misha started, so restart when none is running. [Updates](https://docs.dumdummisha.ai/operate/manage#updates) has the details.

## Remove

1. Untick **Open at login** in the menu bar's Misha menu.
2. Stop Misha. Once setup is finished, choose **Pause Misha** (unless it's already paused), wait for the top card on Home to say "I stopped my workers…", then choose **Quit Misha**. If the card says a worker may still be running, don't go on. While setup is unfinished there is no **Pause Misha**, so choose **Quit Misha** directly.
3. A worker's unpushed or uncommitted changes can sit in `~/.misha/app/work` and `~/.misha/app/workers/worktrees`. Copy out what you want to keep.
4. Other programs that use Misha's browser helper can lose Slack access once the app is gone, so [decide about the extension and the helper](https://docs.dumdummisha.ai/operate/manage#remove-extension) first. Then move `Misha.app` to the Trash.
5. Move `~/.misha/app` to the Trash.

[Remove Misha](https://docs.dumdummisha.ai/operate/manage#remove) has every step, including removing the browser extension and its helper.

## Privacy and support

Misha runs on your Mac and has no Misha server or account. [Privacy](https://docs.dumdummisha.ai/privacy) says where your data goes, and the [terms of use](https://docs.dumdummisha.ai/terms) govern using Misha. [Troubleshooting](https://docs.dumdummisha.ai/operate/troubleshooting) explains what Misha's messages mean. For anything else, email [michal@dumdummisha.ai](mailto:michal@dumdummisha.ai).

<img src="https://docs.dumdummisha.ai/app-icon-512.png" alt="The Misha app icon" width="96" height="96">

# Misha for Mac

[Download Misha for Apple silicon](https://github.com/dumdummisha/desktop-downloads/releases/latest) and open the ZIP under **Assets**. The JSON file is for automatic updates.

**Every Mac app published here, including prereleases, is signed by Michal Jarnot with an Apple Developer ID and notarized by Apple.** Apple checks the signed app for known malware and issues a ticket that macOS can verify. Misha is distributed directly through GitHub, outside the Mac App Store.

The [Misha Browser extension](https://chromewebstore.google.com/detail/misha-browser/nhedacaoeaehebjdjbppfhfcofmmijbn) passed Google's separate Chrome Web Store review. It's unlisted, so use this link in Chrome or Brave.

## Check your download

To check the ZIP, open Terminal, type `shasum -a 256` followed by a space, drag the ZIP into the window and press Return. Compare the result with the SHA-256 on that version's release page.

To check the app after moving it to Applications, run:

```sh
spctl --assess --type execute -vv /Applications/Misha.app
```

Look for `accepted`, `source=Notarized Developer ID` and `Developer ID Application: Michal Jarnot (869HU54VRB)`.

## Requirements

- A Mac with Apple silicon.
- Chrome 140 or later, or Brave, with Slack signed in.
- One of four AI apps, installed and signed in on this Mac: Claude Code, OpenCode, Codex or Antigravity. Your clone runs on the app you pick.

## Install

If you run Misha 0.1, [uninstall it from within 0.1](https://docs.dumdummisha.ai/start/get-started#from-misha-0-1) before you replace it with this version.

1. Open the ZIP and move `Misha.app` to your Applications folder.
2. Open Misha. If macOS asks whether to open an app downloaded from the Internet, click **Open**. There's no invite key to enter.
3. Choose your AI app. In the browser you use for Slack, [install Misha Browser](https://chromewebstore.google.com/detail/misha-browser/nhedacaoeaehebjdjbppfhfcofmmijbn) and reload any open Slack tabs.
4. Choose your Slack account, then create a project or skip that step. [Get started](https://docs.dumdummisha.ai/start/get-started) walks you through your first reply.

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

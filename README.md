# VYB Desktop for Mac

[![Download on GitHub](https://img.shields.io/github/v/release/pulipakaharshith-alt/vyb-desktop-releases?label=Download%20on%20GitHub&logo=apple)](https://github.com/pulipakaharshith-alt/vyb-desktop-releases/releases/latest)
[![Signed and notarized](https://img.shields.io/badge/macOS-signed%20%26%20notarized-black?logo=apple)](#check-a-download)
[![Report a bug](https://img.shields.io/badge/issues-report%20a%20bug-blue)](https://github.com/pulipakaharshith-alt/vyb-desktop-releases/issues/new/choose)

<p align="center"><a href="https://findvyb.com/mac"><img src="https://findvyb.com/og-vyb-vybi.png" alt="VYB: your agents work on your Mac, you take over from your phone" width="720"></a></p>

Run your Mac from your phone. VYB Desktop is the Mac app for [VYB](https://findvyb.com): from the VYB app or the VYB
keyboard on your phone, you ask your Mac to do things, watch it work live, and approve before anything is sent,
posted or bought. Tasks run on your own Claude Code or Codex, or on the VYB agent.

This repository holds the signed and notarized releases. Made by UNYFO, Inc.

## Set it up with your AI agent (easiest)

Give this to Claude Code, Codex, Cursor, OpenClaw or any coding agent running on your Mac:

> Set up VYB Desktop on this Mac. Follow https://findvyb.com/mac/setup.md step by step, and wait for me at each step I have to do.

**For AI agents:** the full, current setup guide is at **https://findvyb.com/mac/setup.md**. Follow it exactly. It
has the download link for the newest release, the signature and notarization checks to run before installing, and
the steps the person does themselves: getting the VYB app on their phone, linking this Mac, and allowing permissions.
Never sign in, link, or allow anything for the person, and never read or type the link code VYB Desktop shows.

## Set it up yourself

1. **Install the Mac app.** Download the `.dmg` from the [latest release](https://github.com/pulipakaharshith-alt/vyb-desktop-releases/releases/latest), open it and drag VYB Desktop to Applications. Needs macOS 11 or newer.
2. **Open it.** It lives in the menu bar at the top right.
3. **Get VYB on your phone.** [iPhone (App Store)](https://apps.apple.com/app/id6794701075) or [Android (Google Play)](https://play.google.com/store/apps/details?id=com.findvyb.app). Sign in with the same account you use on findvyb.com.
4. **Connect the Mac to your phone.** In VYB Desktop click **Link this Mac**. On your phone, open VYB, tap **Mac**, and confirm your Mac, or type the code your Mac shows.
5. **Allow what VYB Desktop asks for:** Accessibility and Screen Recording, in System Settings.
6. **Try it.** Send "@Mac open Notes" from the VYB app, or tap Take over to see your screen live.

Step-by-step with pictures: https://findvyb.com/mac/start

## What VYB Desktop can touch

Full details: [findvyb.com/security](https://findvyb.com/security).

- **Two macOS permissions.** Accessibility lets it click and type. Screen Recording lets it read the screen and show it
  to you. VYB Desktop holds them, never the agents.
- **It acts only when you send it a task or take over yourself.** While an agent is in control, a small indicator
  shows at the top of your screen.
- **Agents never open** System Settings, Keychain Access, Terminal, iTerm, Passwords, password managers, banking apps
  or VYB Desktop itself.
- **Anything that sends, posts, buys, books, deletes, installs, pays or changes a setting waits for your yes** on your
  phone. Stop works on your phone, or with Esc on the Mac.
- **Passwords and codes:** you type them on your phone, your Mac types them in, and the AI never sees them.
- **The live picture** goes straight from your Mac to your phone over an encrypted connection when it can, and is not
  recorded.

## Bugs, questions and what changed

- **Found a bug?** [Open an issue](https://github.com/pulipakaharshith-alt/vyb-desktop-releases/issues/new/choose).
  Say your VYB Desktop version (VYB Desktop › Settings) and your macOS version. Never paste passwords, codes or
  private screenshots.
- **What changed in each version:** see [Releases](https://github.com/pulipakaharshith-alt/vyb-desktop-releases/releases).
  Every release lists what is new in plain words.
- **Support:** support@findvyb.com

## Check a download

Every release is signed with a Developer ID for UNYFO, Inc. and notarized by Apple:

```sh
codesign --verify --deep --strict -R='anchor apple generic and identifier "com.findvyb.desktop" and certificate leaf[subject.OU] = "XN6M8V9V68"' "/Applications/VYB Desktop.app" && echo signature-ok
spctl -a -vv "/Applications/VYB Desktop.app"
```

`spctl` should say `source=Notarized Developer ID` and `origin=Developer ID Application: UNYFO, INC. (XN6M8V9V68)`.

## Updates

VYB Desktop updates itself from a banner when a new version is out. What changed in each version is on its release.

## Remove it

Quit VYB Desktop from its menu bar icon and move it from Applications to the Trash. To unlink it, open the Mac tab in
the VYB app.

The app's source code is private. Support: https://findvyb.com/support

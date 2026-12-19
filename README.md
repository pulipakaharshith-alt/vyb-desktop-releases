# VYB Desktop for Mac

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

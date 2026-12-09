# Parallum Atlas

*Discover beyond the familiar.*

Parallum Atlas was called Parallum World Companion until version 1.3.5. Copies you already have update to Atlas by themselves and keep all your data.

A free companion app for VRChat photographers. It keeps track of **which world every screenshot was taken in**, so you can find your photos by world, see where you've been, and get back to worlds you liked.

## Download

Get **`ParallumAtlas-<version>.exe`** from the [latest release](../../releases/latest). It's a single file, so there's nothing to install: put it in a folder of your own (for example Documents) and double-click it.

Windows may show a SmartScreen warning ("unknown publisher") the first time, because the app isn't code-signed yet. Only download it from this page.

Once it's running, it can update itself: **Settings › Updates › Check for updates**. Every update is signed by Parallum, and the app refuses anything that isn't.

### Check your download

Each release lists the file's **SHA-256** fingerprint. To check that your copy is the real file, open PowerShell in the folder you saved it to and run:

```powershell
Get-FileHash .\ParallumAtlas-<version>.exe
```

The Hash it shows should match the one on the release page exactly. If it doesn't, delete the file and download it again from this page.

## What it does

- **Capture:** the world you're in and your new screenshots, live while you play.
- **Timeline:** your play sessions and the worlds you visited, in order.
- **World Library:** every world you have photos of, with search, date filters, favourites, notes and album export.
- **Unidentified:** helps identify older photos, using VRChat prints, nearby photos and your own tags.
- **Insights:** year in review, most photographed worlds, photos from this day in past years.
- **Utilities:** duplicate finder (photos go to the Recycle Bin only when you choose them) and a shareable favourites list.

The **Guide** tab in the app explains every tool in more detail.

## Privacy

- Everything stays on your PC. No accounts, uploads, analytics, tracking or ads.
- It reads only the world-join lines from VRChat's log, and the world saved in your screenshots. It never stores anything about other players.
- It never asks for your VRChat login, and it doesn't change VRChat.
- It only goes online when you check for updates (automatic checks are off unless you turn them on), or open a world page in your browser.
- You can check this yourself: **Settings › Privacy › Network activity** lists every time the app has gone online.

## Requirements

Windows 10 or 11 (64-bit). The logger uses about 50 MB of memory; the window adds about 300 MB while it's open.

## Licence

Free for personal use. © 2026 Parallum. All rights reserved. See [LICENSE.txt](LICENSE.txt). The source code is not public. Open-source components are listed in `THIRD_PARTY_NOTICES.txt`, which comes with each release.

Not affiliated with or endorsed by VRChat Inc. "VRChat" is a trademark of VRChat Inc. World names and content belong to their creators.

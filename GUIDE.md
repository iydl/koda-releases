# Koda Guide

Everything Koda can do, tool by tool. Koda lives in your menu bar as a small dog: click it to open the panel.

- [Getting started](#getting-started)
- [The panel](#the-panel)
- Tools: [Keep Awake](#keep-awake) · [Sound](#sound) · [System](#system) · [Network](#network) · [Disks](#disks) · [Battery](#battery)
- Extras: [Screenshots](#screenshots) · [Window Snapping](#window-snapping) · [Window Switcher](#window-switcher) · [Clipboard History](#clipboard-history) · [Keyboard Cleaning](#keyboard-cleaning) · [Middle Click](#middle-click)
- [Settings](#settings): [Tools](#tools) · [Menu Bar](#menu-bar) · [Alerts](#alerts) · [Shortcuts](#shortcuts) · [Permissions](#permissions) · [About and updates](#about-and-updates)
- [Privacy](#privacy) · [Uninstalling](#uninstalling)

---

## Getting started

1. Download the latest **Koda-X.Y-macOS-26+.dmg** (or **Koda-X.Y-macOS-15.dmg** on macOS 15 Sequoia) from the [Releases page](https://github.com/iydl/koda-releases/releases/latest).
2. Open it and drag **Koda** into **Applications**.
3. Open Koda from Applications. The first time, macOS may say it can't check the app: open **System Settings → Privacy & Security** and click **Open Anyway**.
4. Click the dog in your menu bar.

Koda needs macOS 15 Sequoia or newer and a Mac with Apple silicon. Run it from **Applications** so it can update itself.

## The panel

<img src="guide/0.8/overview.png" width="340" align="right">

The bar at the top switches between tools. The **gear** opens Settings and the **power button** quits Koda (it asks first, unless you tick "Don't ask again" or turn off **Ask before quitting** in Settings → General).

**Overview** (the first tab) shows a summary card for every tool: Keep Awake, the volume, CPU and memory, network speeds, free disk space and battery. Click **Open** on a card to jump to that tool.

**Edit** (top right of every tab) lets you hide cards you don't need and bring them back later.

Big tools like System and Network have **sections** (All, CPU, RAM...) in a pill bar under the title.

Long tabs **scroll** once the panel reaches its height limit. You can change the limit in Settings → General.

<br clear="right">

---

## Keep Awake

<img src="guide/0.8/keep-awake.png" width="340" align="right">

Stops your Mac (and screen) from going to sleep.

- **Click the big moon** (or its title) to turn Keep Awake on with no time limit, and click again to turn it off.
- Pick **15m, 30m, 1h, 2h, 4h** or **∞**, or set a **custom time**.
- **Keep the screen on**: when off, only the Mac stays awake and the screen can still sleep.
- **Only when plugged in**: pauses while you're on battery.
- **Stop when battery is low**: turns itself off at a battery level you choose.
- **Turn on when Koda opens**.
- **Stay awake for apps**: add apps, and your Mac stays awake while any of them is open (great for downloads or presentations).

<br clear="right">

## Sound

<img src="guide/0.8/sound.png" width="340" align="right">

- The main **volume** and which **speaker or headphones** you're using, with format, channels and delay.
- **A separate volume for every app** that's playing sound: turn Discord down without touching Spotify. Koda finds the real app even when sound comes from a browser tab or a helper process.
- **Output** and **Input** sections: switch speakers and microphones and set the microphone level.

Sliders **snap to 100%** with a small tick, so it's easy to put an app back to normal.

<br clear="right">

## System

<img src="guide/0.8/system.png" width="340" align="right">

- **CPU, GPU and memory** use with live graphs.
- **Temperatures, power use and fans**.
- **Memory pressure** and **heat** at a glance, and how long your Mac has been on.
- **Busiest apps** right now.
- Sections: **CPU** (every core), **RAM** (what's using memory), **GPU**, **Temps** (every sensor), **Mac** (model, chip, macOS and more).

<br clear="right">

## Network

<img src="guide/0.8/network.png" width="340" align="right">

- **Download and upload speeds** with a graph of the last minute.
- **Connection**: Wi-Fi or Ethernet, signal strength, latency (ping), VPN and link speed.
- **Data used** since Koda opened and since your Mac started.
- **Wi-Fi** (signal and radio details), **Internet** (latency and connection health), **Ports** (every network connection: Wi-Fi, Ethernet and more) and **Private** sections.
- **Private info is hidden** until you click Open: IP addresses, the Wi-Fi name, MAC addresses and DNS. Handy when sharing your screen.

<br clear="right">

## Disks

<img src="guide/0.8/disks.png" width="340" align="right">

- **Read and write speeds** with a graph.
- **Storage**: what's using your disk (your files and apps, macOS, swap, "can be cleared" and free space). Opens a bigger Storage window that shows what's using space and your biggest files.
- **Drives**: every connected drive, with **Eject**.
- **Speed** and **Apps**: which apps are reading and writing the most.

<br clear="right">

<img src="guide/0.8/disks-clean.png" width="340" align="right">

**Clean** finds files that are safe to remove: old temporary files, old macOS caches, old logs and crash reports, and old saved window positions. Untick anything you want to keep, then click **Clean up**.

It never touches your documents, downloads, desktop, photos, Trash or other apps' data, and only removes files older than a few days.

**Cleaned files are deleted for good** (they don't go to the Trash).

<br clear="right">

## Battery

<img src="guide/0.8/battery.png" width="340" align="right">

- **Charge** and time left, or time until full.
- **Health**, **charge cycles** and **temperature**.
- **Power right now**: how much power your Mac uses, the charger, and how long a full charge lasts at this rate.
- **Most energy right now**: which apps use the most power.
- Sections: **Health**, **Power** (power flow in and out), **Charger** (watts, volts, model) and **Apps**.

<br clear="right">

---

## Extras

Extras are off until you switch them on in **Settings → Tools**.

## Screenshots

<img src="guide/0.8/screenshots-take.png" width="340" align="right">

Screenshots that work like the Mac's own (same selection tool), with lots of options.

| Shortcut | What it does |
|---|---|
| ⌥⇧3 | Full screen |
| ⌃⌥⇧3 | Full screen, copied only |
| ⌥⇧4 | Drag to select an area (press Space for a window) |
| ⌃⌥⇧4 | Area, copied only |
| ⌥⇧6 | Click a window |
| ⌥⇧5 | Apple's screenshot toolbar (also records the screen) |

Want **⌘⇧3 and ⌘⇧4** instead? Turn on **Replace Apple's screenshot shortcuts** in Settings → Shortcuts. Apple's come back the way they were when you turn it off or quit Koda.

**After a screenshot**:
- **Save**: saved to your folder.
- **Copy**: copied, ready to paste.
- **Both**: saved and copied.
- **Ask**: the preview shows Save / Copy / Both buttons. Close it to throw the screenshot away.

You can also pick the folder and the format (**PNG, JPG or HEIC**). **Recent** shows your last 9 screenshots; right-click one for more.

<br clear="right">

<img src="guide/0.8/screenshots-name.png" width="340" align="right">

**File name**: name screenshots however you like.
- Type a name and add pieces: **App** (the app you were using), **Date**, **Time**, **Type** (Full screen, Area or Window) and **Number** (counts up).
- **Presets**: "Screenshot", "Like Apple's", "App and date" and more.
- Choose how the **date** looks (2026-12-07, 12-07-2026, Dec 7 2026...) and the **time** (14.05.09, 2.05 PM...).
- The **Example** shows what your next screenshot will be called.

**Capture**: a **timer** (3, 5 or 10 seconds), **show the pointer**, **camera sound** and **window shadow**.

<br clear="right">

<img src="guide/0.8/screenshots-preview.png" width="340" align="right">

**Preview**: the picture that pops up after each screenshot.
- **Corner**: any of the four corners.
- **Size**: small, medium or large.
- **Stays for**: 1, 3 or 5 seconds, a **custom** time (1–120 s), or **∞** until you close it. It never slides away while your pointer is on it.
- **Clicking it**: open, edit in Preview, show in Finder, or copy.
- **Buttons**: choose from Copy, Save, Edit, Open, Show in Finder, Share (AirDrop, Messages...), Keep open, Delete and Close. Put them **in any order** with the arrows.
- Show the buttons **always**, only **on hover** (they float over the picture), or **never**, as icons or icons with names.
- **Dragging it**: either **drops the picture** into any app (Messages, Discord...), or **moves the preview** anywhere on screen. With "Moves the preview", turn on **Remember where I put it** and the next preview shows up in that spot.

<br clear="right">

## Window Snapping

<img src="guide/0.8/snapping.png" width="340" align="right">

Move and resize windows instantly.

- **Click a layout** in the panel to snap the front window.
- **Drag a window** to a screen edge or corner to snap it.
- **Shortcuts** (all with ⌃⌥):

| Keys | Layout |
|---|---|
| ⌃⌥ ← → ↑ ↓ | Left, right, top, bottom half |
| ⌃⌥ U I J K | Top left, top right, bottom left, bottom right quarter |
| ⌃⌥ D F G | Left, middle, right third |
| ⌃⌥ E T | Left, right two thirds |
| ⌃⌥ ↩ | Fill the screen |
| ⌃⌥ C | Centre |
| ⌃⌥ ⌫ | Put it back how it was |

- **Gap** adds space between snapped windows.

Needs the **Accessibility** permission.

<br clear="right">

## Window Switcher

<img src="guide/0.8/switcher.png" width="340" align="right">

See every open window and jump to one.

- Hold **⌥ Option** and press **Tab** to move along, then let go. **⇧** goes back, and arrow keys, the mouse and **Esc** work too.
- Options: show **minimized windows**, and show **apps with no windows open**.

Needs the **Accessibility** permission.

<br clear="right">

## Clipboard History

<img src="guide/0.8/clipboard.png" width="340" align="right">

Koda remembers what you copy: text, links, images and files.

- Press **⌃⌥V** in any app to pick something you copied earlier and paste it.
- **Pause** stops recording for a while.
- Choose how many items to keep, and whether text history is **remembered after quitting** (images never are).
- Copies from **password managers** and anything marked secret are **never saved**.

<br clear="right">

## Keyboard Cleaning

Locks the keyboard for a moment so you can wipe it without typing anything. Press **Done** or wait for the timer to unlock it. Needs the **Accessibility** permission.

## Middle Click

Tap or click with **three fingers** on the trackpad to middle click, for example to open links in a new tab or close browser tabs. Needs the **Accessibility** permission.

---

## Settings

Click the **gear** in Koda's panel.

**General**: the **layout** (Compact, Regular or Spacious), the **panel height** before it scrolls, **Open Koda when I log in** and **Ask before quitting**.

### Tools

<img src="guide/0.8/settings-tools.png" width="560">

Switch any tool or extra **on or off**. Tools that are off don't run at all and use no battery.

The **eye** hides a tool's tab while it keeps working. For example, keep the Window Switcher running without its tab in the panel.

### Menu Bar

<img src="guide/0.8/settings-menubar.png" width="560">

Show **live numbers next to the dog** in your menu bar: CPU, memory, GPU, CPU temperature, download and upload speed, free space, battery and battery time left. **Color by level** turns them yellow or red when something needs attention.

### Alerts

<img src="guide/0.8/settings-alerts.png" width="560">

Notifications when something needs you: the Mac **running hot**, an app **using lots of CPU**, **memory almost full**, **internet down** (and back), **disk almost full**, **battery low** and **fully charged**. **Test** sends a sample notification.

### Shortcuts

<img src="guide/0.8/settings-shortcuts.png" width="560">

Every keyboard shortcut in Koda in one place.

- **Click a shortcut**, then press the new keys. **Esc** cancels and **Delete** removes it.
- The **×** removes a shortcut, and the **↺** puts back Koda's default.
- If the keys are already used by another Koda shortcut, Koda moves them and tells you.
- A ⚠️ means another app or macOS already uses those keys.
- **Replace Apple's screenshot shortcuts** lives here too.

### Permissions

Shows which macOS permissions Koda has (Accessibility, Screen Recording, Full Disk Access, Location, Notifications...), what each one is for, and a button to turn it on. Koda only asks for a permission when a tool that needs it is switched on.

### About and updates

- Your version, the **Terms of Service** and **Acknowledgements**.
- **Updates**: Koda checks for new versions shortly after it opens and every few hours, and downloads them in the background. An **Update** button then appears in the panel, and you get one notification. **Nothing installs until you click Update** (or quit Koda with an update waiting).
- Clicking Update shows **what's new** first, then restarts Koda on the new version. After updating, a **What's New** window lists the changes.
- **Check now** checks straight away. You can turn off automatic checks, the release notes and What's New.

---

## Privacy

No accounts, ads, tracking or analytics. Everything Koda measures stays on your Mac. It only goes online to check for updates (GitHub) and to test your connection and public IP in the Network tab (Cloudflare). See the [Terms of Service](TERMS.md).

## Uninstalling

Quit Koda (power button in the panel), then drag **Koda** from Applications to the Trash. If you used **Replace Apple's screenshot shortcuts**, quit Koda first so Apple's shortcuts are put back.

Problems or ideas? [Open an issue](https://github.com/iydl/koda-releases/issues).

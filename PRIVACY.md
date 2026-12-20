# Koda Privacy Policy

Last updated: December 16, 2026

Koda is a menu bar app that runs on your Mac. It has no accounts, no ads, no tracking and no analytics. Koda's developers do not run any server that receives your data, and they never see, collect, sell or share it.

## What stays on your Mac
- Everything Koda measures (CPU, memory, battery, disks, network speed, sound and so on) is read on your Mac and never sent anywhere.
- **Clipboard history** stays in memory unless you turn on Remember after quitting. Saved text, links, file paths, dates and source app identifiers go in ~/Library/Application Support/Koda/clipboard.json. Clipboard images stay in memory. Koda skips copies marked concealed, transient or auto-generated and tries to skip known password apps. Unmarked secrets may still be captured. Pause history before copying sensitive information.
- **Screenshots** are staged in Koda’s Pending Screenshots folder in Application Support, including clipboard-only captures. Disposable files are normally removed after copying or closing the preview. Failed saves and interrupted captures may remain there for recovery. Saving, opening, editing or revealing a capture places it in your chosen screenshot folder.
- **Shelf** stores text, links and file references in preferences. Pasted images and custom timer sounds are kept in Koda’s Application Support folders.
- **Display** stores pending color and brightness previews in preferences so it can attempt recovery after an interruption.
- Your settings are kept in Koda's standard macOS preferences.
- Koda does not write your clipboard, files, file paths or anything you type to logs.

## When Koda uses the internet
These features can make network requests when you use Koda.

- **Updates:** checking for and downloading updates from GitHub (github.com and raw.githubusercontent.com). After an upgrade Koda may also fetch release notes when automatic checks and What’s New are enabled. You can turn automatic checks off in Settings → About.
- **Network tab:** a connection test and your public IP address, from Cloudflare (1.1.1.1).
- **Weather tab:** Koda sends search text to Open-Meteo for city suggestions and coordinates rounded to two decimal places for forecasts. My Location also uses Apple’s geocoding service with rounded coordinates to find the city name. Koda stores a manually selected city and its coordinates in preferences.
- **Media tab:** displaying Spotify artwork can automatically load an image from the address supplied by Spotify. When you click a song, album or artist, its name (or the Spotify track ID) is looked up with Apple (itunes.apple.com) or Spotify (open.spotify.com).

These services see your IP address, like any website you visit, and have their own privacy policies.

## Permissions
Koda asks macOS for a permission only when you switch on or use the tool that needs it:
- **Accessibility:** window snapping, the window switcher, keyboard cleaning and shortcuts.
- **Screen Recording:** screenshots.
- **System Audio Recording:** changing each app's volume in the Sound tab. Sound is never recorded or saved.
- **Full Disk Access (optional):** seeing every folder in the storage map.
- **Location:** the weather where you are, and your Wi-Fi network name in the Network tab.
- **Automation (Spotify and Music):** playing, pausing, skipping and their own volume in the Media and Sound tabs.
- **Notifications:** timers and alerts you switch on.

You can turn any of them off at any time in System Settings → Privacy & Security.

## Children
Koda doesn't collect personal information from anyone, including children.

## Changes
If this policy changes, the new version comes with Koda and is on its download page.

## Contact
Questions: open an issue at github.com/iydl/koda-releases.

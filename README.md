# Hex Saver

An animated 3-D hexagon **screen saver and live wallpaper for Windows**, with a clock, weather, your Windows notifications, optional photos, and a music visualizer that moves to whatever the PC is playing.

## Download

**[Download HexSaver-Setup.exe](../../releases/latest/download/HexSaver-Setup.exe)** (about 110 MB, everything in one file)

1. Run the installer. It needs no administrator rights and installs for the current user only.
2. Leave the boxes ticked to use it as your screen saver and turn on the live wallpaper.
3. That's it. Settings open from the Start menu or the desktop shortcut.

The installer is not code-signed, so Windows may show **"Windows protected your PC"**. Choose **More info**, then **Run anyway**.

**Needs:** 64-bit Windows 10 (version 1809 or later) or Windows 11.

## What you get out of the box

- **Your own desktop picture as the background**, with the tile, edge and glow colors matched to it.
- **Neon hex tiles** that ripple on their own and react to the mouse.
- **Music visualizer** on both the wallpaper and the screen saver: Pulse style, everything combined (Stereo and Surround layouts are a choice in Settings), tiles that fade with the volume. With nothing playing, the field is calm.
- **Song name and buttons** on one slim line in the lower middle: previous, play / pause, next, and a full-screen button. Works with any player Windows shows in its volume flyout (Spotify, a browser, Media Player). On the screen saver, Space and the arrow keys work too.
- **Full-screen settings:** in full screen, the sliders button on the song line opens a small panel for that view only: visualizer style, a new style with every song, sound layout, what is on screen (time, date, weather, info lines, notifications, the song line) and background. **Match desktop** puts it back to what the desktop shows. The panel also sets the tile style and colors, and one switch makes everything (style, background, tiles and colors) change at random with every song. The background can be the same one as the Hex Saver desktop, a slideshow of your own photo folder, or a new random picture with every song (from your photos, the built-in pictures, or both).
- **Clock** with seconds, date, weather, network speed and free disk space.
- **Notifications** floating on the tiles, if Windows notifications are switched on for you.
- **Visual quality on Auto:** it checks the graphics chip, processor, memory and screens and picks what the PC can draw smoothly.

Everything can be changed in Settings; nothing changes until you press **Apply now**.

## Music visualizer

Three styles (Skyline, Pulse, Tide), each in three sound layouts:

- **Combined:** everything together.
- **Stereo:** the left speaker moves the left half of the screen, the right speaker the right half.
- **Surround:** front left and right, center, and rear left and right each get their own place. Windows hands apps the sound as left and right only, so the center and rear are worked out from the mix.

It follows whatever comes out of the speakers or headphones, from any app.

While it is showing music, the screen stays on: no screen-off, screen saver or lock from sitting still while you listen. With nothing playing, or with the desktop covered, the PC sleeps and locks as usual.

## It keeps running

- Starts with Windows.
- Stops drawing when nobody can see it (screen off, locked, asleep, desktop fully covered) and picks up again afterwards, including after sleep and hibernate.
- Comes back by itself if Explorer restarts, a page crashes or hangs, the graphics driver restarts, or the wallpaper process is ended unexpectedly.

## Privacy

- **Sound:** measured on your PC in memory to move the tiles. Never recorded, saved or sent anywhere. Turn it off in Settings > Music visualizer.
- **Weather:** the only part that uses the internet. Open-Meteo (free, no account) gets your town name or rough coordinates, at most every 20 minutes. Turn it off in Settings > Clock & info.
- **Notifications:** read from a copy of Windows' own notification list on your PC. Nothing is changed or sent.
- No account, no telemetry, no ads.

## Uninstall

Windows Settings > Apps > Installed apps > Hex Saver > Uninstall. It removes the startup entry and the screen saver setting if they are still Hex Saver's, and asks before deleting your settings.

---

This repository hosts the installer only; see [Releases](../../releases).

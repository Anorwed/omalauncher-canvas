# canvas

A home page for [Omalauncher](https://github.com/SimonSchubert/omalauncher) that pans and zooms like
a map. It starts empty: long-press an empty spot (or tap **add** in the bar) to put something where
you pressed, then drag things wherever you like.

![canvas](preview.png)

- **clock**: the time, the date and the next alarm
- **battery & system**: the charge, the memory and the disk
- **now playing**: what plays, with previous, play/pause, next and a slider to seek
- **note**: a markdown note, saved into a folder of the phone or into `/sdcard/Documents/Notes`
- **app**: any installed app's icon; a tap opens it, and it follows the app when it updates
- **folder**: up to twelve apps under one icon; an icon dragged onto a folder moves into it, and a
  long press inside takes it out again

The pencil in the bar turns on editing, where a cross removes what it is on. Pinch to zoom, drag to
pan, and the button with a frame fits everything on the screen.

## Install

Save `canvas.owl` into `~/.config/omalauncher/widgets/`. The launcher adds a page for it within a
second; to make it the page home opens on, set `home-page` in `~/.config/omalauncher/style/style.toml`
to that page's number, or just swipe to it.

```
cp canvas.owl ~/.config/omalauncher/widgets/
owl-check ~/.config/omalauncher/widgets/canvas.owl   # prints its errors and a PNG of it
```

It needs `owl: 23`, so Omalauncher 1.5.0 or newer.

## What it reads and runs

It reads the phone's apps (names, packages, icons), the battery, memory and storage, what plays and
the alarm, and it runs `omalauncher folders` to list the phone folders Linux can reach, plus
`omalauncher put` (or `mkdir` and `printf`) to save a note. Nothing leaves the phone.

## Licence

MIT, see [LICENSE](LICENSE).

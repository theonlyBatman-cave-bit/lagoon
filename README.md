# Lagoon

A pill that sits at the top of your Windows screen and opens into tasks, notes,
folders, reminders, media controls and system readouts. Click it, scroll it, and
it gets out of the way during fullscreen video.

![Lagoon open over the desktop](img/tasks.png)

> **Modified build.** Lagoon is a modified version of
> [Dynamic Island for Windows](https://github.com/devcode90/Dynamic-Island-for-Windows)
> by **Himanshu** ([@devcode90](https://github.com/devcode90)), used under the MIT
> licence. The original mod — its architecture, Direct2D renderer and spring
> animations — is his work. The changes listed below are mine.
>
> If you only want the mod, install the original.

---

## Screens

| Add a task | Add a note |
|---|---|
| <img src="img/task-add.png" width="420"> | <img src="img/note-add.png" width="420"> |
| **Notes** | **Volume mixer** |
| <img src="img/notes.png" width="420"> | <img src="img/mixer.png" width="420"> |

Inherited from the original project — screenshots from its README, same island:

| Media | Clipboard | Over the desktop |
|---|---|---|
| <img src="img/upstream/media-v2.png" width="280"> | <img src="img/upstream/clipboard-tab.png" width="280"> | <img src="img/upstream/desktop.png" width="280"> |

## What this build adds

- **Tasks** with done state, due times and reminders, saved between sessions
- **Notes**, with folders for both notes and tasks
- **Smooth drag-to-reorder** in both lists
- **Task links** that open a file or a URL
- **Volume mixer** tab (per-app volume sliders and mute)
- **Hidden tray icons** tab (view and launch running tray apps; optional taskbar control)
- **Safe storage** — atomic writes, two rotating backups, and a refusal to
  save over a list that could not be read (see *Your data* below)
- **JSON export** of every task and note

## Network & external servers

Lagoon only contacts external servers for the modules below (plain HTTPS GET):

| Host | What is sent | When | Setting to disable |
| :--- | :--- | :--- | :--- |
| `wttr.in` | City name (or IP geolocation if blank) | 3 s after start, then every 15 min | **Weather module** (on by default) |
| `lrclib.net` | Track title, artist, album, duration | While any lyrics view is open | **Lyrics module**, **Lyrics in the media tab**, and right-click **Collapsed lyrics** (all off by default) |
| `en.wiktionary.org`, `api.dictionaryapi.dev`, `en.wikipedia.org` | Your submitted search text | Only on Quick Lookup submit | **Quick Lookup** (off by default) |

## Install

1. Install [Windhawk](https://windhawk.net/).
2. Open Windhawk → **Create new mod** → replace all the template text with the
   contents of `lagoon-island-for-windows.wh.cpp`.
3. Compile, then enable the mod.

If you were running *Dynamic Island for Windows*, disable it first — otherwise
two islands appear.

Windows 10/11, 64-bit. The mod compiles inside Windhawk; no separate toolchain
is needed.

## Your data

Tasks and notes are stored per Windows user, inside Windhawk's mod storage folder:

```
<Windhawk storage>\tasks\<user SID>\tasks.dat
<Windhawk storage>\notes\<user SID>\notes.dat
```

Each file has two rotating copies next to it (`.bak` and `.bak2`).

**It is plain text. Back it up yourself if it matters.** Open the folder
context menu on the tasks or notes list and choose **Export tasks & notes to
JSON** to get everything in one file.

What the storage layer guarantees:

- A save never partially overwrites the file — it writes a temporary file and
  swaps it in.
- If the saved list cannot be read at startup, saving is **disabled** for that
  session instead of overwriting it with an empty list.
- An empty list is written as an empty list, never as a deleted file.
- Unchanged data is not rewritten, so repeated actions cannot rotate a good
  backup out of existence.

Enabling **Hidden Icons - control from the island** (off by default) lets you
toggle `IsPromoted` in `HKCU\Control Panel\NotifyIconSettings\<key>`. That
change is written to Explorer's tray settings permanently and remains after
Lagoon is disabled or removed.

## Known limitations

- **Notifications on the island are off by default.** Windows toasts on the
  island are still being fixed; turn them on in the mod settings if you want
  to try them. Task reminders are separate and work.
- **Hidden Icons reads Explorer's tray registry keys.** Windows feature updates
  can change those keys; disable the **Hidden Icons tab** first if icons
  misbehave after an update.
- Tasks and notes are held in memory and written on change; there is no
  cross-device sync.
- No installer, no update channel: you update by replacing the mod source.
- The name "Dynamic Island" and the iOS look belong to Apple. This is an
  independent, unaffiliated project.

## Licence

MIT. The upstream copyright notice applies — see [LICENSE](LICENSE).

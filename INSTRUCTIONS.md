# SumatraLister — instructions

Step-by-step guide to installing, configuring and troubleshooting the plugin. For how it
works, what was tested and what wasn't, see `README.md`. Every setting is documented in
detail in `SumatraLister.ini`.

> **Heads-up:** the plugin was tested against a stand-in and against a real SumatraPDF 3.4.6 (under
> Wine), but not against a real Total Commander, so the menu names below follow Total Commander's usual
> layout and may differ slightly in your version. `README.md` lists exactly what is and isn't verified.

---

## 1. What you need

- **Total Commander** — 64-bit (`TOTALCMD64.EXE`) or 32-bit (`TOTALCMD.EXE`). The plugin must
  match it: **`SumatraLister.wlx64` for 64-bit, `SumatraLister.wlx` for 32-bit.**
- **SumatraPDF** installed (installer or portable). The download page on Sumatra's own site is
  <https://www.sumatrapdfreader.org/download-free-pdf-viewer> — and `#search=` links need Sumatra 3.4 or
  newer, `.ofd` files 3.7 or newer (3.7 was a pre-release build when this was checked; the stable
  release was 3.6.1).
- **The plugin file.** No prebuilt binary is included — build it first (section 2).

> **Compatibility:** the plugin shows Sumatra inside Total Commander using Sumatra's `-plugin`
> command-line mode. Sumatra's user-facing documentation doesn't list that option (its source still
> handles it), and the problem reported by other plugins that embed Sumatra this way is that Sumatra 3.5
> and later takes keyboard focus from Total Commander's file panel in Quick View — see
> `KeepFocusInQuickView=` below. The plugin has been tested with a real SumatraPDF 3.4.6 (under Wine) but not with Total Commander or Sumatra 3.5 and later, so
> **test with the versions you actually use.** If the preview pane says SumatraPDF "exited" or "did not
> appear in this pane", see section 9 and `README.md` ("Compatibility").

## 2. Build the plugin (once)

With Visual Studio and CMake, from the folder containing `CMakeLists.txt`:

```
cmake -S . -B build64 -A x64
cmake --build build64 --config Release
```

The result is `build64\Release\SumatraLister.wlx64`. For 32-bit Total Commander use
`-A Win32` (and a separate folder such as `build32`); that produces `SumatraLister.wlx`.
MinGW users: see *Building* in `README.md`.

## 3. Install into Total Commander

1. Copy the `.wlx64` (or `.wlx`) file to a folder you'll keep, for example
   `C:\Tools\Totalcmd\Plugins\SumatraLister\`. **Optionally** copy `SumatraLister.ini` into the
   *same* folder — the plugin looks for its settings and writes its log next to itself.
2. In Total Commander: **Configuration → Options… → Plugins → Lister plugins (WLX) →
   Configure**, then **Add** and select the file.
3. Check that the plugin's detect string lists the formats (`EXT="PDF" | EXT="CHM" | …`).
4. If another plugin already claims some of these extensions, move SumatraLister above it in the
   list — Total Commander uses the first plugin whose detect string matches.
5. Select a PDF, EPUB, CBZ… and press **F3**. You should see "Opening in SumatraPDF…" for a
   moment, then the document. **Ctrl+Q** (Quick View) is supported as well.

> Total Commander keeps plugin DLLs loaded while it runs, so **close it before replacing the
> file** with a newer build.

## 4. Everyday use

- Once the document has focus, Sumatra's own keys apply: scrolling, page keys, zoom, and so on.
- **Find:** Lister's Find (F7) is handed to Sumatra's own find bar. Ctrl+F inside the document works as well.
- **Copy / Select all** from Lister's menu are forwarded to Sumatra. They work by sending keystrokes,
  so the Lister window must be in the foreground.
- **Next / previous file** in Lister reuses the same pane.
- **Print:** use Lister's Print command (or Ctrl+P inside the document) to get Sumatra's print dialog.
- **File-list thumbnails** come from Windows' own thumbnail handlers, not from this plugin, so what
  you see depends on the handlers installed on your machine. Turn off with `ThumbnailsEnabled=0`.
- If Sumatra stops unexpectedly, the pane says so instead of staying blank. Re-open the file to retry.

**Which files does it open?** By default: PDF, AI, EPUB, MOBI/PRC/AZW/AZW3, FB2/FB2Z/FBZ/ZFB2, DjVu
(DJVU/DJV), CHM, XPS/OXPS, OFD (needs Sumatra 3.7+) and comic archives (CBZ/CBR/CB7/CBT). Current
SumatraPDF can open more — plain text, images, RTF, CAJ and **Markdown** — but claiming those would replace
Total Commander's own viewers (or, for CAJ, trigger a converter-download prompt), so they're opt-in: see
`ExtraExtensions=` in section 5. Markdown is worth a look: Sumatra *renders* it (through WebView2 when that
is installed, otherwise the older IE control) instead of showing the source, so enable `MD` if you read
`.md` files more than you edit them. HTML pages aren't a Sumatra format.

## 5. Settings (`SumatraLister.ini`)

Put the file next to the plugin. **Settings are read when the plugin is first used in a Total
Commander session — restart Total Commander after editing.** Only change what you need; blank or
missing keys use the defaults. Some useful recipes (all under `[Settings]` unless shown):

| I want to… | Put this in the INI |
|---|---|
| Follow Total Commander's light/dark theme | `AutoNightMode=1` (needs a Total Commander version that sends the Lister dark-mode notification, TC 10 or newer) |
| Always read in inverted colours | `NightMode=1` |
| Use a portable or non-standard Sumatra | `SumatraPath=D:\Tools\SumatraPDF\SumatraPDF.exe` |
| Open untrusted files more safely | `RestrictMode=1` — Sumatra then turns **everything** restricted off: document links, printing, copying text and saving settings (so Lister's Copy and Print won't work) |
| Different defaults for comics | add a section: `[CBZ]` then `DefaultView=continuous single page` and `DefaultZoom=fit width` (same for `[CBR]` etc.) |
| Handle only some formats | `EnabledExtensions=PDF,EPUB` (see the note below) |
| Also open Markdown (rendered), CAJ, RTF… | `ExtraExtensions=MD,CAJ` — the INI lists what is available and why these aren't on by default |
| Stop Quick View losing keyboard focus to the preview | on by default (`KeepFocusInQuickView=1`); set `0` to switch it off |
| Keep the plugin's Sumatra away from my own Sumatra settings | `SettingsDir=%LOCALAPPDATA%\SumatraLister` — the embedded Sumatra gets its own settings file; copy your `SumatraPDF-settings.txt` in to carry preferences over |
| Give a slow machine more time to embed | `EmbedTimeoutMs=10000` (allowed range 500–30000) |
| Open the file externally if embedding fails | `FallbackToShellOpen=1` |
| Never show thumbnails from this plugin | `ThumbnailsEnabled=0` |
| Make fallback printing silent (scripts) | `InteractivePrintFallback=0` |

**Two rules that trip people up**

- **Quotes.** Windows' INI reader silently removes one pair of quotes wrapping a whole value. That's
  fine for a path, but it corrupts a command like `"C:\Editor\ed.exe" -n%l "%f"`. Wrap such a value in
  *single* quotes: `InverseSearchCommand='"C:\Editor\ed.exe" -n%l "%f"'`.
- **`EnabledExtensions`/`ExtraExtensions` and Total Commander's stored list.** Total Commander may keep the detect
  string it saw when the plugin was first added. After changing either list, restart; if the
  old list still applies, remove and re-add the plugin or edit its detect string in the same
  Lister-plugins dialog. A non-blank value that matches nothing (a typo, or spaces instead of commas)
  enables *nothing*, by design.

## 6. Optional hotkeys (off by default)

Both are registered **system-wide** while a Lister pane is open, so they can take over a combination
another program uses. That's why they are opt-in and remappable.

| Feature | Enable | Default combo | Change the combo |
|---|---|---|---|
| Pop out: reopen the file in a normal, full SumatraPDF window (Save As, annotations, rotation…) | `EnablePopOut=1` | `Ctrl+Alt+O` | `PopOutHotkey=Ctrl+Shift+F9` |
| Diagnostic snapshot to the clipboard (for bug reports) | `EnableDiagnosticHotkey=1` | `Ctrl+Alt+D` | `DiagnosticHotkey=Ctrl+Alt+Shift+D` |

A combo is one or more of `Ctrl`, `Alt`, `Shift`, `Win` plus **one** key: a letter, a digit, or `F1`–`F24`.
At least one modifier is required. An invalid value falls back to the default (noted in the log).
If another program already owns the combination nothing happens — see Troubleshooting.

## 7. LaTeX users

- **Jump from the PDF to your source:** double-click a spot in the PDF. This needs SyncTeX data next
  to the PDF (compile with `-synctex=1`; without it Sumatra says "No synchronization info at this
  position") and an inverse-search command.
- **Best way to set the command: once, inside Sumatra** (press Ctrl+K in a running Sumatra window and
  choose "Set Inverse Search Command Line", or use its Settings/Options, depending on version). That's
  what Sumatra's documentation recommends.
- The plugin can also supply it via `InverseSearchCommand=`. Sumatra's current documentation doesn't say
  whether that gets stored, but the command line *is* Sumatra's own `InverseSearchCmdLine` setting, so it
  probably does — which would also affect Sumatra outside this plugin. Prefer the one-time setup, or set
  `SettingsDir=` so the plugin's Sumatra uses its own settings.
- If double-clicking does nothing, check Sumatra's `EnableTeXEnhancements` setting.

## 8. Deep links (advanced)

A path handed to the plugin may carry parameters after `#`, combined with `&`:
`C:\book.pdf#page=5&search=hello%20world`, `…#dest=Chapter3`, `…#forwardsearch=C%3A%5Csrc%5Cmain.tex:123`,
`…#pwd=secret`. They only matter when *another tool* (a script, another plugin, a custom command) passes
such a path to the plugin; an ordinary F3 on a file never has one, and no built-in
Total Commander way to type one has been verified. Two cautions: `pwd=` places the password on Sumatra's command line,
where other programs of the same user can read it; `search=` needs Sumatra 3.4+; and `pwd=` needs a Sumatra
that has a `-pwd` option — **the real 3.3.3 and 3.4.6 builds don't**, so the plugin leaves the password out for versions
before 3.5 (it would be taken for a file name) and Sumatra simply asks for it. Which later version introduced it is not
known to the plugin, and the working case on a newer Sumatra is untested.

## 9. Troubleshooting

**First step: turn on the log.** Set `DebugLog=1`, restart Total Commander, reproduce the problem, then
open `SumatraLister.log` in the plugin's folder (it restarts itself at about 2 MB).

- **The plugin won't load / Total Commander reports it can't load the DLL** — wrong bitness (`.wlx64`
  needs 64-bit Total Commander, `.wlx` needs 32-bit), or a build that depends on a runtime that isn't
  installed. The CMake build is set up to avoid that (static runtime); a hand-built DLL may not be.
- **"SumatraPDF could not be found or started."** — Sumatra isn't installed, or isn't where the plugin
  looks. Install it from <https://www.sumatrapdfreader.org/download-free-pdf-viewer> or set `SumatraPath=`.
  The plugin looks, in order, at `SumatraPath`, the registry, standard install folders, its own folder, then
  folders listed in `PATH` — **never the current directory**, on purpose.
- **"SumatraPDF exited (code N) before it could be shown here."** — Sumatra started and ended straight away.
  Likely causes: this SumatraPDF version can't open that file type; the same file is already open in another
  SumatraPDF window (close it and retry); or this version no longer supports being embedded (`README.md`,
  "Compatibility"). With `DebugLog=1` the log records the exit code.
- **"SumatraPDF started but did not appear in this pane in time."** — Sumatra kept running but never showed up
  inside the pane. Try a larger `EmbedTimeoutMs`; if it still fails, this version may not support embedding.
  You might see an ordinary SumatraPDF window flash on screen first.
- **"OFD files need SumatraPDF 3.7 or newer (installed: …)."** (also RTF and LIT) — that file type needs a newer
  Sumatra than the one the plugin found. Update it; 3.7 and later may be pre-release builds, listed at
  <https://www.sumatrapdfreader.org/prerelease>.
- **"SumatraPDF closed unexpectedly while viewing this file."** — usually a damaged file. Try it in
  Sumatra directly; re-open it to retry.
- **A password-protected PDF asks for its password even though the link had `#pwd=`** — SumatraPDF 3.4.6 and earlier have no
  `-pwd` option, so the plugin doesn't pass it (see section 8); type the password into Sumatra's prompt as usual. With
  `DebugLog=1` the log says "Not passing pwd=…".
- **A file type isn't opened by the plugin** — check that its extension is in the default list or in
  `ExtraExtensions=`, isn't excluded by `EnabledExtensions=`, and that Total Commander's stored detect string
  includes it (section 5: re-add the plugin or edit the detect string). `DebugLog=1` logs any invalid
  `ExtraExtensions` entry. For CAJ files, open one once in Sumatra itself first to accept its converter download.
- **In Quick View the cursor keys, Tab or Ctrl+Q stop working once a preview opens** — reported for Sumatra 3.5
  and later, which takes keyboard focus from Total Commander's file panel. The plugin hands focus back by default
  (`KeepFocusInQuickView=1`); it works against a real Sumatra 3.4.6 under Wine but hasn't been tested with Total Commander itself, so if it doesn't help, tell me the
  Sumatra version and send a diagnostic snapshot, and set it to `0` if it causes trouble.
- **Esc, N or P don't act on Total Commander while the preview has focus** — keys typed into the embedded Sumatra go
  to Sumatra, not to Total Commander's Lister, and the plugin can't forward them (reported for other Sumatra-embedding
  plugins too). Click the file list, or use Lister's menu.
- **Another viewer still opens these files** — check the plugin order and detect string (section 3);
  another plugin may be matching first.
- **A hotkey does nothing** — another program probably owns that combination. With `DebugLog=1` look for
  `RegisterHotKey … failed`, then pick a different combo.
- **My settings aren't applied** — restart Total Commander; check the file is named exactly
  `SumatraLister.ini` and sits next to the plugin DLL.
- **Sumatra looks different when I use it on its own** — you probably set `BackgroundColor=` or
  `InverseSearchCommand=`; Sumatra may store those (see the INI). Blank them here, then reset the value in Sumatra
  itself (for the colour, the `MainWindowBackground` value in its settings file) — or set `SettingsDir=` so the
  plugin's Sumatra uses its own settings from now on.

**Reporting a problem:** set `EnableDiagnosticHotkey=1` and `DebugLog=1`, restart, reproduce the problem,
and with a Lister pane open press the diagnostic hotkey (default `Ctrl+Alt+D`). A message confirms the
copy; paste the result into your report. It contains the plugin and Sumatra versions, the detected path, your
effective settings and the recent log, and never a deep link's password, search text or an inverse-search
command (they are replaced by `"***"`, in the debug log as well).

## 10. Updating and uninstalling

- **Update:** close Total Commander, replace the plugin file (keep your INI), start it again.
- **Uninstall:** remove it from *Lister plugins (WLX)* in Total Commander's options, close Total
  Commander, then delete the plugin folder (the INI and log are in it). If you used
  `BackgroundColor=` or `InverseSearchCommand=`, see the last Troubleshooting item to reset Sumatra.

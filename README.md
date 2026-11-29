# SumatraLister — a Total Commander Lister plugin powered by SumatraPDF

SumatraLister (`SumatraLister.wlx` for 32-bit, `SumatraLister.wlx64` for 64-bit
Total Commander) previews **PDF, EPUB, MOBI/Kindle, FB2, DjVu, CHM, XPS/OXPS, OFD and comic
archives (CBZ/CBR/CB7/CBT)** — and, if you opt in, anything else your SumatraPDF can open
(Markdown, CAJ, RTF, plain text, images…) — inside the Lister (F3) pane by embedding SumatraPDF
itself, using SumatraPDF's own built-in `-plugin <HWND>` embedding mode. You get
Sumatra's real renderer, search, selection and keyboard handling — not a re-implementation.

Package contents: `SumatraLister.cpp` (the plugin, single file), `SumatraLister.def`,
`SumatraLister.ini` (fully commented settings template), `CMakeLists.txt`, this
`README.md`, `INSTRUCTIONS.md` (step-by-step install/usage/troubleshooting guide), and `tests/` (the end-to-end verification harness, see *Tests*).

---

## Compatibility — read this first

This plugin works by launching `SumatraPDF.exe -plugin <window handle> <file>`, which makes Sumatra create
its window *inside* a window the plugin provides. **That option is missing from SumatraPDF's user-facing
command-line reference** (re-read in November 2026; its pages describe the 3.7 pre-release, while the stable
release was 3.6.1), which also says Sumatra treats anything it doesn't recognise as an option as a file name.
**It is, however, still in Sumatra's source code:** `src/Flags.cpp` on GitHub master has `Plugin` in its flag
table and a branch commented `-plugin [<URL>] <parent HWND>` ("become the parent of a frameless SumatraPDF …
for embedding it into a browser plugin"). That is an excerpt returned by a search — I could not open the whole
file, and its date isn't certain. An earlier version of this README treated the omission as a sign the option
might be gone; the source shows it is only undocumented, so that was overstated.

What is publicly known about embedding Sumatra in Total Commander:

- **The one reported defect is keyboard focus in Quick View.** sLister has an open issue
  ([sumatrapdf #3798](https://github.com/sumatrapdfreader/sumatrapdf/issues/3798)): with Sumatra 3.5 and
  later, showing a document in Quick View moves the keyboard focus out of Total Commander's file panel into
  the embedded Sumatra, so the cursor keys, Tab and Ctrl+Q stop reaching Total Commander until you switch
  windows and back. Sumatra 3.4.6 and earlier don't do it. The thread shows embedding itself still working.
- The author of TCSumatraPDF wrote in 2023 that he "had to completely rewrite the plugin" to run Sumatra as a
  separate program instead of using its embedding capabilities.
- **This plugin has been tested against a stand-in for SumatraPDF only — never against a real SumatraPDF or
  Total Commander.** Please test with your actual versions before relying on it.

**What the plugin does about the focus problem.** It never takes focus after embedding (it only passes focus
on when Total Commander asks for it), so the grab comes from Sumatra. With `KeepFocusInQuickView=1` (the
default) it compensates: it remembers which window had keyboard focus just before launching Sumatra, and for
the next ~600 ms, if focus has moved into the pane *and Total Commander did not ask for that* (Tab into Quick
View is respected), it gives focus back. It acts only when the pane sits in Total Commander's *main* window
(Quick View); an F3 Lister window, which should keep Sumatra focused, is left alone. Verified against a
stand-in that grabs focus the way the issue describes, with a control showing the stand-in really does keep
focus when the guard is off. Whether it cures the real symptom is **untested**; set `KeepFocusInQuickView=0`
to switch it off.

If embedding doesn't work, the plugin says so instead of showing a blank pane (verified against the stand-in):

- Sumatra **exits at once** (it doesn't honour `-plugin`, or it handed the file to an already-running
  window): noticed immediately rather than after the timeout; the pane says "SumatraPDF exited (code N)…"
  and `DebugLog=1` records the exit code.
- Sumatra **keeps running but never appears** in the pane within `EmbedTimeoutMs`: it is terminated and the
  pane says it did not appear in time.
- Sumatra is **too old for that file type** (OFD, RTF, LIT need 3.7+): the pane names the type, the
  minimum version and the installed version.
- With `FallbackToShellOpen=1` the file is also opened in its default application.

What a Sumatra that ignored `-plugin` would probably look like — an inference from the documentation, not
something observed: it would treat `-plugin` and the window number as file names and open the real file in
an ordinary SumatraPDF window, which the plugin then closes after the timeout, so you might see a normal
Sumatra window flash on screen before the "did not appear in time" message.

Also reported, and **not** handled here: while the embedded Sumatra has keyboard focus, keys that Total
Commander's Lister uses itself (Esc, N/P for next/previous file, the 1–8 mode keys) go to Sumatra, not to
Total Commander. The WLX SDK says Lister "will subclass your window to catch some hotkeys like 'n' or 'p'",
which only helps for keys delivered to the plugin's own window, not to a child owned by another process;
TCSumatraPDF's notes list N and P as keys both programs want. Sumatra also documents that
page/view/zoom/destination commands go to an already-running SumatraPDF when the document is open there (its
`ReuseInstance` setting); whether `-plugin` launches are exempt is unknown, so a file that is open in a normal
Sumatra window may show the "exited" pane.

Options if embedding fails with your Sumatra: point `SumatraPath=` at an older build (the issue thread says
older versions still work), use one of the other plugins, or consider a variant that runs Sumatra as a
separate program (not built, and not testable without a real Sumatra).

## API correctness

An earlier version of this plugin was written largely from memory of the Total
Commander plugin API and of SumatraPDF's command line, and parts of it were simply
wrong. Everything below was found and fixed by checking against the primary sources
(the official [WLX SDK](https://github.com/ghisler/WLX-SDK) and SumatraPDF's official
command-line reference) and, where possible, by actually running the code:

- **`ListSendCommand` was built on constants that don't exist** (`LCS_RESIZE`,
  `LCS_NEXT`, `LCS_BACKGND`, …). The real command set is only `LC_COPY`,
  `LC_NEWPARAMS`, `LC_SELECTALL`, `LC_SETPERCENT`. "Auto night mode" listened for a
  nonexistent constant and was silently inert; it now follows the real
  `LC_NEWPARAMS` + `LCP_DARKMODE`/`LCP_DARKMODENATIVE` flags.
- **`ListPrint[W]`'s `Margins` parameter is `RECT*`, not `RECT` by value** — a genuine
  ABI mismatch (stack corruption under `__stdcall`).
- **`-forward-search` takes the PDF as its own third argument**
  (`-forward-search "<source>" <line> "<pdf>"`), not via the trailing file argument
  that `-page`/`-named-dest` use. An earlier version got this wrong.
- **Sumatra's settings-file side effects.** `-bg-color` is documented as deprecated and as only setting a
  value in `SumatraPDF-settings.txt`. `-inverse-search` is an ordinary option whose command line is
  Sumatra's `InverseSearchCmdLine` setting — an earlier version of this README, following older
  documentation, called it deprecated and persistent; the current page says neither, so treat persistence as
  likely rather than documented. Both are opt-in here, and `SettingsDir=` confines such writes to a private
  folder via `-appdata`. `-invertcolors` (alias of `-invert-colors`) is documented as affecting only the
  current run, but is listed among Sumatra's deprecated options, so a future version may remove it.
- **Documented names, not remembered ones.** `-view` takes `continuous single page` and so on (this
  plugin's INI used to suggest plain `continuous`; it is now mapped). `-bg-color` is documented with a
  leading `#` (a bare hex value now gets one). Silent printing is judged by Sumatra's documented exit
  codes 2–6, not merely by Sumatra exiting.
- **`-plugin` itself is not in the current reference at all** — see *Compatibility*.

## Features

- **Auto-detection** of SumatraPDF: manual `SumatraPath`, registry App Paths and
  install keys, common install folders, the plugin's own folder, then the directories
  listed in `PATH` (absolute entries only — never the current directory, see *Notes*).
- **`SumatraLister.ini`** (optional, next to the plugin): extra args, `-restrict`
  mode, night mode, default zoom/view, background colour, an inverse-search command,
  an extension allowlist plus an `ExtraExtensions` list for formats beyond the defaults, per-extension overrides (`[CBZ]`, `[PDF]`, …), print
  behaviour, embed timeout, shell-open fallback, hotkeys, debug log. See the file.
- **Deep links** — append parameters after `#` to the path handed to the plugin
  (combine with `&`; values are percent-decoded):
  `page=N`, `dest=NAME` (named destination / TOC entry), `search=TERM`,
  `forwardsearch=SOURCE:LINE` (SyncTeX), `pwd=PASSWORD` (never stored; only read
  from a link). `page`/`dest`/`forwardsearch` are mutually exclusive (precedence:
  forwardsearch > dest > page, logged). A real file whose literal name looks like a
  deep link always wins over the heuristic.
  Example: `C:\book.pdf#page=5&search=hello%20world`
- **The real WLX surface**: `ListLoad[W]`, `ListLoadNext[W]` (reuses the pane),
  `ListCloseWindow`, `ListGetDetectString` (honours `EnabledExtensions` and `ExtraExtensions`),
  `ListSendCommand` (copy / select-all / scroll-to-0%/100% / dark-mode),
  `ListSearchText[W]` (with `LCS_BACKWARDS`), `ListSearchDialog`, `ListPrint[W]`,
  `ListGetPreviewBitmap[W]`, `ListSetDefaultParams`. (`ListNotificationReceived` is
  deliberately not implemented — the SDK says only owner-drawn plugins need it.)
- **Thumbnails** through the Windows Shell thumbnail pipeline — no Sumatra process per file.
- **Printing**: if the file is open in a live pane, Sumatra's own Ctrl+P dialog is
  used. Otherwise `InteractivePrintFallback=1` (default) shows Sumatra's print dialog
  and returns immediately; `0` prints silently and waits (for scripted use).
- **Auto night mode** (`AutoNightMode=1`) follows Total Commander's Lister theme: a pane starts in the theme
  Total Commander is in when it opens, and switches when the theme changes.
- **Quick View Panel** (Ctrl+Q) focus notification (`ITM_FOCUS`).
- **Crash detection**: if the embedded Sumatra process dies, the pane says so (and,
  with `FallbackToShellOpen=1`, opens the file in its default app) instead of staying
  a dead blank window. Implemented with a thread-pool wait on the process handle.
- **Says *why* a preview failed, and fast**: Sumatra missing; Sumatra exited at once (with its exit code);
  started but never appeared in the pane; or too old for that file type. A Sumatra that has already exited
  is noticed immediately instead of after the whole `EmbedTimeoutMs` (88 ms against a 4000 ms timeout in the
  stand-in test).
- **Optional private settings folder** (`SettingsDir=`, passed as `-appdata`) so the embedded and print
  launches of Sumatra never touch your own SumatraPDF settings, recent files or window state.
- **Silent printing reports failure properly**: Sumatra's documented exit codes (2–6) decide the result,
  instead of "Sumatra exited, so it must have worked".
- **Quick View focus guard** (`KeepFocusInQuickView=`): gives the file panel its keyboard focus back if the
  embedded Sumatra grabs it, which is reported for Sumatra 3.5+ (see *Compatibility*).
- **Debug log and diagnostic snapshot never contain a document password, search text or inverse-search
  command**: those values are replaced by `"***"` before anything is logged (the real launch still receives
  them).
- **"Opening in SumatraPDF…" indicator** during the (sometimes multi-second) embed
  wait, painted synchronously before the UI thread blocks; dark-aware.
- **Sumatra version detection**: reads `SumatraPDF.exe`'s version resource and logs a
  clear warning when a configured feature needs a newer Sumatra. Currently only
  `-search` (3.4+, confirmed in Sumatra's docs) is checked — other flags' minimum
  versions aren't confirmed, so they're deliberately not guessed. An unreadable version
  is treated as "unknown, give it the benefit of the doubt", never as "too old".
- **Configurable hotkeys** (opt-in, off by default): `EnablePopOut`/`PopOutHotkey`
  (reopen the file in a full SumatraPDF window; default `Ctrl+Alt+O`) and
  `EnableDiagnosticHotkey`/`DiagnosticHotkey` (copy a diagnostic snapshot to the
  clipboard; default `Ctrl+Alt+D`). Format: modifiers (`Ctrl`/`Alt`/`Shift`/`Win`)
  plus one key (`A–Z`, `0–9`, `F1–F24`); at least one modifier is required. An invalid
  combination falls back to the default (logged). The snapshot never contains a deep
  link's `pwd`/`search`, and shows `InverseSearchCommand` only as set/not set.
- **Debug log** (`DebugLog=1`): `SumatraLister.log` next to the plugin, auto-rotating at ~2 MB.

## Verification

What was actually done, and what was not.

**Static analysis (final source):** GCC `-Wall -Wextra -Wshadow -Wconversion
-Wsign-conversion -Wcast-align -Wpedantic -Wnull-dereference -Wformat=2
-Wuseless-cast -Wswitch` — 0 errors, 0 warnings on both x64 and x86. cppcheck
(warning/performance/portability) — no findings. clang-tidy
(bugprone/performance/cert/clang-analyzer/concurrency) — only accepted categories:
`easily-swappable-parameters` (externally mandated WLX signatures and single-call-site
helpers), four standard Win32 `(HBRUSH)(COLOR_WINDOW+1)`/`(WNDPROC)` int-to-pointer
idioms, `LogF`'s deliberate C-variadic, and the `_UNICODE` macro Windows requires.

**Unit-level (285 assertions)** on code extracted *verbatim* from the shipped source
and run under Wine: the hotkey parser (15 valid forms, 20 rejected forms), URL
decoding edge cases, the deep-link parser (including a real file with a literal `#`
in its name), command-line quoting round-tripped through the real
`CommandLineToArgvW` (embedded quotes, trailing backslashes, an injection attempt,
editor commands with their own inner quotes), the forward-search argument shape,
the `EnabledExtensions` and `ExtraExtensions` parsers (including attempts to smuggle
detect-string syntax through an extension entry), the default-claim policy, the Sumatra
version comparison and per-file-type minimum-version table, the `-bg-color` / `-view` normalisation,
the print exit-code table, and settings-folder resolution (including `%ENVIRONMENT%` variables). On top of
those fixed cases, **randomized property tests** with a fixed seed (about 290,000 random inputs): argument
quoting round-trips through the real `CommandLineToArgvW`, deep-link/URL decoding, extension lists, hotkeys,
the normalisers, settings-folder resolution, and the log redaction never leaking a secret whatever its quoting.

**End-to-end (908 checks, 38 scenarios)** by loading the real built plugin DLL under
Wine on a virtual display, against a fake `SumatraPDF.exe` that mimics `-plugin`
embedding (it creates a cross-process child window of the given HWND and records its
exact argv): embedding and window ownership, resize following, `ITM_FOCUS`
delivery, every `ListSendCommand`/search/print entry point, error returns for
unknown windows, `ListLoadNext` swapping processes in the same pane, clean close
with no orphaned processes, **crash detection (including re-arming after a retry)**,
**embed timeout and cleanup**, **the loading indicator being visibly painted during
the blocking wait** (measured with a positive control), system-wide hotkey
registration/release/fallback, both print modes' exact command lines, the
`EnabledExtensions`/`ExtraExtensions` through the real INI reader (including per-extension
sections applying to extra types), **real version-resource parsing against fakes stamped as
Sumatra 3.3 and 3.7** (advisories for `search=`, OFD and RTF on the old one, none on the new),
the Sumatra-not-found path, and `PATH`-only discovery. The exact arguments Sumatra receives were checked
byte-for-byte, including an `InverseSearchCommand` with its own quoting.

Also exercised end to end: **how an embed failure is reported** (Sumatra exiting at once is noticed in
about 50–90 ms instead of after the 4000 ms timeout; a running-but-windowless Sumatra is terminated; a too-old
Sumatra is named in the pane; the pane recovers on the next file), **silent printing against every
exit code Sumatra documents**, **`SettingsDir`** (relative path, `%ENV%` expansion, a space in the path, the
folder created, applied to print launches too), and code paths **no earlier test had run**: every ANSI export
(including a non-ASCII path), `ListSetDefaultParams`, thumbnails (enabled and disabled), **unloading the DLL
with a live pane and loading it again**, **exiting the host process with a pane open** (Sumatra is terminated),
two panes at once (a crash in one leaves the other alone), clipboard restoration after search forwarding, and
a stress run (a background thread making ~375,000 thumbnail calls while the UI thread switches files with
copy and search: no deadlock, no orphaned processes).

Added after that, several of them found real bugs: the **hotkey actions** themselves (pop-out starts a
standalone Sumatra that keeps the deep link; the diagnostic hotkey puts the snapshot on the clipboard), **the
privacy guarantee** (a test that failed on the earlier code: the log and the snapshot leaked a password, search
text and editor command), **dark mode** (a pane opened while Total Commander is dark starts dark; theme switches
relaunch Sumatra; the "native dark mode" capability flag alone does not count as dark; per-extension night
settings are recomputed per file), the **Quick View focus guard** (with a control showing the stand-in really does
keep focus when the guard is off, and that an F3 Lister window and a focus request from Total Commander itself are
left alone), and **keystroke forwarding** — the exact key sequences that Find, Find-next, Copy, Select all, Home/End,
a backwards search and Print deliver into the embedded window, which is also the first test of the plugin
taking focus across processes.

**Builds:** real CMake builds with MinGW-w64 for both architectures; the produced
DLLs import only Windows system DLLs (no MinGW runtime), and all 15 functions are exported.

**Not verified — please treat as untested:** behaviour against a *real* SumatraPDF
(the fake follows Sumatra's documented `-plugin`/argument contract, nothing more) and a
*real* Total Commander; anything on a real Windows desktop (the harness runs under
Wine + Xvfb, which has no window manager — e.g. forwarded keystrokes for find/copy
reach the fake but their effect inside real Sumatra is untested); and an **MSVC** build
of this version (none was available; the `/MT` runtime setting in `CMakeLists.txt` is
standard CMake but unexercised here). Also untested: that a real SumatraPDF opens the extra types in `-plugin` mode (Sumatra's documentation
says it can open them; this was not run against it) — notably CAJ, whose first use prompts for a converter download. The Quick View focus guard and the dark-mode switching are likewise verified against the stand-in only, and
that the forwarded key sequences actually do what is intended *inside a real Sumatra* (Ctrl+F opening its find bar, and so on) is
Sumatra's behaviour and was not tested.

**Bugs found by this process, beyond the API errors above:** command-line quoting
that could be broken out of by a crafted value (now verified safe); the diagnostic
hotkey showing a modal message box while holding the pane's lock (it could freeze
every other operation on that pane); a pane left on the error display after a later
successful load; clipboard contents clobbered by find forwarding; silent-print
timeouts reported as success; a cross-process `WNDPROC` subclass that could never
have worked (replaced with `RegisterHotKey`); `CMakeLists.txt` missing libraries and
producing DLLs that depend on `libstdc++-6.dll`; `LNK4070` from a hard-coded
`LIBRARY` name; **every debug-log line truncated to one character under MinGW**
(`%s` for a wide string is a Microsoft-CRT convention — found only by reading the log
a real run produced; fixed by `%ls` everywhere and by avoiding printf for handles);
and a **binary-planting weakness** in the `PATH` fallback (`SearchPathW(nullptr,…)`
also searches the current directory, which in Total Commander is often a folder the
user is browsing — found when a test double in the working directory got launched). The format list had also gone **stale**: it missed types current SumatraPDF opens (OFD, AZW/AZW3,
FBZ/ZFB2, DJV, AI, and the opt-in ones). Another developer pointed that out, and it was checked against
Sumatra's own "Supported document formats" page rather than taken on trust.
This round's re-check against Sumatra's *current* command-line reference found more of the same kind: the INI
recommended `DefaultView=continuous` (not a documented view name) and a bare `2B2B2B` background colour
(documented with a `#`); the docs called `-inverse-search` deprecated and persistent (stale: the current page
says neither); a source comment claimed every flag including `-plugin` had been checked against that
reference (`-plugin` is not in it); silent printing reported success whenever Sumatra merely exited,
ignoring its documented exit codes; a Sumatra that had already exited was waited on for the full embed
timeout; `RestrictMode`'s description understated that it also disables printing and copying; the INI's
`ExtraArgs` example (`-esc-to-exit`) would make Esc kill the embedded Sumatra; the source claimed the Sumatra
process is reused across next-file navigation (only the pane is); and the download address in the error pane
and the guide was replaced with the one Sumatra's own site links to (a user reported the old one failing).

A further round found more by *running* things that had only been read: the diagnostic snapshot and the debug
log contained any deep-link password, search text and inverse-search command (the launch line was logged in
full, and the snapshot appends the log tail) — an earlier version of this README claimed they never do, which
was false, and a test that fails on the old code now covers it; `AutoNightMode` ignored the dark-mode flag in the
flags Total Commander passes at load, so with Total Commander permanently in dark mode every preview opened
light, and it also treated the "Windows supports native dark mode" capability flag as if it meant dark; a source
comment named a `ShowFlags` value that does not exist; and a settings folder given as a lone `/` resolved to a
nonsense path (found by a randomized test). I had also overstated that `-plugin` might be gone: Sumatra's
source still has it, and the reported problem is Quick View focus (see *Compatibility*).

## How it works

SumatraPDF's `-plugin` mode makes it create its window as a *child* of a window you
name. The plugin creates a small host window inside Total Commander's Lister window,
launches `SumatraPDF.exe -plugin <host HWND> …`, waits (`WaitForInputIdle`, then a
short backoff poll) for a child of the host owned by that process, and keeps it sized
to the host. Closing the pane closes Sumatra gracefully (`WM_CLOSE`, then
`TerminateProcess` as a last resort).

## Thread safety

Total Commander can call a Lister plugin from several threads (notably thumbnail
generation alongside the UI thread). Instances are `shared_ptr`s in a map guarded by
one mutex; each instance has its own `opLock` serialising launch/relaunch/close, so a
slow relaunch never blocks other panes. Config, Sumatra detection and version
detection are `std::call_once`. Every `opLock` acquisition was audited to ensure
nothing with an unbounded, user-paced wait (a modal box) runs under it. `DllMain`
does no file I/O, and on process termination it takes no locks and waits on nothing
(other threads may have died holding them).

## Requirements

- Total Commander with Lister plugin support (use the `.wlx64` for 64-bit TC, `.wlx` for 32-bit).
- SumatraPDF installed (any recent version; `-search` deep links need 3.4+).
- Windows 7 or later (`MOD_NOREPEAT`, Shell thumbnail APIs).

## Building

**CMake (MSVC or MinGW)** — produces `SumatraLister.wlx64` / `.wlx` by pointer size:

```
cmake -S . -B build64 -A x64        # MSVC 64-bit  (use -A Win32 for 32-bit)
cmake --build build64 --config Release
```

With MinGW, `-static` is applied so the DLL doesn't need `libstdc++-6.dll`/`libgcc_s_*.dll`
(a plugin that depends on them fails to load unless they sit next to Total Commander).
With MSVC the C runtime is linked statically (`/MT`) so no Visual C++ Redistributable
is needed.

**MinGW-w64 by hand:**

```
x86_64-w64-mingw32-g++ -shared -O2 -std=c++17 -static -static-libgcc -static-libstdc++ \
    SumatraLister.cpp SumatraLister.def \
    -lshlwapi -luser32 -ladvapi32 -lshell32 -lole32 -lgdi32 -lversion \
    -o SumatraLister.wlx64
# 32-bit: i686-w64-mingw32-g++ … -o SumatraLister.wlx
```

`-lversion` is required (no default library list includes it — leaving it out fails the
link). `ole32`/`gdi32` happen to be added by MinGW's driver anyway, but are listed so the
build doesn't depend on that.

**About `warning LNK4070`:** `SumatraLister.def` deliberately has no `LIBRARY`
statement. This one file serves both the `.wlx` and `.wlx64` builds, and a hard-coded
name always mismatches one of them. Total Commander loads the plugin with
`LoadLibrary` + `GetProcAddress` by name, so that metadata never mattered.

## Installing into Total Commander

1. Copy `SumatraLister.wlx64` (and/or `.wlx`) — and optionally `SumatraLister.ini` — to
   a folder of your choice.
2. Total Commander → *Configuration → Options → Plugins → Lister plugins (WLX) →
   Configure* → *Add*, and pick the file. Move it above other handlers for these types.
3. Press F3 on a PDF/EPUB/CBZ/… file.

## Supported extensions

**Claimed by default (21):** `PDF AI EPUB MOBI PRC AZW AZW3 FB2 FB2Z FBZ ZFB2 DJVU DJV CHM XPS OXPS OFD CB7 CBR CBT CBZ`
— document and e-book formats that SumatraPDF opens (per its own *Supported document formats* page) and
that Total Commander has no built-in viewer for. `OFD` needs Sumatra 3.7+, a pre-release build when this was
checked (November 2026; the stable release was 3.6.1) — on an older Sumatra the pane says so.

**Opt in with `ExtraExtensions=`:** anything else your SumatraPDF can open — plain text, images, RTF, SVG,
Palm DOC, CAJ/KDH/NH, Microsoft Reader, and **Markdown (`MD`)**, which Sumatra *renders*: GitHub-flavored
Markdown shown through an embedded browser (WebView2 when it is installed, otherwise the older IE control —
the same one CHM uses). The INI lists them with notes. These are deliberately **not** claimed by default,
because claiming a type replaces Total Commander's own viewer for every file of that type (it views text and
images well itself; for `.md` that means trading its source view for the rendered one, which is worth it if
you read Markdown rather than edit it), `.pdb` doubles as the debug-symbol format developers have plenty of,
and CAJ's first use prompts for a converter download. The plugin passes the list through rather than
hard-coding more formats, so it doesn't go stale when Sumatra adds one; `EnabledExtensions=` trims the
combined list. HTML pages are not a Sumatra format (CHM compiled help is).

## Notes / limitations

- **Quotes in the INI.** Windows' INI reader silently drops one pair of matching quotes
  around a whole value — harmless for a path, but it corrupts a command like
  `"C:\Program Files\Editor\ed.exe" -n%l "%f"`. Wrap such values in *single* quotes
  (`'…'`); the INI file explains and gives examples. Verified against the real reader.
- **Inverse search is triggered by double-clicking** in the PDF (not Ctrl+click — an
  earlier version of the INI said that, and it was wrong) and needs SyncTeX data next to the
  PDF (compile with `-synctex=1`). Setting the command once inside Sumatra (Ctrl+K, *Set Inverse
  Search Command Line*) is the cleanest route; passing it from the INI on every launch probably stores
  it in Sumatra's settings (see *API correctness*).
- **`BackgroundColor=` (documented as deprecated, and as only setting a value in Sumatra's settings
  file) and `InverseSearchCommand=` (probably stored as well) can change how Sumatra behaves outside
  this plugin.** Leave them blank, or set `SettingsDir=` so they only touch a private settings folder.
- **`RestrictMode=1` turns *everything* restricted off**, per Sumatra's documentation: file-system,
  registry and internet access (so document links don't open), printing, copying selected text, and saving
  settings. That suits untrusted files, but Lister's Copy and Print commands then don't work and silent
  printing fails with exit code 6.
- **Find / copy / select-all** are forwarded as synthesized keystrokes (Sumatra has no
  message-based remote-control API), so Lister must be the foreground window.
  `LCS_MATCHCASE`/`LCS_WHOLEWORDS` aren't translated (no confirmed Sumatra hotkeys), and
  `LC_SETPERCENT` handles only 0 % and 100 % (no page-count query exists).
- **`ListPrint` ignores custom margins** (Sumatra manages its own; use `PrintSettings=`).
  The interactive print fallback is deliberately fire-and-forget: blocking Total
  Commander's UI thread on a person using a dialog would look like a hang.
- **Hotkeys are system-wide while a pane is open**, not scoped to the pane having focus,
  so they can shadow another program's combination — that's why both are opt-in and
  remappable. If a combination is already taken, registration fails quietly (see the log).
- **Executable discovery never uses the current directory** (see *Bugs found*): only
  registry, standard install folders, the plugin's own folder, and absolute `PATH` entries.
- **Claiming a file type replaces Total Commander's own viewer for ALL files of that type**, which is why
  Markdown, plain text, images, RTF, SVG and `.pdb` are opt-in. Total Commander may also keep the detect
  string it stored when the plugin was first added: after changing the lists, restart it and, if needed,
  remove and re-add the plugin or edit the detect string.
- **Quick View and keyboard focus:** other Sumatra-embedding plugins report that Sumatra 3.5+ interferes
  with Total Commander's keyboard navigation in Quick View, and that Lister keys such as Esc and N/P reach
  Sumatra instead of Total Commander (see *Compatibility*). Untested here with a real Total Commander.
- **Related plugins:** sLister and TCSumatraPDF (Total Commander forum / totalcmd.net) take the same
  embed-Sumatra approach. TCSumatraPDF's default list also includes `PDB`, which this plugin leaves opt-in.
- **Per-extension night mode vs `AutoNightMode`:** `AutoNightMode=1` overrides every
  static night-mode setting, including `[EXT] NightMode=`.

## Tests

`tests/` holds the harness described under *Verification*:

- `fake.cpp` — the fake `SumatraPDF.exe`; `driver.cpp` — loads the plugin DLL and runs a
  named scenario; `run.sh` — builds the scenario INIs and runs all scenarios under
  Wine + Xvfb (Linux); `unit/` — the generator that extracts functions verbatim from
  `SumatraLister.cpp` plus the unit test body.
- See `tests/README.md` for how to build and run them.

# Changelog - KonaSnap

## v2.2.1 - Dec 15, 2026 (No more ghost of the KonaSnap menu)
- **Fixed: a faint copy of the KonaSnap window or menu could show up in captures.** Windows fades windows and menus out, and KonaSnap was taking the picture before the fade finished.
  - KonaSnap now turns that fade off for its own windows while it captures, waits 0.3 seconds (was 0.14), and lets Windows finish drawing the screen first.
  - Captures started from the taskbar's right-click menu or hover buttons wait 0.6 seconds, so that menu is gone too.
  - The keyboard shortcuts still start right away when no KonaSnap window is open on the screen.

## v2.2.0 - Nov 16, 2026 (Much better text grab, and linked to PDF and Moore)
- **Text comes out the way it was written.** Before, every line on the screen became its own line, so pasting into a Google Doc gave broken sentences with a hard break every few words. Now KonaSnap gets the position of every word from Windows and rebuilds the text:
  - Lines that only wrapped because the box was narrow are joined back into one paragraph.
  - Headings, list items (•, -, 1., a)), short lines like addresses, indented paragraphs and changes in text size stay on their own lines.
  - A word split with a hyphen at the end of a line is put back together.
  - Separate blocks of text get a blank line between them, and wide gaps (like table columns) become a tab.
  - Want it exactly line for line? Untick **Join lines into paragraphs** in the text window.
- **Dark mode reads properly:** light text on a dark background is flipped to black on white before reading.
- **Small text reads better:** KonaSnap measures how tall the text is and enlarges the picture just enough (about 34 pixels per line, the size Windows reads best), instead of always doubling. It also turns the picture grey and adds a little contrast.
- **Faster on long captures:** a scrolling capture is read in one go instead of starting Windows' reader over for every slice.
- **Read the screen instead:** when the words came straight from the app but picked up extra text (menus, buttons), one click reads just what's in the picture.
- **Linked to PDF and Moore** (needs PDF and Moore 9.8 or newer):
  - Text window › **PDF and Moore ▾** › **New Word document with this text** or **New text file with this text**. It opens as a new, unsaved file; Save asks where to put it.
  - Text window › **Read with PDF and Moore**: for photos, scans and crooked, upside-down or faded text. PDF and Moore straightens the picture and reads it more carefully. When KonaSnap finds no text at all, it offers this too.
  - Markup window › **PDF and Moore** button: opens the capture (with your markup) as a PDF, ready to sign, fill in, combine or email.
  - KonaSnap finds PDF and Moore wherever it's installed or built (PDF and Moore lists itself with Windows each time it starts). KonaSnap lists itself the same way, so Win+R › "KonaSnap" works too.

## v2.1.3 - Nov 13, 2026 (Check for updates actually finds updates)
- **Fixed: "Check for updates" always said KonaSnap was up to date**, even when a newer version was on GitHub. It couldn't read the download link out of GitHub's answer, so it never saw any new version. It now finds the download, its size and its safety fingerprint correctly.
- This one has to be installed by hand once (run build.bat, or download KonaSnap.exe from the GitHub release). After that, updates come through Check for updates.

## v2.1.2 - Nov 13, 2026 (Scrolling capture actually scrolls)
- **Fixed: scrolling capture stopped half a second after it started** and just gave a normal screenshot. It stops when you move the mouse, but it was counting the little drift of your hand right after clicking the panel (about 30-60 pixels on a 4K screen) as "moving the mouse."
  - For the first 1.5 seconds, small drift is ignored and the pointer is put back.
  - After that it only stops if the mouse is moved well away (about 180 pixels on a 4K screen, scaled to your screen size).
- **New: press Esc to stop a scrolling capture** at any time. The "working on it" pill now says so.

## v2.1.1 - Nov 11, 2026 (Crash on open fixed)
- **Fixed: KonaSnap crashed with an "unhandled exception" every time it opened.** While setting itself up, KonaSnap asked for the screen's size settings in a way that made Windows build the window too early. Windows then tried to put the shortcut keys on buttons that didn't exist yet. It now reads those settings without building the window early, and only labels the buttons once they exist. (Found with the new crash report.)

## v2.1.0 - Nov 11, 2026 (Faster captures, in-app updates, crash reports)
- **Snappier captures:**
  - The hotkeys, taskbar menu and hover buttons start the picker right away. Before, every capture waited a fixed 0.3 seconds.
  - The picker opens faster, and dragging an area stays smooth on three monitors because only the part that changed is redrawn.
  - The markup editor opens as soon as you finish the capture. Saving the PNG happens in the background.
  - Drawing arrows, boxes and blur in the editor no longer rescales the whole picture on every mouse move.
- **Updates from inside KonaSnap:** the line at the bottom of the main window now reads "Check for updates". When a new version is out it turns orange ("Update ready"). One click shows what's new, then downloads, verifies and installs it and restarts KonaSnap.
- Your current KonaSnap is only replaced after the download passes its safety check (SHA-256 fingerprint). If anything fails, the old version stays.
- **Crash reports:** if KonaSnap hits an error, it now explains what happened, saves the details to `%LOCALAPPDATA%\KonaSnap\crash.log` and copies them to the clipboard so they can be pasted to Claude, instead of the generic .NET "unhandled exception" box.
- Any open markup windows still save before KonaSnap restarts for an update.
- The project now lives on GitHub (github.com/moorejohnedward/konasnap). Every new version is built there automatically, so updates no longer need build.bat.

## v2.0 - Nov 8, 2026
- Scrolling capture, panels inside windows (mouse wheel in the picker), full-text grab, new markup tools and a fresh look.
- Taskbar right-click menu and hover buttons for one-click captures.

## v1.0 - Nov 3, 2026
- First version: area, window and full-screen capture with markup.

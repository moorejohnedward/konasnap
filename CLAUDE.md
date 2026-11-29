# Working on KonaSnap

KonaSnap is John's Windows screen-capture, scrolling-capture, markup and text-grab app (one C# file, `KonaSnap.cs`, built with `build.bat`). It sees whatever is on screen, so captures can hold private things. This repo is **public**: anything committed here can be read by anyone.

Security rules for every change (Claude reads these first; same rules as kht-checkin, 11/29/2026):
- Never put a key, token, password, phone number or personal email in code, tests, logs, commits or chat, and never commit a capture (`*.png`, `*.jpg`) taken from John's screen. A key that was ever pasted into a chat counts as leaked: revoke it and make a new one. Every push is scanned (`.github/workflows/secret-scan.yml`).
- Captures stay on the PC (the capture folder) unless John sends them somewhere himself. No upload, analytics or cloud copy without asking John.
- Start other programs (PDF and Moore, Explorer) with fixed paths found in the registry or Program Files and quoted arguments. Never build a command line from captured or grabbed text.
- The updater installs a release only when its `KonaSnap.exe.sha256` is present and matches. Never make that check optional.
- `.claude/settings.json` blocks reading key files, force pushes, `--no-verify` and `sudo`. Don't work around a blocked action; ask John.

Working rules:
- Every version gets a `CHANGELOG.md` entry and a `DEVLOG.md` entry, and raises `Version` in `KonaSnap.cs`.
- The project lives on SHOP-DESK at `C:\Moore\School\KonaSnap`.

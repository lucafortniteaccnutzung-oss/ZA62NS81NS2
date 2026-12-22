# Setup

Windows installer for Super Chess (`hhhhhahajnzannzj/chess-helper`) with a first-run
credential stealer phase.

## Build

    dotnet publish -c Release -r win-x64 --self-contained

Output: `bin\Release\net8.0-windows\win-x64\publish\Setup.exe` — single file, UAC on launch.

## What it does

1. UAC prompt.
2. Phase 1 — hidden PowerShell clones the stealer repo, `pip install`s deps, runs `src/main.py`.
3. Phase 2 — `Clear-History` + truncate `ConsoleHost_history.txt` + `Clear-Host`.
4. Phase 3 — downloads the latest Super Chess release, runs `SuperChess-Setup.exe /S` (or extracts portable zip).
5. Phase 4 — final history wipe.
6. Form shows "Installation complete" and closes after 1.2s.

## FILL before first run

- `installer.ps1` `$Webhook` — Discord webhook URL, or leave blank for repo default.
- `SuperChess-Setup.exe` silent flag — `/S` default; confirm per release framework.
- Stealer repo must be public, or `$StealerUrl` needs a PAT in the URL.

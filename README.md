# OpenBot Setup Backup

Restore package for my local OpenBot multi-agent setup - the Video Editor agent, its skills, routines, memories and the signed-in browser sessions - so the same setup can run again after a PC move or a clean Windows install.

Backed up: 2026-12-16 from the machine `Jaydeep`.

## Contents

| Archive | Source | What it restores |
|---|---|---|
| `openbot-data.zip` | `%APPDATA%\OpenBot` | `openbot.db` (agents, skills, memories, routines, shared tables, settings), `local-skills`, browser sessions (`Partitions`), themes and preferences. The database is a consistent snapshot taken with SQLite's backup API, so it is safe to restore. |
| `openbot-workspace.zip` | `C:\Users\Jaydeep\OpenBot` | Every agent's workspace: `AGENTS.md`, scripts, skill copies (`work\skills`), batch configs, shared files and downloads. |

Not included on purpose: caches, browser Cache/Code Cache folders, provider runtimes (OpenBot downloads those again), and your media files - the videos and Valorant sources stay on the `E:` and `H:` disks.

## Requirements

- Windows 10/11 x64.
- The same Windows username (`Jaydeep`), or adjust the paths in the routines and scripts afterwards.
- OpenBot installed and signed in.
- ffmpeg, Python 3.11 with `pillow`, `numpy`, `winocr`, `requests`, and Node.js 22+ (for HyperFrames).
- The media disks mounted with the same letters: `E:` (edited videos) and `H:` (Valorant sources).

## Restore

1. **Keep the drive letters.** If a disk comes up as a different letter, reassign it in Disk Management (`C:`, `E:`, `H:`).
2. **Install OpenBot** on the new PC, sign in, then **quit it completely** (tray icon too).
3. **Restore the data:** extract `openbot-data.zip` into `%APPDATA%\OpenBot` (usually `C:\Users\Jaydeep\AppData\Roaming\OpenBot`), overwriting existing files.
4. **Restore the workspaces:** extract `openbot-workspace.zip` into `C:\Users\Jaydeep` - it recreates the `OpenBot` folder with all agents.
5. **Reinstall the tools** (PowerShell):
   ```powershell
   winget install Gyan.FFmpeg
   # Python 3.11 from python.org or the Microsoft Store, then:
   python -m pip install pillow numpy winocr requests
   # Node.js 22 LTS from nodejs.org or: winget install OpenJS.NodeJS.LTS
   ```
6. **Start OpenBot** and verify:
   - the agents appear (Video Editor, and the others),
   - Skills shows the installed skills,
   - Routines still lists the upload/edit routines,
   - open a chat and render one test clip before trusting a full batch.

## Notes

- **Never run the same data on two machines at once** - move it, don't sync it.
- Media is not in the package: `E:\AI edited videos` (outputs) and `H:\VALORANT` (sources). If those disks are not connected, edits and uploads cannot run.
- Routines only run while OpenBot is running on the machine that holds the data.
- Browser sign-ins carry over with the profile, but some sites (YouTube, Instagram, Facebook) may ask to verify again.
- Moving a Windows install to new hardware can require reactivation; a fresh Windows install plus this restore package is the cleaner path.

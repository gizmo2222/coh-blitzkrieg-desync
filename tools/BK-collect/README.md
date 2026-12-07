# BK-collect: one script per player, one zip back

Purpose: find out why Company of Heroes + Blitzkrieg desyncs. The method is to prove that every player has the same game
files, mod files, maps and settings. Each player runs the collector once. The collector writes a small zip to the
Desktop of the player. The player sends the zip over Discord. You put the zips together here and let Claude read the comparison.

## What each player does

1. Unzip the `BK-collect` folder to any place (the Desktop is correct). The folder holds `BK-collect.cmd`, `BK-collect.ps1`,
   `BK-compare.ps1` and this file.
2. Double-click **BK-collect.cmd**. A console window shows the progress for approximately 1 to 2 minutes. The script
   hashes the 2.5 GB mod folder and the base-game archives that are relevant to the simulation. You do not need administrator rights.
3. The zip appears on the Desktop as `BK-report-<ComputerName>-<date>.zip`. It is normally 1 to 5 MB.
   Attach it in Discord.

If the script says that the zip is more than 10 MB, run the script again without the replay. Send the replay by other means:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\BK-collect.ps1 -NoReplay
```

If the script does not find the game automatically (for example, with an unusual Steam library), it asks for the folder. You can also give the folder to the script:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\BK-collect.ps1 -GamePath "D:\Games\Steam\steamapps\common\Company of Heroes Relaunch"
```

The switch `-Full` also hashes every base-game archive (art, sound, movies). This adds several minutes. Use it only if the normal run shows no difference and we still suspect the base install. The switch `-LogDays N` changes the number of days of logs that the script copies. The default is 14. The script always includes the newest three logs of each log type.

## What the zip contains (tell players this before they send it)

| File | Content |
|---|---|
| `summary.txt` | key=value lines: OS, RAM, CPU, GPU, game exe size and SHA256, mod DLL versions, Steam build ids and update times for app 228200 (game) and 681590 (Blitzkrieg), Steam launch options, mod version from `Blitzkrieg.module`, loose files under `Blitzkrieg\Data`, user-folder location (OneDrive, junction, online-only placeholders), last launch options from the log, sync level and mismatch count of the newest game log, newest data CRC, network adapters, findings |
| `manifest.csv` | every file in `Blitzkrieg\` (all hashed), the game root, `WW2\`, `Engine\`, `DLC1-3\`, `CoH\` (hashed where sim-relevant, otherwise size and date), Workshop maps in `ww2\scenarios\subscriptions` (hashed) |
| `config\` | `RelicCOH.ini`, `Locale.ini`, `*.module`, Steam `appmanifest_*.acf`, user `configuration.lua`, `playercfg.lua`, `Local.ini` |
| `logs\` | `warnings.*`, `designmessages.*`, `datacrc.*` and other LogFiles newer than 14 days plus the newest 3 of each type (files over 25 MB skipped), `warnings.log`, any `SyncError*` dumps, and `log-summary.txt` with the lines that matter per game (sync level, host IP, mismatches, drops, CRC line) |
| `replay\` | newest replays (`playback\temp.rec` and up to 2 more), under 40 MB each; `-NoReplay` omits |

Privacy: the zip includes these items:

- the computer name, the Windows user name and the Steam account id
- the local IP addresses and the in-game player name
- the paths above

The zip has no passwords and no Steam credentials. It has nothing
from outside the game, its user folder and the Steam manifest files.

## Consolidating here

Put the zip of every player into `reports\` at the repo root. Create the folder if it does not exist. Git ignores it. Keep the original `BK-report-*.zip` names. Then run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\BK-collect\BK-compare.ps1
```

The script expands each zip to `reports\extracted\<zipname>\`. It writes
`reports\BK-compare-report.md`. The report has these parts:

1. Key values side by side. A row has **DIFF** if players have different values. The values are: exe hash,
   DLL versions, build ids, launch options, mod version, loose files, OneDrive, sync level, CRC, adapters.
2. For each file group, the number of identical files. It also has a row for each file that is missing for a player. A file with a different hash or size also has a row. The row shows the size, the first 8 hash characters and the timestamp for each player.
3. The findings and errors of each player.
4. The place of the extracted raw files. Use them to look into the logs of a specific player.

Then open Claude Code in the repo root. Ask it to read `reports\BK-compare-report.md`. If necessary, also ask it to read the `logs\log-summary.txt` of a specific player. Run the compare again each time a new zip arrives.

The switch `-ReportDir` points to another folder. The switch `-Out` gives the name of the markdown file.

## Sending the tool to players

To package the tool, run:

```powershell
Compress-Archive -Path ".\tools\BK-collect" -DestinationPath ".\BK-collect.zip" -Force
```

Players need Windows PowerShell 5.1. Every Windows 10 and Windows 11 has it. The `.cmd` wrapper bypasses the
execution policy for this one run only.

## How the collector decides what to hash

- All of `Blitzkrieg\` (mod archives, loose data, locale, module files). The group distributes the mod by hand, so every byte counts.
- Base game: the `.sga` files with Data, Attrib or Engine in the name, and every `.dll`, `.lua`, `.module`,
  `.ini` and `.txt` file. For the art, sound, speech and movie archives, the script records only the size and the date. With `-Full`, it also hashes them.
- Workshop maps: the script hashes all of them. A map that has a difference of one byte desyncs the game that uses it.

## Known limits

- On this build, `game.exe.version` shows "The build server will stamp this field". The exe hash and the size
  are the real identity.
- The sync level appears in a log only if the player played a match in that session. A player who reached only
  the menu gets "(no sync level line ...)".
- The script did not run yet on the PC of another player. The first zip from another player will show if the detection of the game folder and
  the detection of the user folder work there. We assume that the attachment limit of Discord for free accounts is
  10 MB.

# Company of Heroes / Blitzkrieg desync testing checklist

This document is from 2026-11-07. It is the result of an inspection of this PC. All commands are Windows PowerShell 5.1. Each block has one command.

## Where things are

| Item | Path |
|---|---|
| Game (2.700.2, Steam app 228200), called `$game` below | `<Steam library>\steamapps\common\Company of Heroes Relaunch\` |
| Mod (Blitzkrieg 5.3.7, Steam app 681590) | same folder: `Blitzkrieg.module`, `Blitzkrieg\Archives\*.sga` |
| Launch options the launcher adds | `-mod Blitzkrieg -dev -nomovies` |
| User folder, called `$coh` below | `<Documents>\My Games\Company of Heroes Relaunch\` (Documents may be redirected into OneDrive) |
| Logs | `<user folder>\LogFiles\` |
| Last replay (overwritten every game) | `<user folder>\playback\temp.rec` |
| Workshop maps | `<user folder>\ww2\scenarios\subscriptions\` |
| Engine config | `RelicCOH.ini` in the game folder (console key `CONTROL+SHIFT+Grave`, `MaxTimeoutBeforeDisconnect = 30000`) |

## Collect everyone's data in one go (replaces sections 3 and 4 below)

The folder `tools\BK-collect\` holds two tools. The first is a collector. Every player runs it once: double-click `BK-collect.cmd`. It takes 1 to 2 minutes. It puts a zip file of 1 to 5 MB on the Desktop. Send the zip through Discord.
The second tool is `BK-compare.ps1`. It turns the zips in `reports` into `BK-compare-report.md`. The report shows every file, size, hash and setting side by side. See `tools\BK-collect\README.md`. To package the collector for the other players, run:

```powershell
Compress-Archive -Path ".\tools\BK-collect" -DestinationPath ".\BK-collect.zip" -Force
```

## What a desync looks like in the log

When a desync occurs, lines like this fill the `warnings.<date>.txt` file of the game:

```
*** Squad command 45 sent from 1002 (Player C) but received by squad "sbps\races\axis\vehicles\halftrack_squad_kwk37" belonging to 1006 (CPU - Normal)
```

The first such line shows the moment when the simulations diverged. A clean game has no such lines, or it has only CPU-to-CPU lines and
`(none)` lines that are identical on every PC (`findings\game-20261113-2200.md`). Every PC also logs the same
`MOD -- Game Over at frame N`. Do not use `GameOverDialog - normal game ending (no sync errors)` as the check. The
2026-11-17 desync ended with that line on all three PCs, but the game-over frames were different
(`findings\game-20261117-1917.md`).

### Which PC runs each CPU player

Each CPU player's AI runs on one PC (station). The game gives the CPUs to the stations in turn (round-robin), in the order of the player IDs.
The first CPU goes to station 1, which is always the host. The next CPU goes to station 2, then station 3.
After the last station, the order starts again at station 1. There is no lobby setting for it. Three games showed this:

- 2026-05-08, 2 PCs: 1004 on the host (PC-C), 1005 on PC-B. Each PC flagged the other PC's CPU.
- 2026-11-07 18:40, 4 PCs: one CPU per PC (`findings\game-20261107-1840.md`).
- 2026-11-17, 3 PCs: 1002 on station 3 (PC-B). The takeover at the end of the game confirmed this. By the rule, 1000 and 1003
  were on the host (PC-C), and 1001 was on station 2 (PC-A).

To find it in a log:

- The station number of each PC is in `registered local station [N]`. The PC logs this line immediately before the mission starts.
- A PC never flags commands from its own CPU.
- When a PC leaves, the other PCs log `KillAllDropped ... Remote AI` for the CPUs that it ran.
- `Type 1` / `Type 3` in `PopulateGameInfoInternal` show only which PC created the CPU slot. The host's log shows Type 1.
  The logs of all other PCs show Type 3. These values do not show which PC runs that CPU.

```powershell
Get-ChildItem "$coh\LogFiles\warnings.*.txt" | Sort-Object LastWriteTime | Select-Object -Last 1 | Select-String -Pattern 'registered local station|KillAllDropped|AI Simulation for player' | ForEach-Object { $_.Line.Trim() }
```

To control it:

- If there is only one human PC, every CPU runs on that PC.
- If there is only one CPU, it runs on the host.
- If there are fewer CPUs than PCs, the stations with the highest numbers run no CPU. After the host, the stations
  probably get their numbers in the order that the players joined the lobby. This is not confirmed.
- To put the only AI on a suspect PC, make that PC the host. Then add one CPU.

Known desync game: `warnings.2026-02-13.15-51-46.txt`. It was a 4v4 with CPUs. The first mismatch was at 16:33:46. The host dropped at 16:59:46.
Clean games for comparison: 2026-02-15, 2026-02-17, 2026-04-03.

## Before testing

Set a variable for the user folder and a variable for the game folder. Change the Steam library path to your path. The variables keep the commands below short:

```powershell
$coh = "$([Environment]::GetFolderPath('MyDocuments'))\My Games\Company of Heroes Relaunch"
```

```powershell
$game = "C:\Program Files (x86)\Steam\steamapps\common\Company of Heroes Relaunch"
```

Make a backup of the current replay. This keeps the replay safe:

```powershell
Copy-Item "$coh\playback\temp.rec" "$coh\playback\temp.before-testing.rec"
```

## After every game

### 1. Did it desync, and when?

```powershell
Get-ChildItem "$coh\LogFiles\warnings.*.txt" | Sort-Object LastWriteTime | Select-Object -Last 1 | ForEach-Object { "File: $($_.Name)"; $m = Select-String -Path $_.FullName -Pattern 'belonging to'; "Mismatch lines: $($m.Count)"; $m | Select-Object -First 3 | ForEach-Object { "$($_.LineNumber): $($_.Line.Trim())" }; Select-String -Path $_.FullName -Pattern 'GameOverDialog|PlayerDrop|disconnected' | ForEach-Object { $_.Line.Trim() } }
```

### 2. Save the replay and log from a desync game

```powershell
$stamp = Get-Date -Format 'yyyy-MM-dd_HH-mm'; Copy-Item "$coh\playback\temp.rec" "$coh\playback\desync_$stamp.rec"; Get-ChildItem "$coh\LogFiles\warnings.*.txt" | Sort-Object LastWriteTime | Select-Object -Last 1 | Copy-Item -Destination "$coh\LogFiles\desync_$stamp.warnings.txt"
```

### 3. Your data checksums (send to teammates, ask for theirs)

Every player must show identical values. If the values are different, the mod data or the attribute data is not the same on both PCs.

```powershell
Get-ChildItem "$coh\LogFiles\datacrc.*.txt" | Sort-Object LastWriteTime | Select-Object -Last 1 | ForEach-Object { "File: $($_.Name)"; Select-String -Path $_.FullName -Pattern 'Total CRC|Blueprints|Attributes \[|RandomStreamSeed' | ForEach-Object { $_.Line.Trim() } }
```

Reference values from this PC on 2026-04-03: Total CRC `be086e18`, Blueprints `-1857718499`, Blueprints Attributes Count `60352`, Attributes `-874230631`.

This command shows the mod DLL version line from the warnings log. The line should also be the same for all players:

```powershell
Get-ChildItem "$coh\LogFiles\warnings.*.txt" | Sort-Object LastWriteTime | Select-Object -Last 1 | ForEach-Object { Select-String -Path $_.FullName -Pattern 'CRC & Version Info|MOD -- Mounting|GAME -- Company Of Heroes' | ForEach-Object { $_.Line.Trim() } }
```

Reference: `CRC & Version Info : 000002bc:6f6bb514:dc49d0cb blitzkrieg:700:ww2mod.dll 1`, mod 5.3.7, game 2.700.2.

### 4. Map file comparison

List the Workshop maps with size and date. Then compare the row for the map that you played with the row of each teammate:

```powershell
Get-ChildItem "$coh\ww2\scenarios\subscriptions" -File | Sort-Object LastWriteTime -Descending | Select-Object Name, Length, LastWriteTime | Format-Table -AutoSize
```

This command shows the sizes of the mod archives. The sizes should be identical on every PC:

```powershell
Get-ChildItem "$game\Blitzkrieg\Archives" -File | Select-Object Name, Length | Format-Table -AutoSize
```

## Test plan (one variable at a time)

For each game, record the date, the map, the players, the CPU slots (yes or no) and the result of command 1.

- [ ] **Game A: no CPU players.** Both logged desync chains involved CPU-owned squads. The module uses `PlayerDropBehavior = aitakeover`. If games without CPUs never desync, the AI is the cause.
- [ ] **Game B: virtual adapter disabled.** On 2026-02-13 the game used a virtual (WSL/Hyper-V) 192.168.x.x address. It did not use the address of the Ethernet adapter. Look at the current adapters. Then disable the vEthernet adapter for the session. Run PowerShell as administrator:

```powershell
Get-NetAdapter | Where-Object { $_.Status -eq 'Up' } | Select-Object Name, InterfaceDescription, ifIndex | Format-Table -AutoSize
```

```powershell
Disable-NetAdapter -Name "vEthernet (WSL (Hyper-V firewall))" -Confirm:$false
```

After the session, enable the adapter again:

```powershell
Enable-NetAdapter -Name "vEthernet (WSL (Hyper-V firewall))" -Confirm:$false
```

To see which address the game used, look in the log:

```powershell
Get-ChildItem "$coh\LogFiles\warnings.*.txt" | Sort-Object LastWriteTime | Select-Object -Last 1 | ForEach-Object { Select-String -Path $_.FullName -Pattern '192\.168\.|station' | Select-Object -First 8 | ForEach-Object { $_.Line.Trim() } }
```

- [ ] **Game C: OneDrive paused.** The whole user folder (config, cache, maps) is under OneDrive. Before you start the game, pause the sync from the OneDrive tray icon. Then make sure that no file is marked online-only:

```powershell
Get-ChildItem "$coh" -Recurse -File | Where-Object { $_.Attributes -band 0x400000 } | Select-Object FullName
```

- [ ] **Game D: all players have identical CRCs and map files.** Before the game, compare the results of commands 3 and 4.

### Added 2026-11-07 after comparing three PCs (`findings\compare-3PC-20261107.md`)

The collector shows that the setups match. It cannot run these tests. Status on 2026-11-07: the game files and mod files
match on all three PCs. The exception is `6p_RoadToCherbourg_rev2.sga` on the PC of Player B. To fix it, do a Steam verify of Blitzkrieg.
The 2026-05-08 desync had Player C as host. Player C ran CPU 1004. Player B ran CPU 1005. The map was 8p Infantry OP.
The desync started approximately 31 minutes into the game. The data CRCs were identical on both PCs.

The desync on the evening of 2026-11-07 had 4 humans and 4 CPUs on Infantry OP. Player B was the host. The split followed the CPU vendor. The two Intel PCs (Player B, Player A) were on one side. The two AMD PCs (Player C, Player D) were on the other side. It happened approximately 29 minutes into the game. The files and CRCs were identical on all four PCs. For details and next tests, see `findings\game-20261107-1840.md`.

- [x] **First: confirm that `-sync_high` works.** Confirmed on 2026-11-07. Player C hosted three games. They started at sync level 1 with `SyncErrorChecking level to High` (`findings\results-20261107-test-games.md`). Before that, nobody had checked this switch in a game on this build. The host sends the level to everyone. Because of this, the host's launch options decide the level. After the first match, the host looks in the newest log. The host looks for `Starting game with synclevel` with a value other than 0. The host also looks for `SyncErrorChecking level to High`. The command is in "Open question for the Blitzkrieg team" below. If a desync occurs at High, keep the `SyncError*` dump files together with the replay.
- [ ] **Game A again, long.** Use the same players and the same map. Use no CPU slots. Play for more than 40 minutes. The 05-08 desync centred on the AIs. It started at minute 31. A short game proves nothing.
- [ ] **Game E: replay cross-check.** Every player plays back the same replay. The replay is now `reports\game-20261107-1840\desync-20261107.rec`. It is the full recording of the Intel/AMD split of 11-07 by Player D. Each player saves it into their own `playback\` folder. Watch to at least minute 32. The split was at approximately minute 28-29. Quit the replay, then run command 1.
  If the CPU is the cause, you expect this result. The Intel PCs first flag the command of CPU 1007 on 1006's `officer_squad`. The AMD PCs first flag the command of CPU 1005 on the `engineer_infantry` of Player D. This matches the live game. A different result on the screen at the same replay time also points to the CPU. The steps for players are in `findings\game-20261107-1840.md`.
- [ ] **Game F: stock hardware.** BK-collect records only the CPU model. Ask every player if the PC has an overclock or a memory profile (EXPO/XMP, PBO, Intel turbo tweaks). Then play one long test with BIOS defaults and with the overlays off (Discord, RivaTuner, AMD Adrenalin, GeForce Experience). A desync that shows only after half an hour fits unstable hardware. This is a guess. The files cannot confirm it or rule it out.
- [ ] **Game G: everyone has the same FPS cap.** This was researched on 2026-11-07. The evidence is two forum posts. Nobody confirmed them. One is a Blitzkrieg "Constant Desyncs" thread (Oct 2020, NVIDIA Max Frame Rate 45, "30 would help further"). The other is a base-game "Random game desync" thread (Mar 2025, "both players cap to 60, no desyncing"). Relic and BK made no statement. No mechanism is known.
  It fits the finding of 11-07 that something local leaked into the live sim. That thing was not in the recording. The game of 11-07 ran at very unequal speeds. The end-of-game `Max/Avg ... (fps=worst, avg)` line shows them: Player D 49/56, Player B 20/43, Player C 25/40, Player A 7/16.
  Test: All four players set the **same** cap in the GPU driver, not in the game. The cap is 30. Most PCs hold this level late in the game. For NVIDIA: NVIDIA Control Panel > Manage 3D settings > Program Settings > add `RelicCOH.exe` > Max Frame Rate = 30. For AMD: AMD Adrenalin > Gaming > Company of Heroes (or Graphics) > Frame Rate Target Control = 30. If FRTC is not there, set Radeon Chill min = max = 30.
  Keep `-sync_high`. Do not change anything else. Use the same 4 humans and 4 CPUs on Infantry OP. Play for more than 40 minutes. Play at least two games. One clean game proves little. The 82-minute game earlier that day was clean without a cap. After the game, make sure that the cap held. The average should be 30 or less on every PC:

```powershell
Get-ChildItem "$([Environment]::GetFolderPath('MyDocuments'))\My Games\Company of Heroes Relaunch\LogFiles\warnings.*.txt" | Sort-Object LastWriteTime | Select-Object -Last 1 | Select-String -Pattern 'Max/Avg:' | Select-Object -Last 1 | ForEach-Object { $_.Line.Trim() }
```

### Added 2026-11-17 after a pinned game desynced (`findings\game-20261117-1917.md`)

The FPU pin was on, and there were zero corrections. PC-B (Win 10) split from PC-A and PC-C (Win 11) approximately 57 min into the game.
This rules out the x87/SSE settings of the sim thread. Next, find out if the AI that a PC runs is part of the cause
(see "Which PC runs each CPU player" above):

- [ ] **Game F: no CPUs.** Use the same three PCs. Use only human players. Play for more than 60 minutes.
- [ ] **Game G: one CPU on PC-B.** PC-B is the host, and there is one CPU. Thus PC-B runs the only AI. Then play the game again with PC-C as the host.
  If only the games where PC-B runs the AI split, the AI is part of the cause. If both games split, the PC is the cause.
- [ ] Save `playback\temp.rec` after each of these games.

**After every test game**, write down these items: the date, the map, the host, the CPU slots, the length and the result (command 1). Do this if a desync occurred and if it did not.
Every player of the game runs BK-collect on the same day. Do this before the next start of the game overwrites `temp.rec`. Then send the zip. After that, run `BK-compare.ps1` here. Player B runs BK-collect again right after the Steam verify. This makes sure that `6p_RoadToCherbourg_rev2.sga` now has the hash `BCEDF703...`.

## Do once before the playtests: take the user folder out of OneDrive

The game asks Windows for the Documents folder. Windows redirects this folder to `<OneDrive>\Documents`. Because of this, OneDrive syncs everything that the game writes while you play (config, cache, logs, replays, 800 MB).

**`-userdir` does not work.** Test of 2026-11-07: the game accepted `-userdir "D:\CoHUser"` on its command line (`RUN-OPTIONS -sync_high -userdir D:\CoHUser` in the log). It still wrote everything to the OneDrive folder. Do not use it.
The game never wrote to the copy in `D:\CoHUser`. You can delete it.

**Junction (the fix).** Move the folder. Leave a directory junction at the old path. The game then finds the folder where it always looked, and the data are outside OneDrive. OneDrive does not sync through junctions. Close the game and OneDrive, then run:

```powershell
Move-Item "$coh" "D:\CoHUser"
```

```powershell
New-Item -ItemType Junction -Path "$coh" -Target "D:\CoHUser"
```

To undo this, delete the junction, then move the folder back. `Remove-Item` on the junction path removes only the link.

Network adapter: no switch or ini key can select the adapter. The engine lists all interfaces and gives a warning.
Windows already prefers the real NIC (metric 25 compared with 5000 for the WSL vEthernet). The log lists the Ethernet address
first. To fix this, disable the virtual adapters (Game B above) or run `wsl --shutdown` before you play. A patch of the exe is not worth the work. Adapter trouble is also not a plausible cause of a desync, because it shows as drops, not as sync errors.

## Launching the mod: skip the Blitzkrieg Launcher

This was verified on 2026-11-07. The launcher is only a window with three buttons. It does not update or check anything.
Button 1 runs `cmd /c Call Steam.exe -applaunch 228200 -mod Blitzkrieg -dev -nomovies`. This command needs `Steam.exe` on
PATH. It is not on PATH. Steam is in `C:\Program Files (x86)\Steam`, and PATH has no Steam entry. Because of this, cmd fails and the game never
starts. The Steam log shows that every run of the launcher started this cmd with exit code 1 and no game process. The base game
starts correctly from its own Steam entry (two runs to the menu that night).

Fix: Start **Company of Heroes** (app 228200) from Steam with the Launch Options `-mod Blitzkrieg -dev -nomovies -sync_high`.
These are the same arguments that the launcher would pass, plus the sync switch. Other players who still use the launcher
get the same mod arguments. Everyone must add only `-sync_high`. Leave the Launch Options of the Blitzkrieg entry empty.

If a player must use the launcher, there are two alternatives. Button 2 (`steam://rungameid/228200// -mod Blitzkrieg -dev -nomovies`)
works, but Steam shows an "allow launch with parameters" prompt each time. The other alternative is to put the Steam folder on PATH and restart Steam:

```powershell
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";C:\Program Files (x86)\Steam", "User")
```

## Open question for the Blitzkrieg team

The engine can check for sync errors at the levels None, Low and High (`SIM -- Setting SyncErrorChecking level to ...`). When a check fails, the engine writes `SyncError_<frame>` dump files. Every game here ran at Low and no dump files exist.

**How to set High.** The level is a command-line switch on `RelicCOH.exe`. It is not a menu option. The switch is `-sync_high`. The exe logs `GameApp::InitGlobal - SyncLevel set to N by default`. The host sends its level to every player at the start of the game: `SMT_StartGame_To_Everyone - Starting game with synclevel N`. The Blitzkrieg Launcher has the fixed arguments `-mod Blitzkrieg -dev -nomovies`. It starts the game through Steam (`-applaunch 228200 ...`). Because of this, Steam adds its own launch options. To set the switch, do these steps:

1. In Steam, right-click **Company of Heroes**. This is the base game, app 228200. Do not use the Blitzkrieg entry.
2. Click Properties, then General, then Launch Options.
3. Enter `-mod Blitzkrieg -dev -nomovies -sync_high`.
4. Start **Company of Heroes** from Steam. Do not use the launcher (see "Launching the mod" above).

Every player must do these steps. The host's setting decides the level, but identical settings keep the test clean. Look in the newest log. The value must be other than 0:

```powershell
Get-ChildItem "$coh\LogFiles\warnings.*.txt" | Sort-Object LastWriteTime | Select-Object -Last 1 | Select-String -Pattern 'SyncLevel set to|sync level:|SyncErrorChecking'
```

After a desync at High, look for dump files. Keep them together with the replay:

```powershell
Get-ChildItem "$coh" -Recurse -Filter 'SyncError*' | Select-Object FullName, Length, LastWriteTime
```

Nobody has yet verified in a game that this build accepts the switch. The log line above is the check.

Second question for them (added 2026-11-07): The module gives dropped players to the AI (`PlayerDropBehavior = aitakeover`). The 2026-05-08 desync centred on two CPU players. Each PC ran one of them. It was on 8p Infantry OP, after 31 minutes. Are there known AI desyncs in 5.3.7 on 8-player maps or in long games? Is there a fix or a safe setting?

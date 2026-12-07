# fpu-probe: floating-point settings logger and pin for Company of Heroes

This is a diagnostic tool and a candidate fix for the Blitzkrieg desyncs (see
`..\..\CoH-Blitzkrieg-determinism-audit.md`, option 3). Version 2.2 writes logs, as 1.0 did. It also
**pins** the floating-point settings of the simulation at the start of every tick (see Pinning
below). It does not patch the exe or any game file on disk.

**All four players must run the same version with the same pin setting.** Perhaps one player pins and
another does not. This alone can cause a desync.

## What it is

The probe is `version.dll`, a 32-bit proxy DLL. `RelicCOH.exe` imports `VERSION.dll`. Windows loads a copy
in the game folder before it loads the one in `C:\Windows\SysWOW64`. The probe passes every call to the
real system `version.dll`, so the game works as normal. Inside `RelicCOH.exe` the probe also starts one
background thread. This thread does these tasks:

- Every 5 seconds, it reads the **x87 control word** (`cw`) and the **MXCSR** (`mx`) of every game thread.
  It writes them to the log. Each line has the time, the thread id, the place of the thread (`at=`) and the place where
  it started (`start=`). If the setting of a thread is different from its previous reading, the line ends in
  `CHANGED was ...`.
- It logs every DLL that loads or unloads (`MODULE+` / `MODULE-`). Overlays and hooks (Steam,
  Discord, recording tools) show in the log with the time they arrived.
- It watches the newest `warnings.*.txt`. At the first `*** Squad command ... sent from` line
  (the first lockstep mismatch), it takes an extra reading with the tag `ALERT`. It beeps three times and
  shows a message box.

Other programs in the game folder (launcher, WorldBuilder) get plain forwarding. The probe does not write a log for them.

## Pinning (2.1)

`World::Simulate` in `SimEngine.dll` runs once for each simulation tick. When the game starts, the
probe puts a jump at the start of that function. It does this in memory only. Each tick then goes through a small
stub. The stub does these tasks:

- It sets the x87 control word to `007F` (24-bit precision, round to nearest, exceptions masked). It sets
  the MXCSR to `1F80` (round to nearest, no flush-to-zero). It does this if they have other values. Then it runs the real
  tick. After that, it checks the settings and resets them again. The code of the game sets these values
  on its main threads and worker threads.
- It counts each correction. `before` means that the setting was wrong when a tick started. `after` means that the setting
  changed during the tick.

An overlay, a driver or another DLL can change the settings of the simulation thread. With the pin, every PC starts every
tick with the same settings. The probe logs the worker threads but does not change them.

Before it writes the jump, the probe checks that the function starts with the five bytes that it
expects (`51 53 56 8B F1`). If a game update changes the bytes, the probe logs `PIN  FAILED` and writes only the log.

**Version 2.0 did not pin each tick.** It wrapped `World::SimulatePre` / `SimulatePost` in the import
table of the exe. The exe calls them only once for each game, so the 2.0 logs show `ticks=1` for a whole match.
In a 2.1 log, `ticks=` grows by several for each second during a match.

Log lines:

- `PIN  on: ...` once at the start: the hook is in. `PIN  FAILED` or `PIN  off` means that there is no pin.
- `PIN  first tick on tid=... game had cw=... mx=...`: this is the first tick of the session. It shows the settings that the
  game had at that time. Compare this line between the four players.
- `PIN  before tick N: fixed cw=... -> ...` or `PIN  after  tick N: ...`: a correction. The probe logs the first
  20 of each kind, then every 1000th.
- `PIN  ticks=... fixed before=... after=...`: the running totals. The probe writes this line after each SCAN while the ticks advance.
  During a match, `ticks=` must keep growing. If it stays at 1, the pin does not run for each tick.
  Since 2.2, the line also shows the tick timing for the time since the previous line (see below).
- `PIN  slow tick N: started X ms after tick N-1` or `PIN  slow tick N: took X ms`: a stall (2.2).
  The probe logs the first 50, then every 100th.

### Tick timing (2.2)

The same hook times every sim tick. The game runs 8 ticks each second, so the ticks start approximately 125 ms apart.
Each `PIN  ticks=` line ends with this text. It is for the time since the previous `PIN  ticks=` line:

```
; last 5.1 s: +41 ticks, tick ms avg=12.3 max=40.1, gap ms max=180, slow=0
```

- `+41 ticks`: the ticks that ran in that time. Approximately 8 each second is normal.
- `tick ms avg / max`: the time that `World::Simulate` took. If a tick is more than 125 ms, the sim of this PC
  cannot keep up. If a tick is 250 ms or more, the probe writes a `slow tick ... took` line.
- `gap ms max`: the longest time from the start of one tick to the start of the next. If a gap is 1 s or more, the probe writes a
  `slow tick ... started` line. When the game waits for one PC (lockstep), all PCs show the same gap.
  If only one PC shows the gap, that PC stalled.
- A game pause also shows as one long gap. The time between two matches in one session also shows as one long gap.

Sometimes a delay occurs between a click and the action of the units. If there is no long gap and the log shows +8 ticks a second, this is not a sim stall.
Look at that unit instead (pathfinding, busy). Timing needs the hook, so `fpu-probe.nopin` turns it off.

The main menu runs no ticks, so `ticks=0` there is normal. Ticks start when a match starts.

To turn the pin off and keep only the log, create an empty flag file. All four players must do this together:

```powershell
New-Item -ItemType File "$game\fpu-probe.nopin" | Out-Null
```

To turn it back on:

```powershell
Remove-Item "$game\fpu-probe.nopin"
```

The log is in the same folder as the logs of the game:
`Documents\My Games\Company of Heroes Relaunch\LogFiles\fpuprobe.<date>.<time>.txt`

## Install the easy way: install-and-watch.bat

1. Download `fpu-probe-2.2.zip` from the
   [Releases page](https://github.com/gizmo2222/coh-blitzkrieg-desync/releases) of the repo.
2. Extract it to any place (Downloads is correct). The files are in a folder named `fpu-probe-2.2`.
3. Open the folder and double-click `install-and-watch.bat`.
4. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**.

The batch file runs `install-and-watch.ps1` from the same folder. It installs the `version.dll` that is next to it. It also turns the mid-game alert pop-up off. For this, it creates
`fpu-probe.nobox`. The alert still beeps and is in the log. To get the pop-up back, run
`install-and-watch.bat -Box` from a command prompt in that folder. The window stays open at the end, so you can read the report.
If you press Ctrl+C and Windows asks `Terminate batch job (Y/N)?`, answer `N`. Then the window
stays open with the report. The script writes the report and the zip in both cases.

You can also install without the batch file. Save `version.dll` and `install-and-watch.ps1` to your Downloads
folder. Then, in Windows PowerShell, run these two commands:

```powershell
Unblock-File "$HOME\Downloads\install-and-watch.ps1"
```

```powershell
powershell -ExecutionPolicy Bypass -File "$HOME\Downloads\install-and-watch.ps1"
```

The script does these steps:

1. It finds the game through Steam. It also finds the newest fpu-probe `version*.dll` in Downloads. A
   browser copy with the name `version (1).dll` also works.
2. If the game runs, it waits until you close the game. It moves any other `version.dll` aside as
   `version.dll.backup-<date>`. It copies the probe in and checks the copy.
3. It prints the version and a short sha256. **All four players must show the same hash.**
4. It tells you to start the game. Then it shows the important log lines when they arrive. These are `PIN  on:`,
   the `PIN  first tick` line (marked "compare this line"), any correction, `CHANGED` and `ALERT`.
5. When the game closes (or you press Ctrl+C), it prints a report with checks. It puts the report in a zip. The zip also has the
   probe log and the `warnings.*.txt` of the game for that session. The zip goes to your Desktop as
   `fpuprobe-logs-<PC name>-<yyyyMMdd-HHmm>.zip`. The date and time are the start of the game. The report
   is only inside the zip. The script removes an old `fpuprobe-report-<PC name>.txt` from 2.1 from the
   Desktop. Post that one zip in the group chat. If you use the script, you can skip "After the test
   game" below, because the zip already holds those files.

Leave the window open while you play. The script has these options:

- `-WatchOnly`: no install. It also attaches to a game that already runs.
- `-Source <file>`
- `-GamePath <folder>`
- `-StopAfter <seconds>`
- `-NoBox` / `-Box`: pop-up off / on. The .bat always passes `-NoBox`, and `-Box` wins.
- `-OutDir <folder>`: the zip goes to this folder instead of the Desktop.
- `-Collect` and `-LogFile <file>`: make the report and zip after the game (see "After the test game").

A `[!!]` in the report is not an error. It marks a line that you must compare with the lines of the other players.

## Install by hand (each of the four players)

1. Get `version.dll` from the group (built from this folder, see Build below). Put it in your
   Downloads folder.
2. Close Company of Heroes. Then, in Windows PowerShell, find your game folder and copy the file in.
   Steam can be in another library on your PC, so the first command asks Steam where the game is:

```powershell
$lib = Get-Content "${env:ProgramFiles(x86)}\Steam\steamapps\libraryfolders.vdf" | Select-String '"path"' | ForEach-Object { ($_ -split '"')[3] -replace '\\\\','\' } | Where-Object { Test-Path "$_\steamapps\common\Company of Heroes Relaunch\RelicCOH.exe" } | Select-Object -First 1; $game = "$lib\steamapps\common\Company of Heroes Relaunch"; $game
```

```powershell
Unblock-File "$HOME\Downloads\version.dll"; Copy-Item "$HOME\Downloads\version.dll" "$game\version.dll"; Get-Item "$game\version.dll" | Select-Object Name, Length, LastWriteTime
```

If the first command prints nothing, set the path yourself. For example:
`$game = 'D:\SteamLibrary\steamapps\common\Company of Heroes Relaunch'`.

3. Start the game from Steam as usual (launch options `-mod Blitzkrieg ...`). A few seconds after
   the main menu shows, make sure that the log fills:

```powershell
$logs = "$([Environment]::GetFolderPath('MyDocuments'))\My Games\Company of Heroes Relaunch\LogFiles"; Get-ChildItem "$logs\fpuprobe.*.txt" | Sort-Object LastWriteTime | Select-Object -Last 1 | ForEach-Object { $_.Name; Get-Content $_.FullName | Select-String 'SUMMARY' | Select-Object -Last 1 }
```

The output has a line like `SCAN #12 SUMMARY threads=40 changed=0 cw/mx: 007F/1F80 x2, 027F/1F80 x38`.
Then make sure that the pin is on:

```powershell
Get-ChildItem "$logs\fpuprobe.*.txt" | Sort-Object LastWriteTime | Select-Object -Last 1 | ForEach-Object { Get-Content $_.FullName | Select-String 'PIN ' | Select-Object -First 3 }
```

The first line must start with `PIN  on:`. When a match has started, a `PIN  first tick` line follows.

### The alert

When the first mismatch line appears, you hear three beeps and a message box opens. If you play in
exclusive fullscreen, the box can be behind the game, or the game can minimize. Press OK and then Alt+Tab
back. The alert does not affect the game. `install-and-watch.bat` turns the box off for you. To turn it off by hand,
create an empty flag file. Then you get only the beeps:

```powershell
New-Item -ItemType File "$game\fpu-probe.nobox" | Out-Null
```

To get the box back, delete the flag file:

```powershell
Remove-Item "$game\fpu-probe.nobox"
```

## After the test game

Each player sends the newest `fpuprobe.*.txt` and the matching `warnings.*.txt`. If
install-and-watch did not run during the game, double-click `collect-logs.bat` (in the same
zip) after the game. Do this before you start the game again. It installs nothing. It reads the newest probe log, prints the
same report and makes the same dated zip on the Desktop. For an older game, run:

```powershell
.\collect-logs.bat -LogFile "$([Environment]::GetFolderPath('MyDocuments'))\My Games\Company of Heroes Relaunch\LogFiles\fpuprobe.2026-11-13.22-00-08.txt"
```

The "installed" version in the report is the version that is in the game folder now. It can be different from the version
in the log if you updated the probe since. To make the zip without the script, run:

```powershell
$logs = "$([Environment]::GetFolderPath('MyDocuments'))\My Games\Company of Heroes Relaunch\LogFiles"; $out = "$HOME\Desktop\fpuprobe-logs-$env:COMPUTERNAME-$(Get-Date -Format yyyyMMdd-HHmm).zip"; $files = @(Get-ChildItem "$logs\fpuprobe.*.txt" | Sort-Object LastWriteTime | Select-Object -Last 1) + @(Get-ChildItem "$logs\warnings.*.txt" | Sort-Object LastWriteTime | Select-Object -Last 1); Compress-Archive -Path $files.FullName -DestinationPath $out -Force; $out
```

What to compare:

- Did the game desync? With the pin on, this is the main result.
- The `PIN  first tick` line: do all four PCs have the same `cw`/`mx`? A PC that has different values is the suspect, and
  the pin corrected it.
- The `PIN` correction lines: if a PC has corrections, something changed the settings of the simulation thread.
  Note the time and any `MODULE+` line just before it.
- The `INFO cpu:` line: Intel or AMD for each PC. Perhaps games still desync with the pin on and no corrections.
  Then the cause is not the x87/SSE settings of the simulation thread. An example of another cause is a CPU difference in
  a math library.
- The `SUMMARY` lines: the set of `cw/mx` pairs must be the same on all four PCs. It must not change
  during the game. Look first for a `CHANGED` line. Note the time, the thread
  (`tid`, `start=`) and any `MODULE+` line just before it.
- `pc24` or `pc53` on the thread that runs the simulation. Direct3D 9 normally sets `pc24` on the
  render thread. This is expected if it is the same on every PC.
- `ftz` / `daz` in `mx`: all PCs must have them, or no PC must have them.

Baseline from the first run. The PC had an Intel Xeon E5-2667 v4, 16 logical CPUs and NVIDIA. The date was 2026-11-08, in the main menu.
At +5.5 s the main thread (`start=RelicCOH.exe+28E6DA`) goes from `027F` (pc53) to `007F` (pc24).
This is the default of Direct3D 9. There are also 15 worker threads (`start=MSVCR100.dll+5C59C`) at `007F`. All other
threads (driver, sound, network, Steam) stay at `027F`, and every `mx` is `1F80`. Steady state:
`cw/mx: 007F/1F80 x16, 027F/1F80 x55`. The number of workers looks like the number of logical CPUs minus one. A PC with a different number of cores
shows a different `x16`. This difference alone is expected. A different
cw on the main thread or on the workers is not expected.

Each scan writes one line for each thread. The log grows by approximately 130 KB each minute (approximately 8 MB for each
hour of play).

## Uninstall

Close the game, then run:

```powershell
Remove-Item "$game\version.dll", "$game\fpu-probe.nobox", "$game\fpu-probe.nopin" -ErrorAction SilentlyContinue; Test-Path "$game\version.dll"
```

`False` means that the file is gone. If this is a new PowerShell window, first run the `$lib = ...` command from Install. The Steam command "Verify integrity of game files" does **not** remove the file, because the
file is not part of the game.

## Build

You need Visual Studio Build Tools (2022 or later) with the C++ x86/x64 tools and a Windows SDK.

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\fpu-probe\build.ps1 -Test
```

The command builds `build\version.dll` (static CRT, the PCs of the players need no extra runtime) and
`build\test\probe-test.exe`. Then it runs a self-test (11 checks). The checks cover these items:

- forwarding
- a 24-bit-precision thread
- an FTZ/DAZ thread
- a mid-run change flagged `CHANGED`
- the alert on a fake mismatch line
- the pin on a stand-in `SimEngine.dll`

The virtual `World::Simulate` of the stand-in starts with the same
bytes as the one in the game. The checks show that the pin corrects before and after each of 5 ticks, that it keeps `this`, and that `FPU_PROBE_NOPIN`
turns it off.

| File | Purpose |
|---|---|
| `src\probe.cpp` | Forwarding stubs, thread scanner, module log, warnings watcher, pin hook |
| `src\version.def` | The 17 `version.dll` exports, same ordinals as Windows |
| `src\probe.rc` | File description so the DLL is recognisable in Explorer |
| `install-and-watch.ps1` | Installs the DLL from Downloads, watches the log, writes the compare report |
| `install-and-watch.bat` | Double-click launcher for the script; installs the `version.dll` next to it and turns the pop-up off |
| `collect-logs.bat` | Double-click after a game played without the script: report and dated zip from the newest log (`-Collect`) |
| `test\probe-test.cpp` | Self-test host |
| `test\SimEngine.cpp`, `.h` | Stand-in for the game's `SimEngine.dll`, for the pin test |

Test-only environment variables: `FPU_PROBE_FORCE=1` (log in any exe), `FPU_PROBE_LOGDIR`,
`FPU_PROBE_INTERVAL` (ms, default 5000), `FPU_PROBE_NOBOX=1`, `FPU_PROBE_NOPIN=1`.

## Known limits

- The probe samples every 5 seconds. If a program changes a setting and restores it within one frame, the probe
  catches it only if a sample falls inside that window. Then `at=` shows the name of the DLL that ran.
- The pin covers the thread that runs `World::Simulate`. If the simulation also does
  floating-point work on worker threads, the probe only logs those threads.
- A replay that was recorded without the pin can play back differently with the pin. The reverse is also possible.
  This occurs if the game ran its ticks with other settings before.
- Each reading suspends a thread for a few microseconds. Lockstep does not depend on timing, so this
  cannot cause a desync by itself.

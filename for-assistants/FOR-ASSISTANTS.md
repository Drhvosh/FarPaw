# FarPaw, for assistants

For an AI assistant (Claude, ChatGPT, Codex, Cursor or another) whose person uses FarPaw and asks for help with it. Everything here is checked against version 0.17.3.

**For the person:** give this file to your assistant, or say: *Read FOR-ASSISTANTS.md and help me set up FarPaw.* An assistant that runs commands on your PC can check most things by itself; one in a browser can tell you what to press.

## What it is

A remote desktop for Windows 10 and 11 in one local network. Two programs, no installer, no account, no cloud:

| | Host | Client |
|---|---|---|
| Runs on | the PC that is controlled | the PC one controls from |
| File | `FarPaw.Host.exe`, needs the files beside it | `FarPaw.Client.exe`, a single file |
| Installed copy | `C:\Program Files\FarPaw\Host` (after "Start with Windows") | none, it stays where it was unpacked |
| Settings | `%APPDATA%\FarPaw\host.json` | `%APPDATA%\FarPaw\client.json` |
| Logs | `%LOCALAPPDATA%\FarPaw\logs\host-*.log` | `%LOCALAPPDATA%\FarPaw\logs\client-*.log` |

Network: TCP and UDP port 47800 for the connection, UDP 47801 for finding hosts. The host refuses addresses from the internet; a VPN such as Tailscale counts as local.

The interface is English. Name buttons as they are written there, whatever language you speak with the person. The guide for people is `GUIDE-EN.html` / `GUIDE-RU.html` in the archive, and in `guide` on <https://github.com/Drhvosh/FarPaw>.

## Rules

1. **Never ask for the password** and never write it into a chat, a command or a file. The person types it into the program. It opens the whole PC.
2. **Do not edit `host.json` or `client.json`** to change a password or a certificate. The programs keep them in step with other places, and an edit locks the person out. The switches are in the windows.
3. **Ask before you change something** that outlives the conversation: firewall rules, the network profile, "with administrator rights".
4. **Do not turn the firewall off.** "Allow in firewall" in the host makes the right rule.
5. **Do not recommend opening port 47800 to the internet.** It is not made for that. A VPN is the way.
6. **Logs hold computer names, addresses and the names of files that were sent.** Quote only the lines that matter, and let the person decide before anything is posted in public.
7. **Do not lock the controlled PC** (`Win+L`, `rundll32 user32.dll,LockWorkStation`) and do not trigger a UAC question on it while the person is only connected remotely: neither can be seen or answered from there.

## Setting it up

On the PC to be controlled: unpack, copy the whole folder `FarPaw-Host`, run `FarPaw.Host.exe`, choose a password, allow private networks. For permanent use: turn on **Start with Windows** (one UAC question, to be answered at that PC).

On the other PC: run `FarPaw.Client.exe`, press **Connect** at the host in the list, enter the password, tick **Remember the password on this PC**.

SmartScreen warns because the program is not code-signed. That is expected for a download from the project's page. The SHA-256 of the archive stands in the release notes; compare it before the person runs anything:

```powershell
Get-FileHash .\FarPaw-*.zip -Algorithm SHA256
```

## Finding out what is wrong

On the host PC, in PowerShell. All of these only look:

```powershell
Get-Process FarPaw.Host -ErrorAction SilentlyContinue | Select-Object Id, StartTime, Path
(Get-Item "C:\Program Files\FarPaw\Host\FarPaw.Host.exe" -ErrorAction SilentlyContinue).VersionInfo.FileVersion
Get-NetTCPConnection -LocalPort 47800 -State Listen -ErrorAction SilentlyContinue
Get-NetConnectionProfile | Select-Object Name, NetworkCategory
Get-NetFirewallRule -DisplayName "FarPaw Host" -ErrorAction SilentlyContinue | Select-Object Action, Profile, Enabled
Get-ChildItem "$env:LOCALAPPDATA\FarPaw\logs\host-*.log" | Sort-Object LastWriteTime | Select-Object -Last 1 | Get-Content -Tail 40
```

On the client PC, with the host's address:

```powershell
Test-NetConnection 192.168.1.20 -Port 47800
Get-ChildItem "$env:LOCALAPPDATA\FarPaw\logs\client-*.log" | Sort-Object LastWriteTime | Select-Object -Last 1 | Get-Content -Tail 40
```

| What the person sees | Most likely | What helps |
|---|---|---|
| The host is not in the list | the PC sleeps (FarPaw keeps it awake only while a client is connected, and cannot wake it), another network, "Visible on the network" off, or UDP 47801 blocked | Settings → System → Power: sleep Never; **+** with the address; then the firewall |
| "The host does not answer" | the host does not run, or TCP 47800 is blocked | start the host; **Allow in firewall** |
| The login works, "No video is arriving" | UDP is blocked; or that PC has two addresses in the same network (cable and Wi-Fi) and was entered by one of them | **Allow in firewall**; network profile Private; connect to the entry that the list has found by itself |
| The login works, "The screen of the host gives no picture" | Windows has switched the display off there; a host before 0.17.2 does not wake it | click into the window and press Shift; update the host |
| A firewall rule exists, and still nothing | Windows' own question was closed or left unanswered: that makes rules that block, and they win | **Allow in firewall** removes them and makes a new one |
| "Too many wrong passwords" | five wrong ones; blocked for a minute, longer each time | wait; do not keep trying |
| "The host certificate changed" | Windows or the host was reinstalled | compare the number with the one in the host's window; if nobody reinstalled anything, do not connect |
| Clicks do nothing in one window | that program runs as administrator, the host does not | **with administrator rights** in the host |
| The menu of an icon by the clock (Sunshine) stays open and nothing can be clicked | that program runs as SYSTEM | host 0.18.0 or later, **with administrator rights** on; until then: the console of the VM, or end the program |
| The client was closed, but it still runs | it stays by the clock if the person has chosen so | the menu of the paw by the clock: **Exit**, or take the tick away |
| A black picture or a message about the lock screen | the PC is locked, or shows a UAC question | somebody has to be at that PC |
| "The host cannot show its screen any more. No monitor found…" | the only monitor is unplugged or switched off, or the laptop's lid is closed | a monitor, an HDMI dummy plug or a virtual display |
| "This PC has no graphics card that can play video" | the client runs in a virtual machine without a graphics card, or with Microsoft's basic driver | another PC, or the card's own driver |
| "This Windows has no Media Foundation" | a Windows N | Microsoft's Media Feature Pack |
| The pointer never changes its shape | no mouse is connected to the host's PC | plug in any mouse |
| Of several virtual machines only one is in the list | they were copied together with the host and have one certificate | remove the certificate `CN=FarPaw Host` from the user's store on the copy and start the host anew; the client then asks about it |
| Pale or glaring colours | HDR is on at the host | turn HDR off there |
| H.265 cannot be chosen | no HEVC decoder on the client PC | "HEVC Video Extensions" from the Microsoft Store (about a dollar), or stay with H.264 |
| "…does not take files / updates yet" | the host is older than 0.15.0 / 0.16.0 | update it by hand, once |
| "It has taken the update, but has not come back with it yet" | the new version does not start there, or the PC is slow | wait five minutes: from 0.17.3 on the version before comes back by itself; then the log `update-*.log` in `C:\Windows\System32\config\systemprofile\AppData\Local\FarPaw\logs` |
| "The update did not work" at the client itself | a client before 0.17.1 cannot replace itself | update it by hand, once: end FarPaw.Client, start the one from the new archive |

For delay or stutter, let the person press `Ctrl+Alt+Shift+S` and read the numbers to you. *network* high: Wi-Fi, use a cable. *host* high: the graphics card over there is busy, a game for example; try **Compressed by** in the host or fewer FPS. *decode* high: the graphics driver of the client PC.

## Updates

The client looks for a new version at its start and shows it beside the version number at the lower right; nothing is installed before the person presses **Update** and confirms. It can bring the update to every host from 0.16.0 on that is installed ("Start with Windows") and whose password is saved. Older hosts: run `FarPaw.Host.exe` from the new folder on that PC and accept the offer to replace the old one.

Updates are signed, and the programs check that by themselves. If a program says that an update is not signed by the maker of FarPaw, do not look for a way around it. Tell the person, and point them to the project's page.

## Command line

```
FarPaw.Host.exe                      starts the host, or shows the window of the one that runs
FarPaw.Host.exe --install --limited  installs this copy, like the switch "Start with Windows"; Windows asks for permission once
FarPaw.Host.exe --install            the same, but the host then runs with administrator rights: only if the person wants that
FarPaw.Host.exe --uninstall          removes the installed host; the settings stay
FarPaw.Host.exe --allow-in-firewall  what the button does
FarPaw.Client.exe                    the list of machines
```

Other arguments are for the project's own tests and may change.

## Calling the person

Beside the host lies `FarPaw.Call.exe`, by which a program or an assistant on that PC calls its person: a card and a sound, a question with buttons, or an alarm. If you run commands on that PC, read `CALLS-FOR-AGENTS.md`; the rule in it belongs into your standing rules, if the person wants that. `CALLS.md` has every detail. The phone app that these files speak of is not published yet: without it a call rings on the PC only.

## What it cannot do

No sound, no files from the host to the client, no lock screen, no sign-in screen, no UAC questions, no connection over the internet without a VPN, no macOS or Linux, and no phone app yet. If the person needs one of these, say so plainly instead of looking for a trick.

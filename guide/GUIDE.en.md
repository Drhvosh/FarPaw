# FarPaw: the full guide

FarPaw shows the screen of one computer on another and lets you work there with your mouse and keyboard, with very little delay. There are two programs:

- the **host** goes on the computer **you want to control**. Its icon is a ginger cat.
- the **client** runs on the computer **you control from**. Its icon is a paw.

**Contents:** [What you need](#what-you-need) · [First start](#first-start-in-five-minutes) · [The list of machines](#the-list-of-machines) · [Several computers and the grid](#several-computers-and-the-grid) · [Working in a window](#working-in-a-window) · [Files](#files) · [Copy and paste](#copy-and-paste) · [A host that is always there](#a-host-that-is-always-there) · [Updates](#updates) · [Making it faster still](#making-it-faster-still) · [Calls from programs and assistants](#calls-from-programs-and-assistants) · [Security](#security) · [If something does not work](#if-something-does-not-work) · [Removing it](#removing-it)

## What you need

- Two computers with 64-bit Windows 10 or 11 in the same home network. A cable is better than Wi-Fi.
- A graphics card from AMD, NVIDIA or Intel with its usual driver. On the computer you want to control, the processor can do its work, too. The computer you control from needs a card that can play video: a virtual machine without one will not do.
- Nothing else has to be installed. Only Windows N needs Microsoft's Media Feature Pack (Settings → System → Optional features).

There is no sound. Games that turn the camera with the mouse do not work well: the mouse is sent as a place on the screen, not as a movement.

FarPaw does not work directly over the internet: a host accepts connections from its own network only, and from a VPN such as Tailscale.

## First start in five minutes

### On the computer you want to control

1. Unpack the archive and copy the whole folder `FarPaw-Host` there. The `.exe` alone does not start.
2. Run `FarPaw.Host.exe`. If Windows shows the blue window "Windows protected your PC", choose **More info → Run anyway**. The program has no paid code signature, so Windows does not know it.
3. Choose a password of at least 8 characters, better a long phrase that you use nowhere else. Whoever knows it can do everything on this computer that you can.
4. Windows asks about the network. Allow **private networks**. If the question did not appear or you closed it, press **Allow in firewall** in the host.

![The host's window](images/host.png)

The line **Connect to** shows the computer's address. You need it if the client does not find it by itself.

### On the computer you control from

1. Run `FarPaw.Client.exe`. After a few seconds the host appears in the list.
2. Press **Connect** and enter the password. Turn on **Remember the password on this PC** so that you need not enter it again: it is stored encrypted, and only your Windows account can read it.
3. The screen is there after a second or two.

## The list of machines

![The list of machines](images/list.png)

- The dot on the left: **green** is online, **amber** means that somebody is connected already, **grey** is not found now.
- **Connect**, or a double click on the row, opens a computer.
- While it is open there are **Show** (brings its window to the front) and **Disconnect** instead.
- **⋯** on the right: rename it, copy its address, or forget it together with its password.
- **+** at the top adds a computer by its address.
- The version number at the lower right opens the [updates](#updates).
- While the client runs there is a **paw** by the clock: a click on it opens the list. When you close the list for the first time, FarPaw asks once whether to stay by the clock or to exit. The menu of the paw, at a right click, changes that later.

## Several computers and the grid

Every **Connect** opens one more window. **Open all** opens every machine with a tick that is online. A machine can have a tick when its password is saved.

If one of them does not let you in, the others open all the same, and the list says which one it was.

You may close the list: while computers are open it only hides. The button with the lines in the bar of any window brings it back, and so does starting the program again.

![Six computers in a grid](images/grid.png)

To give every window its place, press the button with the four squares in the list:

![The settings of the grid](images/grid-settings.png)

1. Turn on **Arrange the windows in a grid** and choose the monitor, the rows, the columns and the gap.
2. Drag a computer from the list into a cell, in the small map or on the monitor itself. It opens there and remembers its place.
3. Drag a window by its bar into another cell. If that one is taken, the two change places.
4. A double click on the bar of a cell, or the button with the arrows in it, enlarges the window: it has its settings then, and your own taskbar stays in sight. Another double click brings it back into its cell. For full screen, without the bar and the taskbar, press `Ctrl+Alt+Shift+F`; the same keys or the small button in the middle of the upper edge lead back.
5. **Locked** keeps windows from being moved by accident. **Show the cells** draws them over the monitor.

Keyboard and mouse only ever go to the window you are working in.

## Working in a window

Click on the picture, and the keyboard goes to that computer, `Win`, `Alt+Tab` and `Alt+F4` included. Windows lets no program have `Ctrl+Alt+Del`.

Hold `Ctrl+Alt+Shift` and press:

| Key | What it does |
|---|---|
| `F` | full screen and back |
| `M` | shows or hides the settings |
| `S` | shows or hides delay and traffic over the picture |
| `Z` | gives the keyboard back to your own computer |
| `Q` | disconnects |

`Win+Shift+S` and `PrtSc` also go to the other computer while its window is active. For a screenshot of your own screen, switch to another window of yours first.

### The settings in the bar

![The settings](images/bar-settings.png)

Everything can be changed while you are connected, and every computer keeps its own settings.

| Setting | What it means |
|---|---|
| **Screen** | which monitor to show, if there are several |
| **Bitrate** | the most traffic the picture may use. With an AMD or NVIDIA card in the host a still screen costs next to nothing, and the limit matters only in heavy motion |
| **Resolution** | 100% is the monitor's own. Less means less traffic and less detail |
| **FPS** | frames a second. At first it follows the host's monitor, which gives the least delay |
| **Codec** | H.264 works everywhere. H.265 needs less traffic, and on the client's computer “HEVC Video Extensions” from the Microsoft Store, which cost about a dollar |
| **Mode** | Speed is the fastest, Quality compresses a little better for 1–2 ms more |

On Wi-Fi, lower the **Bitrate** if the picture stops again and again.

![The buttons of the window](images/bar-buttons.png)

The buttons on the right: help for the keys, the list of machines, show the settings, show the delay, full screen, disconnect. In full screen a small button in the middle of the upper edge leads back.

## Files

Drag files or a folder onto the picture, and drop them **where they are to go: on the desktop of that computer, or into a folder that is open there**. Over any other window they go to the desktop. The corner shows how far they are, and you can work on meanwhile. A click there stops them.

- Nothing is written over: a second `a.txt` becomes `a (2).txt`.
- Host and client have to be version 0.15.0 or later. With a host before 0.18.0 everything goes to the first free place of the desktop.

**From the other computer to yours:** press `Ctrl+C` on the files or folders there, then `Ctrl+V` in a folder or on the desktop here. Windows shows how far it is, and can stop it.

- They are fetched when you paste, not before. So keep the window of that computer open until they are here.
- Nothing is taken away over there, not even after `Ctrl+X`.
- Host and client have to be version 0.18.0 or later. With **Shared clipboard** turned off in the host nothing leaves that computer, files neither.

## Copy and paste

Copy text on one computer and paste it on the other with the usual `Ctrl+C` and `Ctrl+V`, up to 512 KB. Files go this way from the other computer to yours (see above), pictures not at all.

- While you work in another program, nothing touches your clipboard. The one exception is a text that you have just copied over there with `Ctrl+C`: some programs, PowerShell ISE for one, may need a second for it, and it still arrives after you have changed to another window.
- What a program or a bot over there copies stays there. Beside a bot that does it all the time only `Ctrl+C`, `Ctrl+X` and `Ctrl+Insert` bring a text over, and not the "Copy" of a menu.
- A password from a password manager stays where it is if the manager marks it as secret, as most programs do. One that is copied like any other text, in a browser extension for example, does go across.

## A host that is always there

Turn on **Start with Windows** in the host. Windows asks for permission once, and that has to be answered at the computer itself. From then on

- the host lives in `C:\Program Files\FarPaw\Host` and starts when you sign in to Windows;
- after a crash it is back within a minute;
- it can be [updated from another computer](#updates).

**The computer must not go to sleep.** FarPaw keeps it awake only while you are connected, and cannot wake it up; by itself Windows sends a computer to sleep after some minutes. Settings → System → Power: sleep **Never**. The screen may go off: the host wakes it. After a restart somebody has to sign in to Windows there before it can be reached.

A virtual machine that is copied together with its host has the same certificate as the original, and the client takes the two for one. Install the host after copying.

Minimised, the host hides next to the clock. Windows 11 puts new icons behind the arrow **^**; drag the ginger cat out of there. Or start the host once more, and its window opens.

Turn on **with administrator rights** only if you need to control programs that run as administrator, such as Task Manager or installers. The same goes for programs that run as a service and have an icon by the clock, Sunshine for example: without it, their open menu lets no click and no key through.

The lock screen, the sign-in screen and the question "Do you want to allow this app to make changes?" cannot be seen remotely. Do not lock that computer with `Win+L`: it can only be unlocked there.

## Updates

When it starts, the client asks GitHub whether there is a new version. If so, **… is there** appears beside the version number at the lower right. Nothing else happens by itself.

![The updates](images/updates.png)

1. Click the version number at the lower right.
2. Leave a tick at the computers to update: this client, the host on this computer, and the other hosts.
3. Press **Update** and confirm.

The client fetches the new version once and brings it to one computer first. As soon as it runs there, all the others get it at the same time. Each host is away for some seconds and comes back; the programs on it run on. You can go on working meanwhile, also while the new version is still on its way. The client itself comes last. If computers are open, it waits until you press **Restart FarPaw**, and then opens them again.

- Hosts can be updated from here if they are version 0.16.0 or later, have **Start with Windows** turned on, and their password is saved in the client. Update an older one by hand, once: start `FarPaw.Host.exe` from the new folder on that computer, and it offers to replace the old one.
- Every update is signed. Every computer checks the signature by itself and installs nothing foreign and nothing old.
- The question to GitHub can be turned off in the same window: **Look for a new version when FarPaw starts**.

## Making it faster still

- **A cable instead of Wi-Fi.** That matters more than any setting.
- **Full screen** (`Ctrl+Alt+Shift+F`) has the least delay.
- **A fast monitor on the host.** Windows draws the desktop at the rate of the main monitor, and at 60 Hz a change waits up to 16.7 ms. At 144 or 240 Hz it waits less.
- **A virtual machine with two monitors.** Beside the monitor of the graphics card it often has an emulated one (Proxmox: "Standard VGA" and the like). If the emulated one is the main monitor, the host makes the card's monitor the main one while you are connected: the card can compress the picture, and the icons by the clock are where you see them. Afterwards everything is put back. The emulated one stays on, so the console of the virtual machine keeps working. Whoever does not want that writes `"UseCardMonitor": false` into `host.json` while the host is closed.
- **A virtual display.** If a driver for one is installed on the host (VirtualDisplayDriver by MTT1337, for example), the host turns it on at its highest rate while you are connected, and puts everything back afterwards. FarPaw installs no driver itself. The switch is **Virtual display**.
- **See where the time goes:** `Ctrl+Alt+Shift+S`. *host* is capturing and compressing over there, *network* the way here, *decode* and *present* showing it.

## Calls from programs and assistants

A program, a bot or an AI assistant on a computer with the host can call you with a card, a sound or an alarm: when long work is done, when it needs a decision, or when something has broken.

1. Open **Calls…** in the host and press **Copy for an agent**.
2. Paste it into the file with your assistant's standing rules, `CLAUDE.md` or `AGENTS.md` for example.

Turn on **Gone to sleep** before you go to bed: only alarms ring then, and the rest waits until morning.

There are files for the assistants themselves in the folder `for-assistants`: `FOR-ASSISTANTS.md` (how to help a person with FarPaw), `CALLS-FOR-AGENTS.md` (how to call a person) and `CALLS.md` (all the details). The phone app is not published yet, so for now only the computer rings.

## Security

- One password opens a computer completely. Do not use one that you have elsewhere.
- The connection is encrypted. The host neither stores the password itself nor sends it over the network.
- After five wrong passwords an address is blocked for a minute, and twice as long every time after that.
- If the client says that a host's certificate has changed and you have not reinstalled Windows or the host there, do not connect: another computer may be answering.
- The only thing that goes to the internet is the question to GitHub about a new version, and you can turn it off. **What is new** asks GitHub for the texts when you open it. No statistics, no accounts.

## If something does not work

| What happens | What to do |
|---|---|
| The computer is not in the list | Perhaps it sleeps: see [above](#a-host-that-is-always-there). Then check that the host runs and **Visible on the network** is on. Or press **+** and enter the address from the host's window |
| It does not connect | The network has to be "Private" on both computers: Settings → Network & internet → properties of the connection |
| It connects, but there is no picture | Mostly the firewall: press **Allow in firewall** in the host. Or the screen over there has been switched off because nobody was there. A host from version 0.17.2 on wakes it by itself; help an older one: click into the window and press Shift |
| "Too many wrong passwords" | Wait a minute and try again. Forgotten: **Change password…** in the host's window |
| The pointer is always an arrow, or not there | No mouse is connected to that computer, and Windows then tells nothing about the pointer. Plug in any mouse |
| The colours are pale or too bright | HDR is on there. `Win+Alt+B` turns it off |
| Somebody took the connection over | A host shows itself to one client at a time: whoever connects last |
| Clicks do nothing in some windows | They run as administrator. Turn on **with administrator rights** in the host |
| The menu of an icon by the clock stays open, and nothing can be clicked any more | The program runs as a service. The host has to be version 0.18.0 or later, with **with administrator rights** turned on |
| The connection is lost | Nothing: the window connects again by itself for five minutes |
| The host does not take files or updates | It is an old version. Update it by hand, once |

Still stuck? **Log folder** in the host opens the logs; the client's are in the same place, `%LOCALAPPDATA%\FarPaw\logs`. Write to the [project's page](https://github.com/Drhvosh/FarPaw/issues), but look into the log first: it holds the names and addresses of your computers.

## Removing it

- The host: Settings → Apps → **FarPaw Host**. If it was never installed, just delete its folder.
- The client: delete its folder.
- Settings and saved passwords are in `%APPDATA%\FarPaw`, the logs in `%LOCALAPPDATA%\FarPaw`. Delete both folders as well if you want nothing left. The host's certificate stays in Windows' own store; it is of no use to anybody without the host.

# FarPaw

A remote desktop for the home network: a paw that reaches the other computer. You see the screen of one Windows PC on another and work with its mouse and keyboard, with very little delay.

**[Download the latest version](https://github.com/drhvosh-byte/FarPaw/releases/latest)** (one archive with both programs and a short guide)

> Краткая инструкция на русском лежит в архиве: `START-HERE.txt`.

## What it does

- **Little delay.** The graphics card captures, compresses and shows the picture (AMD, NVIDIA or Intel, H.264 or H.265). Without a suitable card the processor does it.
- **Sharp text.** With an AMD or NVIDIA card in the host the picture keeps a constant quality, and a screen that stands still costs no traffic.
- **Finds your computers by itself** and remembers them.
- **Everything about the picture can be changed while you are connected:** traffic limit, resolution, frame rate, codec, monitor.
- **Comes back by itself** after bad Wi-Fi, a restarted computer or a crashed graphics driver.
- **Shared clipboard** for text.
- **Calls:** a script or an agent on the PC can call you with a card, a sound or an alarm (`CALLS.md` in the archive).

## What you need

- Two PCs with 64-bit Windows 10 or 11 in the same home network, better by cable than over Wi-Fi.
- Nothing else has to be installed.

## Getting started

1. Download `FarPaw-<version>.zip` from [Releases](https://github.com/drhvosh-byte/FarPaw/releases/latest) and unpack it.
2. On the PC you want to control: copy the whole folder `FarPaw-Host` there, run `FarPaw.Host.exe`, set a password and allow private networks when Windows Firewall asks.
3. On the PC you control from: run `FarPaw.Client.exe`, choose the first PC in the list and enter the password.

The programs are not code-signed, so Windows may say "Windows protected your PC". Choose "More info", then "Run anyway". The SHA-256 of the archive stands in the release notes.

## What it does not do

- It does not work over the internet: the host accepts connections from the local network only.
- No sound and no file transfer.
- The lock screen, the sign-in screen and the questions of User Account Control cannot be seen or answered remotely.
- Tried so far with AMD and NVIDIA cards on Windows 10 and 11. Reports about other computers are welcome under [Issues](https://github.com/drhvosh-byte/FarPaw/issues).

## Security

- One password opens a host completely: whoever knows it can do everything there that you can. Use a long one that you have nowhere else.
- The connection is encrypted (TLS, and AES-256-GCM for the picture). The host stores only a verifier of the password, and blocks an address after five wrong ones.
- The program sends nothing to the internet: no telemetry, no accounts.
- Turn on "with administrator rights" in the host only if you need it.

## Licence

Free to use, at home and at work. Selling it, publishing it elsewhere and taking it apart are not allowed: see [LICENSE](LICENSE). The source code is not published.

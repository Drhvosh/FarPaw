<p align="center"><img src="images/farpaw.png" width="120" alt="FarPaw"></p>
<h1 align="center">FarPaw</h1>
<p align="center">A remote desktop for the home network: a paw that reaches the other computer.</p>
<p align="center"><b><a href="https://github.com/Drhvosh/FarPaw/releases/latest">Download</a></b> · <a href="guide/GUIDE.en.md">Guide</a> · <a href="guide/HOW-IT-WORKS.en.md">How it works</a> · <a href="README.ru.md">Русский</a> · <a href="for-assistants/FOR-ASSISTANTS.md">For AI assistants</a></p>

![The tests, recorded from the client's window](guide/images/tests.webp)

<p align="center"><sub>Recorded from the client's window, with the numbers it measured in that very second. The recording is smaller, has 12 pictures a second and is compressed once more: the real picture has 60 and is sharper.</sub></p>

You see the screen of one Windows PC on another and work there with your mouse and keyboard, with very little delay. Free, without an account and without a cloud: the picture never leaves your network.

## Why another one

It began with one person and his own computers, because he wanted less delay, sharper text and less traffic than what he had. He and the first friend who tried it now prefer it to Parsec and Moonlight on their own machines. That is the impression of two people and not a benchmark, so try it on yours: `Ctrl+Alt+Shift+S` shows the delay and the traffic as they are.

FarPaw is made by two: the ideas, the decisions and the testing on real computers are his, and the code is written by [Claude](https://claude.com), the AI of Anthropic.

## What it does

- **Little delay.** FarPaw itself adds 4 to 5 ms, from the captured picture to the finished one (monitors not included), measured on [the two PCs described here](guide/HOW-IT-WORKS.en.md#what-was-measured). The graphics card captures, compresses and shows the picture (AMD, NVIDIA or Intel, H.264 or H.265). Without a suitable card the processor does it.
- **Sharp text, little traffic.** With an AMD or NVIDIA card in the host the picture keeps a constant quality, and a screen that stands still costs next to nothing.
- **Many computers at once,** each in a window of its own, and a grid to arrange them. Drag a computer from the list into a cell, and it opens there.
- **Files both ways:** drop them on the other computer's desktop or into a folder that is open there; press `Ctrl+C` there and `Ctrl+V` here to get some back.
- **Shared clipboard** for text, which a bot on the other computer cannot fill up.
- **Finds your computers by itself** and comes back by itself after bad Wi-Fi, a restart or a crashed graphics driver.
- **Updates all your computers with one button,** and never without it. Every update is signed, and every computer checks that by itself.
- **Calls:** a script or an AI agent on the PC can call you with a card, a sound or an alarm.

![Six computers in a grid](guide/images/grid.png)

| The list of machines | The grid | The updates |
|---|---|---|
| ![List](guide/images/list.png) | ![Grid](guide/images/grid-settings.png) | ![Updates](guide/images/updates.png) |

## Getting started

You need two PCs with 64-bit Windows 10 or 11 in the same network, better by cable than over Wi-Fi.

1. Download `FarPaw-<version>.zip` from [Releases](https://github.com/Drhvosh/FarPaw/releases/latest) and unpack it. (`farpaw-update.json` beside it is for the program itself.)
2. **On the PC you want to control:** copy the whole folder `FarPaw-Host` there, run `FarPaw.Host.exe`, choose a password and allow private networks when Windows asks.
3. **On the PC you control from:** run `FarPaw.Client.exe`, press **Connect** at the first PC in the list and enter the password.

The programs are not code-signed, so Windows may say "Windows protected your PC". Choose **More info**, then **Run anyway**. The SHA-256 of the archive stands in the release notes.

Everything else is in the guide: **[English](guide/GUIDE.en.md)** · **[Русский](guide/GUIDE.ru.md)**. The same pages are in the archive. What is inside, what was hard and what was measured: **[How FarPaw works](guide/HOW-IT-WORKS.en.md)**.

## Do you work with an AI assistant?

Give it [FOR-ASSISTANTS.md](for-assistants/FOR-ASSISTANTS.md): how to set FarPaw up, find out what is wrong, and what to keep its hands off. If it runs on the PC itself, it can also [call you](for-assistants/CALLS-FOR-AGENTS.md) when it needs a decision.

## What it does not do

- It does not work over the internet by itself: a host accepts connections from its own network and from a VPN such as Tailscale.
- No sound, and no pictures over the clipboard.
- The lock screen, the sign-in screen and the questions of User Account Control cannot be seen or answered remotely.
- Windows only. A phone app for Android exists and will come later.
- Tried so far with AMD and NVIDIA cards on Windows 10 and 11, also in virtual machines that share an NVIDIA card. Not with Intel yet: reports about other computers are welcome under [Issues](https://github.com/Drhvosh/FarPaw/issues).

## Security

- One password opens a host completely: whoever knows it can do everything there that you can. Use a long one that you have nowhere else.
- The connection is encrypted (TLS, and AES-256-GCM for the picture). The host stores only a verifier of the password, and blocks an address after five wrong ones.
- The only thing that goes to the internet is the client's question to GitHub whether there is a new version. It can be turned off. No telemetry, no accounts.
- Nothing is installed without your press of a button, and nothing that is not signed with the key of the maker, which is not on GitHub.
- Turn on "with administrator rights" in the host only if you need it. While a client is connected, a small part of such a host runs with the rights of Windows itself, so that clicks reach the menus of services. It can press keys and mouse buttons and nothing else, and it listens to nobody but the host.

## Licence

Free to use, at home and at work. Selling it, publishing it elsewhere, taking it apart and training AI models on it (Claude excepted) are not allowed: see [LICENSE](LICENSE). The source code is not published.

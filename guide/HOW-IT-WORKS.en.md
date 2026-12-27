# How FarPaw works

FarPaw is made by its owner, who has the ideas, decides and tests, together with Claude, the AI of Anthropic, which writes the code. The source code is not published. This page tells what is inside, where the delay was hiding, what was hard, and what was measured. [Русская версия](HOW-IT-WORKS.ru.md)

## The way of a picture

```
THE COMPUTER YOU CONTROL                          THE COMPUTER YOU CONTROL FROM

Windows draws the desktop
  -> the picture is taken, inside video memory
  -> the graphics card converts and
     compresses it (H.264 or H.265)
  -> encrypted, cut into small packets  ------->  put together again
                                                  -> the graphics card decompresses it
  <------- mouse, keys, settings                  -> and shows it at once
```

Four rules are behind most of it:

- **A picture never leaves video memory until it is compressed.** Copying a full-screen picture to the processor and back costs more time than compressing it.
- **Nothing waits in a queue.** If the compressor is busy, the newest picture wins. If the viewer falls behind, it skips to the latest. An old picture is worth nothing.
- **The pointer is drawn where your hand is.** The other computer sends only its shape, so the pointer itself has no delay at all.
- **Quality is constant, traffic is not** (with AMD and NVIDIA cards in the host). Most programs fill a fixed number of megabits, whatever happens on the screen. Here the picture has a fixed quality, and what does not change costs nothing. The limit you set is a ceiling and not a target.

## Where the delay was hiding

An early version added about 11 ms, the current one adds 4 to 5 on the same computers. What made the difference:

1. **Asking Windows for the picture at the right moment.** Windows draws the desktop once per refresh of the monitor. A program that asks at the wrong time waits for the next one. FarPaw knows when the next picture is due and is there a fraction of a millisecond later.
2. **Waiting without standing in the way.** The usual way of waiting for a picture holds a lock that NVIDIA's compressor needs in order to finish the one before. Every picture came out only when the next one arrived. It took a while to find, because each part on its own was fast.
3. **A graphics card that falls asleep.** With so little to do, an NVIDIA card lowers its clock after some seconds, and compressing takes 7 ms instead of 2.5. The host asks the driver to stay awake while somebody is connected, and only then.
4. **The monitor itself.** At 60 Hz a change waits 8.3 ms on average before any program can see it. If a virtual display is installed on the host, FarPaw makes it the main one at 240 Hz while you are connected, and puts everything back afterwards. The wait falls to about 3 ms.
5. **A picture that is sharp at once.** With a fixed number of megabits the first picture after a change is blurred and gets better over the next ones. With a fixed quality it is right the first time.

## What was measured

Version 0.16.0, 28 December 2026. Host: Ryzen 5 5600G with a GTX 1050 Ti, Windows 10. Client: Ryzen 9 7950X with an RX 7900 XTX, Windows 11. Gigabit cable, 1920×1080, H.264, limit 30 Mbps. Every number is the average of eight seconds.

![The tests, recorded](images/tests.webp)

*Recorded from the client's window, with the numbers that it measured in that very second. The recording has 12 pictures a second, is smaller and compressed once more; the real picture has 60 and is sharper.*

| On the host's screen | 60 Hz monitor: delay | traffic | 240 Hz virtual display: delay | traffic |
|---|---|---|---|---|
| Typing, a letter five times a second | **4.7 ms** | 0.1 Mbps | **4.1 ms** | 0.4 Mbps |
| A busy desktop: text, colours, sharp edges | **4.4 ms** | 3.5 Mbps | **4.2 ms** | 30 Mbps (the limit) |
| A game, the camera never stops | **5.1 ms** | 8.5 Mbps | **3.8 ms** | 24 Mbps |
| A long text, scrolling without a pause | **4.7 ms** | 16 Mbps | **4.4 ms** | 30 Mbps (the limit) |

That is 60 pictures a second in the first case and 210 to 235 in the second. No packet was lost, and the slowest single picture took 18 ms.

- **Delay** is what FarPaw itself adds. It runs from the moment Windows hands over the changed picture on the host to the moment the finished one goes to the graphics card of the client for display. The program measures it itself, and shows it to you with `Ctrl+Alt+Shift+S`.
- **What it does not contain:** the wait before Windows draws the change (see 4 above), the drawing on the client, and the two monitors. Whoever measures with a camera will see more, with this program as with any other.
- **What it is not:** a comparison with other programs. Each counts its own way, so their numbers cannot stand side by side. That needs a camera and one scene for all.
- A computer with a slower graphics card, or Wi-Fi instead of the cable, will have more.

A file of 1.5 GB dragged onto the picture arrived at 116 MB/s, which is all that a gigabit cable can do. The picture came about 2 ms later meanwhile.

## What was hard

- **Graphics cards that say yes and do something else.** One maker's H.265 compressor accepts a new quality level, reports success, and ignores it for everything but the first picture. Such things are in no manual. They come out only when one measures what really arrives.
- **A driver that crashes.** After the graphics card has hung and Windows has reset it, a program that was open may never get the card again, while a new one gets it at once. FarPaw finds that out by letting a copy of itself try, and then begins anew. The picture is back within seconds.
- **Keys that stay down.** You hold `Ctrl`, click into the other window, let go: which computer should hear of it? The one that got the press. That sounds simple, and it took a table of cases and many tests.
- **A clipboard that a bot fills.** A program on the other computer that copies something every second must not wipe out the screenshot you have just made. So a text comes over only if you have copied it yourself.
- **Updating a computer where nobody sits.** Windows asks for permission before anything is installed, and nobody is there to answer. The installed host has a helper that may install without a question. It trusts nobody, so it copies the update out of everybody's reach, checks the signature there, and only then unpacks it.

## Security, in short

The password never travels and is not stored: both sides prove to each other that they know it (SCRAM with 600,000 rounds of PBKDF2), and the proof is tied to the host's certificate, so that nobody can sit in between. After that everything is encrypted, the picture with AES-256-GCM and a new key for every connection. Only addresses of the local network are let in. After five wrong passwords an address is blocked, for longer every time.

An honest limit: the code is closed, so you have to take our word for it, or look at the traffic yourself.

## How it is tested

Over 430 automatic tests for the Windows programs, and five runs of the real programs against each other: a normal session, a broken link, a second client that takes over, and a graphics card that is lost on either side. The test scene is a page of its own, with a strip of cells in every picture that says which one it is. So a lost, doubled or late picture can be counted and need not be guessed.

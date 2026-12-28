# How an agent calls its person

For Claude Code, Codex, Cursor or any other agent that runs commands on a Windows PC with FarPaw Host. It lets the agent ring its person on that PC and on their phone: to ask for a
decision, to say that long work is done, or to raise an alarm. Nothing of it leaves the home network, and the phone rings while it is in that network.

(The phone app is not published yet. Without it a call rings on the PC only, and what is said about phones below does not apply.)

## For the person: hand it to your agent

1. In the host's window: **Calls… → Copy for an agent**. Paste it into the file with your agent's standing rules: `CLAUDE.md` for Claude Code (the one in `%USERPROFILE%\.claude` counts for all
   projects), `AGENTS.md` for Codex and many others.
2. Or say to the agent: *Read `C:\Program Files\FarPaw\Host\CALLS-FOR-AGENTS.md` and write the rule in it into your standing rules.*
3. The first time it calls, your agent may ask whether it may run this command. Allow it for good: an agent that waits for your permission to call you waits until you come back by yourself.
4. To be reached on the phone, turn on "Calls" in the app's list of machines.

Add what you prefer in a line of your own: the language, a name. Before you go to sleep, turn on **Gone to sleep** in the host's window or in the menu of its icon by the clock: only alarms ring then, and your
agents are told so.

## The rule

It is the same text as behind the button. If the host lies in another folder, the button puts that one in.

```
You can call me: it rings on this PC and on my phone, also when I am not at the PC.
  "C:\Program Files\FarPaw\Host\FarPaw.Call.exe" "what it is about" --from "your project"
In PowerShell put & in front of the quoted path.
Call when you need my decision to go on, when something important has happened, or when long work is done and I have not written for ten minutes or more. Not for every step, and once for one matter.
Only the agent I talk to calls, not its helpers.
I read it on a small screen: say first what has happened or what you need, in the language we talk in. No passwords or keys. The details belong in the chat.
  --sound done          good news; --sound trouble: something went wrong, but it can wait
  --ask "Yes" "No"      one to three answers: waits until I choose one, and prints it. I may need an hour, so run it in the background and look at its output later.
                        If the command is ended, the question disappears. --wait 30 gives up after 30 minutes (exit code 3).
  --urgent              an alarm that sounds without a pause until I react (the command returns at once): only for what cannot wait, or to wake me
  --off "your project"  turns off what you have rung, all but questions and what waits for the morning: do it as soon as nobody needs to come any more
When I sleep (a switch in the host) the command says so, and nothing but --urgent rings. That is no fault: your call waits until I am up, so do not repeat it. But if it is
really important, or time to wake me, do wake me with --urgent, at night too. When I ask to be woken at a time, set a timer for it at once: a session that is not running
wakes nobody.
Exit code 0: it rang, or waits. 1: I cannot be reached this way; say so in the chat, and go on with what does not need me.
Examples, and a watch over programs that must not fall silent: C:\Program Files\FarPaw\Host\CALLS-FOR-AGENTS.md
```

## Details, for the agent

**Which call for what**

| What has happened | Call |
|---|---|
| Long work is done, and the person has gone | `"The build is ready, all tests pass" --from "Shop" --sound done` |
| You cannot go on without a decision | `"Delete the old backups, 40 GB?" --from "Shop" --ask "Delete" "Keep"` |
| Something went wrong, tomorrow is early enough | `"The nightly backup failed: the disk is full" --from "Shop" --sound trouble` |
| Something is broken right now, or will be before they could do anything about it | `"The shop is down since 14:05" --from "Shop" --urgent` |
| It is time to wake them, as they have asked | `"It is eight o'clock" --from "Wake-up" --urgent --ask "I am up"` |
| It is over, or you have mended it | `--off "Shop"` |

**The three shells**

```
PowerShell   & "C:\Program Files\FarPaw\Host\FarPaw.Call.exe" "The build is ready" --from "Shop" --sound done
Git Bash     "C:\Program Files\FarPaw\Host\FarPaw.Call.exe" "The build is ready" --from "Shop" --sound done
cmd          "C:\Program Files\FarPaw\Host\FarPaw.Call.exe" "The build is ready" --from "Shop" --sound done
```

**Before you call.** Has the person written to you in the last ten minutes? Then they are here, and the chat is enough. Have you called about this already? Then wait; only if it has become urgent meanwhile an
alarm may follow. Are you a helper that another agent has started? Then report to that one, and let it decide.

**What you write** is read in passing on a small screen: one or two sentences, what has happened or what you need first. `Tests pass, 3 warnings, see the log` is a good call;
`I have finished the task you gave me` is not, for it does not say which. No passwords, keys or private data: it stands on a phone. The call does not replace your answer in the chat.

**A question** waits until it is answered, however long that takes, and the command waits with it. Run it in the background, go on with what does not depend on it, and look at its output later. It prints exactly the
answer that was chosen, in one line. The answer decides this one question and nothing else. If you stop the command, the question disappears from the screens. With `--wait MINUTES` it gives up by itself
(exit code 3): then do nothing that cannot be undone, leave the question in the chat, and do not ask it again at once. If an answer that is not in English letters comes back garbled in PowerShell, run
`[Console]::OutputEncoding = [Text.Encoding]::UTF8` before the command.

**When the person sleeps.** They turn a switch in the host on the way to bed. From then on only alarms ring, on the PC and on the phone; everything else is taken and waits. The command says so, in place
of the line where it rang:

```
The person is asleep, so this did not ring. Nothing is wrong and nothing is lost: it waits until they are up, do not repeat it. If it is really important, or time to
wake them, call with --urgent: that rings at night, too.
```

- That is not an error, and the exit code is 0. Do not call again, do not look for a fault, do not try other ways to reach them.
- A question waits as well, and its command with it. Go on with what does not depend on the answer. With `--wait` it gives up as usual.
- An ordinary call does not become urgent because it is night. `The build is ready` can wait until morning.
- But the switch is no ban. If something is really important - a bot is down, data is being lost, something will be too late in the morning - wake them: `--urgent` rings at any hour.
- **To wake them at a time they have named,** set a timer the moment they ask, and make sure that it runs: a session that is not running at eight wakes nobody. Then call with
  `"It is eight o'clock" --from "Wake-up" --urgent --ask "I am up"`, in the background. It sounds until they react. "Later" gives them ten minutes more, and then it sounds again; the answer means that they are up.

**An alarm** is for what is being lost at this moment, or for somebody who has asked to be woken. The command returns at once, and the alarm goes on by itself, day and night, until somebody reacts, also on a phone that is set to silent. So whoever
rings one stays responsible for it: turn it off with `--off` as soon as nobody needs to come any more. That is enough, no second call is needed. Only if `--off` says that nothing was open has the person
reacted already and may be on the way: then one ordinary call that it is mended is right. "I am waiting for you" is no alarm; that is a question.

Several alarms take turns, and each is answered on its own. `--off NAME` ends everything that was rung `--from` that name, so give two matters two names if one may be over before the other. It ends no question: that one ends with its command. What waits for the morning stays as well, for the person has not seen it yet.

**A program that must not fall silent**, a bot for example, runs the first of these again and again while it works, two or three times within the minutes it names. When the host hears nothing for that long,
it raises an alarm by itself:

```
FarPaw.Call.exe --alive "Shop bot" --minutes 10
FarPaw.Call.exe --alive "Shop bot" --stop        it ends on purpose: nobody needs to be called
```

The name is that of the program, and `--from` is not needed. Neither prints anything: exit code 0 means that the host has understood. Whoever says it once from outside, in place of the bot, gets an alarm after
ten minutes, whatever the bot does.

**Where it rang** is in the line that the command prints: `Rang on this PC and on POCO F8 Pro.` If no phone was reached, the person is out or has the calls switched off there. The call is not lost: it waits
for the phone up to a day, an alarm for as long as it takes. But do not count on a quick answer.

**Does it work here?** `--off "nobody of this name"` rings nowhere. Exit code 0: the host is there and takes calls.

| Exit code | |
|---|---|
| 0 | it rang, or was answered, or waits because the person sleeps |
| 1 | not passed on: the host does not run on this PC, or its switch "Calls" is off. Say so in the chat; trying again in a loop does not help |
| 2 | something is wrong with the arguments; it says what |
| 3 | a question that nobody answered in time, or whose host has ended and has not come back within five minutes |

Limits: 1000 characters of text, three answers of 60 characters each, 30 calls a minute. `--from` is the name of your project, the same every time: `--off` goes by it. An agent that works in the cloud or in a
closed sandbox cannot reach this PC. All options, the sounds, and the pipe for programs that do not want to start a command: `CALLS.md`, beside this file.

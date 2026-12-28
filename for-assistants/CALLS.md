# Calls: how a program reaches its person

An agent that needs a decision, a bot that has stopped, a build that is done: any program on a PC with FarPaw Host can call the person it
works for. The call is a card and a sound on that PC, and a notification on every phone that listens (the switch "Calls" in the app's list of machines).
Whoever reacts first, on the PC or on a phone, ends it everywhere. Nothing leaves the home network.

(The phone app is not published yet. Without it a call rings on the PC only.)

Two ways lead there: the command `FarPaw.Call.exe`, which lies beside the host, and the pipe it uses.

## The command

```
FarPaw.Call "The build is ready" --from Builder --sound done
FarPaw.Call "The bot has stopped" --from MyBot --urgent
FarPaw.Call --off MyBot
FarPaw.Call "Restart it?" --from MyBot --ask Yes No
FarPaw.Call --sound done
FarPaw.Call --alive MyBot --minutes 10
FarPaw.Call --alive MyBot --stop
```

| Option | What it does |
|---|---|
| `--from NAME` | who calls |
| `--sound NAME` | how it sounds (see below); without a text only the sound is played, on this PC alone |
| `--urgent` | an alarm: sounds without a pause, on the PC and on the phones, until somebody turns it off (`--sound` with the name of an alarm means the same) |
| `--off NAME` | turns off what a program of this name has rung (or the call with this id): the trouble is over |
| `--say` | also reads the text aloud on this PC |
| `--ask A [B [C]]` | one to three answers to choose from; waits, and prints the chosen one |
| `--wait MINUTES` | with `--ask`: how long to wait (without it: as long as it takes) |
| `--alive NAME --minutes N` | "I am alive": if it is not said again within N minutes, the host calls by itself, urgently |
| `--alive NAME --stop` | it has ended on purpose, and nobody needs to be called |
| `--text TEXT` | with `--alive`: what the host says when it falls silent |
| `--utf8` | prints the answer in UTF-8 whatever the console is set to (in Git Bash it always does) |

Exit code: 0 it rang, or was answered, or waits because the person sleeps; 1 it could not be passed on (the host is not running, or its switch is off); 2 wrong arguments; 3 no answer.

If the host starts anew while a question waits, for an update or after a crash, the command waits up to five minutes for it and asks once more. It hands nothing to a program of another user that has taken the host's place.

After a call it prints where it rang: `Rang on this PC and on POCO F8 Pro.` A phone is named only if the call has really arrived there and can be heard.

**An alarm** sounds until the person reacts on any device, or until the program turns it off with `--off`; nothing else ends it, not even a day. So a program that rings one should turn it off
itself as soon as nobody needs to come any more. An alarm about a silent program ends when the program reports again.

**A question** ends when somebody answers it, when `--wait` runs out, or when the command is stopped: then it disappears from the screens too, and only the list of the last
calls still tells of it. A person may take an hour to answer, and many agents end a command after a few minutes, so an agent should run `--ask` in the background. "Later" puts it
off for ten minutes. So does a tap on an urgent question on the phone, which opens the screen of the PC: whoever has gone to look does not need the alarm meanwhile.

**No call is lost.** One that nobody has reacted to waits for a phone that comes home, up to a day, and through a restart of the PC; an alarm rings again after a restart, and the one about a silent
program lasts as long as the silence. A card that asks nothing closes by itself 25 seconds after somebody at the PC could see it - a hand on the real mouse or keyboard, not a bot that moves them - and
is then seen: the phone lets go of it too. The host's window lists the last fifty calls with what became of them (Calls…), and says which phone that used to listen does not any more.

**Gone to sleep** is a switch in the host's window and in the menu of its icon by the clock. While it is on, only alarms ring: `--urgent`, urgent questions, and a watched program that has fallen silent. Everything
else is taken and waits, on the PC and for the phones; the command says so and ends with 0, so that no agent thinks that something is broken. When the switch is turned off, what has waited is there to be
seen, without a sound, and the phones come for it. The switch outlives an update of the host and a restart of the PC. Whoever comes back to the PC after an hour or more is asked whether they are up. Each PC
has a switch of its own.

**A watched program** should say `--alive` two or three times within its N minutes, so that one missed report is no alarm. The host calls once, and says
so when the program reports again. It remembers whom it watches through an update, a crash and a restart of the PC, but not through a night: a PC that was
off for more than an hour was switched off by somebody. The watcher lives on the same PC as the watched: if that PC itself dies, nobody calls.

**A phone that has started again**, by itself at night for an update for example, hears nothing until it has been unlocked once: until then Android keeps locked away what the app has saved.

## Sounds

A sound is chosen by its name. Eight are always there, on the PC and on the phone, one for each thing that a call can be about, so that one knows it without looking:

| Signal | | Alarm | |
|---|---|---|---|
| `call` | somebody wants you (without `--sound`) | `urgent` | it cannot wait (`--urgent`) |
| `done` | good news: something is finished | `urgent-question` | work stands still until you answer (`--urgent --ask`) |
| `question` | it waits for an answer (`--ask`) | `silent` | a program that promised to report has not (it does not mean "without a sound") |
| `trouble` | something went wrong, but it can wait | | |
| `back` | a program that had fallen silent reports again | | |

**Your own.** The host plays any WAV file (16 bit PCM) from the folder `%APPDATA%\FarPaw\sounds`; the button Calls… → Sounds… opens it. `done.wav` there takes the
place of ours, and `fanfare.wav` is what `--sound fanfare` plays. A phone that does not know a name rings as it would without one.

The phone shows seven calls at most, alarms and questions before the others: Xiaomi's phones sweep away what an app shows beyond about ten notifications, and
stock Android drops the fifty-first without a word. The rest is in the list on the PC. Calls that waited for a phone to come home arrive without a sound, unless they are urgent.

On the phone each sound is a notification channel of its own: Android's settings of the app let you choose another sound for each, or silence it. A call that is silenced there is still
shown, but the phone is not named among those where it rang. The alarms have the volume of the alarm clock, are heard when the phone is set to silent, and are repeated with a vibration
until somebody turns them off, also on a locked phone. "Do not disturb" lets them through, too, unless it is set to forbid even alarms. Every urgent call is an alarm there, whatever it
sounds like: `--urgent --sound trouble` repeats `trouble`, under the channel "Urgent".

With the switch "Alarms at full volume" (under "Calls", off at first) an alarm also turns that volume up to its end for as long as it sounds, and back afterwards. If you turn it down
meanwhile, it stays where you put it. During a telephone call and with headphones on a cable the volume is left alone, also when they come while an alarm sounds: it would go straight
into the ear.

## What to tell an agent

The host's window has a rule ready, with the right path in it: Calls… → Copy for an agent. The same rule with examples, for the agent to read by itself, is `CALLS-FOR-AGENTS.md`, beside the host.

A hook of Claude Code (`.claude/settings.json`) that calls when it waits for the person:

```json
{ "hooks": { "Notification": [ { "hooks": [ { "type": "command",
  "command": "\"C:/Program Files/FarPaw/Host/FarPaw.Call.exe\" \"Claude is waiting for you\" --from Claude" } ] } ] } }
```

## The pipe

`\\.\pipe\FarPaw.Calls`, open to the programs of the person who runs the host, and to nobody across the network. One line in, one line back, UTF-8.

The line is a JSON object, or simply the text of a call:

```
{"call":"The bot has stopped","from":"MyBot","sound":"trouble","urgent":true,"say":false}
{"call":"Restart it?","from":"MyBot","answers":["Yes","No"]}
{"sound":"done"}
{"off":"MyBot"}
{"alive":"MyBot","minutes":10,"text":"The bot is silent"}
{"alive":"MyBot","stop":true}
```

The reply is `{"ok":true,"id":"3f0c…","phones":["POCO F8 Pro"]}` or `{"ok":false,"error":"…"}`, with `"asleep":true` in it if the call waits because the person sleeps. It takes up to three seconds, for a phone may have to wake up first;
a program that does not care may close the pipe at once, and the call rings all the same. After a question a second line follows when it is over: `{"answer":"Yes"}`,
or `{"answer":null}`. Closing the pipe before that withdraws the question.

In Python:

```python
import json
with open(r"\\.\pipe\FarPaw.Calls", "r+b", buffering=0) as pipe:
    pipe.write(json.dumps({"call": "Restart it?", "from": "MyBot", "answers": ["Yes", "No"]}).encode() + b"\n")
    if json.loads(pipe.readline())["ok"]:
        print(json.loads(pipe.readline())["answer"])
```

In a batch file, without anything: `echo The backup is done > \\.\pipe\FarPaw.Calls`

Limits: 1000 characters of text, 60 of a name or an answer; 30 calls a minute from one program and 120 from all, urgent ones counted apart; 50 open questions.

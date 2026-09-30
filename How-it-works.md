VitalAIze has two kinds of machine. The **hub** runs the board: it reads its own sessions, asks GitHub and your other services for news, keeps everything in a small database, and serves the page your iPad shows. A **collector** is one of your other machines: it runs no board, and only sends its sessions to the hub. One machine can be both, which is the usual setup for your main Mac.

## The machines

```mermaid
flowchart LR
  subgraph home["Your network"]
    hub["Hub<br/>the board, port 4747<br/>SQLite database"]
    mac["Collector Mac<br/>Claude and Codex hooks"]
    linux["Collector Linux machine<br/>Claude and Codex hooks"]
    ipad["iPad or any browser"]
  end
  mac -- "sessions when a turn ends<br/>and waits as they start (http)" --> hub
  linux -- "sessions when a turn ends<br/>and waits as they start (http)" --> hub
  hub -. "announces itself on the network" .-> mac
  hub -- "the live board" --> ipad
  hub -- "runs, merge queue, pull requests<br/>every 30 seconds, through gh" --> github["GitHub"]
  hub -- "new version check, once a day" --> github
  hub -- "is dev awake, does prod run<br/>dev's build, through aws" --> aws["AWS<br/>read-only profiles"]
  hub -- "health checks, every minute" --> nr["New Relic"]
  hub -- "Needs you alerts" --> alerts["Messages, Slack,<br/>ntfy, Pushover"]
```

- **Hub to iPad.** The board is a live web page on port 4747. Only what changed is sent to the screen. With a `token` set, each device needs it once (see [Settings](Settings)).
- **Collectors to hub.** Each collector sends a session's transcript when a turn ends and when the session closes, and tells the hub the moment a Claude session starts or stops waiting on you. This goes over plain http with one shared key; see [Known limits](Known-limits).
- **Finding the hub.** The hub announces itself on your network (with `dns-sd` on a Mac, and `avahi-publish-service` on Linux when `avahi-utils` is installed). The Mac app finds it that way. The Connect command carries the hub's address in it. See [Connecting other machines](Connecting-other-machines).
- **GitHub.** Through the `gh` command, signed in as you. The board reads each repository's runs, merge queue and pull requests every 30 seconds, and deploy workflows every 2 minutes. The archive saves finished runs and their jobs every 5 minutes. Once a day the board also asks GitHub for the latest VitalAIze release.
- **AWS (optional).** Through the `aws` command with read-only profiles: whether dev's database and services are awake, and whether prod runs the same build as dev. The reads only look at settings, so they never wake a sleeping dev.
- **New Relic (optional).** Its NerdGraph API. The key is read from 1Password with `op read` once at start, and kept in memory only.
- **Alerts.** See [Alerts](Alerts).

## One session's path

```mermaid
sequenceDiagram
  participant You
  participant Agent as Claude or Codex<br/>on a collector
  participant Hook as wallboard-upload.sh
  participant Hub as Hub
  participant DB as Hub's database
  participant Board as Board on the iPad
  You->>Agent: a prompt
  Agent->>Agent: works, writes its transcript
  Agent->>Hook: turn ends (Stop hook)
  Hook->>Hub: transcript and helper transcripts,<br/>at most once a minute
  Hub->>DB: saves the session for its machine
  Hub->>Board: Archive and Trends update
  Agent->>Hook: session closes (SessionEnd hook)
  Hook->>Hub: last transcript
```

On a collector, the hooks run in the background, so Claude and Codex never wait on them. A session is sent at most once a minute, and its close is always sent. For Claude, a turn that ends within a minute of the last send arrives with the next send (the next turn, or the close). For Codex, it is sent a minute later.

On the hub's own machine nothing is uploaded. The board reads the sessions directly:

- **Claude:** `claude agents --json` every 5 seconds, for each Claude folder, says which sessions are working, idle or waiting. The transcripts in each folder give tokens, cost, lines changed and tools used, read every 30 seconds.
- **Codex:** the session files in `~/.codex/sessions`, read every 5 seconds.

A session is saved in the archive once it has been quiet for `archive.settle_seconds` (2 minutes by default). The first start saves the last `archive.backfill_days` (14 by default).

Only the hub's own sessions get a live card while they work. A Claude session on a collector gets a card only while it waits on you (below).

## One alert's path

```mermaid
sequenceDiagram
  participant Agent as Claude on a collector
  participant Hook as wallboard-upload.sh
  participant Hub as Hub
  participant Board as Board on the iPad
  participant Ch as Your alert channels
  Agent->>Hook: starts waiting on you<br/>(permission prompt, question, MCP form)
  Hook->>Hub: "waiting" and what it asks
  Hub->>Board: card shows Needs you, banner across the top
  Hub->>Hub: waits a few seconds
  alt you answered already
    Hook->>Hub: "done waiting"
    Hub->>Board: card clears, no alert
  else still waiting
    Hub->>Ch: one alert on each channel
  end
  Agent->>Hook: you answer, it moves on
  Hook->>Hub: "done waiting"
  Hub->>Board: card clears
```

- **On the hub's own machine**, `claude agents --json` says a session is waiting, and the board alerts the first time it sees that. Codex sessions there need you when the Codex hook reports an approval request, or a turn that ended on a question (see [Codex](Codex)).
- **On a collector**, Claude's Notification hook (and its question tool) tells the hub the moment a session starts waiting. Its next step (a tool finishing, your next prompt, the turn ending, the session closing) says it is done. To notice a prompt you approved, denied or closed with Esc, the collector also checks `claude agents` every 3 seconds while a session waits. That check needs `claude` and `perl`, gives up after about a minute if the session never shows as waiting, and after 12 hours at most.
- **Limits.** At most 20 alerts from collectors go out in 10 minutes. The hub keeps the waits in memory only, so a hub that restarts forgets the ones under way. If the hub cannot be reached, the session carries on as usual.
- **Every channel** you set up gets the same short text; see [Alerts](Alerts).

## Where data lives

| What | Where |
| -- | -- |
| The database (sessions, GitHub runs, saved settings, the connect key) | Mac app: `~/Library/Application Support/VitalAIze/wallboard.db`. Built from source on a Mac: `~/Library/Application Support/Wallboard/wallboard.db`. Linux: `~/.local/share/vitalaize/wallboard.db`. Change it with `archive.path`. |
| Uploads from collectors, before they are saved | An `inbox` folder next to the database |
| The Mac app's settings | `settings.exs` next to the Mac app's database |
| The board's log | Mac app: `~/Library/Logs/VitalAIze/board.log`. Built from source on a Mac with `scripts/login-item.sh`: `~/Library/Logs/wallboard.log`. Linux: `journalctl --user -u vitalaize`. |
| A collector's upload script | `wallboard-upload.sh` in its Claude folder (`~/.claude`) and its Codex folder (`~/.codex`) |
| A copy of the settings a collector changed | `settings.json.before-wallboard` and `hooks.json.before-wallboard`, next to the originals |
| The Codex hook and what it last saw | `~/.codex/vitalaize` on the hub's machine, cleaned after a week |

The database is SQLite. Nothing in it leaves the hub.

## When something fails

Each source (Claude, Codex, GitHub, usage, AWS, New Relic) runs on its own timer. If one fails, its panel keeps its last good data, says how old it is and why, and the rest of the board carries on. The next round tries again. Trends say "Loading…" beside a section while its history is still coming in.

## GitHub's call limit

GitHub allows 5,000 calls an hour. Each repository costs about 600 an hour while two of its runs are going at once, and fewer when it is quiet. For the first couple of hours after you add repositories, the archive also fills in their older runs, at up to about 1,300 more calls an hour, shared by all of them. Six busy repositories plus that fill come to about 4,950 an hour, so with six busy ones the fill can take longer than a couple of hours. Past six, the board may run out of calls.

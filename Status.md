What each release shipped, and what is being built now. This page matches our tracker as of October 1, 2026. Downloads are on the [releases page](https://github.com/kyroco/vitalaize/releases). For what comes after, see the [Roadmap](Roadmap).

## 0.3.0 (being built now)

0.3.0 is not out yet. The latest release is 0.2.0. 0.3.0 is step 1 of the [Roadmap](Roadmap) and holds two groups of changes. Step 2 will be 0.4.0. A release made before 0.4.0 is finished will be 0.3.1, then 0.3.2.

### Close the gaps from 0.2.0 (done)

- **Several repositories.** Follow up to about six at once. The status line adds them up, and the Git tab gives the four busiest a column each and lists the rest below.
- **Alerts anywhere.** Slack, ntfy (iPhone or Android) and Pushover, besides Messages on a Mac, so a Linux hub can alert you too.
- **Codex needing you.** Codex sessions can show Needs you, through a small Codex hook. This is new and not yet tried with a real Codex; see [Known limits](Known-limits).
- **A note when a new version is out**, which you can turn off.
- **Checked on every change.** Each pull request runs the tests, a code style check and a compiler warning check on Linux and macOS, a security scan of the code (Sobelow), and a check of the libraries VitalAIze uses for known security holes. Those libraries are updated weekly. Each release builds its Linux downloads on real Intel and ARM machines and checks that each one starts.
- **A safety fix for 0.2.0 on Linux.** Every copy of the 0.2.0 Linux download had the same built-in secret for remote control, so a board started by hand (not with `systemd.sh`) let anyone on your network who also had the download run commands on your machine. 0.3.0 turns remote control off unless you ask for it by setting `RELEASE_DISTRIBUTION`; if you do, also set `RELEASE_COOKIE` to a secret of your own.
- **This wiki.**

### The streaming collector (in progress)

A new way to connect your other machines, which replaces the Connect command, the upload scripts and the shared key of 0.2.0. See [How it works](How-it-works).

| Part | State |
| -- | -- |
| What a collector may send: the messages, and the filter that decides what crosses the network | Done |
| The encrypted link between a collector and the hub, with a certificate for each machine and calm reconnects | Done |
| Collector mode: a small, always-running collector that watches its own machine | Done |
| Pairing by code, the mailbox on the board, and the connected machines list | Done |
| The hub shows other machines' sessions live and saves them in the archive | Done |
| The mailbox asks to track a repository when a machine works in one the Git tab does not follow | Done |
| Settings in the Mac app and in `vitalaize setup` in a terminal, which restart only what changed | Done |
| The upload scripts and the shared key are gone, and setup moves a machine connected the old way across | Done |
| Every screen and button of the Mac app tried, and what broke fixed | Done |
| The README, this wiki and a test guide for the new collector | In progress |
| A fix for a second repository that shows an empty runs chart on the Git tab | In progress |

## 0.2.0: Linux (September 29, 2026)

- Linux downloads for Intel and ARM, with a systemd service that starts the board when you log in.
- A Linux hub announces itself on the network when `avahi-utils` is installed, so collectors find it by themselves.
- A Linux machine can be a collector: the Connect command on the hub's Settings page works there too (it needs `python3` and `curl`).
- On Linux the database lives in `~/.local/share/vitalaize`.

Text alerts still needed a Mac in 0.2.0, since they went through Messages.

## 0.1.0: the first release (September 29, 2026)

- A Mac installer, signed and notarized by Apple, that asks what the Mac does (hub, collector or both), fills in what it can find, and starts the board.
- Live cards for every Claude Code and Codex session, marked with each tool's icon: working, idle or needs you.
- GitHub Actions: what is running, recent runs, a 6-hour timeline and deploy tiles.
- An archive of every session, and Trends with a Claude and Codex comparison (tokens per 1,000 lines added, tokens, lines added, failed tool calls).
- Light and dark mode, text alerts through Messages, and an optional New Relic page.

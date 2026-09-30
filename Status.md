What each release shipped, and what is being built now. This page matches our tracker as of September 30, 2026. Downloads are on the [releases page](https://github.com/kyroco/vitalaize/releases). For what comes after, see the [Roadmap](Roadmap).

## 0.3.0 (being finished now)

- **Several repositories.** Follow up to about six at once. The status line adds them up, and the Git tab gives the four busiest a column each and lists the rest below.
- **Alerts anywhere.** Slack, ntfy (iPhone or Android) and Pushover, besides Messages on a Mac, so a Linux hub can alert you too.
- **Alerts for your other machines.** A connected machine tells the hub the moment one of its Claude sessions starts waiting on you, so its card shows Needs you on the hub and you get the alert.
- **Codex needing you.** Codex sessions on the hub's machine can show Needs you, through a small Codex hook. This is new and not yet tried with a real Codex; see [Known limits](Known-limits).
- **Codex from other machines.** Connected machines send their Codex sessions to the hub's Archive and Trends, not only their Claude ones.
- **A note when a new version is out**, which you can turn off.
- **Checked on every change.** Each pull request runs the tests, a code style check and a compiler warning check on Linux and macOS. Each release builds its Linux downloads on real Intel and ARM machines and checks that each one starts.
- **A safety fix for 0.2.0 on Linux.** Every copy of the 0.2.0 Linux download had the same built-in secret for remote control, so a board started by hand (not with `systemd.sh`) let anyone on your network who also had the download run commands on your machine. 0.3.0 turns remote control off unless you ask for it by setting `RELEASE_DISTRIBUTION`; if you do, also set `RELEASE_COOKIE` to a secret of your own.

Still being built before 0.3.0 is tagged:

- **Safer uploads to the hub:** a key per machine, a size limit on uploads, and no key sent in plain text on the network.
- **A security scan of the code** on every pull request, and weekly updates of the libraries VitalAIze uses.
- **A fix for a test that fails at random**, so the checks on each pull request can be trusted.
- **This wiki.**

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

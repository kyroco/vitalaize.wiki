What VitalAIze does not do yet, and where it can be wrong. This page describes version 0.3.0; see [Status](Status).

## Your network and your data

- **Some of what you type reaches the hub.** A collector's link to the hub is encrypted, and it never sends the agent's replies, tool output, commands or file contents. It does send each session's title, folder, git branch and repository, and the first and latest prompt clipped to 300 characters (500 for Codex). Over a live session, the start of each prompt is sent once. The hub keeps these in its database. See [How it works](How-it-works#what-crosses-the-network-and-what-never-does).
- **A new machine cannot tell a fake hub from yours.** If something on your network answers a new machine before your hub does, that machine can pair with it and stream to it. Check that the machine's code shows up in your hub's mailbox before you rely on it.
- **Anyone on your network can open the board**, unless you set a board password (`token`, see [Settings](Settings)). They can read pull request titles, what your sessions ask you, and the codes in the mailbox. They cannot approve a machine: with no password, only a browser on the hub's own machine can.
- **The board itself is plain http.** Only the link between a collector and the hub is encrypted. Keep the hub on a network you trust.
- **Alerts leave your machines.** An alert names the session and says what it asks, such as the question it put to you or the end of Codex's reply. Sent by Messages, that text passes through Apple (and your phone carrier, for SMS). Sent by Slack, ntfy or Pushover, it passes through their servers. Anyone who knows your ntfy topic can read it too, so pick one that is hard to guess, or run your own ntfy server.

## Needs you

- **A Codex card can say Needs you for longer than it should.**
  - After you approve a command: Codex says nothing when the command starts, so the card stays until the command finishes.
  - A card waiting on your approval stays up to 12 hours, even past the idle time, so you can find it after a night away.
- **At most 20 alerts from other machines go out in 10 minutes.** Past that, the hub logs each one it drops.
- **After the hub restarts**, sessions on other machines that were already waiting show Needs you again but do not alert a second time.

## Codex

- **Codex "Needs you" has not yet been seen working with a real Codex.** It may mark a card wrongly or send a wrong alert. You can help check it with the [payload recorder](Codex#help-us-check-it-the-payload-recorder).
- **A Codex card can clear too early.** If Codex runs other commands at the same time as the one waiting on you, the first of those to finish clears the card although Codex still waits.
- **Codex Needs you takes a one-time step.** VitalAIze puts its one small Codex hook on the machine by itself, but you add it to Codex's `hooks.json` and trust it in Codex, once on each machine where Codex runs. See [Codex](Codex).

## Other machines

- **A card from another machine shows a little less.** It has no list of changed files, and its cost is worked out on that machine with that machine's prices.
- **A machine that goes quiet.** When a machine's link closes, its cards stay, marked stale, for a day. The hub never guesses that a session ended; only its collector says so.
- **Hubs and collectors run on Mac and Linux.** A Windows collector is on the [Roadmap](Roadmap).
- **A disconnected machine can take up to 20 seconds to drop** when its certificate is cancelled by pairing the same name again. Disconnect on the Settings page is immediate.

## Costs and limits

- **Costs are list prices.** Claude costs use the API list prices in `usage.prices`. On a Claude plan your bill is different; read the dollars as a measure of work.
- **A second repository can show an empty runs chart and "Main Unknown"** on the Git tab when its workflow files are named differently from the first repository's. This is being fixed.
- **About six repositories.** Past that, the board may run out of GitHub calls. See [How it works](How-it-works#githubs-call-limit).
- **Messages alerts need a Mac.** On Linux, use Slack, ntfy or Pushover.

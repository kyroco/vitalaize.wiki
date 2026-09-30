What VitalAIze does not do yet, and where it can be wrong. Some of these are being fixed now; see [Status](Status).

## Your network and your data

- **Sessions cross your network unencrypted.** A connected machine sends the hub each session's whole transcript (what you typed, what the agent replied and ran), and the questions a waiting session asks, over plain http. The key that lets it in travels the same way. Anyone who can watch traffic on your network can read them. Connect machines only on a network you trust, such as your home or office Wi-Fi, not a café's.
- **Anyone on your network can open the board**, unless you set a board password (`token`, see [Settings](Settings)). The board is read-only and shows no keys, but it does show pull request titles and what your sessions ask you.
- **Alerts leave your machines.** An alert names the session and says what it asks, such as the question it put to you or the end of Codex's reply. Sent by Messages, that text passes through Apple (and your phone carrier, for SMS). Sent by Slack, ntfy or Pushover, it passes through their servers. Anyone who knows your ntfy topic can read it too, so pick one that is hard to guess, or run your own ntfy server.

## Needs you

- **A card can say Needs you for longer than it should.** In these cases it stays until the session's next step (often your next prompt):
  - On a connected machine without `claude` or `perl` on its PATH. That machine checks `claude agents` every few seconds while a session waits, to notice a prompt you approved, denied or closed with Esc. Without them, nothing notices until the session does something else. The check also gives up after about a minute if the session never shows as waiting, and after 12 hours at most.
  - On Codex, after you approve a command: Codex says nothing when the command starts, so the card stays until the command finishes.
  - On Codex, a card waiting on your approval stays up to 12 hours, even past the idle time, so you can find it after a night away.
- **A hub that restarts forgets the waits under way** on connected machines, since it keeps them in memory only.
- **At most 20 alerts from connected machines go out in 10 minutes.** Past that, the hub logs each one it drops.

## Codex

- **Codex "Needs you" has not yet been seen working with a real Codex.** It may mark a card wrongly or send a wrong alert. You can help check it with the [payload recorder](Codex#help-us-check-it-the-payload-recorder).
- **A Codex card can clear too early.** If Codex runs other commands at the same time as the one waiting on you, the first of those to finish clears the card although Codex still waits.
- **Codex sessions on other machines** reach the hub's Archive and Trends, but do not show Needs you or alert yet.
- **The Codex hook is not added for you.** You add it to `hooks.json` by hand, once. See [Codex](Codex).

## Other machines

- **A connected machine's sessions show on the Agents tab only while they wait on you.** Their full history is in the Archive and Trends.
- **A connected machine that goes quiet.** A session on another machine that says nothing for a day is dropped from the board.

## Costs and limits

- **Costs are list prices.** Claude costs use the API list prices in `usage.prices`. On a Claude plan your bill is different; read the dollars as a measure of work.
- **About six repositories.** Past that, the board may run out of GitHub calls. See [How it works](How-it-works#githubs-call-limit).
- **Messages alerts need a Mac.** On Linux, use Slack, ntfy or Pushover.

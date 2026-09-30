Once each time a session starts waiting on you, the board sends an alert on every channel you set up. Use as many channels as you like; leave one empty to turn it off. With none set up, alerts are off.

## Where to set them

On the board, tap **Settings** and fill in the Alerts section, then tap Save. Changes take effect at once. You can also set them in the `alerts` section of `settings.exs` (see [Settings](Settings)). A value saved on the page wins over the file, and so does an empty field: clearing one on the page turns that channel off even when the file sets it.

![The Alerts section of the Settings page, with sample values](images/settings-alerts.jpg)

The Settings page opens only in a browser on the machine that runs the board, unless you set a board password. See [Settings](Settings#who-can-open-the-settings-page).

## Messages (Mac only)

1. Sign in to the Messages app on the Mac that runs the board.
2. Set **Phone number** (`phone`) to your number. The Mac sends an iMessage to it from the Apple ID signed in there.
3. The first time an alert goes out, macOS asks whether the board may control Messages. Allow it.

If your number is not on iMessage (Google Voice, for example), set **Send as** (`via`) to SMS. That sends a plain text through your iPhone, and needs Text Message Forwarding on (iPhone Settings, Messages, Text Message Forwarding).

On Linux, Messages is not there, so use one of the channels below.

## Slack

1. In Slack, make an [incoming webhook](https://api.slack.com/messaging/webhooks) for the channel you want alerts in.
2. Set **Slack webhook** (`slack_webhook`) to the `https://hooks.slack.com/...` address Slack gives you.

## ntfy (free, iPhone or Android)

1. Install the [ntfy app](https://ntfy.sh) on your phone.
2. Pick a topic name that is hard to guess, such as `acme-board-7f3k`. Anyone who knows the topic can read it. Use letters, numbers, `-` and `_` only.
3. Subscribe to that topic in the app, and set **ntfy topic** (`ntfy_topic`) to the same name.
4. If you run your own ntfy server, set **ntfy server** (`ntfy_server`) to its address. Empty uses `https://ntfy.sh`.

## Pushover

1. Sign in at [pushover.net](https://pushover.net) and copy your user key.
2. Make an app there and copy its API token.
3. Set **Pushover user key** (`pushover_user`) and **Pushover app token** (`pushover_token`). Both are needed.

## What an alert says

"VitalAIze: *session name* needs you." and then what the session asks, such as the question it put to you or the end of Codex's reply, cut to 240 characters.

That text leaves your machines on every channel you turn on. Messages carries it through Apple, and SMS through your phone carrier. Slack, ntfy and Pushover carry it through their own servers. Anyone who knows your ntfy topic can read it too, so pick one that is hard to guess, or run your own ntfy server.

## Which sessions alert

- **Claude sessions on the machine that runs the board.**
- **Claude sessions on every machine connected to it.** A connected machine tells the hub the moment one of its sessions starts waiting (a permission prompt, a question, or a form from an MCP server). Its card shows Needs you on the hub's board, marked with that machine's name, until the session moves on. The alert waits a few seconds and is skipped if you answer first, and at most 20 go out in 10 minutes. If the hub cannot be reached, the session carries on as usual. A hub that restarts forgets the waits already under way. See [Connecting other machines](Connecting-other-machines).
- **Codex sessions on the machine that runs the board**, once its Codex hook is set up. See [Codex](Codex).

Codex sessions on other machines reach the hub's Archive and Trends, but do not show Needs you or alert yet.

## If no alert comes

See [Troubleshooting](Troubleshooting#no-alerts).

You can run Claude Code and Codex on several machines and see them on one board. The machine that runs the board is the **hub**. Each other machine is a **collector**: it sends its sessions to the hub for the Archive and Trends, and tells the hub the moment one of its Claude sessions starts waiting on you, so the hub's board shows Needs you and sends your [alerts](Alerts). See [How it works](How-it-works) for the whole picture.

Before you connect a machine, read [Known limits](Known-limits): sessions cross your network unencrypted, so connect machines only on a network you trust.

## What a collector sends

- Each session's whole transcript (what you typed, what the agent replied and ran), and its helper agents' transcripts, when a turn ends and when the session closes. At most once a minute per session.
- For Claude, the moment a session starts waiting on you (a permission prompt, a question, or a form from an MCP server), what it asks, and the moment it stops waiting.

The hub saves the transcripts in its database under that machine's name. A collector's Claude session shows on the hub's Agents tab only while it waits on you; the rest of its history shows in the Archive and Trends.

## A Mac with the app

1. Install VitalAIze on the other Mac from the [latest release](https://github.com/kyroco/vitalaize/releases/latest), as the [README](https://github.com/kyroco/vitalaize#install-on-a-mac) says.
2. When it asks what this Mac does, pick **Collector only**.
3. It finds hubs on your network by itself. Pick yours, and paste the hub's key: on the hub, open Settings, go to **Connect another Mac** and tap **Show key**.
4. Click **Connect this Mac**.
5. If this Mac has Codex, open Codex, type `/hooks` and trust the two `wallboard-upload.sh` hooks. Codex runs a new hook only once you trust it.

If the Mac app cannot find the hub, check that the hub announces itself (`archive.advertise`, on by default; on a Linux hub it needs `avahi-utils`), or type the hub's address.

## Any Mac or Linux machine, with the Connect command

On the hub, open **Settings** and find **Connect another Mac**. It shows one command:

![The Connect another Mac section of the Settings page, key hidden](images/connect.jpg)

Tap **Show key**, copy the whole command, and run it once in Terminal on the other machine:

```
curl -fsS -H "Authorization: Bearer <the hub's key>" http://<the hub's address>:4747/ingest/install.sh | sh
```

It saves a small script, `wallboard-upload.sh`, in that machine's Claude folder, and adds hooks to its Claude settings, backing them up first (as `settings.json.before-wallboard`). The hooks send the session when a turn ends and when it closes, and report waits as they start and end. They run in the background, so Claude never waits on them.

- **Claude folders.** It hooks up `~/.claude`, or the folder in `CLAUDE_CONFIG_DIR`. If you use more than one Claude folder, run it once for each, with `CLAUDE_CONFIG_DIR` set to that folder.
- **Codex.** When the machine has Codex (`~/.codex`, or the folder in `CODEX_HOME`), it hooks that up too, with two hooks in Codex's `hooks.json`. Afterwards, open Codex on that machine, type `/hooks` and trust the two `wallboard-upload.sh` hooks. Codex skips a new or changed hook until you do.
- **What it needs.** `curl`, and `python3` on Linux. To notice a prompt you approved, denied or closed with Esc as it happens, it also needs `claude` and `perl` on the PATH. Without them, a card can say Needs you until the session's next step.
- **The hub's address.** The command carries the address other machines use to reach the hub. If it is wrong (a hub with several network cards, say), set **Address other Macs use** on the hub's Settings page, then copy the command again.

## After an upgrade

On a machine connected by VitalAIze 0.2.0 or earlier, run the Connect command once more to add the newer hooks, or on a Mac with the app, open VitalAIze and run its setup again.

## A new key

**Make a new key** on the hub's Settings page replaces the key. Every connected machine then stops sending until you run the new Connect command on it. Do this if the key may have leaked.

## Which machines have sent

The hub's Settings page lists **Saved sessions by Mac**: each machine's name, how many sessions it has sent, and when it was last active.

## Stop sending

On a Mac with the app, open VitalAIze and remove it. Elsewhere, restore the backup of the Claude settings (`settings.json.before-wallboard`) and Codex hooks (`hooks.json.before-wallboard`), or delete the entries that run `wallboard-upload.sh`, and delete the script.

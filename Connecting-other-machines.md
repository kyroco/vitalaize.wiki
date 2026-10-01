You can run Claude Code and Codex on several machines and see them all on one board. The machine that runs the board is the **hub**. Each other machine is a **collector**: it watches its own sessions and streams what the board needs to the hub, over an encrypted link. Its sessions get live cards on the hub's board, show Needs you and send your [alerts](Alerts), and are saved for the Archive and Trends. See [How it works](How-it-works) for the whole picture.

This page describes version 0.3.0, which is being finished. The exact install and setup steps are added here when it is released. In 0.2.0, machines connect with the Connect command on the hub's Settings page instead.

## What a collector sends

Numbers, short names and a few short lines of text: tokens and cost, the model, tool names, the session's title, folder, git branch and repository, the first and the latest prompt clipped short, and whether the session is working, idle or waiting on you.

It never sends the agent's replies, what tools were given or returned, the commands a session ran, or the names and contents of your files. [How it works](How-it-works#what-crosses-the-network-and-what-never-does) has the full list.

## Before you start

- **The hub must take collectors.** This is off until you turn it on: `link: %{enabled: true}` in the hub's `settings.exs` (see [Settings](Settings#collectors)). It also needs the archive on, which it is by default.
- **Two ports on the hub.** A new machine asks to connect on the board's port (4747), and then streams on the link's port (4748). If the hub has a firewall, allow both.
- **Same network.** The hub and its collectors are meant to sit on one network you trust, such as your home or office.

## Connect a machine

<picture><source media="(prefers-color-scheme: dark)" srcset="images/diagram-pairing-dark.png"><img src="images/diagram-pairing-light.png" alt="Pairing in four steps: the new machine asks the hub to connect, both show the same six-digit code, you approve it in the hub's mailbox, the hub gives the machine a certificate, and the machine starts streaming." width="900"></picture>

1. **On the new machine, start pairing.** It looks for a hub on your network for a few seconds. If it finds none, or more than one, give it the hub's address, like `192.168.1.20`.
2. **It shows a six-digit code**, like `482-913`, and says: "Open the mailbox on the hub's board and approve this code. It matches only this machine and expires in 10 minutes."
3. **On the hub's board, open the mailbox**, the envelope button at the top. It holds one item: "A new machine wants to connect", with the machine's name and the code it shows. Tap **Approve** only if the code matches what the machine shows. **Refuse** turns it away.
4. **The machine saves its certificate and starts streaming.** Within a few seconds its sessions show on the board.

Nothing is typed or pasted between the machines. The code is what proves that the machine asking is the one in front of you. If a code shows on a machine but never appears in your hub's mailbox, that machine is talking to something else: stop there.

### Who can approve

- **With no board password**, only a browser on the hub's own machine can approve, refuse or disconnect. Anyone else who opens the board can see the mailbox, but its buttons are off.
- **With a board password** (`token`), any device that opened the board with the current password can.

### Limits

- A code is good for 10 minutes. After that, start again for a new one.
- A machine that stops asking (you closed its window, say) leaves the mailbox after about a minute.
- The mailbox holds 5 requests at once, and one for each machine name.
- A machine's name can use letters, numbers, spaces, dots, `-` and `_`, 63 at most, and cannot be the hub's own name.

## Connected machines

The hub's Settings page lists **Connected machines**: each machine's name, its system, when it was last seen, how many sessions it has had in the last 10 minutes, and the folders it watches. The hub itself is the first row.

**Disconnect** takes a machine's certificate away. Tap it, then tap **Tap again** within 8 seconds. The hub tells the machine and closes its link at once, and the machine stops trying. To connect it again, pair it again.

## Pairing a machine again

Pair a machine again under the same name and the hub makes it a new certificate and cancels the old one. The mailbox item says so before you approve: "A machine named … is connected already; approving this one disconnects it." Use this when a machine was rebuilt, or when you think its certificate was copied.

## When the hub is away

A collector keeps what it has not sent on its own disk and keeps trying, up to a minute apart. When the hub is back it carries on from where the hub left off. On the board, that machine's cards are marked stale in the meantime.

## What this does not protect against

- **A fake hub from the very start.** If something on your network answers a new machine before your hub does, that machine can pair with it and stream to it. Your check is the mailbox: the code must show up there.
- **Someone who controls the hub's machine**, or who holds the board password. They can approve machines.
- **People on your network can fill the mailbox's five places** for a while, which delays a real pairing. They cannot approve anything.

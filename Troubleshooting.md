Common problems and how to fix them. If yours is not here, ask in [Q&A](https://github.com/kyroco/vitalaize/discussions/categories/q-a).

Most answers start in the board's log. On a Mac with the app it is `~/Library/Logs/VitalAIze/board.log`, and built from source it is `~/Library/Logs/wallboard.log`. On Linux, run `journalctl --user -u vitalaize`.

## The iPad cannot reach the board

- Check that both are on the same Wi-Fi.
- Check that the firewall allows incoming connections on the board's port (4747 unless you changed it): on a Mac in System Settings, Network, Firewall; on Linux with ufw, `sudo ufw allow 4747/tcp`.
- Use the address the board printed when it started (VitalAIze shows it on a Mac), not `localhost`.

## "Add ?token= ..." on the page

You set a board password (`token`), and the address is missing it or has a different one. Add `/?token=<your token>` to the end of the address once; after that the browser remembers it. A board password changed on the Settings page, or a restart after one was changed, signs every device out, so each needs the new one once.

## The Settings page will not open

Without a board password, the Settings page opens only in a browser on the machine that runs the board. Open it there, or set a `token` (see [Settings](Settings#who-can-open-the-settings-page)).

## A panel shows "stale" in red

It says why. Usually `gh` or `claude` is signed out, or the machine lost its connection. Sign in again (`gh auth login`, or run `claude` once), and the panel catches up on its next round. The rest of the board keeps working meanwhile.

## No alerts

The board's log says which channel failed and why.

- **Messages:** check the phone number, that the Messages app is signed in on the board's Mac, and that macOS allowed the board to control Messages (System Settings, Privacy & Security, Automation). If your number is not on iMessage, set Send as to SMS, and turn on Text Message Forwarding on your iPhone.
- **Slack, ntfy or Pushover:** check the address, topic or keys, and that the board's machine can reach the internet.
- **A session on another machine:** check that the machine is connected (it shows under **Saved sessions by Mac** on the Settings page) and was connected by 0.3.0 or later. Run the Connect command once more if in doubt. See [Connecting other machines](Connecting-other-machines).
- **Codex:** Codex alerts need the Codex hook, trusted in Codex. See the next section.

See [Alerts](Alerts) for the setup of each channel.

## A Codex session never shows Needs you

- It works only for Codex on the machine that runs the board, not on connected machines yet.
- The hook must be in `~/.codex/hooks.json` (see [Codex](Codex)).
- **Codex must trust the hook.** Codex skips a new or changed hook until you trust it: open Codex, type `/hooks`, and trust the VitalAIze entries. Do this again after you change `hooks.json`, and after you upgrade VitalAIze, since an upgrade can replace the hook script.

## Codex sessions from another machine never arrive

Codex runs the upload hooks the Connect command added only once you trust them. On that machine, open Codex, type `/hooks` and trust the two `wallboard-upload.sh` hooks.

## A card says Needs you after I already answered

On a connected machine, check that `claude` and `perl` are on the PATH; without them the card waits for the session's next step. See [Known limits](Known-limits#needs-you) for the other cases.

## Sessions from another machine never arrive

- Run the Connect command again on that machine; it prints what it did.
- Check that the hub's address in the command is one that machine can reach. If not, set **Address other Macs use** on the hub's Settings page and copy the command again.
- If someone tapped **Make a new key** on the hub, every machine needs the new command.
- If you use more than one Claude folder on that machine, run the command once for each, with `CLAUDE_CONFIG_DIR` set to that folder.

## The Mac app cannot find the hub

The hub announces itself on your network. On a Linux hub that needs `avahi-utils`. `archive.advertise` must be on (it is by default). Some networks, such as guest Wi-Fi, block these announcements; type the hub's address instead.

## Costs look wrong

Costs use the API list prices in `usage.prices`, not what your plan charges. A new model shows $0.00 until it has a price there; see [Settings](Settings#claude).

## Too many GitHub calls

With more than about six busy repositories, the board can run out of GitHub's 5,000 calls an hour, and its GitHub panels go stale. Follow fewer. See [How it works](How-it-works#githubs-call-limit).

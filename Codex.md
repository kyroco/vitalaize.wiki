VitalAIze shows Codex sessions beside Claude ones, marked with Codex's icon. Codex runs on a plan rather than per-token prices, so its cards show tokens and plan use instead of dollars.

## What works without setup

The board reads the session files in `~/.codex/sessions` on its own machine (change the folders with `codex.dirs`, see [Settings](Settings#codex)). Each Codex session gets a card while it works, and stays for `codex.idle_minutes` (2 hours by default) after its last turn. Its sessions reach the Archive and Trends.

Connected machines send their Codex sessions to the hub too, for the Archive and Trends. See [Connecting other machines](Connecting-other-machines).

## Codex needing you

Codex writes nothing to its session file while it waits on you, so the board needs a small Codex hook to know. This works for Codex sessions on the machine that runs the board. Codex sessions on other machines do not show Needs you yet.

The board keeps the hook at `~/.codex/vitalaize/hook.sh`, and puts it back if it is deleted or out of date. To turn it on:

1. Add these entries to `~/.codex/hooks.json`, next to any hooks you already have there:

   ```json
   {
     "hooks": {
       "PermissionRequest": [{"hooks": [{"type": "command", "command": "sh ~/.codex/vitalaize/hook.sh", "timeout": 5}]}],
       "PostToolUse": [{"hooks": [{"type": "command", "command": "sh ~/.codex/vitalaize/hook.sh", "timeout": 5}]}],
       "UserPromptSubmit": [{"hooks": [{"type": "command", "command": "sh ~/.codex/vitalaize/hook.sh", "timeout": 5}]}],
       "Stop": [{"hooks": [{"type": "command", "command": "sh ~/.codex/vitalaize/hook.sh", "timeout": 5}]}],
       "SubagentStop": [{"hooks": [{"type": "command", "command": "sh ~/.codex/vitalaize/hook.sh", "timeout": 5}]}],
       "Interrupt": [{"hooks": [{"type": "command", "command": "sh ~/.codex/vitalaize/hook.sh", "timeout": 5}]}],
       "SessionEnd": [{"hooks": [{"type": "command", "command": "sh ~/.codex/vitalaize/hook.sh", "timeout": 5}]}]
     }
   }
   ```

2. Open Codex, type `/hooks` and trust them. Codex skips a new or changed hook until you do.

A Codex card then shows **Needs you** (and sends an alert, if [alerts](Alerts) are on) when Codex asks to run something, or, in a session you started yourself in Codex, when a turn ends on a question, meaning the last paragraph of its reply ends in a question mark. It clears when Codex moves on or you reply.

The card names only the program Codex wants to run, never the whole command, since that can hold a password. The hook keeps only the latest thing Codex sent it for each session and each helper agent, in `~/.codex/vitalaize`, and the board removes those after a week. The hook prints nothing and never reports an error, so it cannot stop Codex.

This is new and has not yet been seen working with a real Codex. See [Known limits](Known-limits#codex) before you rely on it.

## Help us check it: the payload recorder

You can record what Codex sends the hook, so we can check that Needs you reads it right.

1. Turn recording on: `touch ~/.codex/vitalaize/capture-on`
2. Use Codex as usual. A run where it asks for your approval is the most useful.
3. Turn recording off: `rm ~/.codex/vitalaize/capture-on`
4. Every call Codex made to the hook is now a line in `~/.codex/vitalaize/payloads.jsonl`.

That file holds what you typed and what Codex ran, so read it first and leave out anything private. Then send it to the VitalAIze team, for example attached to an [issue](https://github.com/kyroco/vitalaize/issues). Issues are public, so attach it only once you have checked it.

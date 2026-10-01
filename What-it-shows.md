Across the top, always in view: a status line for all your repositories, then the tabs (Agents, Git, and New Relic if you use it). The board turns from tab to tab on its own; tap a tab to pick one, and tap Pin to stay on it.

## Status line

Main, the merge queue, what is running, failures in the last day, and your dev and prod deploys. With several repositories it adds them up: Main says "3 of 6 green" and names the red one. Dev and Prod follow the first repository in your list.

## Agents tab

One card per Claude Code or Codex session, on the machine that runs the board and on every machine connected to it, marked with that tool's icon and the repository it works in. Each card says whether the session is working (green), idle, or needs you (orange), plus how full its context is, its model and effort, lines added and removed, its helper agents, and its cost (Claude) or tokens and plan use (Codex).

A session on one of your other machines carries that machine's name. If the hub loses the link to a machine, its cards stay with their last status, marked stale with a dashed border, until the machine is back. See [Connecting other machines](Connecting-other-machines).

## Needs you

When a session stops to ask you something, a banner runs across the screen and its card moves to the top. This works for Claude sessions on this machine and on your other machines, and for Codex sessions once the Codex hook is set up where Codex runs (see [Codex](Codex)). The board can also send you an alert (see [Alerts](Alerts)).

## Mailbox

The envelope button at the top opens the mailbox: the few things the board needs you to decide. Today that is a new machine asking to connect, with the code it shows and Approve and Refuse. A number on the button says how many are waiting. Anyone who can open the board can read the mailbox. Deciding needs a browser on the hub's own machine, or the board password. See [Connecting other machines](Connecting-other-machines).

## Git tab

A column per repository, up to four across: its main, what is running, recent runs and a timeline of the last 6 hours. With more than four, the busiest get the columns (anything running or failed first, then the most recent run), and the rest sit below as one line each, under Quiet repos, until they run or go red.

![The Git tab: four busy repositories in columns, two quiet ones below](images/git.jpg)

Tap a repository, in a column or a quiet line, for its details: every workflow's recent runs, its merge queue, its failures in the last day and its open pull requests.

![One repository's details: running now, merge queue, failures, pull requests and every workflow](images/repo-details.jpg)

## Archive

Every session is saved in a small SQLite database on the machine that runs the board, so you can look back at any one: what it cost, what tools it used, what it changed. Tap Archive at the top of the Agents tab.

## Trends

A chart per measure, one bar per day: spend, tokens, cache hits, failed tool calls, lines added, GitHub run times and more. If you use both Claude and Codex, a row compares them, starting with how many tokens each spends per 1,000 lines of code. Hover over or tap any bar for its value. Tap Trends at the top of the Agents tab.

![The Trends view: Claude and Codex compared, then each tool's own charts](images/trends.jpg)

If your agents use [Korium](https://korium.ai), Trends also shows how often their memory searches find something, how many saves work, and how often code searches hit.

## New Relic tab (optional)

Production health checks from New Relic: one big check and a row of smaller ones. See `new_relic` on the [Settings](Settings) page.

## New version

When a newer VitalAIze is out, a note next to Settings says "Version 0.4.0 is available" (or whichever it is) and links to it. The board asks GitHub once a day. To turn it off, see `updates` on the [Settings](Settings) page.

## Light and dark

Switch with the button next to Settings. Each device keeps its own choice.

![The Agents tab in dark mode](images/agents-dark.jpg)

## Costs

Claude costs use the API list prices in `usage.prices`. On a Claude plan your bill is different, so read the dollars as a measure of work. Codex runs on a plan rather than per-token prices, so its cards show tokens and plan use instead.

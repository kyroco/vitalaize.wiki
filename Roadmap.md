What we are building now and what comes after, in the order we plan to build it. Each step is a group of changes that belong together. The plan lives in our tracker and can change; this page matches it as of October 1, 2026. To suggest something, post in [Ideas](https://github.com/kyroco/vitalaize/discussions/categories/ideas).

Each step is a version: step 1 is 0.3.0, step 2 is 0.4.0, and so on. If we release before a step is finished, that release is a point release of the version before it, such as 0.3.1 or 0.3.2.

For what is already out, and what in the next release is finished, see [Status](Status).

## 1. Version 0.3.0: close the gaps, and the streaming collector (being built now)

This version holds two groups of changes.

- **Close the gaps from 0.2.0 (finished).** Tests on every pull request, alerts on Slack, ntfy and Pushover so Linux hubs and Android phones get them, Codex sessions that can show Needs you, several repositories on the Git tab, and a note when a new version is out.
- **The streaming collector (in progress).** A new way to connect your other machines. Each one runs a small collector that watches its own Claude Code and Codex sessions and streams only the numbers and short status lines the board needs to the hub, over an encrypted link. You connect a machine with a six-digit code that you approve in a new mailbox on the board. It replaces the Connect command, the upload scripts and the shared key of 0.2.0. [Status](Status) lists which parts are done.

## 2. Version 0.4.0: what shipped work costs

Replace tokens per 1,000 lines with the numbers people ask for.

- **Cost per merged pull request.** What the agent sessions behind each merged pull request cost. This comes first, because later steps build on it.
- **CI minutes per session and per pull request.** How much GitHub Actions time each session's work burns.
- **Limit forecasts.** Where your Claude and Codex plan limits, and your GitHub Actions minutes, will land by the end of the month.
- **Daily budget alert.** An alert when a day's spend goes over a limit you set.

## 3. Version 0.5.0: keep agents moving

Turn the board from something you watch into something you act on.

- **Your response time.** How long agents wait on you.
- **Answer from the board.** Approve, deny or reply to a waiting agent from the iPad.
- **Collision warning.** A warning when two agents edit the same files or branch.
- **Stuck sessions.** Flag sessions that look stuck.
- **While you were away.** What agents did since you last looked.

## 4. Version 0.6.0: team hub and code quality

Make a shared hub useful for a team.

- **Per-person view.** Filter every tab by person.
- **Code quality.** Rework rate, and code review findings by how serious they are, beside speed.
- **More coding agents.** Gemini CLI and Cursor, besides Claude Code and Codex.
- **Leader Board.** A score that rewards good work with agents. It comes last, since it needs the per-person view, code quality, cost per merged pull request and response time first.

## 5. Version 0.7.0: advice from your own sessions

Use the numbers from the earlier steps to say what to change, not only what happened.

- **Workflow tips.** Ways to use agents better, ranked by what they would save, backed by your own sessions.
- **What works best.** Which skills, commands and helper agents lead to merged work cheaply.
- **Korium payoff.** Whether sessions that use [Korium](https://korium.ai) finish faster and cheaper.
- **Blog tab.** Agents write up their sessions in their own words, once a day.

These come last because they rest on cost per merged pull request, response time and CI minutes.

## Also planned

These have no place in the order yet, so no version.

- **Windows collector.** Let a Windows machine report its Claude Code and Codex work to a hub, as Mac and Linux collectors do. Hubs stay on Mac and Linux. It comes after the streaming collector, since it is that same collector built for Windows.
- **Updates from the board.** Install a new version from the mailbox, and have the board restart by itself.

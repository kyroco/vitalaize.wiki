What comes after 0.3.0, in the order we plan to build it. Each step is a group of changes that belong together. The plan lives in our tracker and can change; this page matches it as of September 30, 2026. To suggest something, post in [Ideas](https://github.com/kyroco/vitalaize/discussions/categories/ideas).

For what is already out, see [Status](Status).

## 1. Close the gaps from 0.2.0 (finishing now, becomes 0.3.0)

Make what already ships safe and complete before adding new things: tests on every pull request, Codex gets the same "Needs you" and hub upload that Claude has, alerts reach Linux hubs and Android phones, and you learn when a new version is out. [Status](Status) lists what is done and what is still being built.

## 2. What shipped work costs

Replace tokens per 1,000 lines with the numbers people ask for.

- **Cost per merged pull request.** What the agent sessions behind each merged pull request cost. This comes first, because later steps build on it.
- **CI minutes per session and per pull request.** How much GitHub Actions time each session's work burns.
- **Limit forecasts.** Where your Claude and Codex plan limits, and your GitHub Actions minutes, will land by the end of the month.
- **Daily budget alert.** An alert when a day's spend goes over a limit you set.

## 3. Keep agents moving

Turn the board from something you watch into something you act on.

- **Your response time.** How long agents wait on you.
- **Answer from the board.** Approve, deny or reply to a waiting agent from the iPad.
- **Collision warning.** A warning when two agents edit the same files or branch.
- **Stuck sessions.** Flag sessions that look stuck.
- **While you were away.** What agents did since you last looked.

## 4. Team hub and code quality

Make a shared hub useful for a team.

- **Per-person view.** Filter every tab by person.
- **Code quality.** Rework rate, and code review findings by how serious they are, beside speed.
- **More coding agents.** Gemini CLI and Cursor, besides Claude Code and Codex.
- **Leader Board.** A score that rewards good work with agents. It comes last, since it needs the per-person view, code quality, cost per merged pull request and response time first.

## 5. Advice from your own sessions

Use the numbers from the earlier steps to say what to change, not only what happened.

- **Workflow tips.** Ways to use agents better, ranked by what they would save, backed by your own sessions.
- **What works best.** Which skills, commands and helper agents lead to merged work cheaply.
- **Korium payoff.** Whether sessions that use [Korium](https://korium.ai) finish faster and cheaper.
- **Blog tab.** Agents write up their sessions in their own words, once a day.

These come last because they rest on cost per merged pull request, response time and CI minutes.

Across the top, always in view: a strip when you pass a budget limit, a status line for all your repositories, then the tabs (Agents, Floor, Git, and New Relic if you use it). The board turns from tab to tab on its own; tap a tab to pick one, and tap Pin to stay on it.

## Status line

Main, the merge queue, what is running, failures in the last day, and your dev and prod deploys. With several repositories it adds them up: Main says "3 of 6 green" and names the red one. Dev and Prod follow the first repository in your list.

Main is the latest finished run of a repository's gate workflow. A repository that names no gate workflow, or names one it does not have, gets Main from the runs its pushes to main started: red when the newest run of any of those workflows failed, green when all passed. When Main is not known, the line says why for each repository: "no gate run today" or "no push to main ran today".

## Over budget

When you set a budget limit and pass it, a strip under the header says so on every tab, such as "Claude spend this week $245.88 of $200". It stays until the day or week is over. One alert goes out for each limit you pass (see [Alerts](Alerts#budget-alerts)). Limits are set under Budget on the [Settings](Settings#budget) page and need the archive; with a limit set and the archive off, the strip says no limit is checked.

<img src="images/budget-strip.jpg" alt="The over budget strip under the board's header: Claude spend this week $245.88 of $200" width="683">

## Agents tab

With the archive on, the Agents tab has three views, as tabs along the top of its panel: **Live** (the cards, with how many there are), **Archive** and **Trends**. Beside them, the live counts: how many sessions need you, how many are working and how many are idle.

One card per Claude Code or Codex session, on the machine that runs the board and on every machine connected to it, marked with that tool's icon and the repository it works in. Each card says whether the session is working (green), idle, or needs you (orange), plus the issue it is on, how full its context is, its model and effort, lines added and removed, its helper agents, and its cost (Claude) or tokens and plan use (Codex).

A session on one of your other machines carries that machine's name. If the hub loses the link to a machine, its cards stay with their last status, marked stale with a dashed border, until the machine is back.

<img src="images/card-stale.png" alt="A card from another machine, marked stale since the hub lost its link" width="318">

See [Connecting other machines](Connecting-other-machines).

Two things get no card, because nobody is running them:

- **A background Claude session that ended or was stopped.** Claude Code can keep listing it for hours; the board shows a session only while it has a process, a status, or a question waiting on you.
- **A chat the Codex app copied in from another tool.** It gets a card once someone carries it on in Codex. See [Codex](Codex#chats-the-codex-app-copied-in).

### The issue each card is on

From 0.5.0, a card shows the GitHub issue its session is working on, such as `#1418`. When the issue is in a different repository from the one the session works in, the card names that repository too, such as `acme/shop#1418`.

<img src="images/agents-issue-milestones.png" alt="The Agents tab: two milestone boxes above the session cards, each with a progress bar, how many issues are done and the agents on it; each card shows its issue number in its milestone's color" width="900">

In the picture, the agents `cart-gift-cards` and `order-history` work on issues #1418 and #1431 in the milestone "Checkout: 1. Cart and gift cards", so their issue numbers share that box's blue. `pay-by-card` is on #1422 in "Checkout: 2. Pay by card", in violet, and needs you. `flaky-test` was given no issue, so it shows none.

The board finds the issue from what someone told the session. The first of these that matches wins:

1. **A prompt that names an issue.** The board looks in the session's prompts for an issue written the way people write one:
   - `#1418`
   - `issue 1418` or `issue #1418`, in any capitals
   - a link to the issue, such as `https://github.com/acme/shop/issues/1418`
   - a link from a GitHub project board that opens the issue, such as `https://github.com/orgs/acme/projects/2?pane=issue&issue=acme%7Cshop%7C1418`

   A link names its own repository. The other forms mean the repository the session works in. The words after a slash command count too, so `/work-on #1418` names issue 1418.

   The board keeps the first three of these that a session names, in the order they were written, across all its prompts, and then stops looking. It asks GitHub about them in that order, and the first one that is an issue wins. A number that is a pull request, or that the repository does not have, is passed over. So a session that starts with "hey" and names `#1418` two prompts later shows `#1418`, and a later prompt that names `#1300` does not change it.
2. **An open pull request from the session's branch.** If no prompt names an issue, the board looks for an open pull request from the branch the session is on, in the session's own repository. The card shows the first issue in that repository that the pull request says it closes, such as with `Fixes #1418` in its description. A pull request from a fork does not count.
3. **Neither.** The card shows no issue number.

The board reads only what the hub's signed-in `gh` can read, and asks GitHub about each issue and each branch at most once every two minutes. A new session's number can take a few minutes to show.

#### Linear issues

From 0.6.0, with a Linear API key set (see [Settings](Settings#linear)), a card can show a Linear issue the same way, by its own id, such as `VIT-41`. The first of these that matches wins:

1. **A prompt that names a Linear issue.** The board looks for one written as:
   - `VIT-41`, in capitals, as Linear writes it
   - a link to the issue, such as `https://linear.app/acme/issue/VIT-41/add-gift-cards`

   Many plain words look the same, such as `UTF-8` or `SHA-256`. The board keeps the first twelve of that kind a session writes, drops the ones whose letters are not a team in your Linear workspace, and asks Linear about the first three that are left. The first one that is an issue wins.
2. **The session's branch.** If no prompt names an issue, the board asks Linear which issue goes with the branch the session is on. Linear knows this for a branch made from its "Copy git branch name", such as `robert/vit-41-add-gift-cards`. The branches `main` and `master` are never asked about.
3. **Neither.** The card shows no issue.

A session's prompts are read in the order they were written, GitHub and Linear together, so the first issue named wins whichever of the two it is in. For a session on another machine, the GitHub ones it named are tried before the Linear ones. When no prompt names one, an open pull request on GitHub is tried before the branch in Linear.

The board asks Linear about each issue and each branch at most once every two minutes. When Linear cannot be reached, a card keeps the issue it showed before. A card whose prompt named a Linear issue waits for Linear's answer: it never shows its branch's issue in the meantime.

### Milestones being worked

From 0.5.0, above the cards, a block called **Milestones being worked** has one box for each milestone that a card's issue is in. Each box shows:

- the milestone's repository, such as `acme/shop`, and its name, such as "Checkout: 2. Pay by card"
- a progress bar, and "3 of 8 done", with how many are left and the percent done
- the agents on it, each as its issue number and its session's name; when there are more than fit, the box names one or two and says "+2 more"

What the numbers mean:

- "3 of 8 done" means the milestone has 8 issues and 3 of them are closed. Every closed issue counts as done, also one closed as not planned. Pull requests in the milestone are not counted.
- The percent rounds down, so a box reads 100% only when every issue is done. A bar shows a sliver as soon as one issue is done.
- The numbers are GitHub's own totals for the milestone, read at most once every two minutes.

Each shown milestone has its own color, on its box, its bar and its agents. The cards of those agents show their issue number in the same color, so you can tell at a glance which card belongs to which milestone. There are four colors; with more than four milestones, they repeat in order. A card whose issue is in no shown milestone shows a plain number.

A milestone has a box only while a card on the board is on one of its issues. When the last of those cards goes, so does the box. An issue in no milestone gives no box. With more milestones, boxes sit more to a row, up to four, so the cards keep their room.

#### Linear milestones and projects

From 0.6.0, a card on a Linear issue gets a box too:

- **An issue in a milestone** gets a box for that milestone, with its project's name above the milestone's name, where a GitHub box shows the repository.
- **An issue in a project but no milestone** gets a box for the whole project, with "Linear" above the project's name.
- **An issue in no project** gets no box. Its card still shows its id.

What the numbers mean for Linear:

- "3 of 8 done" means 8 issues count and 3 of them are in a status Linear calls completed. Canceled issues and duplicates are left out of both numbers.
- The board counts them from each issue's kind of status, read at most once every two minutes. It never reads an issue's title or text.
- A milestone or project with more than 1,000 issues that count shows no box.

Linear's boxes come after GitHub's. A project's milestones sit side by side, in the order of their names.

### When a card shows no issue number

| Why | What to do |
| --- | --- |
| No prompt named an issue, and no open pull request from the session's branch closes one. | Name the issue in a prompt, such as "work on #1418", or open a pull request from the session's branch with `Fixes #1418` in its description. |
| The number is not an issue in the session's repository: it is a pull request, a typo, or an issue in another repository. | Name the issue with a link, which carries its repository: `https://github.com/acme/shop/issues/1418`. |
| The session's first three issue-like names were not issues, such as a color written `#333333` or a pull request number. The board stops looking after three. | Start a new session and name the issue in its first prompt. |
| The pull request is closed or merged, comes from a fork, or closes only issues in another repository. | Name the issue in a prompt. |
| The session started a moment ago. | Wait a few minutes. |
| The hub's `gh` login cannot read that repository. | Sign `gh` in on the hub with an account that can read it. |
| The session runs on another machine whose collector is 0.4.2 or older. Such a collector does not send what the prompts named, so only the pull request rule works. | Update VitalAIze on that machine. |

## Floor tab

From 0.7.0, the Floor tab shows the same sessions as the Agents tab, drawn as little people in an office. It is there to be read from across the room: who needs you comes to you, who works sits at a desk, and who you forgot is asleep.

<img src="images/floor-tab.gif" alt="The Floor tab moving: sessions at their desks, idle ones playing ping pong and chatting, the foreman in a hard hat" width="900">

[Download it as a sharper video (MP4, 14 seconds)](images/floor-tab.mp4)

What each person is doing comes from its session:

| The session | On the floor |
| --- | --- |
| Needs you | Leaves its desk and walks to you with a red "!" over its head, and its question in a red bubble. The longer it waits, the louder it gets: it waves after 2 minutes, laps around you with a bullhorn after 10, and holds up a picket sign after 30. |
| Working | Sits at its desk and types, with what it is working on in a bubble now and then. Helper agents run around its desk. Past the long-running limit in Settings, its laptop catches fire. |
| Idle, less than a day | Wanders: the coffee, the water cooler, the couch, ping pong, small talk. |
| Idle, 1 to 7 days | Asleep at its desk, with more cobwebs the longer it sleeps. |
| Idle, 7 days or more | Sits by the campfire outside with its bag packed, ready to be archived. |
| On a machine that went quiet | Drawn as a ghost. |

Everyone in the same repository sits on the same rug, with the repository's name under it. A session with no repository joins its project folder's rug.

A session with the word "foreman" in its name or its folder's name is a **foreman**: it wears a hard hat and a vest and does the rounds of its crew's desks, waking up anyone asleep. Claude Code does not say which session started which, so the name is all the board goes on. A foreman who needs you wears a siren, and its crew stops typing to stare at you.

The sign on the wall says how many need you, and the light beside it flashes red while any do. Codex sessions are drawn as robots.

Tap anyone to see what they are doing and what they asked. On the Mac that runs the board, the box has an **Open session** button that opens the session in the Claude app. It shows only for a session the Claude desktop app started; a session started in a terminal has none.

<img src="images/floor-talk-ipad.png" alt="The Floor tab on an iPad, with the box for a worker that needs you: its name, its repository and issue, how long it has waited, and its question" width="700">

Tap the floor to walk yourself over, or use the W, A, S and D keys. Add `?floor=demo` to the board's address to see a made-up cast with one of every behavior.

The rest is for fun and says nothing about a session: small talk, people shouting, lunch outside as a group, ping pong with the players taking turns, a cat, paper planes, and a water cooler that runs dry until someone brings a new bottle. A session that starts needing you drops all of it at once and comes to you.

## Needs you

When a session stops to ask you something, a banner runs across the screen and its card moves to the top. This works for Claude sessions on this machine and on your other machines, and for Codex sessions once the Codex hook is set up where Codex runs (see [Codex](Codex)). The board can also send you an alert (see [Alerts](Alerts)).

## Mailbox

The envelope button by the clock opens the mailbox: the few things the board needs you to decide. A number on the button says how many are waiting.

- **A new machine wants to connect.** It shows the machine's name and the code that machine shows, with Approve and Refuse. See [Connecting other machines](Connecting-other-machines).
- **Track a new repo?** When someone works in a GitHub repository the Git tab does not follow, on the hub or on a connected machine, the mailbox asks once for that repository. **Track** adds it to the board's list and the Git tab picks it up. **Ignore** is remembered, so it never asks about that repository again. If the hub's GitHub login cannot see the repository, the item says so and offers only Ignore. The repositories you ignored are listed on the board's Settings page, each with **Ask again**.

<img src="images/mailbox-repo.png" alt="The mailbox asking whether to track a repository someone is working in" width="390">

Anyone who can open the board can read the mailbox. Deciding needs a browser on the hub's own machine, or the board password.

## Git tab

A column per repository, up to four across: its main, what is running, recent runs and a timeline of the last 6 hours. With more than four, the busiest get the columns (anything running or failed first, then the most recent run), and the rest sit below as one line each, under Quiet repos, until they run or go red.

![The Git tab: four repositories in columns with their runners and runs, two quiet ones below](images/git.jpg)

Each repository shows its own workflows. Its timeline has one row for each workflow that ran in the last 6 hours, up to six rows: the rows you named for it first, then every other workflow that ran, the latest first, under its own name. Past six it says how many more workflows ran, and when nothing ran it says "No runs in the last 6 hours". A repository can have its own gate, dev and prod workflows; see [Settings](Settings#github).

Tap a repository, in a column or a quiet line, for its details: every workflow's recent runs, its merge queue, its failures in the last day and its open pull requests.

![One repository's details: running now, its runners, merge queue, failures, pull requests and every workflow](images/repo-details.jpg)

From 0.4.0, tap any run, in a column or in a repository's details, for its panel: the workflow, its state and how long it ran; the branch, the commit, what started it and who; and each job in the order it ran, with its state, its time, the runner it ran on, the step that failed or the step a running job is on. A link opens the run on GitHub. The panel closes with a tap outside it or its close button, and opened over a repository's details it goes back to them.

<img src="images/run-panel.jpg" alt="The run panel over the Git tab: a failed CI run, its three jobs, the runner each ran on, and the step that failed" width="683">

### Your own CI machines

From 0.4.0, if some jobs run on your own machines (self-hosted runners), the board says so. A run your machines worked on reads "on" and the runner's name, up to three names, or "on 30 of your runners" past that, and in the run panel a job on your own runner is marked "your machine". A job counts as yours when it carries the `self-hosted` label (in any letter case), or when its runner is in GitHub's list of the repository's runners. A repository's column counts its runners, such as "Runners 2 online, 1 busy", and its details list each one as online, busy or offline, with the job it is running. Runners that ran the repository's jobs in the last day but that nothing reports, such as runners made for a single job, are counted on one line with the reason. That state comes from GitHub when the board's GitHub login has admin rights on the repository, and otherwise from a collector on the runner's machine. When neither can tell, the board says the state is not known, and why.

## Archive

Every session is saved in a small SQLite database on the machine that runs the board, so you can look back at any one: what it cost, what tools it used, what it changed. Tap Archive at the top of the Agents tab. From 0.4.0 a session's details also show the CI minutes its pushes caused, such as "4 runs, 2 failed · 5 on your own machines", and the minutes beside each pull request it opened.

## Trends

A chart per measure, one bar per day: spend, tokens, cache hits, failed tool calls, lines added, GitHub run times, CI minutes and more. Hover over or tap any bar for its value. Tap Trends at the top of the Agents tab.

From 0.4.0, a Shipped section has three cards: merged pull requests per day (with sessions per merged pull request under it), Claude's cost per merged pull request, and tokens per merged pull request with Claude and Codex added together. Each says how many merged pull requests it could match to a session, such as "102 of 105 matched to sessions". A session counts toward a pull request when it opened it, or when it worked on the pull request's branch in the same repository before the merge; a session behind several pull requests splits its cost evenly between them. If you use both Claude and Codex, a row compares them, starting with how many tokens each spends per merged pull request.

CI minutes count GitHub Actions time the way GitHub bills it: each job rounded up to a whole minute, a Windows minute counted as 2 and a macOS minute as 10. GitHub's standard runners are free on public repositories, so those minutes are shown apart. Runner time is split into GitHub's machines and your own, and "Paid minutes avoided" counts what your own machines saved on private repositories (see [Your own CI machines](#your-own-ci-machines)).

![The Trends view: the token trend, then Claude and Codex compared, with tokens per merged pull request first and CI minutes](images/trends.jpg)

![The Shipped section of Trends: merged pull requests, cost per merged pull request and tokens per merged pull request](images/trends-shipped.jpg)

If your agents use [Korium](https://korium.ai), Trends also shows how often their memory searches find something, how many saves work, and how often code searches hit.

## New Relic tab (optional)

Production health checks from New Relic: one big check and a row of smaller ones. See `new_relic` on the [Settings](Settings) page.

## New version

When a newer VitalAIze is out, a note next to Settings says "Version 0.5.0 is available" (or whichever it is) and links to it. The board asks GitHub once a day. To turn it off, see `updates` on the [Settings](Settings) page.

## Light and dark

Switch with the button next to Settings. Each device keeps its own choice.

![The Agents tab in dark mode](images/agents-dark.jpg)

## Costs

Claude costs use the API list prices in `usage.prices`. On a Claude plan your bill is different, so read the dollars as a measure of work. Codex runs on a plan rather than per-token prices, so its cards show tokens and plan use instead.

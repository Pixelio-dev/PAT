<p align="center">
  <img src="docs/icon.png" width="128" alt="P.A.T icon">
</p>

<h1 align="center">P.A.T <a href="https://github.com/Pixelio-dev/PAT/releases/latest"><img src="https://img.shields.io/github/v/release/Pixelio-dev/PAT?label=&color=001D43&style=flat-square" alt="Latest version" valign="middle"></a></h1>

<p align="center">
  <b>Pixelio Agentic Terminal: run Claude Code and Codex across all your projects, and see at a glance which one needs you.</b>
</p>

<p align="center">
  <a href="https://github.com/Pixelio-dev/PAT/releases/latest/download/PAT.dmg">
    <img src="https://img.shields.io/badge/Download_for_macOS-FFBB00?style=for-the-badge&logo=apple&logoColor=001D43&labelColor=FFBB00" alt="Download for macOS" height="44">
  </a>
  <br>
  <sub>macOS 14 Sonoma or later · Apple silicon and Intel · Updates itself</sub>
</p>

<p align="center">
  <img src="docs/screenshot.png" alt="P.A.T with two Claude Code sessions and a Codex session in one project, Keep Awake on, how much of both plans is used, open Git work, the tasks, time and tokens of the open session on the right, and the robot pointing to another project that needs an answer">
</p>

## What it does

- **Projects on the left**, each as a pixel letter. A coloured corner shows when one needs you or is working, and how many of its sessions have finished since you last looked.
- **Your order, your names.** Drag a session in the left sidebar or its tab, and both move. Double-click either one to rename the session, or right-click it. P.A.T remembers the name when you resume the session, and changes nothing in Claude or Codex.
- **More room when you need it.** The button at the top of the left sidebar, or ⌘B, turns your sessions into their agents' icons with their status. Point at any icon for the rest: name, context, plan limits, Git, Keep Awake.
- **Who started what.** In the right sidebar, each Claude Code subagent shows its task, what it's doing now, and the shells and subagents it started connected below it. When one needs your permission, the question is on its row. A workflow shows its phases, how many agents of each are done, and what the running ones do.
- **A page for each project.** Its overview shows how many tokens Claude and Codex used and how long they worked over the last two weeks, and lists every session. Past ones resume with a click.
- **What it would cost.** The overview also shows what the tokens would cost through the API, for each day, each session and the whole project. With a Claude or ChatGPT plan you don't pay this.
- **Stats for every session.** Click **Stats** beside a session, open or long gone, to see which agents and workflows worked when, what each used, and what the session did.
- **Keep Awake.** Choose which projects keep your Mac awake while Claude or Codex works. Set a timer for a long build. The screen can still turn off and lock.
- **What isn't saved yet.** The Git row shows uncommitted files in amber, commits to push in blue (↑) and commits to pull in lavender (↓). A coral ! marks conflicts, which are included in the file count. Its page lists them for every branch your sessions work on, also in worktrees, and can put "commit this" in an agent's prompt for you to send.
- **What takes the space.** The project's size on disk is next to its name. Click it to see the largest folders, with caches and builds such as `node_modules` listed apart. P.A.T only shows them and deletes nothing.
- **Which model, and how hard it thinks.** The right sidebar shows the session's model and effort level, as of its last reply.
- **Where a session's time went.** The right sidebar splits it into working, waiting for you and idle, and its tokens into read, written and used by subagents.
- **Context at a glance.** Each Claude Code and Codex session shows how full its context is, out of the point where the agent sums up the conversation by itself, also as a line under its tab. Coral means it's a good time to compact, red that it will soon happen by itself. You can have coral sooner or later. Point at the numbers in the sidebar for the details.
- **How much of your plan is left.** The Limits row shows what Claude and Codex have used of your plan. Click it for each limit, such as five hours or a week, and when it resets. Coral means 80% is used, red 95%.
- **"Needs you".** When an agent in another project waits for an answer, the Pixelio robot points to it. If several wait, it shows how many, and each click takes you to the next. While you're in another app, it drops down from the menu bar to tell you, and a click takes you there. Prefer standard Mac notifications? Turn off **Robot alerts** in Settings or in the menu bar menu.
- **Alert sounds.** Two rising notes mean Claude needs your input. Three falling notes mean Claude or Codex has finished. If Claude's subagents or a workflow work on after its reply, that's when they're done too. They also play while you're in P.A.T. Turn off **Alert sounds** in Settings or in the menu bar menu to mute them.
- **In the menu bar too.** The robot turns amber and shows a count when an agent needs you. Otherwise, it stays green while any agent is working, subagents and workflows included, then turns blue if you have unread results. When all agents are idle and you're caught up, it returns to monochrome. A cup beside it means that a project is keeping your Mac awake. Its menu takes you to any session.
- **The real tools.** It runs the `claude` and `codex` you already have, in a real terminal, with your own login and settings.
- **Easy on the eyes.** Soft, Warm or Deep Night, or Day, for the whole window. Text in the terminal and around it can be larger.

Codex sessions show only working or finished for now.

<p align="center">
  <img src="docs/robot.png" width="452" alt="The robot pointing to a card that says: Needs you, Old map PNG cleanup, Atlas: allow Bash to delete three files?">
</p>

## Install

1. [Download P.A.T](https://github.com/Pixelio-dev/PAT/releases/latest/download/PAT.dmg), open it and drag `pat` to Applications.
2. The welcome page shows whether you have [Claude Code](https://code.claude.com/docs) and [Codex](https://github.com/openai/codex), and installs either one for you with its official installer. Click the **Home** button at the top left, or choose **Window → Welcome to P.A.T**, to return there. Your sessions keep running.

Updates download in the background and install when you quit, so they never interrupt a session. An **UPDATE** button next to the version shows when one is ready, and can restart P.A.T to install it right away. If you turn off **P.A.T → Update Automatically**, P.A.T still shows the button but downloads nothing until you click it. After an update, the Home page says what's new; **P.A.T → What's New** shows it again.

## Shortcuts

Double-click empty space in the tab bar or left sidebar to open a new tab in the current project. The default is **Terminal** (your regular shell). To change it, select **Claude** or **Codex** under **Default terminal** in Settings or on the Home page. P.A.T remembers your choice.

With **Claude** or **Codex** as the default, the Git page can put a commit, pull or push request in that agent's prompt on the same branch. You decide when to send it. Choosing **Terminal** hides these request buttons.

| Keys | Action |
|---|---|
| ⌘T / ⇧⌘T / ⌥⌘T | New Claude / Codex / terminal |
| ⌘1 to ⌘9 | Switch tabs |
| ⌘W | Close the tab |
| ⌘O | Open a folder |
| ⌘, | Settings |
| ⌘+ / ⌘− | Bigger or smaller terminal text |
| ⌘0 | Project overview |
| ⇧⌘G | Git: what isn't committed or pushed |
| ⌘B | Show the sessions as icons, or with their names |
| ⌥⌘B | Show or hide the session's time and tokens |

The left Option key sends shortcuts to the agent. The right one types the symbols your keyboard has on it, such as `@`, `|` or `[`.

## Settings

Click the gear at the bottom left, or press ⌘,. Changes apply at once, also to sessions that are running.

- **Theme** colours the window and the terminal. Claude Code picks some colours itself, so with Day you may want a light `/theme` there too.
- **Text size** is 10 to 20 points in the terminal. Larger text means fewer columns, and the page says how many are left. Everything around the terminal has three sizes of its own.
- **Alerts** can tell you when an agent needs you, when one finishes, or both.
- **Ask before closing a tab** always, or only if an agent works or waits for you, or a command runs in a terminal. Codex doesn't report that it waits, so its tab then closes without asking.
- **Context warning** sets when the context turns coral. Standard is 60% of the point where the agent compacts, or 400K tokens on Claude if that comes first. Earlier is 40% or 250K, Later 80% or 600K. Red always starts at 90%.
- **Open links in** a browser of your choice. It applies to web links you ⌘-click in a terminal.

## How live status works

P.A.T starts Claude Code with an extra settings file (`--settings`) whose [hooks](https://code.claude.com/docs/en/hooks) report to the app on a random local port. Your own settings are never edited, and P.A.T only listens: permission prompts stay in Claude Code. Codex's status comes from the spinner in its terminal title.

Plan limits come from the agents too; P.A.T never reads your login or asks a server. Codex writes them in its logs. Claude Code tells them only to its [status line](https://code.claude.com/docs/en/statusline), after the first reply and only with a subscription, so P.A.T sets one that passes them on. If you have your own status line, it runs as before; a change to it shows in new tabs.

Context use comes from the session log each agent keeps on your Mac. P.A.T only reads it, and to know where each agent compacts, also its settings files and environment variables. A size set with `--autocompact` isn't seen.

## Keep Awake

Select a project and click **Keep Awake** under Overview, or choose **View → Keep Awake**. It's off by default. Turn it on for each folder where you want it. P.A.T remembers your choices on this Mac until you remove the project.

- **Auto** keeps your Mac awake during Claude and Codex turns. Claude subagents and workflows count, even after the main reply. Waiting for your input alone, passive monitors and open shells don't count. Codex follows its title spinner, so it may count startup and can't always distinguish a wait.
- **After agents finish**, Auto gives you five minutes for another prompt. Pick Off, 1, 2, 5, 10 or 15 minutes. **End wait** skips the rest. A new turn cancels the countdown.
- **Always** stays on until you change modes or quit P.A.T. **Timer** runs for 30 minutes to 8 hours, even without an agent. Stopping the timer or letting it expire returns to Auto. After relaunch, enabled projects start in Auto.
- **Keep display on** applies only while that project keeps your Mac awake. Closing the lid still follows macOS settings.

The banner and the robot menu show which projects are keeping the Mac awake, including projects in the background. Disabling one leaves the others alone. When the last request ends or you quit, P.A.T releases its sleep assertion. Other apps can still keep your Mac awake.

## How Git is read

P.A.T runs `git` to look, never to change your files, branches or commits. It knows about the remote what git learned last; only **Check now** runs `git fetch`. Folders inside a repository that aren't its top folder show no Git row. Without Apple's command line tools you see only the branch.

## How usage is counted

Tokens and working time come from the same logs, so sessions from before you had P.A.T count too, as far back as the logs go. The agents delete old logs; P.A.T keeps what it added up in `~/Library/Application Support/PAT/history`, one file per project with the titles of sessions, the names of their agents and workflows, times and counts, and never prompts or output. The names you give sessions are in P.A.T's settings.

- **Tokens** are what was sent to an agent outside the cache or written by it, with its subagents. A fork's log starts with a copy of earlier replies; those count once. Every request also sends the conversation so far again from a cache. That is often twenty times as much and says little about the work, so it's shown apart. When the cache expires, the conversation is sent in full, and that counts again.
- **API cost** is what the tokens would cost at the prices of [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) and [OpenAI](https://developers.openai.com/api/docs/pricing) as of 13 December 2026, worked out on your Mac. It includes what came from the cache. Models without a public price are named and left out. A `~` marks an estimate, for sessions whose log was deleted before P.A.T could read it in full.
- **Worked** is the time from your message to the end of the turn, without the time Claude Code waited for your answer. If subagents or a workflow work on after the turn, that counts too while the session is open in P.A.T. Codex doesn't report waiting, so there it's included.
- **Waiting** and **idle** count only while a Claude Code session is open in P.A.T.
- **Scripted runs** (`claude -p`, `codex exec`) count in the totals but aren't listed.

Sessions in a git worktree of the project count as the project's, unless you opened the worktree as a project of its own. Sessions started in a subfolder belong to that folder, not to the project above it.

## Credits

Terminal by [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) (MIT), updates by [Sparkle](https://sparkle-project.org) (MIT). [Figtree](https://github.com/erikdkennedy/figtree) font (OFL). Agent icons from [Lobe Icons](https://github.com/lobehub/lobe-icons) (MIT). Claude is a trademark of Anthropic and OpenAI of OpenAI; their logos only show which agent a session runs. The Pixelio name, logo letters, icons and robot belong to Pixelio.

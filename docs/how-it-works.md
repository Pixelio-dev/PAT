# How P.A.T works

## What the signs mean

| Where | Sign | Meaning |
|---|---|---|
| Project's corner, robot in the menu bar | Amber | An agent needs you |
| | Green | An agent is working, its subagents and workflows included, also a subagent that waits for a command it started |
| | Blue | Finished, and you haven't looked yet |
| Project's corner, session | Red | An error stopped the agent |
| Session | Green dash | A background task is running |
| | Green dash, "Scheduled" | Claude goes on by itself later |
| | Grey dash | The session has ended |
| Context | Coral | A good time to compact |
| | Red | The agent will soon compact by itself |
| Plan limits | Coral, red | 80% or 95% is used |
| Git row | Amber | Files that aren't committed |
| | Blue ↑, lavender ↓ | Commits to push, commits to pull |
| | Coral ! | Conflicts |
| Menu bar | Cup | A project keeps your Mac awake |
| | Infinity sign | The same, with a project on **Always**. That project's tile in the sidebar has it too |
| | Coral cup or sign | Also with the lid closed, although it runs on battery |
| Dock icon | Red badge | Number of sessions waiting for input or with unread results. macOS asks once whether P.A.T may show it |

In Day, small amber marks are darker to stand out against the light sidebar. The coffee cup opens Keep Awake. The branch icon opens Git. In the compact sidebar, a bell takes you to the next session waiting for you.

Two rising notes mean an agent needs you or an error stopped it, three falling notes that one has finished. A session that stopped stays red, and counts in the Dock and for ⌘J until you open it. Codex reports that it waits for you since October 2026; an older one shows only working or finished.

## Live status

P.A.T starts Claude Code with an extra settings file (`--settings`) whose [hooks](https://code.claude.com/docs/en/hooks) report to the app on a random local port. Your own settings are never edited. Codex tells its terminal whether it works, waits for you or is done ([OSC 7501](https://www.superlogical.com/rex/docs/build/program-status)), but not what it asks: **Answer Codex in P.A.T**, below, is for that. With an older Codex, P.A.T follows the spinner in the terminal title.

When Claude asks to run a command, read a file or open a web page, the sidebar card and the floating alert have **Deny** and **Allow once**. Claude asks in the terminal at the same time, and the first answer counts. P.A.T never answers by itself. It only offers the buttons when you can read all of the request there: for a long command, an edit, or a tool from a connector, you answer in the terminal. So you do for subagents, whose questions Claude Code shows only once P.A.T has passed them on, and to allow something for good.

When Claude asks a question with answers to pick from, they're on the card too, and **Answer something else** takes you to the terminal. Several questions at once, questions with more than one answer, and long ones you answer in the terminal.

When Claude's sandbox blocks a website, Claude asks about it after its reply, and P.A.T tells you. Nothing waits for that answer, so the amber goes once you open the session. With the sandbox on, P.A.T's hooks run as commands, as Claude would hold them back otherwise; P.A.T doesn't change what the sandbox allows. If you turn the sandbox on in a session that's open, start that session again.

### When you reach a usage limit

Claude waits in the open session and goes on by itself after the reset. P.A.T then says **Usage limit, goes on at** that time, and keeps your Mac awake with Keep Awake on Auto, as Claude would wait for Return after a longer sleep. Press Esc in the session to stop waiting. Claude doesn't wait if the reset is more than a day away, with Remote Control on, or if you turned off **Continue automatically at usage limit** in its `/config`; the session then says when the limit resets.

### Answer Codex in P.A.T

With **Settings → Answer Codex in P.A.T**, the card has **Deny** and **Allow once** for Codex too. It's off until you turn it on, and counts for sessions that start after that.

P.A.T then gives each new Codex session five [hooks](https://learn.chatgpt.com/docs/hooks), only for that launch and beside your own. Codex asks you once whether to trust them. Choose **Trust all and continue**, and Codex notes that in its `config.toml`; P.A.T never writes there. Without your trust, Codex works as before. If an update of P.A.T changes the hooks, Codex asks again.

Unlike Claude, Codex shows its own question only after P.A.T's. So P.A.T asks only while you are somewhere else. When you open the session, the question goes back to the terminal, with all of Codex's choices. For everything that the card couldn't show in full, Codex asks in the terminal right away: access to a server, edits, long commands, tools from a connector, or a command in another folder.

The hooks also tell about Codex's subagents and about compacting. A session whose subagents work on after the reply counts as working until the last one is done.

### When others can see your screen

Turn off **Settings → Show commands**. Alerts and the robot menu then only say that an agent asks for permission or has a question, without the command, file, web address or answers, and you answer in P.A.T. The names of projects and sessions still show.

### What P.A.T reads

Not everything sends an event: stopping a compaction with Esc doesn't, and with `disableAllHooks` in your settings nothing does. So P.A.T also reads the small file that Claude Code keeps for each running session (`~/.claude/sessions`), the same as `claude agents --json` prints, and listens to what Claude tells the terminal. Both say only whether Claude works, waits for you or is idle, so without hooks you don't see what it asks or which agents run. If there's none of that, the session says **Status unknown** with a hollow square. You get no alerts from it then, and P.A.T keeps your Mac awake to be safe.

Plan limits come from the agents too; P.A.T never reads your login or asks a server. Codex writes them in its logs. Claude Code tells them only to its [status line](https://code.claude.com/docs/en/statusline), after the first reply and only with a subscription, so P.A.T sets one that passes them on. If you have your own status line, it runs as before; a change to it shows in new tabs.

Context use comes from the session log each agent keeps on your Mac. P.A.T only reads it, and to know where each agent compacts, also its settings files and environment variables. A size set with `--autocompact` isn't seen.

When the context turns coral is up to you, in Settings. Standard is 60% of the point where the agent compacts, or 400K tokens on Claude if that comes first. Earlier is 40% or 250K, Later 80% or 600K. Red always starts at 90%.

With `/loop`, or when Claude sets itself a time to go on, the session says **Scheduled** and when. That works only while the session is open and your Mac is awake, and a schedule alone doesn't keep it awake. After a restart of P.A.T, open the session so that Claude takes up its schedule again; P.A.T shows it after the next turn.

If the branch has an open pull request, the session shows its number and whether it's approved. Claude Code looks that up with the login of GitHub's `gh` command; P.A.T doesn't ask GitHub.

## Other ways to start Claude and Codex

The arrow beside the Claude or Codex button, and the **File** menu, have more:

- **Claude in a worktree**: Claude makes a checkout of its own in `.claude/worktrees`, so its edits don't mix with yours or another session's. It starts from the main branch on the remote, without what you haven't pushed, unless `worktree.baseRef` in Claude's settings is `head`. P.A.T never deletes a worktree. Type `/exit`, and Claude removes it or asks what to do with your changes.
- **Codex in a worktree**: Codex keeps its checkouts in `~/.codex/worktrees`. They start from your last commit, without what isn't committed, and have no branch. When you use **Ask Codex to commit** there, P.A.T's request asks for a branch too. The worktree stays on your Mac when you close the session, and a session you open again goes on in it. Before your first message Codex doesn't say which worktree it made, so a session that P.A.T restarts by then gets a new one.
- **Claude with Remote Control**: you can go on with the session on your phone or at [claude.ai/code](https://claude.ai/code). It needs a Claude subscription. For a session that's open, right-click it and choose **Turn On Remote Control…**, then press Return. The sidebar shows that it's on, and P.A.T keeps your Mac awake meanwhile. After a restart of P.A.T it's off until you turn it on again.
- **A copy** of the conversation, also with a right-click: try something else from there, while the first one stays as it is. Both work on the same files.

## Claude's background

Claude Code can run sessions without a terminal, for example after `/background`. P.A.T lists those of a project under **Background**, below its sessions. Click one to open it; close its tab, and it goes on. Point at it and click the **×** to end it, as on a tab. If it still works, P.A.T asks first. Its conversation stays in the project's overview. Nothing in this list sends alerts.

Claude puts a session to sleep when it has waited for you for about an hour. It stays in the list as **Asleep**, with the day it was last active, and wakes up when you open it. One that you closed is back in the list if it runs again.

## Sessions that come back

P.A.T always opens on the Start page. **Continue** there takes you back to the project and session you used last. Each session starts when you first open it, Claude and Codex with their conversation. A terminal starts as a new shell, and work that was running has stopped. Web pages you had open don't come back. If a project's folder is gone, its sessions say so and don't start.

A session you sent to Claude Code's background keeps running when P.A.T quits. P.A.T then opens it with `claude attach`, as `claude --resume` refuses it. It goes on when you close its tab. Its status comes from Claude Code's own file, so **Deny** and **Allow once** aren't there and you answer in the terminal.

P.A.T remembers the names you give sessions, and changes nothing in Claude or Codex.

## Keep Awake

Select a project and click **Keep Awake** under Overview, or choose **View → Keep Awake**. It's on for every project, in Auto. Turn it off for each folder where you don't want it. P.A.T remembers your choices on this Mac until you remove the project.

- **Auto** keeps your Mac awake during Claude and Codex turns. Claude subagents and workflows count, even after the main reply, and so do Codex's with **Answer Codex in P.A.T**. Remote Control counts as long as it's on. A running command counts too, in a terminal or in a shell that Claude left running. Turn off **Running commands count too** where a server runs all day. Waiting for your input alone, an empty prompt and passive monitors don't count, nor does a command you sent to the background with `&`. An older Codex that doesn't report its status may also count startup and waiting.
- **After agents finish**, Auto gives you five minutes for another prompt. Pick Off, 1, 2, 5, 10 or 15 minutes. **End wait** skips the rest. A new turn cancels the countdown.
- **Always** stays on until you change modes or quit P.A.T. **Timer** runs for 30 minutes to 8 hours, even without an agent. Stopping the timer or letting it expire returns to Auto. After relaunch, enabled projects start in Auto.
- **Keep display on** applies only while that project keeps your Mac awake.
- **Stay awake with the lid closed** is on too, but only while your Mac is plugged in. Close the lid while an agent works, and your Mac sleeps once the last project is done, or when you unplug it. A command alone doesn't count then; for a long build, choose Always or Timer. It needs no admin password.
- **Also on battery** is off, so closing the lid on battery puts your Mac to sleep. Turn it on for a project whose agents should go on. Your Mac then uses its battery and can get warm in a bag. While that can happen, the cup or infinity sign in the menu bar is coral, and **Let It Sleep with the Lid Closed** in the robot menu turns it off. When you open the lid again, the robot tells you how long your Mac stayed awake and how much battery it used, unless it was less than a minute. macOS still sleeps when the battery is nearly empty or the Mac gets too hot. If P.A.T quits or crashes, closing the lid works as usual again.

The banner and the robot menu show which projects are keeping the Mac awake, including projects in the background. Disabling one leaves the others alone. When the last request ends or you quit, P.A.T releases its sleep assertion. Other apps can still keep your Mac awake.

## Updates

P.A.T looks for a new version when it opens and every six hours, but downloads nothing by itself. If it can't reach GitHub, it tries again after five minutes. A red **Update** button beside the name shows that one is out, and **Help → What's New in P.A.T** what it brings. The robot tells you too, once no agent works or needs you, and once more three days later. **Update** looks again, so you always get the newest version, downloads it and restarts P.A.T: your sessions come back, but running commands stop. With **Settings → Look for updates** off, only **Check for Updates…** in the P.A.T menu looks.

## Git and disk space

P.A.T runs `git` to look, never to change your files, branches or commits. It knows about the remote what git learned last; only **Check now** runs `git fetch`. Folders inside a repository that aren't its top folder show no Git row. Without Apple's command line tools you see only the branch.

The Git row counts files and commits on the branch in the project's folder, and on a line below it, those in all worktrees together. The Git page starts with the project's branch too. **Worktrees** below it has every other folder of the repository, those with open work or a session first, also when everything there is committed. Only a worktree you opened as a project of its own is missing: it has its own Git page. Click **Not committed** to see the files. **Other branches** at the bottom has the branches on your Mac that no folder has checked out, those with commits you haven't pushed first. Branches that are only on the remote aren't listed, and the Git row doesn't count any of these.

With Claude or Codex as your default terminal, the Git page can put "commit this" in that agent's prompt. You decide when to send it.

**Review with Codex** puts `/review` in the prompt of a Codex session on that branch, or starts one in the project. Press Return, and Codex asks what to review: what isn't committed, one commit, or everything since another branch.

P.A.T only shows which folders take the space, and deletes nothing.

## Activity

The **Activity** row at the bottom of the sidebar shows how busy your whole Mac is: the share of all its processor cores in use, then the memory in use, as Activity Monitor counts it. Point at it to see the GPU too. The CPU number turns coral once your Mac has been more than 80% busy for 30 seconds. The memory number turns coral, then red, when macOS reports memory pressure.

Click it, or choose **View → Activity**, for CPU, memory and GPU over the last ten minutes and what each project uses. A project counts everything its tabs started, and what those started in turn. Open a project to see each process, its tab and how long it has run. **Left running** marks a process that an agent started and that still runs after the agent finished, such as a dev server. Apps you opened yourself, Docker containers and the Simulator count under **Other apps and macOS**. CPU is a share of the whole Mac, so the rows add up to the number at the top.

P.A.T only shows these numbers and never stops a process. It reads every process only while the page is open; otherwise just the whole Mac, every two seconds. The GPU of each process comes from figures the graphics driver keeps. If a macOS update removes them, projects show 0% GPU.

## How usage is counted

Tokens and working time come from the same logs, so sessions from before you had P.A.T count too, as far back as the logs go. The agents delete old logs; P.A.T keeps what it added up in `~/Library/Application Support/PAT/history`, one file per project with the titles of sessions, the names of their agents and workflows, times and counts, and never prompts or output. The names you give sessions are in P.A.T's settings.

- **Tokens** are what was sent to an agent outside the cache or written by it, with its subagents. A fork's log starts with a copy of earlier replies; those count once. Every request also sends the conversation so far again from a cache. That is often twenty times as much and says little about the work, so it's shown apart. When the cache expires, the conversation is sent in full, and that counts again.
- **API cost** is what the tokens would cost at the prices of [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) and [OpenAI](https://developers.openai.com/api/docs/pricing) as of 18 December 2026, worked out on your Mac. It includes what came from the cache. Models without a public price are named and left out. A `~` marks an estimate, for sessions whose log was deleted before P.A.T could read it in full.
- **Worked** is the time from your message to the end of the turn, without the time Claude Code waited for your answer. If subagents or a workflow work on after the turn, that counts too while the session is open in P.A.T. For Codex, waiting is included, as its logs don't tell it apart.
- **Waiting** and **idle** count only while a Claude Code session is open in P.A.T.
- **Scripted runs** (`claude -p`, `codex exec`) count in the totals but aren't listed.

Sessions in a git worktree of the project count as the project's, unless you opened the worktree as a project of its own. So do sessions started in a subfolder, such as `codex exec` runs in `art/icons`, unless that subfolder is a project in P.A.T too.

**Home → Overview** adds up every project you ever opened in P.A.T. A project you removed stays there, marked **Not in P.A.T**, and goes on counting sessions you run in it without P.A.T; **Add** opens it again with its history. A deleted folder is marked **Folder gone** and still counts. Right-click a project that isn't in P.A.T and choose **Forget** to delete what P.A.T added up for it; the agents' own logs stay. Folders you never opened in P.A.T aren't counted.

## Agent news

**Home → Agent news** shows what's new in Claude Code and Codex. P.A.T reads their public release notes on GitHub when it opens and every six hours, and sends nothing about you or your projects. New versions show up by themselves; you don't have to update P.A.T for them.

A version can have a hundred changes, so the page shows up to four you can try right away, in the words of Anthropic and OpenAI. New models come first. Fixes, settings and what's only for companies, scripts or other systems are under **All changes**, and a version without new features is left out. The number on the row counts what came since you last looked. P.A.T never alerts you about it.

**Not on this Mac yet** marks a version newer than yours. P.A.T doesn't update the agents; they do that themselves. An agent you haven't installed isn't shown.

With **Settings → Agent news** off, P.A.T doesn't ask GitHub for news, and the page leaves Home.

## Reports and privacy

The **?** above Settings opens this guide in P.A.T, with everything below.

**Help → Report a Bug** and **Request a Feature** open a page in P.A.T. What you write goes privately to Pixelio when you click **Send**, and not before. You don't need a GitHub account. The page shows the details it adds about P.A.T and your Mac: versions, memory, numbers of projects and sessions, and a few settings, but no project names, folders or terminal text. You can change them or leave them out. If sending fails, your text stays and you can copy it. **Help → Copy Diagnostics** copies the same details.

By itself, P.A.T contacts only GitHub, for updates and for agent news. **Settings → Privacy** turns off either one, and shows where P.A.T keeps its data. **Help → Privacy and Licenses** has the privacy policy, the license and the notices for the software P.A.T contains, also offline.

## Themes

Choose one in **Settings → Theme** or in the **View** menu. Pixelio Night is the default. Warm Night, Deep Night and Day are also available.

From 15 December to 10 January, Pixelio Night has winter decorations: a snowy scene in the right sidebar, and snow and a Santa hat on the window. The scene leaves when a session's details need its space. The snow and the hat leave when there's no room around the window. Turn it all off with **Settings → Winter decorations**.

The robot appears in all four themes. **Settings → Robot alerts** switches between the floating robot card and standard Mac notifications.

## Shortcuts

**Help → Keyboard Shortcuts** lists them all.

| Keys | Action |
|---|---|
| ⌘J | Go to the next session that needs you, and after those to the next one that finished |
| ⌘T / ⇧⌘T / ⌥⌘T | New Claude / Codex / terminal |
| ⌘F | Find text in the terminal. Return goes to the next match, ⇧Return to the one before |
| ⌘G | Next match, also without the bar |
| ⌘1 to ⌘9 | Switch tabs |
| ⌘W | Close the tab, or the page you clicked in last |
| ⌘O | Open a folder |
| ⌘, | Settings |
| ⌘+ / ⌘− | Bigger or smaller terminal text |
| ⌘0 | Project overview |
| ⇧⌘G | Git: what isn't committed or pushed |
| ⌘B | Show the sessions as icons, or with their names |
| ⌥⌘B | Show or hide the session's time and tokens |

Double-click empty space in the tab bar to open a new tab. Click a web link to open it beside the terminal, or ⌘-click it for your browser. The bar above the page shows its address: click it to type another one. If a page wants to open another app, P.A.T asks you first. Files open with ⌘-click, also when the path goes over more than one line, or when Codex shows only a file's name.

Text files open beside the terminal too: Markdown with its formatting, code and other text with line numbers, at the line the link names. Reload reads the file again, and the button with the arrow opens it in its own app. P.A.T only shows these files; you can't edit them there, nothing in them runs, and pictures from the web stay links. Web pages, tables such as CSV, and files over 2 MB open in their own app. With **Settings → Open links → In the browser**, all files do.

⌘F searches what the terminal has kept, also above what you see. Codex, and Claude Code in its fullscreen mode, fill the whole screen and scroll by themselves, so there it finds only what is on the screen now; the bar then says **Find on this screen**.

The scroll bar beside the terminal shows where you are in what it has kept. Drag it, or click where you want to go. Programs that fill the whole screen don't tell how long their text is, so there is no bar in Codex or in Claude Code's fullscreen mode.

The left Option key sends shortcuts to the agent. The right one types the symbols your keyboard has on it, such as `@`, `|` or `[`.

## Credits

All licenses are under **Help → Privacy and Licenses**.

Terminal by [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) (MIT), updates by [Sparkle](https://sparkle-project.org) (MIT). [Figtree](https://github.com/erikdkennedy/figtree) font (OFL). Agent icons from [Lobe Icons](https://github.com/lobehub/lobe-icons) (MIT). Claude is a trademark of Anthropic and OpenAI of OpenAI; their logos only show which agent a session runs. The Pixelio name, logo letters, icons and robot belong to Pixelio.

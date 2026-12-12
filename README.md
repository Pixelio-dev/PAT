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
  <img src="docs/screenshot.png" alt="P.A.T running two Claude Code sessions in one project while its robot points to another project that needs an answer">
</p>

## What it does

- **Projects on the left**, each as a pixel letter. A coloured corner shows when one needs you, is working or has finished.
- **Live sessions.** Each Claude Code session lists its subagents, background shells and monitors, with a timer for each.
- **"Needs you".** When an agent in another project waits for an answer, the Pixelio robot points to it. While you're in another app, it drops down from the menu bar to tell you, and a click takes you there. Prefer standard Mac notifications? Turn off **Robot Alerts** in the menu bar menu.
- **In the menu bar too.** The icon's cursor turns amber, with a count, when something needs you. Its menu takes you to any session.
- **The real tools.** It runs the `claude` and `codex` you already have, in a real terminal, with your own login and settings.
- **Easy on the eyes.** Soft Night by default, or Warm Night from the View menu.

Codex sessions show only working or finished for now.

<p align="center">
  <img src="docs/robot.png" width="452" alt="The robot pointing to a card that says: Needs you, Old map PNG cleanup, Atlas: allow Bash to delete three files?">
</p>

## Install

1. [Download P.A.T](https://github.com/Pixelio-dev/PAT/releases/latest/download/PAT.dmg), open it and drag `pat` to Applications.
2. Install [Claude Code](https://code.claude.com/docs) or [Codex](https://github.com/openai/codex) if you haven't yet. P.A.T runs the one you have.

Updates download in the background and install when you quit, so they never interrupt a session. To update sooner, choose **P.A.T → Check for Updates…**.

## Shortcuts

| Keys | Action |
|---|---|
| ⌘T / ⇧⌘T / ⌥⌘T | New Claude / Codex / terminal |
| ⌘1 to ⌘9 | Switch tabs |
| ⌘W | Close the tab |
| ⌘O | Open a folder |
| ⌘B | Show or hide the session list |

## How live status works

P.A.T starts Claude Code with an extra settings file (`--settings`) whose [hooks](https://code.claude.com/docs/en/hooks) report to the app on a random local port. Your own settings are never edited, and P.A.T only listens: permission prompts stay in Claude Code. Codex's status comes from the spinner in its terminal title.

## Credits

Terminal by [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) (MIT), updates by [Sparkle](https://sparkle-project.org) (MIT). [Figtree](https://github.com/erikdkennedy/figtree) font (OFL). Agent icons from [Lobe Icons](https://github.com/lobehub/lobe-icons) (MIT). Claude is a trademark of Anthropic and OpenAI of OpenAI; their logos only show which agent a session runs. The Pixelio name, logo letters, icons and robot belong to Pixelio.

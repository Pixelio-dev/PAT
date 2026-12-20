# Questions and answers

## Is it free?

Yes, also at work. There's no trial, no subscription and no account. You pay only Anthropic and OpenAI for Claude Code and Codex, as you do now. If we ever offer paid features, a version you got for free stays free.

## Is it open source?

No. P.A.T is free, but its code isn't public. The [privacy policy](PRIVACY.md) says what it reads, where it stores its data and what it sends.

## What does it send?

By itself, P.A.T contacts only GitHub: for updates, and for the release notes of Claude Code and Codex. **Settings → Privacy** turns off either one. There are no analytics. We get something from you only if you write a report and click **Send**.

Claude Code, Codex and the web pages you open use the network themselves, as they do without P.A.T.

## Does it read my conversations?

On your Mac, yes: it reads the session logs of Claude Code and Codex to count tokens and time and to find titles. It keeps titles, models, times, counts and the names of agents, and never prompts, replies or output.

## Do I need an API key?

No. P.A.T runs the `claude` and `codex` on your Mac, with the login they already have. It never reads that login.

## Does it use extra tokens?

No. P.A.T doesn't ask any model for anything.

## Does it change my Claude Code or Codex settings?

No. It starts Claude Code with an extra settings file for that session and leaves yours alone. Your own status line keeps working. If you turn on **Settings → Answer Codex in P.A.T**, Codex asks whether you trust P.A.T's hooks and writes your yes in its own settings.

## Can it approve something without me?

No. **Allow once** and **Deny** are your clicks. If P.A.T can't show you the whole request, you answer in the terminal.

## Why am I not alerted when Codex has a question?

Update Codex: since October 2026 it tells P.A.T when it waits for you. To allow or deny its commands on the robot's card, turn on **Settings → Answer Codex in P.A.T**.

## Why does a session show no status?

Start the agent with **⌘T** (Claude) or **⇧⌘T** (Codex). P.A.T can't follow one that you start by typing `claude` or `codex` in a plain terminal tab. **Status unknown** means that Claude Code sent nothing, for example because `disableAllHooks` is on in your settings.

## Are the costs what I'll pay?

No. They show what your tokens would cost at the public API prices. With a subscription you pay its price. [How usage is counted](docs/how-it-works.md#how-usage-is-counted)

## Which Macs does it run on?

Macs with Apple silicon or Intel, with macOS 14 Sonoma or later. There's no version for Windows or Linux.

## Why does macOS ask about folders or the microphone?

macOS holds P.A.T responsible for the programs that run in it. If an agent opens your Documents folder, the question names P.A.T. P.A.T itself doesn't use the microphone.

## What happens to my sessions when P.A.T updates?

They come back, Claude and Codex with their conversation. Commands that were running stop. P.A.T installs an update only when you click **Update**.

## How do I remove it?

Quit P.A.T and delete the app. To delete its data too, remove the files listed under "What P.A.T stores" in the [privacy policy](PRIVACY.md). Your projects and the agents' own files stay.

## Is it made by Anthropic or OpenAI?

No. P.A.T is made by [Pixelio](https://pixelio.dev), which is independent of both.

---

Something else? See [Support](SUPPORT.md).

# P.A.T Privacy Policy

Last updated: 20 December 2026. Applies from P.A.T 0.17.0.

P.A.T (Pixelio Agentic Terminal) is made by Pixelio FZC. In short:

- P.A.T has no accounts, no ads, no analytics and no tracking.
- Your projects, prompts, conversations and terminal output are not sent to us.
- By itself, P.A.T contacts only GitHub: to look for updates and for news about Claude Code and Codex. You can turn both off.
- We receive something from you only if you write a report and click **Send**.

Claude Code, Codex, the commands you run and the web pages you open use the network themselves. See "What other programs send".

## What P.A.T reads on your Mac

To show status, context, usage and costs, P.A.T reads:

- **Claude Code's files**, normally in `~/.claude`: session logs, the files about running sessions, and settings. It also reads `~/.claude.json` for the list of folders Claude Code was used in.
- **Codex's files**, normally in `~/.codex`: session logs, `config.toml` and the list of models.
- **Agent settings of your projects and your company**, such as `.claude/settings.json`, `.codex/config.toml` and managed settings.
- **Your projects**: Git status, branches and changes through your Mac's `git`, the sizes of folders, and whether files exist that a link in the terminal points to.
- **Running processes**: CPU, memory, GPU and working folder, to show what each project uses, and the command line of processes, to find its own. From the variables an agent runs with, it keeps only those that decide where the agent's files are and when it compacts.

Session logs contain your conversations. P.A.T reads them on your Mac to count tokens, time and tools and to find the title and the context size. It doesn't copy the conversations anywhere.

P.A.T doesn't read your Claude or OpenAI login. The agents sign in by themselves. Plan limits come from what Claude Code gives its status line and from Codex's logs.

## What P.A.T stores

Everything is in your user account on this Mac:

| What | Where |
|---|---|
| Usage history: for each session its title, model, times, token counts, numbers of tools used, the names of its agents and workflows, and where its log is. No prompts, replies or command output | `~/Library/Application Support/PAT/history` |
| Public release notes of Claude Code and Codex | `~/Library/Application Support/PAT/agent-news.json` |
| The local address and the small files that connect Claude Code and Codex with P.A.T. If you have your own status line command, a copy of it | `~/Library/Application Support/PAT/hooks` |
| Settings, the folders of your projects, also of those you removed until you choose **Forget**, the sessions that were open with their titles, the names you gave sessions, the last plan limits | `~/Library/Preferences/app.pat.mac.plist` |
| Cookies and data of web pages you open in P.A.T, as in any browser | `~/Library/WebKit/app.pat.mac`, `~/Library/HTTPStorages/app.pat.mac*`, `~/Library/Caches/app.pat.mac` |

P.A.T also writes short error messages to the log of macOS, without the names of your projects. They stay on your Mac unless you share them.

## The connection with Claude Code

P.A.T starts Claude Code with an extra settings file, so that Claude Code reports to P.A.T what it does. Your own settings aren't changed. These reports can contain prompts, commands and their output. They go only to an address on your Mac that other devices can't reach and that is protected with a secret token. P.A.T uses them to show the status and doesn't store their content, except titles and numbers as listed above.

P.A.T never answers a permission request by itself.

## What P.A.T sends

| When | To | What |
|---|---|---|
| When it opens and every six hours, or five minutes after a check that failed, unless you turn it off | GitHub (`github.com`) | A request for the newest version of P.A.T. If you click **Update**, the download |
| When it opens and every six hours, unless you turn it off | GitHub (`api.github.com`) | A request for the public release notes of Claude Code and Codex |
| When you click **Install** for an agent | Anthropic (`claude.ai`) or OpenAI (`chatgpt.com`) | Their official installer is downloaded and run |
| When you click **Check now** on the Git page | The Git servers of that project | `git fetch` |
| When you click **Send** on a report | Pixelio, see below | What the page shows you |

As with every connection, the server sees your IP address and technical details such as the version of the app. GitHub, Anthropic and OpenAI handle these under their own privacy policies.

## Reports you send

If you report a bug or request a feature, we receive your text, the details about P.A.T and your Mac if you leave them in, and your email address if you enter one. You see all of it before you send it, and you can change or remove the details. They list versions, the kind of Mac, its memory, numbers of projects and sessions, and a few settings, but no project names, folders, prompts or terminal output. Please don't put passwords, keys or private code in your text.

The report goes through a server at Vercel and is stored in a private GitHub repository that only Pixelio can open. We use it to fix and improve P.A.T, and your email address only to answer you. The server also sees your IP address. It uses it only to stop floods of reports and doesn't add it to your report. Vercel may keep it for a short time in its technical logs.

We delete reports within one year after we receive them, or earlier if you ask us. The same goes for emails you send us about P.A.T. We don't sell any of this, use it for advertising, or make automated decisions about you with it.

## Legal basis, transfers and your rights

Pixelio FZC is responsible for the personal data in reports and emails. Where the law asks for a legal basis, such as the GDPR in the EU and the UK, ours is our legitimate interest in fixing and improving P.A.T, answering you and protecting our server from abuse. You don't have to send us anything, and P.A.T works the same without it.

We are in the United Arab Emirates, and Vercel and GitHub process data for us in the United States and other countries. These may protect personal data differently from your country. Where the law asks for safeguards, we rely on those in our providers' data protection terms, such as the standard contractual clauses of the EU.

Depending on where you live, you can ask us for a copy of your data, to correct or delete it, to limit how we use it, or to give it to you in a common format. You can also object to our use of it. Write to support@pixelio.dev. We answer within one month. If you didn't leave your email address in a report, tell us its title and about when you sent it, so we can find it. You can also complain to the data protection authority where you live.

Apart from the reports you send, nothing that P.A.T keeps on your Mac reaches us. You can look at it and delete it yourself, as described below.

## What other programs send

P.A.T starts your own installed Claude Code, Codex and shell. What they send, and to whom, is up to them and their providers. Prompts and code that you give Claude Code go to Anthropic or the provider you set up there, and those you give Codex go to OpenAI or the provider you set up there. Web pages you open in P.A.T can use cookies and contact other servers, as in a browser.

## Permissions

P.A.T asks for notifications when it first has something to show. macOS may also ask whether P.A.T may open a folder, use the microphone or control another app, because it holds P.A.T responsible for programs that run in it. P.A.T itself doesn't use the microphone.

## Deleting your data

To delete the usage history of one project, remove the project from P.A.T, then right-click it in **Home → Overview** and choose **Forget**. The agents' own logs stay.

To delete everything, quit P.A.T, delete the app and the files listed under "What P.A.T stores". Your projects and the files of Claude Code and Codex aren't affected. The agents delete old logs, so usage history you delete can't always be rebuilt.

## Changes

If this policy changes, we publish the new version with the release it applies to and mention it in the release notes.

## Contact

Pixelio FZC, Business Centre, Sharjah Publishing City Free Zone, Sharjah, United Arab Emirates
support@pixelio.dev

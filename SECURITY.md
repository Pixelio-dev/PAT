# Security

## Report a problem

Write to support@pixelio.dev with "Security" in the subject. Please don't open a public issue.

Tell us your version of P.A.T and macOS, what an attacker could do, and the steps to show it. Leave out real passwords, keys and other people's data.

We'll tell you that we got it, and when a fix is out. Please give us time to release the fix before you publish details. If you like, we'll name you in the release notes.

## Which versions get fixes

Only the [latest one](https://github.com/Pixelio-dev/PAT/releases/latest). **Check for Updates…** in the P.A.T menu gets it.

## How P.A.T is protected

- Every release is signed and notarized by Apple.
- Updates come from this repository. P.A.T checks their signature before it installs them.
- Claude Code reports to P.A.T at an address that only your Mac can reach, protected with a secret token.
- P.A.T never answers a permission request by itself, and never reads your Claude or OpenAI login.

Agents and commands in P.A.T can do what your user account can do, as in any terminal. What an agent may do without asking is up to its own settings.

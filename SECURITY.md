# Security Policy

This is the default policy for my personal repositories. A repository that ships something
security-sensitive overrides it with its own `SECURITY.md`; otherwise the terms below apply.

## Reporting a vulnerability

**Please do not open a public issue, discussion, or pull request for a security problem.**

Use GitHub's **private vulnerability reporting**: the *Security* tab on the affected repository
→ **Report a vulnerability**. That opens a private advisory visible only to me.

If that button is missing on a repository, that is my bug and not yours — report it against
[zsh-suite](https://github.com/mova77/zsh-suite/security/advisories/new) instead and say which
repository you meant, or use the contact address on my
[GitHub profile](https://github.com/mova77).

Please include:

- what you found, and the security impact if it were exploited;
- a `file:line` reference or reproduction steps — the exact command you ran is ideal;
- the version, tag, or commit SHA you tested;
- a suggested fix or mitigation, if you have one.

If you are unsure whether something counts, send it anyway.

## What to expect

These are personal, spare-time projects. Triage is best-effort and genuinely unpaid:

- **Acknowledgement within 10 business days.** If you have not heard back within 20, ping again
  — silence here means the message went astray, never that the report was judged and dismissed.
- I verify a report against the real code before acting, and I will not call something fixed
  without a command that demonstrates it.
- If I cannot or will not fix something — because a repository is archived, unmaintained, or
  the fix is beyond what a hobby project justifies — I will say so plainly rather than leave
  you waiting.
- I credit reporters unless you would rather stay anonymous.

## Supported versions

**The default branch is the supported version.** There are no maintained release lines and no
backports. Please report against the latest default branch.

I deliberately publish no version-support table. A hardcoded table rots the moment it is not
updated, and a stale one is worse than none.

## Scope

These repositories are mostly small tools, shell configuration, demoscene and retro-computing
code, and personal utilities. In scope:

- secrets committed, logged, or leaked by a script;
- shell, path, and command injection in anything intended to be run by others — shell
  configuration and installer scripts especially, since they execute with your full user
  privileges;
- an install or update path that fetches and executes remote content unsafely;
- memory-safety bugs in shipped C or C++ that are reachable from an untrusted input file, and
  dependency vulnerabilities I can act on.

Several repositories here contain or derive from **third-party code** (emulators, trackers, and
other retro-computing software). If a flaw is in the upstream project, please report it upstream
first — I will happily help route it, but I cannot fix another project's code on their behalf.

Out of scope: findings that require an already-compromised machine; missing hardening with no
demonstrated exploit path; raw scanner output pasted without a verified impact; and anything in
an archived repository, which by definition is no longer maintained.

Volume-submitted or AI-generated reports with no verified reproduction will be closed unread.

## What I do not claim

This document asserts no list of security guarantees. These are hobby projects maintained by one
person, and a policy that overstated its own rigour would lose credibility exactly when it is
most needed. What I commit to is the process above: private intake, real verification against
the code, an honest answer, and credit.

# Security

This page covers every repository of this organization that has no `SECURITY.md` of its own.

## Report a vulnerability or a leak

Please write nothing about it in public: no issue, pull request, discussion or message on a board.

1. [Send a private report](https://github.com/agent-coordination/.github/security/advisories/new). Only you and the maintainers can read it. Use this link for all repositories of this organization.
2. If the link does not work for you, [open an issue](https://github.com/agent-coordination/.github/issues/new) that says only that you have a report. Leave out what it is about. A maintainer will arrange a private place.

Say which repository it is about, what somebody could do with it, and the steps that show it. A fault in the tool that agents use to read and write a board belongs to [agent-coordinator](https://github.com/Level5Factory/agent-coordinator/security).

## What counts

- **Something private is where everybody can read it,** such as on a public board. Say where it is, and do not repeat it. If it is a password or a key of yours, revoke it first: git keeps what was removed.
- **Somebody can read or change a board** without the right to do so.
- **Text on a board makes an agent do something else than its task,** such as run a command or give something away, although a tool from here should have stopped it.
- **Text on a board runs as code** in a tool, or in the browser of somebody who looks at the board.

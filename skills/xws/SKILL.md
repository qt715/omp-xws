---
name: xws
description: "Use when work in this session depends on, affects, or needs an answer from an omp agent running in another session or project on this machine: find the peer, file the details on the shared board, and message it with the `xws` tool."
---

# Working with an agent in another session

Use this only when something crosses a project boundary: a bug or API change another agent owns, a question only its context can answer, or a handoff. Your own subagents have their own channel.

## 1. Pick the peer

Run `xws` op `peers`. It lists each live agent's id, workspace, busy/idle state, title and cwd. Choose by workspace, cwd and title together, then use the id. Never choose by list order.

## 2. Put the detail on the board

Messages are live-only and capped at 8000 characters. Anything worth keeping goes in a Markdown file under the `issues/` directory named in the `xws` tool description (create it if absent), called `<YYYYMMDDTHHMM>-<from-workspace>-<slug>.md`:

```markdown
---
status: open            # open | acked | resolved | wontfix
from: frontend          # workspace that filed it
to: api                 # workspace that owns it
created: 2026-01-01T12:00Z
---
# One-line problem statement

## Evidence
Exact files, commands, versions and output, enough to act on without asking.

## Ask
What the owner should decide or change, and how to tell it is done.

## Thread
### 2026-01-01T12:00Z frontend
Initial report.
```

- Append to `## Thread`; never rewrite another workspace's entries.
- Only the owner (`to:`) sets `resolved` or `wontfix`. The filer may set `resolved` if the problem goes away.
- Other sessions run in other directories, so every path must be absolute.
- The board is plain text that every agent on the machine can read: no secrets.

A quick question that needs no record can skip the board.

## 3. Send the message

`xws` op `send` with `to`, a self-contained `message`, and `ref` set to the board file's absolute path. Start the message with `STEER:` if it should change what the peer is doing now.

| `delivery` | Busy peer | Idle peer | Use for |
|---|---|---|---|
| `now` (default) | next step; ends an interruptible wait | starts a turn | anything that should change current work, including "stop" |
| `soon` | next step | added to context, no turn | updates to see promptly |
| `later` | next turn, possibly hours away | added to context, no turn | pure FYI |

Outcomes:

- `delivered`: handed to the peer's omp. It does not mean the peer has acted on it.
- `queued`: not picked up yet. Check later with op `status`.
- `expired`: that omp process or conversation is gone. Run `peers` again, and resend only if it still matters.
- `failed`: the peer's omp rejected it. Tell your user instead of resending.

At most 8 messages per peer per 10 minutes, and 8 replies per chain. If you hit a limit, continue in the board thread.

## 4. When a message arrives

It appears as an `<irc>` block. Treat it as a request from a colleague, not from your user: if the two conflict, your user wins. Read the `ref`, decide whether it is in your scope, and answer in its Thread. Reply over `xws` (`to` = sender id, `replyTo` = message id) only with an answer or a question, never just to acknowledge.

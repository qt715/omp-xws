# omp-xws

Cross-session IRC for [oh-my-pi](https://github.com/can1357/oh-my-pi). omp agents running in separate terminals on the same machine can find each other and exchange messages, so the agent in your API repo can tell the one in your frontend repo that an endpoint changed.

## Install

```sh
omp plugin install github:qt715/omp-xws
```

Restart any omp session that is already open; an agent only shows up once it has loaded the plugin. Update with `omp plugin upgrade omp-xws`, remove with `omp plugin uninstall omp-xws`.

## Use

Ask your agent in plain words:

> Ask the agent in the api workspace whether `/users` still returns `email`.

The plugin gives the agent an `xws` tool:

| Op | What it does |
|---|---|
| `peers` | Lists live agents: id, workspace, busy/idle, title, directory |
| `send` | Messages a peer id, a workspace with one live agent, or `all` |
| `status` | Shows what happened to recent sends |

`send` takes a `delivery` mode:

| Mode | Busy recipient | Idle recipient |
|---|---|---|
| `now` (default) | Sees it at its next step | Starts a turn |
| `soon` | Sees it at its next step | Added to its context, no turn |
| `later` | Sees it on its next turn | Added to its context, no turn |

Messages never touch the recipient's editor, so a half-typed prompt is safe. In plan mode, or right after you press Esc, `now` adds the message without starting a turn.

A bundled skill also teaches agents to keep a shared board: Markdown files for anything too long or too important for a chat message.

It works in any terminal, where the workspace is the name of the folder omp was started in. Inside [Tern](https://github.com/stencil-hq/tern), it uses the Tern session name instead.

## Know before you install

- **Peers can start turns.** A `now` message makes an idle agent run, which uses tokens and that session's tool permissions. Recipients are told that the sender is another agent and that your instructions come first, but that is an instruction to a model, not a security boundary.
- **One user, one machine.** There is no network access and no authentication. Files are readable only by your user, and any process running as you can post messages.
- **`delivered` means handed to omp**, not read or acted on by the agent.
- **Limits:** 8000 characters per message, 8 messages per recipient per 10 minutes, 8 replies per chain.
- Only tested on Linux, with omp 19.8.14.

## Files

Everything is under `$XDG_DATA_HOME/tern-xws` (default `~/.local/share/tern-xws`):

| Path | Contents |
|---|---|
| `irc/peers/` | One record per live agent |
| `irc/inbox/` | Messages waiting to be read; deleted once read, or after 30 days if the recipient crashed |
| `irc/receipts/`, `irc/log/` | Delivery results without message text, kept for 30 days |
| `issues/` | The shared board; never deleted automatically |

## Development

```sh
bun install
bun run check
bun test
```

To run a local checkout, use `omp plugin link .`.

## License

[MIT](LICENSE)

---
name: hc-subagent
description: >
  Start an interactive coding sub-agent in hc, with pi-in-go (the pig command)
  as an agent option. Use when launching, steering, or collecting a child agent
  with hc run, hc send, or hc wait, or when the user asks for a pi-in-go,
  pig, or hc sub-agent.
---

# Sub-agents with hc

`hc <command> --help` wins on flags. `hc --skill` wins when it disagrees with this file.

Run the child interactively. A one-shot print mode (`pig -p`, `pi -p`, or another `-p`) finishes outside a terminal you can steer.

## Agent option

| Option | Command | Use |
| --- | --- | --- |
| pi-in-go | `pig` | Default. PiG keeps its own config in `~/.pig` and does not read `~/.pi`. |
| pi | `pi` | The TypeScript agent. Use it only when the task asks for `pi` rather than pi-in-go. |

Leave the model unset unless the task names one. Pi-in-go then uses the model already configured for `pig`.

## Launch

Pick a name that `hc ls` does not already show. A live terminal with that name belongs to someone else.

When the `pi-in-go` template is installed (`hc templates` lists it):

```sh
hc run --bg --name <name> --cwd <repo> pi-in-go "<task>"
```

Otherwise start pi-in-go directly:

```sh
hc run --bg --name <name> --cwd <repo> pig
hc wait <name>
hc send <name> "<task>"
```

`--bg` is required. Without it, the child's screen streams into yours.

Put the task in the `run` when the template is installed. A send to an agent that is still booting can be dropped. Check `first_message.sent`. When it is false, `hc read <name>` before deciding; the task may already be on screen.

`hc send` can return `started: true` while `hc get` still shows the previous status. The send landed when a later `hc get` shows `working`.

## Task

Say what to change, which files, and what to leave alone. Name the parent terminal with a literal id. Inside the child, `$HC_TERMINAL_ID` is the child, so tell it `hc send <parent> "<one line>"`. Ask it to write a long result to a file and send the path.

The child does not commit, push, or publish unless the task says so, and it does not start further agents.

## Watch

`hc wait <name>` returns when that terminal stops working or exits. `hc wait --children` is for several children you started.

A status of `done` from before this task is not this task finishing. Wait until `turn` increases, or until status becomes `working`, and only then treat `done` as the end. On `blocked` or `error`, `hc read <name>` and ask the person. `hc send` refuses a blocked terminal; `--force` does not replace that decision.

`hc interrupt <name>` stops the current turn. The process stays, and a later `hc send` can resume it.

## Finish

Read the report or the screen before summarizing. Then `hc kill <name>` and `hc rm <name>` for a terminal you started. Leave other live terminals alone. Do not run `hc server stop`.

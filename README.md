# hc-subagent

Rules for starting an interactive sub-agent with `hc`. The pi-in-go option runs [`pig`](https://pi-in-go.dev).

The procedure is `skills/hc-subagent/SKILL.md`.

## Install in Grok Build

The repository root is a plugin. Grok reads `skills/hc-subagent/SKILL.md` from it.

```sh
grok plugin install anhtubui/hc-subagent --trust
```

Without `--trust`, Grok prints the source and stops. Start a new session, or press `r` in `/plugins`, and run `/hc-subagent`.

In the terminal UI, open `/plugins`, press `a`, and enter `anhtubui/hc-subagent`.

## Install in PiG

```sh
pig install git:https://github.com/anhtubui/hc-subagent.git
```

## pi-in-go agent option

Copy `templates/pi-in-go.md` to `~/.config/herdr-core/templates/pi-in-go.md`. hc then accepts the name:

```sh
hc run --bg --name review --cwd /path/to/repo pi-in-go "Inspect src/x only. Report with hc send <parent> when done or stuck."
```

The template's command is `pig`, with no `-p`. Without the template, the same agent is `hc run --bg --name review --cwd /path/to/repo pig`.

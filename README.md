# dk-agentic-demo

A bare-minimum demo of the consumer-side wiring for [`danfking/dk-agentic`](https://github.com/danfking/dk-agentic).

This repo has nothing in it except a `.claude/settings.json` with a `SessionStart` hook and a `.gitignore`. It exists so anyone reading the LinkedIn post or the dk-agentic README can clone it, run Claude Code, and watch the plugin install itself in real time.

## Try it

```bash
git clone https://github.com/danfking/dk-agentic-demo.git
cd dk-agentic-demo
claude
```

On first run, the SessionStart hook clones `dk-agentic` into `.claude-plugins/dk-agentic/`. From that point you can either:

- Run `claude --plugin-dir .claude-plugins/dk-agentic` to load the commands and skills, or
- Source one of the launchers from `.claude-plugins/dk-agentic/scripts/` and use `dk-agentic` instead of `claude`.

See the [dk-agentic README](https://github.com/danfking/dk-agentic) for what's in the plugin.

## What lives here

```
dk-agentic-demo/
  .claude/settings.json     # The SessionStart hook
  .gitignore                # Keeps .claude-plugins/ out of the repo
  README.md                 # This file
```

That's the whole story. Five lines of JSON does the work; everything else is annotation.

---
name: codex-cloud
description: "Start, continue, check or read a Codex Cloud job from the terminal, and list its environments."
---

# Codex Cloud

The official `codex` CLI has no `codex cloud` command any more, so use this script. Work on this Mac is plain `codex exec`.

```sh
CC=~/.claude/skills/codex-cloud/scripts/codex_cloud.py
uv run $CC jobs list
uv run $CC environments list --browser-session dekopon
uv run $CC jobs create --environment-id '<ACCOUNT~asenvcfg_ID>' --prompt-file /abs/prompt.txt --title '…' --model <id> --effort <level> --write
uv run $CC jobs continue <thread> --prompt-file /abs/more.txt --write
uv run $CC jobs wait <thread> --deadline 600
uv run $CC jobs logs|diff|status <thread>
```

`--dry-run` in place of `--write` shows the request. Anything else: `jobs --help`, and [API.md](references/API.md) before a raw `api` call.

- **A create that times out may have worked.** Look for the thread before trying again, or you pay for two.
- **`idle` isn't finished.** Read the last turn's status.
- Each machine needs its own `codex login`. A refresh cancels the old token, so copying the login file logs the other machine out.
- `jobs create` takes an environment's ID, never its name. If you only have the name, look the ID up in your project's docs first. `environments list` is the last resort: it borrows the ChatGPT cookies from his `dekopon` browser, so leave that session open.
- Never answer a job's security or approval question for him.

# Agent Inbox

All waiting Claude Code sessions in one place, ranked by leverage. Replies go straight from the browser to the session that asked.
Plus a stats tab on your own AI usage (Claude Code, OpenCode, Codex).
Idea: [Mark Burazin, "I rank my decisions by how much work each answer unblocks"](https://www.linkedin.com/pulse/i-rank-my-decisions-how-much-work-each-answer-unblocks-mark-burazin-sb6df/).

macOS, Python 3.9+, standard library only. Reads local files only, binds to `127.0.0.1` only, sends nothing anywhere.

```sh
python3 server.py --open   # http://127.0.0.1:8787
./install.sh               # optional: autostart via launchd
```

## Setup by an agent

For Claude Code or similar, executable as written. Goal: server runs permanently, inbox is reachable.

1. Check prerequisites: `python3 --version` (≥ 3.9) and `command -v claude`. Without `claude`, everything works except sending replies.
2. Optionally check that `gh auth status` is ok. Cards then show open PRs + CI status.
3. Clone the repo, e.g. to `~/Tools/agent-inbox`, and run `./install.sh` there.
   The script writes `~/Library/LaunchAgents/local.agent-inbox.plist` with the current `PATH` and starts the service.
   Run `install.sh` from a shell that has `claude` and `gh` in its `PATH`, otherwise the service won't find them.
4. Test: `curl -s 127.0.0.1:8787/api/inbox` returns JSON with `items`. With Claude sessions running, the list is not empty.
   Errors go to `~/.local/state/agent-inbox/server.log`.
5. Groups for the stats: ask the user about their folder structure (e.g. `~/Projects/Clients/…`, `~/Projects/Private/…`)
   and write `~/.config/agent-inbox/config.json` (see below). Without a config there are no groups, only projects.
   The file is re-read on every request, no restart needed.
6. Port taken? `AGENT_INBOX_PORT=8790 ./install.sh`. Then also add the variable to the plist under `EnvironmentVariables`, or start `server.py` directly.
7. Give the user the URL. The first stats build takes a few seconds to minutes, depending on the number of transcripts.

Remove: `./install.sh uninstall`. State lives in `~/.local/state/agent-inbox/` and can be deleted.

## Configuration

`~/.config/agent-inbox/config.json`, optional:

```json
{
  "groups": {
    "Clients": "Client",
    "Internal": "Internal",
    "Private": "Private"
  }
}
```

Key = folder name anywhere in the session's working directory, value = group. The project is the folder directly below it.
`~/Projects/Clients/acme/api` → group "Client", project "acme". Sessions outside these folders end up in `Andere` (other).

Environment variable `AGENT_INBOX_PORT` (default 8787).

## Sources (read-only)
- `~/.claude/sessions/*.json`: live sessions, `busy`/`idle`
- `~/.claude/projects/*/<sessionId>.jsonl`: last agent message, open AskUserQuestion, `away_summary` as headline
- `gh pr list --head <branch>`: open PR + CI status (5 min cache), optional
- Hook events under `~/.local/state/busybar-agents/events/*.json`, optional. Used to detect permission prompts ("blocked" state).
  Format per file: `{"agent": "claude", "pid": 123, "state": "waiting", "event": "PermissionRequest", "updated": 1730000000}`.
  Without these events only the "blocked" state is missing.

Own state: `~/.local/state/agent-inbox/` (`parked.json`, `stats-index.json`, log). Parking ends automatically on new activity.

## Score
Weights in `server.py`, every card shows its calculation: blocked +3, question +2, open PR +2, CI red +1, age 0.1/h (max. 24 h), parked ×0.5.

## Reply path
`claude -p --model haiku` calls the official `SendMessage` tool (~8 s). The recipient gets it as a peer message from `agent-inbox-*`.
Costs one short Haiku call per reply.
Deliberate limits: permission prompts and open choice dialogs only work in the terminal, because peer messages don't count as approval.
POST endpoints require the token from the page (CSRF).

## Stats tab (`#stats`)
Sources: Claude Code transcripts (incl. subagents), Codex (`~/.codex/sessions`), OpenCode (`~/.local/share/opencode/opencode.db`, read-only; table `session_message`, older ones from `message`).
Missing sources are skipped.
`stats.py` indexes incrementally into `~/.local/state/agent-inbox/stats-index.json` (every 10 min, sums only, no content).
Claude Code deletes transcripts after `cleanupPeriodDays` (default 30). The index keeps the sums, so history grows from the first start.
Comparisons with the previous period appear only once it is fully in the index.

- USD: API list prices incl. cache (price table in `stats.py`). With a subscription this is a reference value, not your bill.
  OpenCode reports its own costs, Codex (GPT) stays unpriced.
- "Saved": cache reads at the regular input price minus the read price.
- Waiting time: end of an agent reply until the next prompt. Breaks over 8 h don't count.
- Changed the parser? Bump `INDEX_VERSION`: existing files get re-read, sums of deleted transcripts are kept.

## Operation

```sh
launchctl kickstart -k gui/$(id -u)/local.agent-inbox   # restart after code changes
./install.sh uninstall                                  # remove autostart
```

## License
MIT

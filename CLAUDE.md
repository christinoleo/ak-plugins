# ak-plugins: Claude Code instructions

Project-level guidance for Claude Code working in this repo.

## What this repo is

A personal Claude Code plugin marketplace. The `ak-plugins` marketplace catalogs three plugins:

- `ak`, our own dev workflow plugin (commands in `plugin/commands/`, skills in `plugin/skills/`, one folder per source)
- `frontend-design`, git-subdir from `anthropics/claude-plugins-official`
- `plugin-dev`, git-subdir from `anthropics/claude-code`

Three installation targets stay in sync: this machine (local), `distilo`, `engage` (both via SSH).

## Workflow rules

### Editing the `ak` plugin

The `ak` plugin lives at `plugin/`. When committing changes there:

- The `pre-commit` hook auto-bumps the **patch** version in both `plugin/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` so consumers' `claude plugin update ak@ak-plugins` detects the change.
- For minor or major bumps, run `AK_BUMP=minor git commit ...` or `AK_BUMP=major git commit ...`.
- To skip the bump (e.g. for hook fixes, docs-only commits inside `plugin/`), use `AK_BUMP=skip` or `AK_NO_BUMP=1`.
- For out-of-band bumps without committing, run `./scripts/bump.sh patch|minor|major`.
- If the staged diff already changes `"version"`, the hook detects this and skips its auto-bump.

The hook is registered via `git config core.hooksPath .githooks`. Re-run that command after a fresh clone.

### Adding a plugin to the marketplace

`.claude-plugin/marketplace.json` is the catalog. Add an entry with one of:

- `"source": "./local-path"` for plugins living in this repo
- `"source": { "source": "github", "repo": "owner/repo" }` for a whole-repo external plugin
- `"source": { "source": "git-subdir", "url": "...", "path": "plugins/x", "ref": "main" }` for a subdir of another repo

Validate before commit:

```bash
claude plugin validate /home/christinoleo/Projects/ak-plugins
```

Adding a plugin entry counts as a `plugin/` change for the version hook only if it also touches `plugin/`; marketplace.json changes are filtered into the same auto-bump path.

### Multi-machine rollout

After pushing a change that affects the marketplace, propagate to remotes:

```bash
ssh distilo 'bash -lc "claude plugin marketplace update ak-plugins && claude plugin update ak@ak-plugins"'
ssh engage  'bash -lc "claude plugin marketplace update ak-plugins && claude plugin update ak@ak-plugins"'
```

The marketplaces sometimes cache stale content in `~/.claude/plugins/marketplaces/ak-plugins/`. If `claude plugin update` reports "already at latest" but you know it isn't, force a `git pull` in that directory:

```bash
ssh distilo 'bash -lc "cd ~/.claude/plugins/marketplaces/ak-plugins && git pull origin main"'
```

### Vendored skills carry an attribution file

`plugin/skills/` has one folder per source, each listed in the `skills` array of `plugin/.claude-plugin/plugin.json`. A new folder that is not listed there does not load:

- `ak/` holds our own `caveman`, `maestro`, and `maestro-worker`.
- `pstack/` holds 49 skills vendored from pstack (MIT, Lauren Tan), plus the `comment-sicko` agent in `plugin/agents/`.
- `mattpocock/` holds 27 skills vendored from `mattpocock/skills` (MIT, Matt Pocock).

Every name must be unique across the folders and `plugin/commands/`, since they all become `ak:<name>`. Each vendored folder's `ATTRIBUTION.md` records what was taken, what was deliberately left
behind, and every local change. Keep it accurate when you add, drop, or edit a vendored skill.
`LICENSE.pstack` and `LICENSE.mattpocock` must ship with their skills; MIT requires it.

Upstream ships far more than we vendored. Before pulling anything else across, check the
exclusion list in `ATTRIBUTION.md` for why it was left out.

`show-me-your-work/scripts/log.sh` is the only script run as vendored. It was reviewed and
hardened; `pstack/ATTRIBUTION.md` records what changed. Two Matt Pocock skills ship reviewed shell
templates, recorded in `mattpocock/ATTRIBUTION.md`. Any further script coming across from
upstream gets the same treatment before it lands.

### `ak` commands use GitHub Issues, not Beads

The plugin used to depend on the `bd` (Beads) CLI; that was swapped out in v1.1.0 for the `gh issue` CLI. Epic/task structure now uses:

The issue shape matches the `to-tickets` skill, so the commands, the skills, and the maestro daemon read the same issues:

- Epic issues labeled `epic`; tasks are native sub-issues of it (`gh issue create --parent <epic>`)
- Task issues labeled `task` plus a triage label: `ready-for-agent` (an agent may take it, blocked or not) or `ready-for-human` (hands-on, the daemon never claims it)
- Blocking lives only in GitHub's native issue dependencies (`--blocked-by`), never in a label or a body line
- `in-progress` marks a claim and `needs-help` a worker waiting on a decision
- The frontier is computed, not stored: `gh issue list --label ready-for-agent --state open --search "-is:blocked -label:in-progress -label:needs-help"`

Do not reintroduce `bd` references when editing commands.

### Plugins we do NOT want

- `hookify` from `anthropics/claude-code` was removed from the marketplace because its `pretooluse.py` import path breaks under the plugin manager's versioned cache layout. If upstream fixes it, the entry can be re-added.

## Caveman scope (when active)

The `caveman` skill lives at `plugin/skills/ak/caveman/SKILL.md`. It is user-invoked only (`disable-model-invocation: true`), so the model cannot switch itself into the register.

It is nevertheless **on by default**: `plugin/hooks/caveman.sh` runs on `SessionStart` and injects the skill body as context. The hook reads `SKILL.md` rather than carrying its own copy of the rules, so edit the skill and the always-on behaviour follows. Three off switches, widening blast radius: saying "stop caveman" drops it for the session; `/caveman-off` writes `off` to `~/.claude/ak-caveman.state` and keeps it off in every future session; `/caveman-on` deletes that file to restore the default.

Keep `caveman.sh` free of `jq` and other non-core binaries. `SessionStart` accepts plain stdout as context, so no JSON is needed, and jq is genuinely missing on some machines this plugin installs to.

If `caveman` mode is active in the session, it governs conversation only. **Never apply caveman register to files** in this repo. Commands, command descriptions, README, plugin.json descriptions, and CLAUDE.md are all artifacts read by other people and other agents. Write them in normal prose regardless of conversation register.

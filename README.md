# armamentarium

The owner's agentic toolset in one Claude Code marketplace: own reasoning and verification skills, plus open-source plugins referenced upstream at a pinned commit. One marketplace to add, one list to read.

The private counterpart, `armamentarium-privatum`, holds the plugins that cannot be published: voice profiles built from the owner's own writing, and personal infrastructure conventions.

## Install

```
/plugin marketplace add sanchpet/armamentarium
/plugin install think@armamentarium
```

## Own plugins

| Plugin | What it does |
|---|---|
| `think` | Structured reasoning through the ADI cycle: abduction, deduction, induction, audit, decide. For decisions with more than one plausible answer, where the risk is anchoring on the first idea. |
| `dialectic` | The blind solver and discriminator method for a decision that is not obvious: a fresh solver gets the task without your options, a discriminator checks both positions against the code and the measurements, and the answer is a synthesis of which both are special cases. For a responsible decision, role agents then try to refute the synthesis. |
| `verify` | Runs a fresh sub-agent against a finished artifact with context isolation, so it judges the result rather than the reasoning that produced it. Types: `code`, `chain`, `adversarial`. |
| `techdoc` | Rewrites a draft into the technical documentation register: names which of the four kinds of page it is, leads with what the page is and who it is for, makes every step verifiable, documents the failure path. Owns the prose, not the house template — a template-driven pass runs after it. |
| `socratic-editor` | Gives feedback on a draft the author is writing themselves, by questions instead of rewrites. A finding on meaning is reached by walking the author back to the source, one question per message; grammar and spelling are corrected for the author, with the recurring patterns reported; replacement wording for an idea is never produced. The companion to the upstream `socratic-tutor`, for a text instead of a topic. |
| `upstream` | Takes a defect seen in third-party software to its project. `investigation` finds out whether the project already knows, what the cause is and what it accepts from outsiders, and files nothing. `bug` files the issue in the project's own form, and a pull request where its rules allow one before triage. |

## Upstream plugins

Referenced, not copied: `marketplace.json` names the upstream repository, the tag and the commit, and Claude Code fetches the plugin from there at that commit.

| Plugin | Upstream | Pinned | Runs code outside the pin |
|---|---|---|---|
| `modern-web-guidance` | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | `v1.0.0` | Yes: every search runs `npx modern-web-guidance@latest`, the newest npm release, whatever the pin. |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (`plugin`) | `skill-v4.10.0` | Hooks on session start, every `Edit`/`Write` and stop run its launcher, which downloads the engine binary from the upstream releases on first use; the binary's sha256 is in the pinned files, so it is covered by the pin. Not covered: live mode's Apply can start the `codex` or `claude` CLI with permission checks off unless `IMPECCABLE_LIVE_COPY_AGENT=chat` is set. |
| `socratic-tutor` | [janestreet/agent_skills](https://github.com/janestreet/agent_skills) (`socratic-tutor`) | `master` at `45a7e47` | No: one `SKILL.md`, no hooks, MCP or scripts. |

The last column is where the pin stops protecting: a plugin that fetches or calls code at run time executes whatever that code is today.

### Updates

`bump-upstream` runs every Monday (and on demand). For each upstream plugin it finds the newest tag in the series of the pinned one (`skill-v4.10.0` follows `skill-v*`, not the repository's `engine-v*` releases), or the head of the branch for an upstream that has no tags, moves the pin, and opens one PR listing, per plugin, the compare link and the changed files that run code or steer the agent (`SKILL.md`, hooks, MCP, agents, commands, scripts). Merging the PR is the update; nothing reaches the agent before that.

Repository setting it relies on: Actions may create pull requests.

## Layout

Own plugins are grouped by their primary component type. A plugin is a directory with `.claude-plugin/plugin.json` and its content next to it: `skills/<skill>/SKILL.md` for skills, `hooks/hooks.json` plus `scripts/` for hooks. The registry is `.claude-plugin/marketplace.json`; upstream plugins exist only there.

## Validation

`claude plugin validate .` at the root checks manifests and `source` syntax; the per-plugin form also parses frontmatter. Neither checks that a `source` resolves, so a renamed directory or a moved upstream path is caught only by installing: `CLAUDE_CONFIG_DIR=$(mktemp -d) claude plugin marketplace add ./ && claude plugin install <plugin>@armamentarium`.

## License

The own plugins and the scripts are [MIT](LICENSE). Upstream plugins are only referenced here and keep their own licenses, listed in `marketplace.json`.

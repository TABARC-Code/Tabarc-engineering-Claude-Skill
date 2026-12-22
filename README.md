# tabarc-engineering

A coding skill set for Claude Code. It gives Claude one short working loop for any change to code, and keeps the deeper guides (234 of them) on the shelf until a job needs one. You get research before building, a bit of Karpathy-style restraint while building, and a feedback log afterwards.

It's for people who ask Claude to write, fix, review or ship code and want it to slow down at the right moments. It won't stop a model making a confident mistake. What it does is make the mistake smaller and easier to see.

## What it does

When a request involves code, the `engineering` skill runs five steps: read the code you'll touch, say what done looks like, change as little as the fix needs, run it, and show what you ran. A typo gets one pass and no commentary. Bigger work loads one stage skill that matches the job.

| Skill | Does |
|---|---|
| `engineering` | the five-step loop, and which skill to load if that isn't enough |
| `eng-think` | getting to an answer before typing |
| `eng-discipline` | Karpathy's four rules, applied while building |
| `eng-research` | evidence, spikes, checking what you claim |
| `eng-design` | specs, architecture, data, decisions that are hard to undo |
| `eng-build` | language and framework guides |
| `eng-debug` | cause first, fix second |
| `eng-test` | tests that can actually fail |
| `eng-review` | review, security, and running someone else's code |
| `eng-ship` | CI, containers, releases, incidents |
| `eng-agents` | prompts, agents, MCP, RAG, evals |
| `eng-improve` | feedback log and kaizen |
| `eng-vibefix` | rescuing half-working AI-built projects |
| `eng-harden` | hardening checklist and fixes |
| `eng-humancode` | code that reads like your project, not a brochure |

Each stage skill has an `INDEX.md` that says when to use each guide. Guides live in `skills/<stage>/guides/`.

## Status

**Checked.** The package checker (`scripts/check.py`) and the plugin validator both pass on 1.5.2. The checker catches broken links, index entries that point nowhere, and version drift. it should.

**Hook.** `project.py hook` was run directly with passing checks, failing checks, unchanged code and bad input. It stays silent on a pass, blocks on a failure, and stays quiet on code it has already seen.

**Reviewer.** `agents/fresh-reviewer.md` has read-only tools (`Read`, `Grep`, `Glob`) and is offered only for risky changes.

**Scope.** The results in `DEVELOPMENT.md` come from three small jobs, one run each. Large repositories are the next step.

## Requirements

- Claude Code with plugin support. No minimum version is set.
- Python 3 for the scripts. Standard library only, nothing to install.
- Git is optional. `project.py` uses it to find the repository root and falls back to the current folder without it.
- The scripts make no network calls.

## Install

Unzip the package, then from Claude Code run:

```
claude --plugin-dir /path/to/tabarc-engineering
```

That loads it for the session. It isn't on a plugin marketplace yet. To check the package first:

```
claude plugin validate /path/to/tabarc-engineering
```

## Setup (optional)

The loop works without any setup. If you want the done check, save the command that proves a project is healthy:

```
python3 /path/to/tabarc-engineering/scripts/project.py set-check "npm test"
```

- The command and any notes are stored in `~/.tabarc-engineering/projects`, not in the repository. A repo you've just cloned can't pick the command for you.
- `project.py show` prints the saved command and notes.
- `project.py note "text"` keeps a short note about a past mistake, so the next run sees it.
- The done check is off until you turn it on. Run `project.py hook-setup` and it prints a Stop hook snippet. Paste that into `.claude/settings.local.json` yourself. The script never edits your settings.

Once it's on, the hook runs your saved command when Claude finishes. It only blocks when that command fails on code that has changed since it last checked.

To log how a skill went:

```
python3 /path/to/tabarc-engineering/skills/eng-improve/scripts/feedback.py add --skill eng-test --result bad --note "missed the empty case"
```

Add `--guide <name>` if a guide was read. Entries go to `~/.tabarc-engineering/feedback.jsonl`. `feedback.py report` summarises them.

## Security

- The scripts use only the standard library and make no network calls. I checked the source for the common network modules and found none. That's a search, not an audit.
- The scripts write only under `~/.tabarc-engineering/`.
- The hook runs whatever command you saved. The package never chooses that command, so save only commands you'd run yourself.
- The reviewer agent has read-only tools (`Read`, `Grep`, `Glob`). It can't edit files or run commands.
- Stage skills tell Claude to ask before commits, pushes, installs, deletions and spawning agents.
- Some borrowed guides include scripts. Read a script before you run it.

## Known limitations

- Most of the guides are borrowed. Framework versions in them date, so where a guide and your lockfile disagree, the lockfile wins.
- The three-job test found no gain in correctness. The model already handled those jobs well, so the value on large work is still unproven.

## Licence and credits

The package's own material is MIT, and the text is in `LICENSE`. That covers the skills, scripts and documentation written for this package. The borrowed guides keep their own licences.

Third-party guides keep their own licences. The full texts are in `licenses/`, and `SOURCES.md` gives the source repository and commit for each guide.

- MIT: Jeffallan/claude-skills and alirezarezvani/claude-skills (the base collections), addyosmani/agent-skills, mattpocock/skills, pskoett/pskoett-ai-skills and pedronauck/skills.
- Apache 2.0: getsentry/skills and openai/skills.
- CC BY 4.0: sickn33/agentic-awesome-skills (one guide).
- CC BY-SA 4.0: nine guides. Seven come from trailofbits/skills: `sharp-edges`, `variant-analysis`, `fp-check`, `vulnerability-triage-brocards`, `differential-review`, `property-based-testing` and `mutation-testing`. Two come from getsentry/skills, `security-review` and `django-access-review`, whose reference material is derived from OWASP. Changed copies of these guides must stay under CC BY-SA 4.0.

Author: TABARC-Code.

The version history is in `DEVELOPMENT.md`.

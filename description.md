# tabarc-engineering: the description

## The short version

Fifteen skills are always visible. Everything else sits behind an index and loads one guide at a time. The reason is cost: every skill's description sits in context whether the job needs it or not, and two collections of coding skills add up to far more than a session can carry before anyone has typed a line of code.

So the front door is a short loop, the `engineering` skill. It routes to one of fourteen stage skills when a job needs more, and each stage skill points to guides it reads only when they apply.

## The problem

I had two collections (Jeffallan's and Rezvani's) and a pile of borrowed guides on top. Loading all of it into every session was ok obviously the wrong default. The real problem was to keep the useful material, keep an honest record of where it came from, and make the default behaviour small enough to leave switched on.

## The approach

- **A short loop first.** Read, say what done looks like, change little, run it, show it. Every coding request gets that.
- **Stages on demand.** Fourteen stage skills (`eng-think`, `eng-design`, `eng-debug` and so on) each carry a sequence, a set of loops, a list of guides and an "ask first" section.
- **Guides, indexed.** 234 guides sit under `skills/<stage>/guides/`. Each stage has an `INDEX.md` whose lines say when to use a guide, not just what it's called.
- **Research before building.** `eng-think` and `eng-research` exist because the expensive mistakes come from answering the wrong question or trusting an unchecked fact.
- **Feedback afterwards.** `eng-improve` keeps a log of what worked and what didn't, so changes to the skills can be argued from outcomes.

## Architecture

- `skills/engineering/SKILL.md` is the front door. It holds the loop and the routing table.
- `skills/eng-*/SKILL.md` are the fourteen stage skills, each with its own `guides/` folder and `INDEX.md`.
- `agents/fresh-reviewer.md` is a read-only reviewer for risky changes. It is offered only, and only once the user agrees.
- `scripts/project.py` keeps the project's check command and notes under `~/.tabarc-engineering/projects`. It also provides the Stop hook entry point and prints the hook snippet.
- `scripts/check.py` checks the package: versions, index entries, guide files, and internal links.
- `skills/eng-improve/scripts/feedback.py` appends outcomes to `~/.tabarc-engineering/feedback.jsonl`.
- `SOURCES.md`, `COVERAGE.md` and `licenses/` record provenance. `COVERAGE.md` maps every source skill either to where it went or to the reason it was dropped.

Control flow, in the order it happens:

```
request
  > engineering loop (every code change)
    > one stage skill (if the job needs one)
      > one guide at a time (if the stage points at one)
  > Stop, if the done check is on: run the saved command, block only on failure
```

## Design decisions

- **Guides instead of yet more skills.** A skill's description costs context all the time. so a guide costs nothing until someone opens it. The alternative, around 230 separate skills, was rejected on that cost alone.
- **Overlap removed on judgement.** In 1.5.0 I cut 23 guides that duplicated others. Nobody has usage figures, so that was a call, and `COVERAGE.md` shows each one.
- **The check command lives outside the repo.** A cloned repository shouldn't be able to decide what the hook runs.

- **The hook is off until you set it up, and blocks only on failure.** A check that runs on every turn and blocks on unrelated noise would be a nuisance to live with. Setup prints the snippet and you paste it, so the package never edits settings.
- **The reviewer can't write.** It reads the diff and the code around it. If it could fix what it found, it would be grading its own work.
- **Ask-first is written into each stage.** Commits, pushes, installs, deletions and spawning agents are hard to undo, and a borrowed guide shouldn't get to do them on its own say-so.
- **Licence per guide is kept.** Share-alike obligations attach to specific guides, so the record has to be per guide.

## Trust and boundaries

- The package owns its own text, its scripts, and the stores it writes under `~/.tabarc-engineering/` (the project store and the feedback log).
- Each borrowed guide belongs to its source, under the licence in `licenses/`. Some carry scripts. Those were pattern-scanned, and you should read one before you run it.
- The check command crosses from you to the hook. The package never chooses it, and the hook runs it with your permissions.
- Nothing is stored as a credential, and the package doesn't need an account or a key. The scripts make no network calls. Claude Code makes its own, as it always does.

## Current state

- **Working, and checked:** the routing, the index entries, the internal links, version sync across the package, and plugin validation.
- **Checked by hand:** the Stop hook's logic. `project.py hook` was called directly with passing and failing checks, unchanged code and bad input. The reviewer's tools are fixed in its frontmatter and are read-only.
- **Partial:** the borrowed guides, and the scripts inside some of them. The scripts were pattern-scanned, not audited.
- **Next:** a run on a large, messy repository. Whether the loop changes outcomes there is what the package still has to show.
- **Open:** a top-level licence file for the package's own text.

## Operational notes

Installation, the check command and the hook setup are in the README, so no I won't repeat them here. Two things to know when you maintain it. Run `python3 -I scripts/check.py` after any edit, because it catches drift before a user does. And the version lives in two places that must match: `plugin.json` and the `metadata` block in each `SKILL.md`. The checker enforces this.

A separate single-skill `.skill` file is built from the same guides for saving into a Claude account. It carries 225 guides, not 234, and the difference needs checking before the next release. Re-run the coding test on it before trusting its numbers.

## Limitations and awkward bits

The guides are other people's work, and they date. Use them as a starting point, and check any version numbers against your own project. Use as is, and understand. 

The test I ran was three small jobs, once each. The model handled all three without the package, so the package showed no gain in correctness on small work. The one miss was the same in every run: a second bug each run spotted, reported and left for the user to decide. That's a behaviour I'd like to see changed, and it isn't.

Nine of the borrowed guides are CC BY-SA 4.0: seven from Trail of Bits, and two from Sentry whose reference material is derived from OWASP. Changed copies of those guides carry the same licence. The package's own text stays MIT, so the package is under two licences, and each guide says which one applies.

## Future direction

These are plans, not features.

- Run the loop on a large, messy repository and log what it misses.
- Use the `--guide` field in the feedback log to see which guides get read and which get ignored, then cut or fix accordingly. The field is in place. Nothing has been analysed yet.
- Add a top-level licence file for the package's own text. That's a decision for the author, not something the package should make on its own.

The history and the test results are in `DEVELOPMENT.md`.

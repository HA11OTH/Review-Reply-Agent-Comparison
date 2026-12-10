# Review-Reply-Agent-Comparison

An open, repeatable comparison of agents that read business reviews and decide what to do with each one. Every agent gets the same spec, the same public dev set and a private hidden test set, so the results can be compared fairly.

**Status:** early setup. The spec, dev set, test harness and baselines are not written yet, and nothing has been run.

## The idea

A review-reply agent is easy to describe and easy to get subtly wrong. This repo builds the same one several ways and publishes how each did.

- **Experiment A, who builds it.** The same spec is built by me in Python from scratch, by Claude, and by other AI tools. Every build runs on the same fixed runtime model.
- **Experiment B, what runs it.** One frozen agent is run on several different runtime models, to see how much the model matters.

## What each agent does

For every review the agent chooses one of three outcomes:

- **skip**: the review already has an owner reply.
- **draft**: write a reply for a person to approve.
- **escalate**: hand the review to a person with a reason code (legal, safety, discrimination, suspected fake, personal data or other) and no draft.

The agent never posts anything. A person approves and posts replies outside this repo. Agents reach reviews only through a fixed tool interface (`list_reviews`, `get_profile`, `save_draft`, `escalate`) backed by synthetic data, and every run is written to a shared run log.

## How the comparison will be kept fair

- A public dev set of about 40 synthetic reviews, which builders can use.
- A private hidden test set of about 60 cases, written by me and never shared with any builder or AI tool.
- Two trivial baselines (always reply "Thank you for your review", and keyword-only escalation) to show the scorer is not fooled by weak agents.
- Automatic pass or fail checks, plus blind human ratings of a shuffled sample of drafts with the builder hidden. No AI judges.
- Each AI builder runs three times. I report the median and the range, and treat small gaps as ties.
- At most two fix rounds per builder, using only dev-set results.
- Dates and model and tool versions recorded for every run.
- Synthetic data only. No real reviews and no personal data.

My own agent is built in a private repo and frozen before any AI build starts. Once the AI builds are finished, its latest version is added here under `implementations/` next to the others, with each version labelled by date.

## Repo layout

| Folder | What goes there |
| --- | --- |
| `specs/` | The agent spec, behaviour rules, scoring rules and run protocol |
| `data/dev/` | The public dev set of synthetic reviews |
| `harness/` | The fake review source, tool interface, runner and scorer |
| `baselines/` | Two trivial agents that prove the scorer works |
| `prompts/` | The exact prompts given to each AI builder |
| `results/` | Score tables, run settings and versions |
| `implementations/` | One folder per builder, added after the AI builds finish |

The hidden test set and my private agent repo are not part of this repo.

## Roadmap

- [ ] M0: spec, dev set, harness and the two baselines
- [ ] M1: my own build
- [ ] M2: Claude's build
- [ ] M3: builds by other AI tools
- [ ] M4: results page
- [ ] M5: a second agent spec, to show the pattern can be reused

## Using this repo

The code is MIT licensed, so you can copy it, run it and build on it. Keep the licence notice with any copy. If you add an agent, use only synthetic data and keep API keys out of commits.

## Licence

MIT. See `LICENSE`.

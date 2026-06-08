# Ship or Die Crew AI Dataset

An unofficial, AI-readable snapshot of the Ship or Die crew.

This directory turns public Ship or Die crew profiles into Markdown and JSON so AI assistants can help members discover collaborators, compare missions, and find people with relevant experience.

Ship or Die is created by Marc Lou and Jack Friks. This dataset is a community contribution and is not an official Ship or Die product.

## What is included

- `crew.json` - source metadata and the list of public profile URLs extracted from the Ship or Die crew page.
- `crew/` - one Markdown profile per crew member, including public Ship or Die profile data and any extracted public X profile data.
- `crew_status_and_rank.md` - quick reference for crew statuses and ranks.
- `prompts.md` - useful prompts for asking AI assistants about the crew.
- `llms.txt` - an AI entrypoint describing how agents should use this dataset.

## Example uses

Ask an AI assistant to answer questions like:

- "I am building a B2C app. Who in the crew might help with marketing?"
- "Which crew members are working on mobile apps?"
- "Suggest a squad of five people with complementary skills."
- "Who has shipped products with visible revenue?"
- "Which members should I follow on X if I care about gaming?"

See `prompts.md` for more ideas.

## How to use with Codex, Claude, or Cursor

Open this directory in your AI coding tool and point the assistant at:

1. `llms.txt` for orientation.
2. `crew.json` for the profile index.
3. Relevant files in `crew/` for detailed member context.
4. `prompts.md` for starter questions.

For best results, ask the assistant to cite the member files it used and to distinguish between directly stated facts and its own recommendations.

## Data notes

- Source: public Ship or Die crew profiles from `https://www.ship-or-die.com/crew`.
- Extracted at: `2026-06-07`.
- Snapshot size: 250 listed crew members, with 234 public profile URLs in `crew.json`.
- Some fields are missing because they were not shown publicly at extraction time.
- X profile details are public profile snippets and may become stale.

## Privacy and corrections

This dataset is intended to help the Ship or Die community discover each other, not to rank, judge, or expose people.

If your profile is included and you want it changed or removed, open an issue or PR, or contact the maintainer directly. See `CONTRIBUTING.md` for update and removal guidance.

## License and attribution

Add an open source license before publishing this directory as a standalone repository. If you are unsure, MIT is simple for tooling and docs, but the underlying profile content still belongs to the people and services that published it.

Please credit Ship or Die, Marc Lou, Jack Friks, and the individual crew members when building on this work.

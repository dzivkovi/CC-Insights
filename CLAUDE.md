# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A prompt engineering project that analyzes Claude Code `/insights` reports from ~20 members of an AI builder community. Three analysis prompts read all contributor files and produce group-level outputs: a best-practices extraction, a sophistication ranking, and a collective SWOT analysis.

This is not a software codebase. There are no build steps, tests, or dependencies. The prompts *are* the product.

## How to run

1. Place contributor `.txt` or `.md` files in `Early-AIdopters-CC-insights/`
2. Name each file with contributor name as prefix (e.g., `Jane-Doe-claude-code-insights.txt`)
3. Paste the contents of any `.prompt` file and let it read all contributor files
4. Save output as the corresponding `.md` file

## The three prompts

| Prompt | Output | Purpose |
|--------|--------|---------|
| `Top-10-Nuggets.prompt` | `Top-10-Nuggets.md` | Top 10 transferable practices, deduplicated across contributors |
| `Sophistication-Ranking.prompt` | `Sophistication-Ranking.md` | Ranks contributors on 5 dimensions (Im/Cl/Sy/Co/Ri) with archetypes |
| `Group-SWOT.prompt` | `Group-SWOT.md` | Collective SWOT with prevalence counts and prescriptive actions |

`Sophistication-Ranking.prompt` is the canonical current version (v9). Earlier versions live in `archive/`.

## Ranking dimensions (Im/Cl/Sy/Co/Ri)

These measure builder thinking, not tool knowledge:

- **Im** (Imagination): novel applications, creative combinations, attempting what nobody else tries
- **Cl** (Clarity): intent, decomposition, constraints, feedback quality (how well you communicate with AI)
- **Sy** (Systems): multi-agent pipelines, connected workflows, feedback loops across tools
- **Co** (Compounding): reusable assets (CLAUDE.md rules, spec libraries, skills, memory files) that make future sessions smarter
- **Ri** (Rigor): verification proportional to risk, quality gates, demanding proof not claims

Two archetype clusters: Creative builders (high Im+Sy) vs Disciplined builders (high Cl+Co+Ri).

## Directory structure

- `Early-AIdopters-CC-insights/` - raw contributor insight files (the input data, gitignored except Daniel's example)
- `archive/` - historical prompt versions (v1 through v9) and earlier Top-10-Nuggets versions
- `BACKUP/` - original working files from the prompt development session (gitignored)
- `PKG/` - earlier packaged subset, now superseded by the root structure (gitignored)
- `21/` - outputs from a 21-contributor run with stability testing (gitignored)
- Root `.prompt` files - current canonical prompts (v9 ranking, current nuggets, current SWOT)
- Root `.md` files - current canonical outputs (gitignored, contain personal data)

## Scoring caveat

Rankings reflect what each contributor's self-reported `/insights` summary reveals, not their full ability. Someone with 686 sessions gets a richer summary than someone with 6. A low score may mean the summary didn't surface their best work. Treat archetypes and signature moves as more reliable than the rank number itself. A 1-point difference between two people is noise, not signal.

## Prompt versioning

The Sophistication Ranking prompt evolved through 9 versions. Key design decisions preserved in `README.md`:

- v1-v2: Tool-centric dimensions replaced with thinking-centric ones (rank the person, not the tool)
- v6: 7-dimension overcorrection toward execution; buried creative builders
- v7: Merged to 5 dimensions balancing imagination and discipline; stabilized rankings
- v8-v9: Fixed the cold-start problem and grade inflation (see below)

When modifying ranking prompts: test rank stability across versions. If a creative builder drops more than 3 ranks, the framework likely over-indexes on execution.

## The cold-start problem (critical for running prompts)

When the v7 prompt ran cold (no conversation history), **12 of 21 people had content from someone else's file attributed to them.** The 21 insight files share identical structure (same 4 section headings, similar tone). Reading all in one pass causes the LLM to retain facts but lose which fact belongs to which file.

**v8 fix - score-as-you-read:** The prompt forces scoring each person immediately after reading their file with 2-3 evidence items. These intermediate scoring lines anchor content to the right person before any cross-document work. Attribution errors dropped to zero.

**v8 created a new problem: grade inflation.** Citing impressive-sounding achievements primes higher scores. People with flashy metrics inflated more than people with quiet process discipline.

**v9 fixes (current):**

1. Scoring lines require both strengths AND gaps (from "where I could do better" section)
2. Calibration anchors define what each score level means (2 = basics, 3 = solid but inconsistent, 4 = strong and consistent, 5 = best-in-group)
3. Sanity check step: review all scoring lines before building the final table to verify consistent bar

**Result:** Two independent cold runs of v9 put 18 of 21 people within 2 positions of each other. Top 5 and bottom 5 were stable.

**When running these prompts:** Follow the scoring process strictly. Do not read all files then rank from memory. Score each file immediately after reading it, cite evidence, note gaps, then sort into the table only after all scoring lines are complete.

## Key conventions

- Contributor name is extracted from filename prefix (everything before "claude", "insights", or "summary", hyphens become spaces)
- Prompts are tool-agnostic - they work with insights from any AI coding agent
- Score on evidence of sophistication, not session volume or commit counts
- Calibration anchors: 2 = basics, 3 = solid with gaps, 4 = strong consistent practice, 5 = best-in-group
- Each prompt specifies its own output format strictly - follow it exactly
- The Group SWOT prompt targets under 50 lines total; respect line budgets when they're specified

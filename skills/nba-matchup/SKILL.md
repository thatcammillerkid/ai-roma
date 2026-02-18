---
name: nba-matchup
description: Deep comparison between two specific NBA teams. Head-to-head analysis, playoff series predictions, and style matchup breakdowns.
---

## When to Use
- User names two specific teams and asks who wins
- User asks about a specific playoff series
- User asks about stylistic matchups or schematic advantages

## Workflow
1. Read the orchestrator agent at `ai-roma/repo/agents/orchestrator.md`
2. Classify the question as **MATCHUP** type
3. Follow the MATCHUP pipeline:
   - **data_acquisition**: Fetch both teams' per-game stats (local file). Supplement with head-to-head game logs and opponent stats from basketball-reference.com.
   - **eda_explorer**: Side-by-side statistical comparison. Identify mismatches in 5–7 key dimensions (pace, 3P%, rebounding, turnovers, FT rate, defense).
   - **experiment_designer**: Comparative Analysis — weight dimensions by playoff importance. Identify the swing factor.
   - **analysis_writer**: Produce output in MATCHUP format (TLDR → Tale of the Tape → Where A Wins → Where B Wins → Verdict).

## Example Invocations
- "/nba-matchup Lakers vs Celtics — who wins a 7-game series?"
- "/nba-matchup How does Oklahoma City match up against Denver?"
- "/nba-matchup Cavaliers vs Knicks playoff preview"

## Data Requirements
- Both teams' per-game stats (local file covers this)
- Head-to-head results this season (web fetch)
- Both teams' opponent stats for defensive comparison (web fetch)

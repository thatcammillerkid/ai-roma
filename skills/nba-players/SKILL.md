---
name: nba-players
description: Analyze individual player performance for MVP rankings, rising stars, regression candidates, breakout seasons, or positional rankings.
---

## When to Use
- User asks about the MVP race or award predictions
- User asks about the best players at a position
- User asks about rookies, breakout players, or regression candidates
- Any individual player-focused question

## Workflow
1. Read the orchestrator agent at `ai-roma/repo/agents/orchestrator.md`
2. Classify the question as **PLAYER_RANKING** type
3. Follow the PLAYER_RANKING pipeline:
   - **data_acquisition**: Fetch player per-game and advanced stats from basketball-reference.com. (Local file is team-level only — player data requires web fetch.)
   - **eda_explorer**: Rank players by relevant metrics. Identify statistical outliers. Compare to historical benchmarks for the award/category in question.
   - **analysis_writer**: Produce output in PLAYER_RANKING format (TLDR → Rankings → Methodology → Notable Omissions).
   - **NOTE**: experiment_designer is SKIPPED for rankings — they are descriptive, not experimental.

## Example Invocations
- "/nba-players Who is the MVP this season?"
- "/nba-players Top 5 point guards in the league right now"
- "/nba-players Which rookies are having breakout seasons?"

## Data Requirements
- Player per-game stats (web fetch required)
- Player advanced stats: PER, WS, BPM, VORP (web fetch required)
- Team records for context on player impact (local file or web)

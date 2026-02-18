---
name: nba-trade
description: Before/after analysis of an NBA trade or major roster change. Evaluates statistical impact on the team(s) involved.
---

## When to Use
- User asks how a trade affected a team
- User asks about a player's impact since joining or leaving a team
- User asks about a mid-season roster change or deadline deal

## Workflow
1. Read the orchestrator agent at `ai-roma/repo/agents/orchestrator.md`
2. Classify the question as **TRADE_IMPACT** type
3. Follow the TRADE_IMPACT pipeline:
   - **data_acquisition**: Identify the trade date. Fetch team game logs pre-trade and post-trade from basketball-reference.com. Calculate per-game averages for both periods.
   - **eda_explorer**: Before/after statistical comparison. Control for schedule difficulty. Identify the biggest stat shifts.
   - **experiment_designer**: Frame as Natural Experiment. Treatment = post-trade period, control = pre-trade period. Account for confounds (other injuries, schedule, regression to mean).
   - **analysis_writer**: Produce output in TRADE_IMPACT format (TLDR → Before vs. After → What Changed → Verdict).

## Example Invocations
- "/nba-trade How has the [player] trade affected [team]?"
- "/nba-trade Was the trade deadline deal worth it for the Knicks?"
- "/nba-trade Impact of the Jimmy Butler trade"

## Data Requirements
- Team game logs with dates (web fetch required)
- Trade date (user provides or look up)
- Player stats for traded players (web fetch)

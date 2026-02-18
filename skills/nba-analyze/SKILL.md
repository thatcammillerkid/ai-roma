---
name: nba-analyze
description: Run a full NBA analytical pipeline for team performance, playoff predictions, conference finals projections, or general team analysis questions.
---

## When to Use
- User asks about which teams will make the playoffs or conference finals
- User asks "Who is the best team in the NBA right now?"
- User wants a broad team performance analysis
- Default skill when the question is about teams but does not fit matchup or trade categories

## Workflow
1. Read the orchestrator agent at `ai-roma/repo/agents/orchestrator.md`
2. Classify the question as **PREDICTION** type
3. Follow the PREDICTION pipeline:
   - **data_acquisition**: Load local `sportsref_download.xls` via `pd.read_html()`. Supplement with web data from basketball-reference.com for standings and opponent stats.
   - **eda_explorer**: Analyze offensive efficiency, defensive metrics, point differential, 3-point shooting, rebounding differential. Produce top findings and 1–2 visualizations.
   - **experiment_designer**: Frame Historical Precedent Test — which statistical profiles historically reach the conference finals? Produce confidence tiers via Scenario Analysis (Pythagorean projection).
   - **analysis_writer**: Produce final output in PREDICTION format (TLDR → Question → Data → Key Findings → Prediction with confidence tiers → Risk Factors → Data Sources).

## Example Invocations
- "AI-Roma, which teams are most likely to reach the conference finals?"
- "/nba-analyze Who has the best chance at the championship this year?"
- "/nba-analyze Based on current stats, who are the top 4 teams in each conference?"

## Data Requirements
- Team per-game stats (local file covers this)
- Team standings with W-L records (may need web fetch)
- Opponent stats for defensive analysis (may need web fetch)

---
name: nba-explore
description: Free-form exploratory data analysis for any NBA question that does not fit neatly into predictions, rankings, matchups, or trade analysis.
---

## When to Use
- User asks a creative or unconventional NBA question
- User wants to explore a specific stat or trend
- User says "explore" or "dig into" or "what does the data say about..."
- Catch-all for questions that don't fit the other four categories

## Workflow
1. Read the orchestrator agent at `ai-roma/repo/agents/orchestrator.md`
2. Classify the question as **OPEN_EDA** type
3. Follow the OPEN_EDA pipeline:
   - **data_acquisition**: Determine what data the question requires. Fetch accordingly — start with local file, supplement with web data as needed.
   - **eda_explorer**: Full exploratory analysis. Broader scope than other pipelines — investigate multiple angles. Up to 3 visualizations.
   - **analysis_writer**: Summarize findings in OPEN_EDA format (TLDR → The Question → What We Found → So What?).
   - **NOTE**: experiment_designer is SKIPPED unless EDA reveals testable hypotheses worth framing.

## Example Invocations
- "/nba-explore What does the 3-point shooting data tell us this season?"
- "/nba-explore Which teams are the most efficient on offense?"
- "/nba-explore Is there a relationship between pace and winning?"

## Data Requirements
- Varies by question
- Start with local file, supplement with web data as needed

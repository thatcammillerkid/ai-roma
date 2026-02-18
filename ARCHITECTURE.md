# AI-Roma Architecture

This document explains how AI-Roma works under the hood: the agent roles, the routing logic, and how data flows through the system.

## System Overview

```
┌─────────────────────────────────────┐
│      User Question                  │
│  (slash command or conversational)   │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│      ORCHESTRATOR                   │
│  • Classify question type            │
│  • Select pipeline                   │
│  • Manage handoffs                   │
└────────────┬────────────────────────┘
             │
      ┌──────┴──────┬──────────┬──────────┬──────────┐
      │             │          │          │          │
      ▼             ▼          ▼          ▼          ▼
   PREDICT   RANKING    MATCHUP   TRADE    EXPLORE
   Pipeline Pipeline   Pipeline  Pipeline  Pipeline
      │             │          │          │          │
      ▼             ▼          ▼          ▼          ▼
   DATA_ACQ  DATA_ACQ   DATA_ACQ  DATA_ACQ  DATA_ACQ
      │             │          │          │          │
      ▼             ▼          ▼          ▼          ▼
   EDA        EDA       EDA      EDA       EDA
      │             │          │          │          │
      ▼             ▼          ▼          ▼          ▼
   EXP_DES   SKIP    EXP_DES   EXP_DES   SKIP
      │             │          │          │          │
      └─────────┬───┴──────┬───┴──────┬───┴─────────┘
                │          │          │
                ▼          ▼          ▼
           ANALYSIS_WRITER
           (Templated Reports)
                │
                ▼
           Final Output
        (Report + Charts)
```

## The Five Question Types & Pipelines

### 1. PREDICTION
**When**: "Who wins the championship?", "Which teams make the playoffs?", "Conference finals prediction"

**Pipeline**: `DATA_ACQ → EDA → EXP_DES → ANALYSIS_WRITER`

**Agents Used**:
- `data_acquisition`: Fetches team standings, W-L records, offensive/defensive profiles
- `eda_explorer`: Profiles each team's strengths/weaknesses; identifies outliers
- `experiment_designer`: Tests historical precedents ("teams with this profile have X% chance"), applies Pythagorean Projection
- `analysis_writer`: Produces ranked prediction with confidence tiers (HIGH/MEDIUM/LOW)

**Output Format**:
```
TLDR: [One sentence]
Key Finding: [Stats-backed]
Prediction:
  1. [Team A] (HIGH confidence) — [Reasoning]
  2. [Team B] (MEDIUM confidence) — [Reasoning]
  3. [Team C] (WATCH LIST) — [Reasoning with caveats]
```

---

### 2. PLAYER_RANKING
**When**: "Who's the MVP?", "Top 5 point guards", "Best rising stars"

**Pipeline**: `DATA_ACQ → EDA → ANALYSIS_WRITER` (skips `EXP_DES`)

**Agents Used**:
- `data_acquisition`: Fetches per-player stats, advanced metrics (TS%, usage, etc.)
- `eda_explorer`: Ranks players by relevant stats, identifies tiers
- `analysis_writer`: Produces numbered rankings with stat justifications

**Why skip experiment_designer?**
Player rankings don't require hypothesis testing—they're purely statistical. Skipping saves steps.

**Output Format**:
```
TLDR: [One sentence summary of the ranking]
Rankings:
  1. [Player] — [Key stats] ([Justification])
  2. [Player] — [Key stats] ([Justification])
  ...
Methodology: [2-3 sentences on weighting]
Notable Omissions: [Players just outside top N]
```

---

### 3. MATCHUP
**When**: "Lakers vs Celtics", "How does Denver match up against Boston?", "Who wins the series?"

**Pipeline**: `DATA_ACQ → EDA → EXP_DES → ANALYSIS_WRITER`

**Agents Used**:
- `data_acquisition`: Fetches head-to-head stats, strength-of-schedule, injury info
- `eda_explorer`: Compares teams side-by-side; identifies statistical advantages
- `experiment_designer`: Tests historical precedents for similar matchups; Pythagorean projection
- `analysis_writer`: Produces side-by-side breakdown with verdict + confidence

**Output Format**:
```
TLDR: [Who wins and why]
Tale of the Tape: [Stat comparison table]
Where [Team A] Wins: [3-5 advantages with stats]
Where [Team B] Wins: [3-5 advantages with stats]
The Verdict: [Team X in N games] (HIGH/MEDIUM confidence)
Risks: [What could flip this]
```

---

### 4. TRADE_IMPACT
**When**: "How did the [player] trade affect [team]?", "Was the deadline deal worth it?"

**Pipeline**: `DATA_ACQ → EDA → EXP_DES → ANALYSIS_WRITER`

**Agents Used**:
- `data_acquisition`: Fetches stats for traded player(s), team performance before/after
- `eda_explorer`: Compares team metrics pre-trade vs. post-trade
- `experiment_designer`: Tests historical impact of similar trades; projects future performance
- `analysis_writer`: Produces before/after analysis with verdict

**Output Format**:
```
TLDR: [Was it a good trade?]
Before the Trade: [Team stats]
After the Trade: [Team stats]
What Changed: [Specific stat shifts with context]
The Verdict: [Impact rating] (HIGH/MEDIUM confidence)
Caveats: [Sample size, context]
```

---

### 5. OPEN_EDA
**When**: "What does 3-point data tell us?", "Which teams are most efficient?", "Any surprising trends?"

**Pipeline**: `DATA_ACQ → EDA → ANALYSIS_WRITER` (skips `EXP_DES`)

**Agents Used**:
- `data_acquisition`: Fetches full dataset or relevant subset
- `eda_explorer`: Explores freely; generates visualizations, identifies patterns
- `analysis_writer`: Narrates findings in a natural, engaging way

**Why skip experiment_designer?**
Exploratory analysis is about discovery, not confirmation. No hypotheses to test.

**Output Format**:
```
TLDR: [Main insight]
The Question: [What was explored]
What We Found: [3-5 key insights with data]
So What?: [Why it matters, implications]
Next Steps: [Related questions to explore]
```

---

## Agent Definitions

### Orchestrator (`agents/orchestrator.md`)

**Role**: Master router and coordinator.

**Responsibilities**:
1. Read incoming user question
2. Classify into one of 5 types (PREDICTION, PLAYER_RANKING, MATCHUP, TRADE_IMPACT, OPEN_EDA)
3. Select the appropriate pipeline
4. Invoke agents in sequence
5. Pass outputs from one agent to the next
6. Handle errors (missing data, ambiguous questions, etc.)
7. Assemble final report

**Key Logic**:
```
IF question contains keywords like "championship", "playoff", "finals" → PREDICTION
ELIF question is about individual player(s) → PLAYER_RANKING
ELIF question compares two teams → MATCHUP
ELIF question involves a trade/roster move → TRADE_IMPACT
ELSE → OPEN_EDA
```

**Input**: Raw user question (string)
**Output**: Final report + visualizations

---

### Data Acquisition (`agents/data_acquisition.md`)

**Role**: Fetch and normalize all required data.

**Data Sources** (in priority order):
1. **Local file** (`./sportsref_download.xls`) — Sports Reference HTML export
   - Parse with `pd.read_html()` (never `pd.read_excel()`)
   - Columns: Team, G, MP, FG, FGA, FG%, 3P, 3PA, 3P%, 2P, 2PA, 2P%, FT, FTA, FT%, ORB, DRB, TRB, AST, STL, BLK, TOV, PF, PTS
   - Drop "League Average" row (index 30)
2. **basketball-reference.com** — Web scraping (standings, advanced stats, player data)
3. **nba.com/stats** — Secondary source for tracking data

**Normalization Steps**:
- Standardize team names (e.g., "LA Lakers" → "Los Angeles Lakers")
- Convert stats to numeric types (float/int)
- Add `Conference` column (Eastern/Western)
- Add `Division` column (Atlantic, Central, Southeast, Northwest, Pacific, Southwest)
- Remove rank suffixes/asterisks
- Sort by sensible defaults

**Handoff Output** (to next agent):
```python
{
  "teams_df": DataFrame,        # Main data
  "context": {
    "source": "local+web",
    "freshness": "2025-02-18",
    "teams_included": 30,
    "columns": ["Team", "Conference", "Division", "W", "L", "FG%", ...]
  }
}
```

---

### EDA Explorer (`agents/eda_explorer.md`)

**Role**: Statistical analysis and visualization.

**Analyses Performed**:
- **Offensive Profiling**: PTS, FG%, 3P%, FT%, pace, efficiency metrics
- **Defensive Profiling**: Opponent stats, rebounding, steals, blocks
- **Efficiency Metrics**: True Shooting %, AST/TOV, rebound differential
- **Contextual Analysis**: Games played, conference tiers, division standings

**Visualization Standards**:
- Max 3 charts per run
- Preferred types: scatter, bar, distribution plots
- Every chart has title, labeled axes, 1-sentence takeaway
- Style: `seaborn-v0_8-whitegrid` or similar

**Handoff Output** (to next agent):
```python
{
  "data_overview": "30 teams, 25 columns, no missing values",
  "top_findings": [
    "Boston offensive efficiency (TS% 0.615) is elite",
    "Denver defense is underrated (opp DRtg 110.5)",
    "Mid-tier teams cluster around +3.0 point differential"
  ],
  "recommended_hypotheses": [
    "Elite offense + league-average defense → playoff lock",
    "Teams with >3pt% > 36% have positive point differential"
  ],
  "key_viz": {"title": "Offensive Efficiency vs Wins", "path": "output/oe_wins.png"},
  "open_questions": [
    "Does TS% predict playoff seeding?",
    "Outliers (Orlando, Phoenix) — what explains their clustering?"
  ]
}
```

---

### Experiment Designer (`agents/experiment_designer.md`)

**Role**: Frame findings as testable hypotheses with confidence assessment.

**Experiment Types**:
1. **Historical Precedent** — "Of teams with profile X, Y% reached the finals"
2. **Scenario Analysis** — "If current trends continue, pythagorean projection is..."
3. **Natural Experiment** (trades) — "Pre-trade vs. post-trade performance delta"
4. **Comparative Analysis** (matchups) — "Gap on key dimensions, weighted by importance"

**Hypothesis Template**:
```
CLAIM: [One-sentence assertion based on data]
EVIDENCE: [Which stats support this]
TEST: [Experiment type and method]
CONFIDENCE: [HIGH/MEDIUM/LOW] — [Justification]
CAVEATS: [What could invalidate this]
```

**Guardrails**:
- Always state confidence tier
- Flag if sample size < 30
- Distinguish regular season from playoff readiness
- Account for regression to the mean
- Identify primary risks

**Handoff Output** (to next agent):
```python
{
  "hypotheses": [
    {
      "claim": "Boston will win the East",
      "confidence": "HIGH",
      "evidence": "TS% 0.615, defensive rating 109.2, +6.5 point differential",
      "test": "historical_precedent: Teams with profile X reached Finals 85% of time",
      "caveats": "Assumes no major injuries; regular season trends often regress in playoffs"
    }
  ],
  "confidence_summary": "HIGH (East prediction), MEDIUM (Finals matchup)",
  "risks": ["Injury to key player", "Playoff shooting variance"]
}
```

---

### Analysis Writer (`agents/analysis_writer.md`)

**Role**: Final report composition. Convert analysis into narrative.

**Output Templates**:

#### PREDICTION Template
```
TLDR: [One sentence summary]
The Question: [Why does this matter? 2-3 sentences]
The Data: [Freshness and limitations]
Key Findings: [3-5 stat-backed findings]
The Prediction: [Ranked list with confidence tiers]
What Could Change This: [2-3 risk factors]
Data Sources: [Links to sources]
```

#### PLAYER_RANKING Template
```
TLDR: [Ranking headline]
Rankings: [Numbered list with stats]
Methodology: [How you weighted stats]
Notable Omissions: [Players just outside top N]
```

#### MATCHUP Template
```
TLDR: [Who wins and why]
Tale of the Tape: [Side-by-side stat comparison]
Where [Team A] Wins: [3 advantages with stats]
Where [Team B] Wins: [3 advantages with stats]
The Verdict: [Final prediction with confidence]
```

#### TRADE_IMPACT Template
```
TLDR: [Was it good or bad?]
Before vs After: [Stat comparison table]
What Changed: [3-5 specific shifts]
The Verdict: [Impact rating with confidence]
Caveats: [Context and limitations]
```

#### OPEN_EDA Template
```
TLDR: [Main insight]
The Question: [What was explored]
What We Found: [3-5 findings with data]
So What?: [Implications]
Next Steps: [Related questions]
```

**Writing Principles**:
- Bold key statistics
- 1 TLDR that captures 80% of value
- Max 1000 words
- Include primary visualization
- End with honesty about unknowns

---

## Data Flow Example: PREDICTION Pipeline

```
User: "Who makes the conference finals?"
              │
              ▼
       ORCHESTRATOR
       (Type: PREDICTION)
              │
              ▼
    DATA ACQUISITION
    ┌──────────────────────────┐
    │ Fetch:                   │
    │ • Team stats (local .xls) │
    │ • Standings (web)        │
    │ • Advanced metrics (web) │
    └──────────────────────────┘
         Returns: teams_df, metadata
              │
              ▼
       EDA EXPLORER
    ┌──────────────────────────┐
    │ Analyze:                 │
    │ • Offensive profiles     │
    │ • Defensive profiles     │
    │ • Efficiency clusters    │
    │ • Chart top 10 teams     │
    └──────────────────────────┘
    Returns: findings, viz path, hypotheses
              │
              ▼
    EXPERIMENT DESIGNER
    ┌──────────────────────────┐
    │ Test:                    │
    │ • Historical precedent   │
    │ • Pythagorean projection │
    │ • Confidence tiers       │
    └──────────────────────────┘
    Returns: hypothesis statements, confidence, risks
              │
              ▼
    ANALYSIS WRITER
    ┌──────────────────────────┐
    │ Compose:                 │
    │ • TLDR + explanation     │
    │ • Ranked prediction      │
    │ • Risk factors           │
    │ • Source attribution     │
    └──────────────────────────┘
    Returns: Final report text
              │
              ▼
        User sees report
```

---

## Design Principles

### 1. **Modularity**
Each agent is independent. You can:
- Replace the data_acquisition agent with a different source
- Swap the analysis_writer template
- Add new question types without touching existing agents

### 2. **Separation of Concerns**
- **Data layer** (data_acquisition) handles all I/O
- **Analysis layer** (eda_explorer, experiment_designer) handles computation
- **Presentation layer** (analysis_writer) handles output formatting

### 3. **Pipeline Optimization**
Not every question needs all agents. PLAYER_RANKING and OPEN_EDA skip hypothesis testing because:
- Rankings are purely statistical (no hypotheses to test)
- Exploratory analysis is about discovery, not confirmation

### 4. **Confidence Transparency**
Every prediction includes:
- Confidence tier (HIGH/MEDIUM/LOW)
- Statistical evidence
- Caveats and risks
- No false certainty

### 5. **Composability**
Agents communicate via structured dictionaries (Python dicts or JSON). Easy to:
- Log agent outputs
- Debug handoffs
- Monitor data quality
- Replay analyses

---

## Extending AI-Roma

### Add a New Question Type
1. Edit `agents/orchestrator.md` — add classification logic
2. Define the pipeline (which agents to call, in order)
3. Create a new skill (`skills/my-new-skill/SKILL.md`) that calls the orchestrator

### Replace an Agent
1. Keep the same input format (DataFrame + context dict)
2. Return the same output structure (report text + metadata)
3. Update the orchestrator if handoff data changes

### Add a New Data Source
1. Modify `agents/data_acquisition.md` to fetch from your source
2. Normalize output to same DataFrame schema
3. Test with existing agents

---

## Next Steps

- **See it in action**: Check [examples/README.md](examples/README.md)
- **Set it up**: Follow [SETUP.md](SETUP.md)
- **Contribute**: See [CONTRIBUTING.md](CONTRIBUTING.md)

---

*AI-Roma: Modular, composable, domain-first agent architecture.*

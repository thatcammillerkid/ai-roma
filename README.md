# AI-Roma: Agentic Workflow Framework for NBA Analytics

**AI-Roma** is a modular agent framework that demonstrates how to build composable, multi-agent AI systems. It's specifically tuned for NBA analytics, but the architecture is a template for any domain analysis task.

## What It Does

AI-Roma answers complex sports questions by orchestrating specialized agents:
- **Data Acquisition**: Fetches and normalizes data from multiple sources
- **EDA Explorer**: Performs statistical analysis and visualization
- **Experiment Designer**: Frames findings as testable hypotheses with confidence tiers
- **Analysis Writer**: Produces polished, domain-specific reports

## Key Features

✨ **Modular Agent Design** — Each agent has one job; easy to extend or swap
📊 **Multi-Pipeline Architecture** — Different question types follow optimized paths
🎯 **Confidence-First Reporting** — Every prediction includes HIGH/MEDIUM/LOW confidence + caveats
🔄 **Local + Web Data** — Works with local files or fetches live data on demand
📈 **Templated Outputs** — Predictions, rankings, matchups, and trades use consistent formats

## Quick Start

### Installation

1. **Clone the repo**:
   ```bash
   git clone https://github.com/thatcammillerkid/ai-roma.git
   cd ai-roma
   ```

2. **Install Python dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up Claude Code** (see [SETUP.md](SETUP.md) for detailed instructions):
   - Copy the `skills/` directory into your Claude Code `.claude/skills/` folder
   - Copy the `agents/` directory into your Claude Code project

4. **Get sample data**:
   Download a Sports Reference stats export (HTML → save as `.xls`), place in project root as `sportsref_download.xls`

### Your First Query

Open Claude Code and ask:
```
AI-Roma, which teams are most likely to reach the conference finals?
```

Or use a slash command:
```
/nba-analyze
```

This triggers the **PREDICTION** pipeline:
1. **Data Acquisition** fetches standings + team stats
2. **EDA Explorer** profiles each team's offense/defense
3. **Experiment Designer** tests historical precedents
4. **Analysis Writer** produces a ranked prediction with confidence

## Available Commands

| Command | Purpose | Example |
|---------|---------|---------|
| `/nba-analyze` | Predict conference outcomes, general team analysis | "Who wins it all?" |
| `/nba-players` | MVP rankings, rising stars, breakout candidates | "Top 5 point guards" |
| `/nba-matchup` | Head-to-head team comparison | "Lakers vs Celtics" |
| `/nba-trade` | Trade/roster move impact analysis | "How did the [player] trade affect [team]?" |
| `/nba-explore` | Free-form exploratory analysis | "What does 3-point shooting tell us?" |

Or simply address the system naturally:
```
AI-Roma, how does Denver match up against Boston in a playoff series?
```

## Project Structure

```
ai-roma/
├── agents/                    # Core agent definitions
│   ├── orchestrator.md        # Master router (question → pipeline)
│   ├── data_acquisition.md    # Fetch & normalize data
│   ├── eda_explorer.md        # Statistical analysis
│   ├── experiment_designer.md # Hypothesis testing
│   └── analysis_writer.md     # Report composition
│
├── skills/                    # Claude Code slash commands
│   ├── nba-analyze/
│   ├── nba-explore/
│   ├── nba-matchup/
│   ├── nba-players/
│   └── nba-trade/
│
├── examples/                  # Sample queries & expected outputs
├── output/                    # Generated charts & artifacts
├── CLAUDE.md                  # Project configuration
└── requirements.txt           # Python dependencies
```

## How It Works

```
User Question (conversational or slash command)
           ↓
    ORCHESTRATOR
    (Classify question type → Select pipeline)
           ↓
   ┌──────────────────────────────┐
   ├─ DATA ACQUISITION            │
   ├─ EDA EXPLORER                │
   ├─ EXPERIMENT DESIGNER (opt)   │ ← Pipeline varies by question type
   └─ ANALYSIS WRITER             │
           ↓
    Final Report + Visualizations
```

Different question types use different pipelines:
- **PREDICTION** (conference finals, winner): All 4 agents
- **PLAYER_RANKING** (MVP, rising stars): Skip experiment designer
- **MATCHUP** (Lakers vs Celtics): All 4 agents
- **TRADE_IMPACT** (trade analysis): All 4 agents
- **OPEN_EDA** (exploratory): Skip experiment designer

See [ARCHITECTURE.md](ARCHITECTURE.md) for detailed pipeline specs.

## Data Sources

AI-Roma works with:
1. **Local Sports Reference export** (`sportsref_download.xls`) — parsed with `pd.read_html()`
2. **basketball-reference.com** — primary web source (standings, player stats)
3. **nba.com/stats** — secondary source (tracking data, clutch stats)

For setup instructions and how to provide your own data, see [SETUP.md](SETUP.md).

## Philosophy

**Truth-seeking over assumption.** Every prediction includes confidence tiers and caveats.
**Occam's Razor over complexity.** One clear chart with a takeaway beats 10 charts.
**Impact over dashboards.** Analyses are actionable, not decorative.

## Extending AI-Roma

### Add a New Question Type
1. Edit `agents/orchestrator.md` to add your question type
2. Update the pipeline selector to route to the right agent sequence
3. Add a new skill (slash command) in `skills/`

### Replace an Agent
Each agent is independent. To swap out, say, the analysis writer:
1. Keep the same input format (DataFrame + findings dict)
2. Return the same output structure (report string + artifacts)
3. Update the orchestrator handoff

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## Examples

See [examples/README.md](examples/README.md) for walkthroughs of 3 sample queries and expected output formats.

## Requirements

- Python 3.8+
- `pandas`, `matplotlib`, `seaborn` (see `requirements.txt`)
- Claude Code with skill support

## License

MIT (or your preferred license — customize as needed)

## Questions?

- **Setup issues?** See [SETUP.md](SETUP.md)
- **How does it work?** Read [ARCHITECTURE.md](ARCHITECTURE.md)
- **Want to add a feature?** See [CONTRIBUTING.md](CONTRIBUTING.md)

---

**Built with Claude Agent SDK.** An example of how to design composable, modular AI workflows.

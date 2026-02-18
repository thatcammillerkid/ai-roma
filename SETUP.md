# AI-Roma Setup Guide

This guide will get you up and running with AI-Roma on your local machine.

## Prerequisites

- **Python 3.8+** (download from [python.org](https://www.python.org/))
- **Claude Code** (the CLI tool; [install here](https://claude.com/claude-code))
- **Git** (for cloning the repo)

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/thatcammillerkid/ai-roma.git
cd ai-roma
```

### 2. Install Python Dependencies

```bash
pip install -r requirements.txt
```

Or, if you prefer using `pip3`:

```bash
pip3 install -r requirements.txt
```

**What gets installed?**
- `pandas` — Data manipulation and analysis
- `matplotlib` — Visualization
- `seaborn` — Statistical graphics
- `beautifulsoup4` — HTML parsing (for Sports Reference data)

### 3. Set Up Claude Code Integration

AI-Roma uses **Claude Code skills** (slash commands) and **agent definitions** to power its workflows. You need to tell Claude Code where to find them.

#### Option A: Manual Setup (Recommended for First-Time Users)

1. **Locate your Claude Code project directory**:
   - On macOS/Linux: `~/.claude/`
   - On Windows: `%USERPROFILE%\.claude\`

2. **Copy skills into Claude Code**:
   ```bash
   # Copy the skills folder from ai-roma
   cp -r skills/* ~/.claude/skills/

   # Verify structure (you should see these directories):
   # ~/.claude/skills/nba-analyze/SKILL.md
   # ~/.claude/skills/nba-explore/SKILL.md
   # ~/.claude/skills/nba-matchup/SKILL.md
   # ~/.claude/skills/nba-players/SKILL.md
   # ~/.claude/skills/nba-trade/SKILL.md
   ```

3. **Point Claude Code to the agents** (add to your Claude Code project):
   - Update your project's `CLAUDE.md` or project settings to reference the `agents/` folder in this repo
   - See [CLAUDE.md](CLAUDE.md) in this repo for the exact configuration

#### Option B: Symlink (For Active Development)

If you're extending AI-Roma, use symlinks instead of copying:

```bash
# Link skills
ln -s $(pwd)/skills/* ~/.claude/skills/

# Link agents (ensure orchestrator.md is accessible to Claude Code)
ln -s $(pwd)/agents ~/.claude/agents
```

This way, edits to `agents/` or `skills/` are immediately visible to Claude Code.

### 4. Get Sample Data (Optional)

AI-Roma works best with data. Here's how to provide it:

#### Option A: Use Sports Reference (Recommended)

1. Go to [basketball-reference.com/leagues/NBA_2025_per_game.html](https://www.basketball-reference.com/leagues/NBA_2025_per_game.html) (adjust year as needed)
2. Right-click the table → **Save as...** → Save as HTML, name it `sportsref_download.xls`
3. Move it to the project root:
   ```bash
   mv ~/Downloads/sportsref_download.xls .
   ```

**Important**: Save as HTML, not Excel. AI-Roma uses `pd.read_html()` to parse it.

#### Option B: Provide Your Own CSV

Create a CSV file with columns like: `Team, G, MP, FG%, 3P%, FT%, AST, STL, BLK, TOV, PTS`

Place it in the project root. The data_acquisition agent will detect and normalize it.

## Verify Installation

### Test 1: Python & Dependencies

```bash
python3 -c "import pandas, matplotlib, seaborn; print('✓ All libraries installed')"
```

### Test 2: Claude Code Integration

1. Open Claude Code
2. Type: `AI-Roma, hello` (or any greeting)
3. You should see Claude recognize the AI-Roma system

### Test 3: Run a Skill

1. In Claude Code, type: `/nba-explore`
2. You should see the skill prompt load
3. Follow the prompts to run an exploratory analysis

If this works, you're all set!

## Troubleshooting

### Issue: `ModuleNotFoundError: No module named 'pandas'`

**Solution**: Reinstall dependencies.
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Issue: Skills not showing up in Claude Code

**Solution**: Ensure skills are in the right location:
```bash
# Check that SKILL.md files exist
ls -la ~/.claude/skills/nba-*/SKILL.md
```

Each skill needs a `SKILL.md` file with YAML frontmatter:
```yaml
---
name: nba-analyze
description: Full NBA analytical pipeline for team analysis and predictions
---
```

### Issue: `pd.read_html()` fails when loading data

**Solution**: Ensure your Sports Reference file is saved as **HTML**, not Excel.
- File extension should be `.xls` or `.html`
- The file should be valid HTML (you can open it in a browser)
- If unsure, save a fresh copy from basketball-reference.com

### Issue: "Claude Code not found" or connection errors

**Solution**:
1. Ensure Claude Code is installed: `which claude-code` or `which claude`
2. Restart Claude Code and try again
3. Check your project's `CLAUDE.md` for correct configuration

## Next Steps

1. **Read the architecture**: See [ARCHITECTURE.md](ARCHITECTURE.md) for how agents work together
2. **Try examples**: See [examples/README.md](examples/README.md) for sample queries
3. **Explore the agents**: Open `agents/orchestrator.md` to understand the routing logic
4. **Extend it**: See [CONTRIBUTING.md](CONTRIBUTING.md) to add your own agents or skills

## Running Queries

### Via Slash Command

```
/nba-analyze
```

### Via Conversational Trigger

```
AI-Roma, which team has the best offensive efficiency?
```

### Via Specific Skill

```
/nba-players

Who are the top rising stars in the league?
```

## Common Use Cases

| Question | Recommended Command | Result |
|----------|-------------------|--------|
| "Who makes the conference finals?" | `/nba-analyze` | PREDICTION pipeline |
| "Who's the MVP?" | `/nba-players` | PLAYER_RANKING pipeline |
| "Lakers vs Celtics?" | `/nba-matchup` | MATCHUP pipeline |
| "Impact of [trade]?" | `/nba-trade` | TRADE_IMPACT pipeline |
| "3-point trends?" | `/nba-explore` | OPEN_EDA pipeline |

## Advanced: Customizing the Pipeline

If you want to modify how agents work:

1. **Edit agent definitions**: Modify `agents/*.md` files
2. **Update the orchestrator**: `agents/orchestrator.md` routes questions to agents
3. **Add new question types**: Add to the orchestrator's classification logic
4. **Create new skills**: Copy `skills/nba-analyze/SKILL.md` as a template

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidance.

## Need Help?

- **How does the system work?** → [ARCHITECTURE.md](ARCHITECTURE.md)
- **Examples of queries?** → [examples/README.md](examples/README.md)
- **Contributing new agents?** → [CONTRIBUTING.md](CONTRIBUTING.md)
- **Still stuck?** → Check the GitHub Issues page

---

Happy analyzing! 🏀

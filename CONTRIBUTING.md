# Contributing to AI-Roma

Thanks for your interest in extending AI-Roma! This guide walks you through how to add new agents, skills, or data sources.

## How to Contribute

### Option 1: Add a New Question Type

**Goal**: Support a new kind of NBA analysis (e.g., "Trade deadline value", "Injury impact")

**Steps**:

1. **Edit the orchestrator** (`agents/orchestrator.md`):
   - Add your new question type to the classification logic
   - Define which agents to invoke and in what order
   - Document the pipeline in the orchestrator's pipeline table

2. **Create a new skill** (`skills/my-new-type/SKILL.md`):
   - Copy an existing skill as a template
   - Update the YAML frontmatter:
     ```yaml
     ---
     name: my-new-type
     description: Your description here
     ---
     ```
   - Describe how the skill invokes the orchestrator with your new question type

3. **Test**:
   - Run your new skill in Claude Code
   - Verify the orchestrator routes to the correct agents
   - Ensure output matches your expected format

4. **Update documentation**:
   - Add your new question type to the pipeline table in [ARCHITECTURE.md](ARCHITECTURE.md)
   - Add an example query to [examples/README.md](examples/README.md)

**Example**: If you want to add "INJURY_IMPACT" analysis:
- Orchestrator: Add `elif "injury" in question.lower(): return INJURY_IMPACT`
- Skill: Create `skills/nba-injury/SKILL.md`
- Test: Ask "How does the [player] injury affect [team]?"

---

### Option 2: Replace or Improve an Agent

**Goal**: Swap out an agent with a better implementation

**Steps**:

1. **Understand the contract**:
   - Read the agent you're replacing in `agents/`
   - Note its input format (dict keys, DataFrame structure)
   - Note its output format (what it returns to the next agent)

2. **Write your new agent**:
   - Create a new `.md` file in `agents/` (or edit existing)
   - Keep the same input/output structure
   - Document your approach clearly

3. **Test**:
   - Run a skill that uses this agent
   - Verify the output format matches expectations
   - Ensure downstream agents can consume the output

4. **Update references**:
   - Edit `agents/orchestrator.md` if you changed agent names
   - Update [ARCHITECTURE.md](ARCHITECTURE.md) with the new agent's role

**Example**: Improving `agents/analysis_writer.md`:
- Change the template to include a "Confidence Dashboard"
- Keep output as a string (for compatibility)
- Test with `/nba-analyze` to ensure orchestrator can still consume it

---

### Option 3: Add a New Data Source

**Goal**: Fetch data from a new source (ESPN, NBA.com, local database, etc.)

**Steps**:

1. **Modify `agents/data_acquisition.md`**:
   - Add your source to the list of sources (with priority order)
   - Document the fetch logic (web scraping, API call, file read, etc.)
   - Normalize output to the same DataFrame schema
   - Handle errors gracefully (fallback to other sources)

2. **Test**:
   - Run a query that uses the new data source
   - Verify the DataFrame matches expected schema
   - Ensure downstream agents (EDA, etc.) work with the new data

3. **Document**:
   - Update [SETUP.md](SETUP.md) if users need to do anything special
   - Add data source to the "Data Sources" section of [README.md](README.md)

**Example**: Adding ESPN data:
- Write a function to fetch from ESPN API
- Normalize columns to match our schema
- Add as a secondary source in data_acquisition agent
- Update documentation with API key requirements

---

### Option 4: Add Example Queries

**Goal**: Help users understand how to use AI-Roma

**Steps**:

1. **Edit [examples/README.md](examples/README.md)**:
   - Add a new example query
   - Show the expected pipeline sequence
   - Include sample output (or screenshot)

2. **Test**:
   - Run the query in Claude Code
   - Capture the actual output
   - Include in the example doc

**Example**: Add a "Rising Stars" example:
```markdown
## Query: "Who are the top rising stars this season?"

**Skill**: `/nba-players`

**Pipeline**: DATA_ACQ → EDA → ANALYSIS_WRITER

**Expected Output**:
```
TLDR: Three guards lead the rookie/sophomore cohort.

Rankings:
1. [Player] — [Stats] — Reason
2. [Player] — [Stats] — Reason
...
```
```

---

## Code Style Guide

### Markdown Conventions

**Agent definitions** (`.md` files in `agents/`):
- Use clear section headers (`##`, `###`)
- Include responsibility statement at the top
- Document input/output formats explicitly
- Provide examples where helpful
- Keep under 500 lines per agent

**Skill definitions** (`.md` files in `skills/`):
- Start with YAML frontmatter (required):
  ```yaml
  ---
  name: skill-name
  description: One sentence about what this skill does
  ---
  ```
- Describe the skill's purpose
- Include example queries
- Keep under 200 lines

### Python Style (within agents)

If your agent includes Python code:
- Use `pandas` for data manipulation
- Use `matplotlib.pyplot` and `seaborn` for visualization
- Variable names: `snake_case`
- Functions: `snake_case()`
- Classes: `PascalCase`
- Follow PEP 8 conventions
- Add comments for complex logic

### Naming Conventions

- **Question types**: UPPERCASE_WITH_UNDERSCORES (e.g., `PREDICTION`, `PLAYER_RANKING`)
- **Agents**: lowercase with underscores (e.g., `data_acquisition`, `eda_explorer`)
- **Skills**: lowercase with hyphens (e.g., `/nba-analyze`, `/nba-players`)
- **Output artifacts**: descriptive_lowercase.png (e.g., `offensive_efficiency_scatter.png`)

---

## Testing Your Changes

### Test Checklist

Before submitting a pull request or sharing your changes:

- [ ] **Run a skill that uses your new code**: Does it complete without errors?
- [ ] **Check output format**: Does it match expected format from the agent contract?
- [ ] **Test edge cases**: What if data is missing? Ambiguous question?
- [ ] **Verify documentation**: Are new agents, skills, or question types documented?
- [ ] **Update examples**: Add a sample query if you added a new feature

### Debugging Tips

1. **Enable verbose logging**:
   - Add `print()` statements in your agent to see intermediate values
   - Claude Code shows all output

2. **Test isolated agents**:
   - Don't test the full pipeline; test agents one at a time
   - Manually pass data between agents to isolate issues

3. **Check data schemas**:
   - Print DataFrame columns: `print(df.columns.tolist())`
   - Check for missing values: `print(df.isnull().sum())`
   - Verify types: `print(df.dtypes)`

4. **Use the orchestrator as a reference**:
   - Look at how the orchestrator invokes agents
   - Ensure your agent follows the same contract

---

## Deployment

### Local Testing (Before Sharing)

```bash
# Verify all skills are in place
ls -la .claude/skills/*/SKILL.md

# Verify agents are accessible
ls -la agents/*.md

# Run a quick test in Claude Code
# (Open Claude Code and run: /nba-analyze)
```

### Sharing Your Changes

1. **Push to GitHub** (if you have access):
   ```bash
   git add .
   git commit -m "Add [feature description]"
   git push origin main
   ```

2. **Create a pull request**:
   - Describe your changes
   - Reference which agents/skills were modified
   - Include testing results

3. **Or open an issue**:
   - Describe the feature you'd like to add
   - Link to relevant code
   - Ask for feedback

---

## Common Patterns

### Pattern 1: Adding a Confidence Tier to Output

Many agents assess confidence in their findings. Use this format:

```
CONFIDENCE: [HIGH/MEDIUM/LOW]
JUSTIFICATION: [1-2 sentences explaining the tier]
CAVEATS: [What could make this wrong]
```

### Pattern 2: Fallback Data Sources

Data sources often fail. Use this pattern in `data_acquisition`:

```python
try:
    # Try primary source
    data = fetch_from_primary_source()
except Exception as e:
    # Fallback to secondary source
    data = fetch_from_secondary_source()
```

### Pattern 3: Templated Outputs

Each question type has a template. Follow it for consistency:

```
[TLDR]
[Key Findings]
[Detailed Analysis]
[Confidence Assessment]
[Caveats]
[Sources]
```

---

## FAQ

**Q: How do I add a new agent that sits between existing agents?**
A: Define its input/output contracts, add it to the pipeline in the orchestrator, and test thoroughly. You may need to update intermediate agent outputs to feed your new agent.

**Q: Can I create a new pipeline that doesn't use all agents?**
A: Yes! The orchestrator supports this. Define your pipeline in the orchestrator and create a skill for it.

**Q: What if I want to use a data source that requires authentication (API keys)?**
A: Store keys in a `.env` file (don't commit to GitHub). Update [SETUP.md](SETUP.md) to document the authentication requirement.

**Q: How do I handle large datasets?**
A: Use pandas efficiently: filter early, drop unnecessary columns, use appropriate dtypes. If data is too large, consider caching results locally.

**Q: What if my agent changes the data schema?**
A: Document the change in your agent's output section. Update downstream agents to expect the new schema. Test end-to-end.

---

## Support

- **Questions about architecture?** See [ARCHITECTURE.md](ARCHITECTURE.md)
- **Stuck on setup?** See [SETUP.md](SETUP.md)
- **Want to see examples?** See [examples/README.md](examples/README.md)
- **Need help?** Open a GitHub issue

---

**Happy hacking!** 🏀

AI-Roma is designed to be extended. Your improvements make it better for everyone.

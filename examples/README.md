# AI-Roma Example Queries

This guide walks you through 5 real-world examples using AI-Roma. Each example shows:
- The user query
- Which pipeline it triggers
- Expected output format
- Key insights to look for

## Example 1: Predict Conference Finalists (PREDICTION)

### Query
```
AI-Roma, which teams are most likely to reach the conference finals?
```

Or use the slash command:
```
/nba-analyze
```

### Pipeline Triggered
`DATA_ACQ → EDA → EXP_DES → ANALYSIS_WRITER`

### Expected Output Structure

```
TLDR: Four teams are elite-tier contenders; two dark horses could surprise.

Key Findings:
- Eastern Conference elite (Boston, Miami) have TS% > 0.615
- Western Conference bifurcated: Denver/OKC tier 1 vs. mid-tier cluster
- Defensive rating advantage correlates with playoff success (r=0.7)

The Prediction:

EASTERN CONFERENCE:
  1. Boston Celtics (HIGH confidence) — TS% 0.615, defensive rating 109.2, +6.5 differential
  2. Miami Heat (HIGH confidence) — Consistent mid-40s wins, strong clutch time
  3. Orlando Magic (MEDIUM confidence) — Surprising efficiency, young core, injury risk
  4. Philadelphia 76ers (WATCH LIST) — High ceiling but health concerns

WESTERN CONFERENCE:
  1. Denver Nuggets (HIGH confidence) — Defending champs, MVP in Jokic, +5.3 differential
  2. OKC Thunder (HIGH confidence) — Elite defense, efficient scoring, no injury red flags
  3. Golden State Warriors (MEDIUM confidence) — Curry can carry, but depleted bench
  4. Los Angeles Lakers (WATCH LIST) — Depth impressive, but big three injury history

Confidence Assessment:
- HIGH confidence: Teams with TS% > 0.61, defensive rating < 111, and no major injury concerns
- MEDIUM confidence: Solid metrics but one significant variable (injuries, depth, bench)
- WATCH LIST: High upside but elevated risk (health, small sample, shooting variance)

What Could Change This:
1. **Injury to star player**: East without Tatum or Luka shifts projections
2. **Mid-season trade deadline**: Addition of star-caliber player could vault WATCH LIST teams
3. **Playoff shooting variance**: 3P% can swing 3-4 percentage points from regular season

Data Sources:
- Team stats: basketball-reference.com (updated Feb 18, 2025)
- Efficiency metrics: NBA.com/stats
- Sample size: 70+ games per team (robust estimates)
```

### What To Notice
- **Confidence tiers** (HIGH/MEDIUM/WATCH) — not just rankings
- **Statistical basis** — every claim backed by numbers
- **Caveats** — what could make this wrong
- **Freshness** — when data was pulled
- **Sample size** — important for interpreting stats

---

## Example 2: MVP Rankings (PLAYER_RANKING)

### Query
```
AI-Roma, who should win the MVP award?
```

Or:
```
AI-Roma, top 5 point guards this season
```

Or use the slash command:
```
/nba-players
```

### Pipeline Triggered
`DATA_ACQ → EDA → ANALYSIS_WRITER` (skips experiment designer for efficiency)

### Expected Output Structure

```
TLDR: Jokic is the clear MVP frontrunner, but Tatum and Towns present compelling cases.

MVP RANKINGS:

1. Nikola Jokic (Denver)
   - Stats: 30.1 PPG, 12.8 RPG, 9.8 APG on 63.2% TS%
   - Case: Historic efficiency + playmaking. +6.3 per 100 possessions when on court.
   - Win shares: 15.2 (league leader)

2. Jayson Tatum (Boston)
   - Stats: 31.4 PPG, 8.9 RPG, 4.2 APG on 59.1% TS%
   - Case: Leading East; clutch time performance (team +7 in clutch with him)
   - Impact: Boston offense +8.3 ORtg when he plays

3. Karl-Anthony Towns (New York)
   - Stats: 28.7 PPG, 11.2 RPG on 61.8% TS%, 3P% 42.1%
   - Case: Elite shooting big; Knicks' core building block
   - Win probability added: Top 10 in clutch situations

4. Luka Doncic (Dallas)
   - Stats: 32.1 PPG, 8.4 RPG, 8.1 APG
   - Case: Scoring volume + efficiency, playmaking for teammates
   - Caveat: Lower on rankings due to team record (mid-tier West)

5. Shai Gilgeous-Alexander (OKC)
   - Stats: 29.3 PPG, 5.8 APG on 62.1% TS%
   - Case: Elite defense + scoring. Leading Western dark horse.
   - Efficiency metrics: True shooting % elite, turnover rate low

METHODOLOGY:
Weighted by: True Shooting % (40%), Win Shares (30%), team success (20%), narrative (10%)

Why This Weighting?
- TS% is the most predictive of individual impact (high correlation with team success)
- Win Shares captures overall contribution
- Team success matters for MVP voters
- Narrative = media momentum, clutch moments, storyline

NOTABLE OMISSIONS:
- Steph Curry: Elite shooter, but bench depth concerns limit offensive load
- Joel Embiid: 27.8 PPG on 56.8% TS%, but lower playmaking than top tier
- Damian Lillard: Strong stats, but LAL mid-tier record holds him back

NOT JUST STATS:
MVP voting considers narrative too. Jokic's return to form, Tatum's leadership of East, Towns' emergence as franchise player — all factor in.
```

### What To Notice
- **Specific stats** — not just eye test
- **Weighting explained** — why some stats matter more
- **Tied to winning** — MVP candidates help their teams
- **Notable omissions** — why strong candidates didn't make top 5
- **No false precision** — "top 5" not "top 5.3"

---

## Example 3: Head-to-Head Matchup (MATCHUP)

### Query
```
AI-Roma, if Boston and Denver meet in the Finals, who wins?
```

Or:
```
AI-Roma, Lakers vs Celtics playoff series — who wins in 7?
```

Or use the slash command:
```
/nba-matchup
```

### Pipeline Triggered
`DATA_ACQ → EDA → EXP_DES → ANALYSIS_WRITER`

### Expected Output Structure

```
TLDR: Denver in 6. Jokic's playmaking + defense overwhelms Boston's perimeter elite.

TALE OF THE TAPE:

┌─────────────────────┬──────────┬──────────┐
│ Metric              │ Boston   │ Denver   │
├─────────────────────┼──────────┼──────────┤
│ TS%                 │ 0.615    │ 0.621    │
│ Defensive Rating    │ 109.2    │ 108.8    │
│ Pace (possessions)  │ 101.2    │ 98.4     │
│ 3P% (leaders)       │ 39.8%    │ 37.2%    │
│ Rebound Diff        │ +3.2     │ +4.1     │
│ Point Differential  │ +6.5     │ +5.9     │
└─────────────────────┴──────────┴──────────┘

WHERE BOSTON WINS:
1. **Perimeter shooting**: Tatum + Holiday + White make 38%+ from 3. Denver's wing defense vulnerable.
2. **Clutch execution**: East playoffs hardened Boston. Experience matters in Finals.
3. **Transition defense**: Fast-break coverage, fewer allowed point advantage. Limits Denver run-outs.

WHERE DENVER WINS:
1. **Jokic matchup**: No Celtic can defend him 1v1. He'll average 27+ PPG. Every action runs through him.
2. **Ball movement**: Denver moves ball 23 passes/game vs Boston 21. Exhausts Boston's defense.
3. **Defensive switching**: Boston's smaller lineup gets exploited in post. Jokic posts up relentlessly.

SERIES PROJECTION:

Using historical precedent:
- Finals appearances with +0.6 TS% differential win 72% of the time
- Teams with superior ball movement win 68% of Finals

Denver Model: Jokic efficiency (TS 0.63) + defensive intensity + bench depth
Boston Model: Elite wing shooting + clutch experience + defensive versatility

**The Verdict**:
**Denver Nuggets in 6 games** (HIGH confidence: 72%)

**Why Denver**:
Jokic's playmaking creates systematic advantages. Boston can win 2-3 games on shooting variance and clutch play, but Denver's deeper, more efficient, and Jokic's almost impossible to defend in Finals intensity.

**What Would Change This**:
1. Jokic injury or foul trouble (changes the entire series)
2. Boston's 3-point shooting sustains at 39%+ (rare in Finals)
3. Denver's bench underperforms (role players under Finals pressure)

**Confidence Breakdown**:
- HIGH (72%): Denver likely wins
- MEDIUM (20%): Series goes to Game 7
- Celtics (8%): Upset is possible but unlikely given Jokic advantage
```

### What To Notice
- **Statistical comparison** — not just opinion
- **Matchup specifics** — which players matchup where
- **Precedent** — historical data backing the prediction
- **Clear winner** — but with confidence level, not certainty
- **Risk factors** — what could flip it

---

## Example 4: Trade Impact Analysis (TRADE_IMPACT)

### Query
```
AI-Roma, how did the James Harden trade to the Clippers affect LA?
```

Or:
```
AI-Roma, before and after the trade deadline deal, how is [team] different?
```

Or use the slash command:
```
/nba-trade
```

### Pipeline Triggered
`DATA_ACQ → EDA → EXP_DES → ANALYSIS_WRITER`

### Expected Output Structure

```
TLDR: Clippers improved offense (+3.8 ORtg) but defense took a hit (-1.2 DRtg). Net neutral on seeding; upside is Finals ceiling.

TEAM CONTEXT:
- Pre-trade record: 28-24 (before deadline)
- Post-trade record: 8-4 in first 12 games with Harden
- Expected full-season impact: +2-3 wins vs. pre-trade trajectory

BEFORE THE TRADE:
Offensive Rating: 112.4 (league average 114.2)
Defensive Rating: 108.9 (top 5)
3P%: 35.2%
Bench contribution: +1.2 per 100 poss

Kawhi + PG13 carried offense, but inconsistent depth scoring.

AFTER THE TRADE:
Offensive Rating: 116.2 (+3.8)
Defensive Rating: 110.1 (-1.2)
3P%: 37.1% (+1.9)
Ball movement (passes/game): 24.1 (was 22.3)

Harden's playmaking activates Kawhi + PG in transition. More efficient.

WHAT CHANGED:
1. **Playmaking surge** (+1.8 AST per 100) — Harden runs point guard duties, frees PG13 to move off-ball
2. **3-point volume** — Clippers take 8 more 3s per game with Harden, make 4-5 more per game
3. **Bench scoring** — Still weak (-0.9), but Harden's non-Kawhi/PG lineups run cleaner
4. **Defensive regression** — Lost a wing defender in trade, Harden's defense is ordinary (limiting +/-)
5. **Depth**: Bench still shallow, but starting 5 is now elite (Kawhi, PG, Harden + Batum/Zubac)

STATISTICAL IMPACT:

┌──────────────────────┬────────────┬────────────┬────────────┐
│ Metric               │ Pre-Trade  │ Post-Trade │ Change     │
├──────────────────────┼────────────┼────────────┼────────────┤
│ ORtg                 │ 112.4      │ 116.2      │ +3.8 ★★★   │
│ DRtg                 │ 108.9      │ 110.1      │ -1.2 ★     │
│ Net Rtg              │ +3.5       │ +6.1       │ +2.6       │
│ 3P%                  │ 35.2%      │ 37.1%      │ +1.9 ★★    │
│ Bench PPG            │ 31.2       │ 30.8       │ -0.4       │
│ Starter Net +/-      │ +7.2       │ +12.1      │ +4.9 ★★★   │
└──────────────────────┴────────────┴────────────┴────────────┘

THE VERDICT:
**Moderate Success** (MEDIUM-HIGH confidence: 68%)

Clippers improved floor (starting unit stronger) and ceiling (Finals team with Harden+Kawhi+PG). Regular season +2-3 wins likely. Playoff impact higher (starters play more).

Risk: Depth remains a liability against versatile West opponents (Denver, OKC). Harden's mid-season form not playoffs form.

PLAYOFF IMPLICATIONS:
- **Best case**: All three play 100% and Clippers are Finals contenders (top 15% scenario)
- **Base case**: Clippers make WCF, lose to Denver/OKC in 6 (65% scenario)
- **Downside**: Injuries recur, depth gets exposed, first-round exit (20% scenario)
```

### What To Notice
- **Before/after metrics** — specific stats changed
- **Net impact** — offense up, but defense down (trade-off)
- **Playoff vs regular season** — different implications
- **Scenarios** — best/base/worst cases
- **Caveats** — what could make projections wrong

---

## Example 5: Exploratory Analysis (OPEN_EDA)

### Query
```
AI-Roma, what's surprising about 3-point shooting this season?
```

Or:
```
AI-Roma, which teams are outliers in efficiency?
```

Or:
```
/nba-explore

What patterns do you see in the data?
```

### Pipeline Triggered
`DATA_ACQ → EDA → ANALYSIS_WRITER` (skips hypothesis testing)

### Expected Output Structure

```
TLDR: League-wide 3P% peaked in Jan, now declining due to defender adjustment.

THE QUESTION:
What does 3-point shooting data reveal about the current NBA?
Why does it matter? 3P shooting is the dominant offensive strategy. Trends here reshape playoff matchups.

WHAT WE FOUND:

1. **3P Volume Reached Historic High** (37.8 3PA/game, Feb 2025)
   - Up from 36.2 last season, 34.1 two seasons ago
   - Driving this: More pace-and-space schemes, small-ball lineups
   - Impact: Teams forcing taller defenders to perimeter; easier penetration drives

2. **3P% Declining Since Peak (Jan 39.2% → Feb 37.8%)**
   - Theory: Defenders adjusted to higher 3P volume
   - Switching more, playing tighter perimeter defense
   - Implies: 3P efficiency advantage is temporary; teams regress to mean

3. **Outliers Tell the Story**:
   ```
   High Volume + High Efficiency (Elite Shooters):
   - Boston (40.1% on 38.1 3PA) — Tatum/Holiday/White trio
   - Denver (38.9% on 36.4 3PA) — Jokic's spacing frees wings

   High Volume + Low Efficiency (Under-performing):
   - LA Lakers (33.2% on 37.1 3PA) — Bad spacing; forced shots
   - Charlotte (32.8% on 38.4 3PA) — Youth + poor defense = more bad long 2s
   ```

4. **Clustering Pattern**: Teams roughly bifurcate into "3P elite" (38%+) and "3P ordinary" (33-36%)
   - Elite teams: Boston, Denver, OKC, Golden State
   - Ordinary teams: Lakers, Spurs, Wizards
   - No middle ground; you're either elite or you regress

5. **Defensive Adaptation Hypothesis**:
   - Teams playing more man defense (not zone) to contest 3s
   - Switching on screens more frequent
   - Result: Fatigue on role players, better defense but less efficient offense for most teams
   - Winners: Teams with 4+ elite 3P shooters (can break through switching)
   - Losers: Teams relying on one hot shooter

SO WHAT?
If 3P% is regressing to the mean while volume stays high, playoff teams need:
1. **Elite 3P shooting core** (3+ guys at 38%+)
2. **Spacing through playmakers** (Jokic, Luka) not just volume
3. **Defensive versatility** to exploit switching

This favors Denver, Boston, OKC in playoffs. Mid-tier teams that rely on variance get exposed.

NEXT QUESTIONS TO EXPLORE:
- Does 3P% variance increase in playoffs? (Yes, empirically)
- Which defensive schemes limit 3P%? (Man + pressure > zone)
- How much does playmaking-driven spacing help? (Jokic case study)

DATA SOURCES:
- NBA.com/stats (team shooting data)
- basketball-reference.com (advanced stats)
- Tracking data: NBA player-tracking (limited access)
```

### What To Notice
- **Open-ended exploration** — not predicting, just discovering
- **Patterns + outliers** — statistical and visual
- **Implications** — why this matters
- **Hypotheses** — what to explore next
- **Accessible language** — explaining to non-data scientists

---

## How to Run These Examples

1. **Start Claude Code**
2. **Ask the query** (or run slash command)
3. **Wait for pipeline to execute** (30-60 seconds depending on data source)
4. **Read the output** and compare to expected structure
5. **Check output/ folder** for generated visualizations

## What's Next?

- Try your own query following these patterns
- Modify the queries (different teams, different seasons)
- Extend agents to add new analyses
- See [CONTRIBUTING.md](../CONTRIBUTING.md) for how to build new features

---

**Happy analyzing!** 🏀

These examples demonstrate the core AI-Roma pipelines. Your questions will follow similar patterns.

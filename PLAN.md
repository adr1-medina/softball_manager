# Softball manager app — MVP learning plan

Dec 20, 2026 · @Shy

## Overview

The MVP is a Python app that pulls your team's stats from the Elevated Softball site, lets you tick off who showed up tonight, and recommends a batting order with a short explanation of why. It runs on your iPhone in Pythonista. You build every line yourself; Claude explains, reviews and unblocks.

The plan has 11 parts (0–10), roughly 35–50 hours total. Each part teaches a set of Python skills and ends with something that runs. A test team of 15 fake players with randomizable stats is built early (Part 3) so every later part can be tested without touching the real site.

**MVP is done when:**

- You open Pythonista on your phone, run `main.py`, pick your team, and select who is present.
- The app fetches (or loads cached) stats and prints a recommended batting order with each player's key stats.
- The same app can switch to the 15-player test team, reroll its stats, and show how the recommendation changes.
- An analysis script compares lineup strategies across hundreds of random teams and shows which scores more runs.

**Learning goals:** core Python syntax, functions, data classes, modules, files (JSON/CSV), HTTP requests, randomness and seeds, simulation, sorting and optimization, unit tests, and a simple iPhone UI.

## Data source: the Elevated stats API

The Stats page loads its numbers from a JSON endpoint, so no HTML scraping is needed. One request returns every player in the league for a season (1,114 rows for 2026 as of today); you filter to your team in Python.

| Endpoint | Returns |
|---|---|
| `GET /api/player-stats/years` | Seasons available (2025, 2026) |
| `GET /api/player-stats?year=2026` | List of player objects for that season |

Each player object looks like this (one real row, trimmed):

```text
{"id": 11564, "name": "Talha Wahab", "team": "Cold Blooded", "division": "Competitive",
 "year": 2026, "gamesPlayed": 1, "plateAppearances": 1, "hits": 1, "doubles": 0,
 "triples": 0, "homeRuns": 0, "rbi": 1, "battingAvg": 1.0, "obp": 1.0, "slg": 1.0,
 "ops": 2.0, "qab": 1, "jerseyNumber": null, "strikeouts": null, "era": null, ...}
```

**What's missing, and how to derive it.** There are no walks, at-bats, runs or batting strikeouts. You can estimate what the lineup engine needs:

- At-bats ≈ `hits ÷ battingAvg`
- Walks ≈ `obp × plateAppearances − hits` (ignores sac flies; close enough for slo-pitch)
- Singles = `hits − doubles − triples − homeRuns`
- Outs ≈ `plateAppearances − hits − walks`

**Small samples.** A player who went 1-for-1 shows a 1.000 average. Before ranking anyone, blend their numbers toward the league average based on how many plate appearances they have (Part 5). This is the most important stats idea in the project.

**Be a good citizen.** This is an undocumented endpoint, so it can change without notice. Fetch at most once per session, cache the result to a file, and work from the cache. Ask the league if they mind before sharing the app with others.

## Tech stack and running it on iPhone

Write on your laptop, run on your phone with Pythonista 3. Pythonista runs Python 3.10 offline on iPhone and ships with `requests`, `matplotlib` and an iOS `ui`/`dialogs` module, which covers everything the MVP needs. Pyto is the alternative if you need pip packages, but its App Store reviews report frequent crashes.

| Piece | Choice | Why |
|---|---|---|
| Language | Python, written to be 3.10-compatible | Matches Pythonista; avoid 3.11+ features (e.g. `tomllib`, `ExceptionGroup`) |
| Dependencies | Standard library + `requests` only | Both available in Pythonista without installs |
| Laptop editor | IntelliJ IDEA + Python plugin | Debugger, inspections, built-in pytest runner, git UI; runs pytest |
| Tests | `pytest` on laptop; `unittest` also works on phone | pytest is nicer to learn with |
| Version control | git + a private GitHub repo | You already know git; gives you history and sync |
| Phone sync | iCloud Drive folder opened in Pythonista (or Working Copy app for git) | Edit on laptop, run on phone, no copy-paste |
| Phone UI | Console menu first, then `dialogs` for pickers/checklists | `dialogs.list_dialog(multiple=True)` gives a native "who's here" checklist |

**Workflow:** edit, run and test in IntelliJ on the laptop, commit, let the folder sync, run `main.py` in Pythonista. Keep phone-only code (`dialogs`, `console`) behind one small `ui_phone.py` module so everything else runs and tests on the laptop.

Later, if you want a real app icon or to share with teammates, the same core modules can sit behind a small web app (Flask or Streamlit) that you open in Safari and add to the Home Screen. That is a stretch goal, not MVP.

## Project structure

Data flows one way: a source (real API or fake team) produces `Player` objects, the stats layer cleans and adjusts them, the lineup engine picks an order, and the UI shows it.

```text
softball_manager/
├── models.py          # Player dataclass + derived stats (Part 2)
├── fake_team.py       # 15-player test team generator (Part 3)
├── storage.py         # save/load JSON + CSV, cache (Part 4)
├── fetch.py           # Elevated API client (Part 4)
├── stats.py           # cleaning, league averages, small-sample blending (Part 5)
├── lineup_rules.py    # rule-based batting order (Part 6)
├── simulator.py       # Monte Carlo game simulator (Part 7)
├── optimizer.py       # search for the best order using the simulator (Part 7)
├── analysis.py        # compare strategies over many random teams (Part 8)
├── ui_phone.py        # Pythonista dialogs; the only iPhone-specific file (Part 10)
├── main.py            # entry point: menu → pick team → attendance → lineup
├── config.py          # team name, season, lineup size, league rules
├── data/              # cached API responses, saved test teams
└── tests/             # pytest files, one per module (Part 9, but written as you go)
```

## The build, part by part

Work through the parts in order; each one depends on the last. Write the tests for a part while you build it, not at the end. When a part is done, paste your code to Claude for a review before moving on.

| Part | Topic | Est. hours |
|---|---|---|
| 0 | Setup | 2 |
| 1 | Python basics through box-score math | 5 |
| 2 | Modelling a player | 3 |
| 3 | Test team generator (15 players) | 5 |
| 4 | Files, caching and the Elevated API | 4 |
| 5 | Cleaning and small-sample adjustment | 3 |
| 6 | Lineup engine v1: rules | 3 |
| 7 | Lineup engine v2: simulate and optimize | 7 |
| 8 | Analysis of test output | 4 |
| 9 | Test suite clean-up | 3 |
| 10 | iPhone app | 4 |
| | **Total** | **~43** |

### Part 0 — Setup

**You'll learn:** installing Python, virtual environments, running scripts, the REPL.

- [x] Install Python 3.12 and IntelliJ IDEA with the Python plugin on the Windows laptop (write code that also runs on 3.10)
- [ ] Create the repo, a `.venv`, and install `requests` and `pytest`
- [ ] Install Pythonista 3 on the iPhone and open the synced project folder
- [ ] Write `hello.py` that prints your team name; run it on both laptop and phone

**Done when:** the same script runs in both places from the same folder.

### Part 1 — Python basics through box-score math

**You'll learn:** variables, numbers, strings, f-strings, lists, dicts, `for` loops, `if`, functions, `sorted()` with `key=`.

- [ ] Hand-type 3 players as dicts (`{"name": ..., "pa": ..., "h": ..., "doubles": ...}`)
- [ ] Write `avg()`, `obp()`, `slg()` and `ops()` functions; handle zero plate appearances
- [ ] Print a neat table with f-string alignment, e.g. `f"{name:<15}{avg:.3f}"`
- [ ] Sort the players by OPS, highest first

**Done when:** your numbers match the Elevated site for one real player you copy in by hand.

### Part 2 — Modelling a player

**You'll learn:** `@dataclass`, type hints, `@property`, `@classmethod`, modules and imports.

- [ ] `models.py` with a `Player` dataclass holding raw counts (PA, H, 2B, 3B, HR, RBI, GP)
- [ ] Properties for singles, estimated walks, at-bats, outs, AVG, OBP, SLG, OPS
- [ ] `Player.from_api(row: dict)` that maps the API's camelCase keys to your fields
- [ ] Rewrite Part 1's script to use `Player` objects

**Done when:** `Player.from_api(sample_row).obp` matches the row's own `obp` within 0.01.

### Part 3 — Test team generator (15 players)

**You'll learn:** `random`, seeds and reproducibility, constraints and validation, list comprehensions.

- [ ] `fake_team.py` with `make_team(size=15, seed=None)` returning a list of `Player`
- [ ] Player archetypes (slugger, contact, gap hitter, average, weak) with stat ranges — see [Test team and analysis plan](#test-team-and-analysis-plan) below
- [ ] Guarantee valid stats: hits ≤ PA, extra-base hits ≤ hits, walks ≥ 0
- [ ] `reroll(team, names=None)` to re-randomize everyone or chosen players; a `--seed` option so a run can be repeated exactly

**Done when:** `make_team(seed=42)` returns the same 15 players every time, and 1,000 random teams pass your validity checks.

### Part 4 — Files, caching and the Elevated API

**You'll learn:** `pathlib`, `json`, `csv`, `requests`, HTTP status codes, `try/except`, timeouts, timestamps.

- [ ] `storage.py`: save and load a team to JSON and CSV (CSV opens in Numbers or Excel for eyeballing)
- [ ] `fetch.py`: `get_season(year)` calls `/api/player-stats?year=...` with a 10-second timeout
- [ ] Cache the response to `data/stats_<year>.json` with a fetched-at time; reuse it if under 12 hours old
- [ ] `list_teams()` and `get_team(name)`; handle no network by falling back to the cache with a warning

**Done when:** airplane mode on the phone still shows your team from the cache.

### Part 5 — Cleaning and small-sample adjustment

**You'll learn:** aggregation, averages over a list, writing a formula as code, docstrings.

- [ ] Compute league per-PA rates for singles, doubles, triples, HR, walks and outs (from your division only)
- [ ] Blend each player toward the league rate: `adjusted = (player_count + K × league_rate) ÷ (PA + K)`, starting with K = 30 PA
- [ ] Store the six adjusted rates on the player; they must sum to 1.0
- [ ] Print raw vs adjusted OBP side by side for your team and check the 1-for-1 players come back to earth

**Done when:** every player has six rates that sum to 1.0, and low-PA players sit near league average.

### Part 6 — Lineup engine v1: rules

**You'll learn:** sorting by multiple keys, `lambda`, building explanation strings, `config.py` constants.

- [ ] Input: the players present tonight; lineup size from config (bat everyone, or a fixed 10)
- [ ] A simple baseline: sort by batting average (what most captains do)
- [ ] A sabermetric rule set adapted for slo-pitch: your three best hitters by adjusted OBP and power bat 1, 2 and 4; the next two bat 3 and 5; everyone else follows in descending order of on-base rate
- [ ] Return each slot with a one-line reason, e.g. `"1. Kareem — highest OBP (.696), gets the most PAs"`

**Done when:** any set of 9–15 present players gives a valid order with every player exactly once.

### Part 7 — Lineup engine v2: simulate and optimize

**You'll learn:** Monte Carlo simulation, `random.choices` with weights, game state as data, loops inside loops, timing with `time.perf_counter`, hill-climbing search.

- [ ] `simulator.py`: play one half-inning — each batter draws an outcome from their six adjusted rates; move runners with simple rules (single: runners advance 1, runner on 2nd scores 60% of the time; double: runners advance 2; triple and HR clear the bases; walk: forced runners only); stop at 3 outs
- [ ] Play a 7-inning game carrying the lineup position between innings; add the league's run limit per inning to `config.py` if Elevated uses one
- [ ] `expected_runs(lineup, games=2000, seed=...)` returns average runs per game
- [ ] `optimizer.py`: 10 batters have 3.6 million possible orders, too many to try. Start from the Part 6 order, try every pair swap, keep any swap that scores more, repeat until nothing improves
- [ ] Time it on the laptop and the phone; tune `games` so the phone answers in under 30 seconds

**Done when:** the optimizer never returns an order that scores worse than its starting order (with the same seed), and it runs on the phone in under 30 seconds.

### Part 8 — Analysis of test output

**You'll learn:** experiment design, aggregating results, simple statistics, `matplotlib` charts.

- [ ] `analysis.py` runs the strategies in [Test team and analysis plan](#test-team-and-analysis-plan) below against hundreds of random teams
- [ ] Print a summary table and draw one chart of runs per game by strategy
- [ ] Run the sensitivity checks described below

**Done when:** you can say, with a number, how many runs per game the optimized order is worth over sorting by average.

### Part 9 — Test suite clean-up

**You'll learn:** pytest fixtures, parametrized tests, testing randomness with seeds, edge cases.

- [ ] A shared fixture that builds the seeded 15-player test team
- [ ] Stats tests: derived numbers for a known player; zero-PA player doesn't crash
- [ ] Generator tests: 1,000 seeds all valid; same seed gives the same team
- [ ] Simulator sanity: a team of all-outs scores 0; a team of all-HR hitters hits the run limit (or scores every PA if none)
- [ ] Lineup tests: every present player appears exactly once, for 9 to 15 players

**Done when:** `pytest` passes in one command and covers every module except `ui_phone.py`.

### Part 10 — iPhone app

**You'll learn:** Pythonista's `dialogs` and `console` modules, keeping platform code at the edge, a small state machine for menus.

- [ ] `main.py` menu: Real team / Test team / Reroll test team / Quit
- [ ] Real team: pick your team from `list_teams()`, then a multi-select checklist of who's present
- [ ] Show the recommended order with reasons and each player's adjusted OBP and SLG; option to compare against the by-average order and show the runs-per-game difference
- [ ] Save the last lineup to `data/` so you can pull it up at the field without re-running
- [ ] Add a Home Screen shortcut that runs `main.py`

**Done when:** at the diamond, you can go from tapping the icon to a batting order in under a minute.

## Test team and analysis plan

The test team is 15 players built from archetypes, so random rosters look like real slo-pitch rosters instead of noise. Starting ranges below are anchored to the 2026 Competitive leaderboard (top hitters around .700–.770 AVG); tune them once you've loaded your own division's real numbers in Part 5.

| Archetype | Count in 15 | AVG | Extra-base hits / hit | HR / hit | Walks / PA |
|---|---|---|---|---|---|
| Slugger | 2 | .600–.750 | 35–50% | 10–20% | 2–6% |
| Contact / table-setter | 3 | .650–.770 | 10–20% | 0–3% | 3–8% |
| Gap hitter | 3 | .580–.700 | 25–35% | 2–8% | 2–5% |
| Average | 4 | .500–.620 | 10–25% | 0–5% | 2–6% |
| Weak bat | 3 | .350–.500 | 0–10% | 0–2% | 1–5% |

Each player also gets a random PA total (15–90) so the small-sample adjustment gets exercised. Names can be "Player 01" to "Player 15" or drawn from a list.

**Randomization controls:**

- `seed` — the same seed always produces the same team
- `reroll(team)` — new stats for everyone, archetypes kept
- `reroll(team, names=["Player 07"])` — new stats for one player only
- `shuffle_archetypes=True` — random mix of archetypes instead of the fixed counts

**Strategies compared in Part 8:**

1. Random order (the floor)
2. Sorted by batting average
3. Rules engine (Part 6)
4. Optimized by simulation (Part 7)

**Experiment:** for 300 seeded teams, score each strategy with the same simulation seed and 2,000 games. Report mean runs per game per strategy, the average gain of each over "sorted by average", and how often the optimizer beats the rules engine.

**Sensitivity checks:**

- Reroll one player from weak to slugger: where does he move, and how many runs does the team gain?
- Shrink the roster to 10 present players: does the gap between strategies grow or shrink?
- Change K in the small-sample blend (10, 30, 60): how much does the recommended order change for your real team?
- Run the same lineup with 500 vs 2,000 vs 10,000 games to see how much the answer wobbles from randomness alone.

Expect the gaps to be small, often a fraction of a run per game. The point of the analysis is to know how much the order really matters before trusting it.

## Risks, open questions and next steps

**Risks**

- The API is undocumented and could change shape or move. Keep all parsing in `Player.from_api()` so a change means one fix.
- No walks or runs in the data means the walk estimate is approximate. Compare it against a few players you know.
- Pythonista runs slower than a laptop. The simulator may need fewer games or a smarter search on the phone.

**Open questions for you**

- Which team and division are you on? That sets the default filter and the league averages.
- Does Elevated have a per-inning run limit or an open inning? That changes the simulator.
- Does your league bat everyone present, or only the 10 on the field?

**Stretch goals after the MVP**

- Defensive positions and a field chart
- Opponent scouting from the same API (their top hitters)
- Game-by-game stat entry for players the league doesn't track yet
- A small web version for teammates, added to the Home Screen from Safari

## Working with Claude

- Start each part by asking for a short explanation of its concepts with small examples, not the solution.
- When stuck, paste the code and the full error message.
- When a part is done, paste it for a review against its "Done when" line.

Sources: Elevated Softball Association stats · Pythonista 3 on the App Store · Pyto on the App Store

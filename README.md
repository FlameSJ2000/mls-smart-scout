# MLS Smart Scout
![Python: 3.11](https://img.shields.io/badge/Python-3.11-3776AB)
![Jupyter: Notebooks](https://img.shields.io/badge/Jupyter-Notebooks-F37626)
![scikit-learn: Similarity](https://img.shields.io/badge/scikit--learn-Similarity-0F6CBD)
![Power BI: Dashboard](https://img.shields.io/badge/Power%20BI-Dashboard-D9B600)
![Case Study: Austin FC](https://img.shields.io/badge/Case%20Study-Austin%20FC-00B140)
[![License: MIT](https://img.shields.io/badge/License-MIT-44AA00)](LICENSE)
![Status: Completed](https://img.shields.io/badge/Status-Completed-44AA00)

A recruitment tool that ranks MLS players by how well they fit a club's needs, playing style, coach and budget. It uses public data only.

**Case study:** Austin FC declined Ilie Sánchez's option after the 2026 season. Who should play in midfield next?

**[Read the one-page Austin FC report](documentation/reports/Austin_FC_Report.pdf)**

![Find Similar Players page of the dashboard](dashboard/images/04_find_similar_players.png)

## What it found

- **Midfield is Austin FC's top need.** It scored 60 out of 100, the highest of five position groups under all four weightings tested.
- **Alonso Coello (Toronto FC) is the first recommendation, and Owen Gene (Minnesota United) the second.** Coello has the best coach fit of the 20 candidates.
- **The top score is not the first pick.** Kai Trewin ranks first in the model, but he had ankle surgery in July 2026 and New York City FC uses him as a defender. The final order is a judgment made on top of the score.

| Player | Overall | Style match | Coach fit | Affordability |
|---|---|---|---|---|
| Kai Trewin | 71 | 62 | 73 | 84 |
| Alonso Coello | 69 | 54 | 77 | 82 |
| Niklas Dorsch | 68 | 83 | 70 | 41 |
| Owen Gene | 67 | 55 | 75 | 76 |

## Dashboard

A five-page Power BI dashboard. One club selector controls every page.

| Page | Question |
|---|---|
| League Overview | Where does the club stand? |
| Team Needs | Which position comes first? |
| Player Profile | What kind of player is this? |
| Find Similar Players | Who could replace them? |
| Team Payroll | Where does the money go? |

![League Overview](dashboard/images/01_league_overview.png)
![Team Needs](dashboard/images/02_team_needs.png)
![Player Profile](dashboard/images/03_player_profile.png)
![Team Payroll](dashboard/images/05_team_payroll.png)

## How it works

1. **Compare like with like.** 467 outfield players with more than 900 minutes in the 2026 regular season, measured per 90 minutes and only against their own position.
2. **Team needs.** Departures (40%), quality of the remaining players (30%), age (15%) and depth (15%).
3. **Style match.** Cosine similarity on 10 standardized statistics. The target keeps Sánchez's style but raises key passes to the midfield average.
4. **Coach fit.** Percentiles weighted to reflect Jim Curtin's stated principles: win the ball (40%), use the ball (25%), attack (20%) and set pieces (15%, using height).
5. **Affordability.** 2026 pay against the 2027 Targeted Allocation Money ceiling, after checking open roster slots.
6. **Overall score.** Style match (40%), coach fit (35%) and affordability (25%).

The weights are project choices, not an industry standard. Each score was tested with other weightings: Trewin, Coello, Dorsch and Gene stayed in the top five every time.

## Data

| Source | Used for | As of |
|---|---|---|
| [American Soccer Analysis](https://www.americansocceranalysis.com/) | Performance statistics | 2026 regular season |
| [MLSPA Salary Guide](https://www.mlsplayers.org/salary-guide) | Pay | October 9, 2026 |
| MLS Club Roster Profiles (PDF) | Contracts and roster status, 30 clubs | September 15, 2026 |
| [Austin FC Roster Profile](https://www.austinfc.com/club/roster-profile) | Open roster slots | December 26, 2026 |
| MLSsoccer.com eligible player lists | Free agents, waivers, Re-Entry | December 21, 2026 |

The data files belong to their sources and are not included here. The Power BI file is left out too, because it contains the same data. `01_fetch` collects the statistics, pay, Austin FC roster and available players from live pages, so a later run will return newer data. `08_powerbi_export` also needs two roster files (`club_rosters.csv` and `club_slots.csv`) that were prepared separately from the MLS PDF.

## Run it

```bash
conda create -n mls-scout python=3.11
conda activate mls-scout
pip install -r requirements.txt
```

Run the notebooks in order, from the `notebooks` folder.

| Notebook | Purpose |
|---|---|
| `01_fetch` | Collect the raw data |
| `02_clean` | Match player names across sources and build the player table |
| `03_team_needs` | Score each position group for 30 clubs |
| `04_similarity` | Find similar players and style groups |
| `05_coach_fit` | Score fit with the coach |
| `06_budget_fit` | Check pay and roster slots |
| `07_ranking` | Combine the scores |
| `08_powerbi_export` | Export the dashboard tables |

## Limits

- Public data does not measure pressing, running or set-piece skill.
- Trade cost and the club's real budget are unknown.
- The 2027 Targeted Allocation Money ceiling ($1,883,438) is an estimate based on the 2026 formula.
- The shortlist covers one case, replacing Sánchez. Coach fit uses Curtin's weights for every club.
- Rosters change quickly in the offseason. Check a player's status before relying on it.

## Tools

Python (pandas, scikit-learn, RapidFuzz, itscalledsoccer), Jupyter, Power BI (DAX, Power Query).

## License

The code is available under the [MIT License](LICENSE). The data belongs to its sources and is not covered by this license.

## Author

Siripaiboon Janpetch · [LinkedIn](https://www.linkedin.com/in/siripaiboon-janpetch) · [GitHub](https://github.com/FlameSJ2000)

This is an independent project. It is not affiliated with Austin FC or MLS.

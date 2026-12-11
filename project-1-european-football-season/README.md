# Project 1: One Season of European Football

**Data:** 6,020 matches from the 2025/26 European season across 44 competitions, with one row per match keyed on `game_id`.

## What I did

- **Audited the data.** I dropped 54 matches dated outside the 2025/26 season, 53 of them from 2021. I mapped where values are missing: club positions are 100% missing, and attendance is missing for 28.5% of domestic cup games.
- **Engineered features:** match-level `total_goals` and `goal_difference`.
- **Answered three questions** using metrics I defined myself.

## Findings

- **Home advantage is real.** Home teams outscore away teams by 0.289 goals per match (p < 0.01). Spain's top league (ES1) has the largest gap.
- **Rest doesn't matter much.** Teams on short rest (under 3 days) won 37.9% of the time, compared with 36.9% after long rest (p = 0.70).
- **The crowd effect isn't causal.** Attendance and home goal difference are weakly correlated (r ≈ 0.17), but the correlation disappears within stadium-size tiers. Bigger clubs draw bigger crowds and also win more.

![Home advantage by league](figures/home_advantage_by_league.png)

## Files

- `project1.ipynb`: full analysis with outputs, ending with my project journey

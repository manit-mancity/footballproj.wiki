# Results & Output

## 🖥️ Screenshots

> 📌 Add screenshots from your running application here. Upload images to the GitHub wiki's image folder and reference them like:
> `![Dashboard](images/dashboard.png)`

### Dashboard
- Stats strip showing total teams, players, and tracked teams.
- Pinned teams listed with country badge.
- Top 5 scorers with goals and assists pills.
- Navigation links to Compare, Select Teams, Import Players.

### UCL Team Selector (`/select-teams/`)
- Table of all 36 UCL 2024/25 clubs.
- Search bar filters by team name or country in real time.
- Country dropdown filters by nation.
- Selected row highlights in blue; counter updates live.

### Player Import (`/add-player/`)
- Drag-and-drop CSV upload zone.
- Preview table shows name, team, matches, goals, assists, G+A, goals/game, rating badge, and status (✓ Ready / ⚠ error).
- Invalid rows (team not found, missing name) are flagged and excluded from the confirm save.

### Player Detail (`/player/<id>/`)
- Player name, team, and match count.
- Goals, Assists, G+A, Goals/Game, Assists/Game cards.
- Performance rating badge (Excellent / Good / Average / Poor).
- Animated progress bars for goal contributions, goals per game, and assists per game.

### Compare (`/compare/`)
- Tabs for Teams and Players.
- Side-by-side dropdowns; clicking **Compare Teams** builds the full table instantly.
- Sections: Match Record, Goals, Shooting & Chances, Defence, Possession & Style, Discipline, Squad.
- Winning side value highlighted in the team's colour (blue for A, pink for B).
- Animated bar rows for visual weight comparison.

---

## 📊 Performance Metrics

| Metric | Value |
|--------|-------|
| Page load time (dashboard, seeded DB) | < 100ms |
| CSV import — 70 players preview render | < 200ms |
| Compare page client-side render | < 50ms (no server request) |
| Database size (36 teams, 70 players) | ~200 KB |
| Lines of Python (views + models + forms + commands) | ~600 |
| Lines of HTML/CSS/JS (all templates) | ~2,500 |

---

## 🔬 Observations

- The performance rating formula rewards high-volume contributors (strikers) more than creative midfielders, since goals have a higher weight than assists. A future improvement could introduce position-aware weighting.
- The client-side compare approach (embedding all data as `data-*` attributes) is fast but would not scale well if the team count grew to thousands — an API call per comparison would be more appropriate at larger scale.
- SQLite is sufficient for a single-user local deployment. For multi-user deployment, migrating to PostgreSQL would require only changing `DATABASES` in `settings.py`.
- The `seed_team_stats` command uses approximate statistics aligned with the UCL 2024/25 league phase. Exact figures may differ slightly from official UEFA data.

---

## 📋 Sample Outputs

### Top 5 Players (by goals, from sample data)

| Player | Team | Goals | Assists | Rating |
|--------|------|-------|---------|--------|
| Viktor Gyokeres | Sporting CP | 43 | 15 | Excellent |
| Harry Kane | Bayern Munich | 36 | 8 | Excellent |
| Kylian Mbappé | Real Madrid | 31 | 9 | Excellent |
| Serhou Guirassy | Borussia Dortmund | 28 | 5 | Excellent |
| Erling Haaland | Manchester City | 27 | 5 | Excellent |

### Team Comparison — Liverpool vs Real Madrid (UCL League Phase)

| Stat | Liverpool | Real Madrid |
|------|-----------|-------------|
| Matches Played | 8 | 8 |
| Wins | 6 | 5 |
| Goals Scored | 22 | 19 |
| Goals Conceded | 6 | 14 |
| Clean Sheets | 3 | 2 |
| Shots on Target | 61 | 55 |
| Avg Possession | 60.1% | 56.9% |
| Yellow Cards | 9 | 12 |

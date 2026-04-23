# Future Scope

## 🚀 Possible Improvements

### 1. Live Data Integration
Connect to a football data API (e.g., **API-Football**, **football-data.org**, or **StatsBomb**) to automatically sync team and player statistics at the start of each match week. This would eliminate the need for manual CSV imports and seed commands.

### 2. User Authentication & Multi-User Support
Add Django's built-in authentication system to support multiple users, each with their own tracked teams, player watchlists, and dashboard. Migrate from SQLite to **PostgreSQL** for concurrent write support.

### 3. Advanced Player Metrics
Extend the `Player` model to store defensive stats (tackles, interceptions, clearances), creative stats (key passes, dribbles completed, chances created), and physical stats (distance covered, sprints). Update the rating formula to be position-aware — a goalkeeper's rating should weigh clean sheets and saves, not goals and assists.

### 4. Expected Goals (xG) Integration
Add xG and xA (expected assists) fields to players. These metrics are more predictive of future performance than raw totals and are now standard in professional scouting. Display xG vs actual goals to identify over/under-performing players.

### 5. Interactive Charts
Replace the CSS progress bars in the player detail and compare pages with interactive **Chart.js** or **D3.js** visualisations — radar charts for player profiles, grouped bar charts for team comparisons, and trend lines for performance over time.

### 6. Match Log
Add a `Match` model to record individual match results. This would enable time-series analysis — form over the last 5 games, home vs away splits, and goals-per-game trends across a season.

### 7. Watchlist & Alerts
Allow users to pin specific players for scouting and set threshold alerts (e.g., "notify me if a player scores 20+ goals"). Email or in-app notifications could be implemented using Django signals and Celery for async task processing.

### 8. PDF / CSV Export
Add export buttons to download the current dashboard, a player's analytics card, or a comparison result as a formatted **PDF** or **CSV** — useful for presenting scouting reports.

### 9. Mobile App
Build a companion React Native or Flutter app that consumes a Django REST Framework API, enabling scouting on the go from a phone or tablet.

### 10. Deployment
Deploy to a cloud platform (**Heroku**, **Railway**, or **AWS**) with PostgreSQL, gunicorn, and nginx so the application is accessible from any device — not just localhost.

---

## 🔬 Research Opportunities

- **Performance prediction model** — Train a regression model to predict end-of-season goals/assists from mid-season stats, using the growing player dataset as training data.
- **Team style clustering** — Apply k-means clustering to team stats (possession, shots, fouls, corners) to group teams by playing style and surface tactical patterns.
- **Transfer value estimation** — Combine age, rating, position, and performance trends to generate a rough transfer market value estimate for each player.

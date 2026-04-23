# Demo

## 🎬 Video Demo

> 📌 Record a walkthrough of your application and upload it to YouTube or Google Drive. Paste the link below.

**Demo Video:** [Link to be added]

Suggested walkthrough script (3–5 minutes):
1. Show the dashboard with seeded data (teams, players, stats strip).
2. Navigate to **Select Teams** — search, filter by country, select 4–5 teams, save.
3. Return to dashboard — show tracked teams appearing in the My Teams section.
4. Navigate to **Import Players** — upload `sample players.csv`, walk through the preview table (point out a valid row and an error row), confirm import.
5. Click a player name from the dashboard Top Players list — show the player detail card and rating.
6. Navigate to **Compare** — select Real Madrid vs Liverpool, click Compare Teams. Walk through each stat section. Switch to Players tab and compare two top scorers.

---

## 🖼️ Screenshots

> Upload screenshots to your GitHub wiki's `images/` folder and insert them here.

```markdown
![Dashboard](images/dashboard.png)
![Team Selector](images/select-teams.png)
![Player Import Preview](images/add-player-preview.png)
![Player Detail](images/player-detail.png)
![Team Compare](images/compare-teams.png)
![Player Compare](images/compare-players.png)
```

---

## 🗂️ GIF Previews

> Short GIFs (created with LICEcap, Recordit, or ScreenToGif) work well for showing interactions like:
> - The search/filter on the team selector updating in real time.
> - The CSV drag-and-drop upload triggering the preview table.
> - The compare bars animating in when two teams are selected.

```markdown
![Team Search Filter](images/team-filter.gif)
![Compare Animation](images/compare-animation.gif)
```

---

## ⚡ Quick Start (for reviewers)

```bash
git clone https://github.com/username/pinnacle4football.git
cd pinnacle4football
python -m venv venv && source venv/bin/activate
pip install django
python manage.py migrate
python manage.py seed_ucl_teams
python manage.py seed_team_stats
python manage.py runserver
```

Then open **http://127.0.0.1:8000** and import `data/sample players.csv` via the Import Players page.

# Objectives and Scope

## 🎯 Project Objectives

- Design and implement a relational database schema using Django ORM to store team, player, and tracked-team records.
- Build a multi-page web application with Django's URL routing, view functions, and template engine.
- Implement a UCL team selector that allows users to curate a personal watchlist from all 36 UCL 2024/25 clubs.
- Support CSV-based bulk player import with per-row validation, preview rendering, and a two-step confirm workflow.
- Calculate a weighted performance rating (out of 10) for each player using goals, assists, and matches played.
- Create a head-to-head comparison interface covering 20+ statistical categories for both teams and players.
- Provide database seeding commands so the application is fully functional immediately after setup.
- Deliver a responsive, accessible UI using vanilla CSS and JavaScript — no front-end build tools required.

---

## 🔭 Scope of the Project

**In scope:**
- UCL 2024/25 team and player data management.
- Dashboard with live counts, pinned teams, and top scorers.
- Team comparison: match record, goals, defence, shooting, discipline, possession, and squad stats.
- Player comparison: goals, assists, matches played, per-game rates, and performance rating.
- CSV import pipeline for players with validation and preview.
- Django admin panel for data management.
- Management commands for seeding teams and stats.

**Out of scope:**
- Live/real-time data feeds or external API integration.
- User authentication or multi-user support.
- Mobile app or native desktop application.
- Video analysis or heatmap generation.
- Automated scraping of statistics.

---

## 🧩 Applications / Use Cases

| Use Case | Who Benefits |
|----------|-------------|
| Scouting shortlists | Amateur scouts tracking UCL player performance |
| Assignment / project work | Students studying sports analytics or web development |
| Pre-match preparation | Coaches comparing upcoming opponents |
| Fantasy football research | Enthusiasts comparing player stats before picking a squad |
| Teaching tool | Instructors demonstrating Django CRUD, ORM, and CSV handling |

---

## 📦 Expected Outcomes

- A fully functional web application reachable at `http://localhost:8000`.
- A pre-seeded database containing all 36 UCL teams with 20+ statistical fields each.
- A sample player dataset (`sample players.csv`) with 70+ real UCL players ready for import.
- Clean, maintainable code split into models, views, forms, templates, and management commands.
- A documented GitHub repository with setup instructions and this wiki.

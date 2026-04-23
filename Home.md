Welcome to the footballproj wiki!
# ⚽ Pinnacle Football Analytics

> A web-based football scouting and analytics platform for tracking UEFA Champions League teams and players.

---

Manit Aravind 2409933 

---

## 🗂️ Project Domain
`Web Development` · `Sports Analytics` · `Data Visualisation`

---

## 📝 Short Description

Pinnacle Football Analytics is a Django-based web application that lets users scout, track, and compare football teams and players from the UEFA Champions League. Users can select teams to follow, import player data via CSV, view individual player performance ratings, and run head-to-head comparisons between any two teams or players — all through a clean, dark-themed dashboard.

---

## ❗ Problem Statement

Football analysts and enthusiasts currently rely on scattered, subscription-based tools or raw spreadsheets to track team and player statistics. There is no lightweight, self-hosted solution that consolidates UCL team tracking, player performance metrics, and head-to-head comparison into a single, easy-to-use interface. Pinnacle addresses this gap by providing a free, open-source analytics dashboard tailored to the UCL.

---

## 🎯 Objectives

- Build a full-stack web application for football data management using Django and SQLite.
- Allow users to select and track UEFA Champions League teams on a personalised dashboard.
- Enable CSV-based bulk import of player data with preview and validation.
- Compute and display performance ratings for individual players based on goals, assists, and matches played.
- Provide a head-to-head comparison tool for both teams and players across 20+ statistical categories.
- Deliver a responsive, modern UI without relying on heavy front-end frameworks.

---

## ✨ Key Features

- **Dashboard** — Live stats strip (total teams, players, tracked teams) with pinned teams and top scorers.
- **UCL Team Selector** — Browse and select from all 36 UCL 2024/25 clubs with search and country filter.
- **Player Import** — Drag-and-drop CSV upload with preview table, validation, and one-click confirm save.
- **Player Detail View** — Per-player analytics card with performance rating, goals/game, assists/game, and bar charts.
- **Compare Tool** — Side-by-side team and player comparison across match record, goals, defence, discipline, possession, and squad stats.
- **Management Commands** — `seed_ucl_teams` and `seed_team_stats` to populate the database with real UCL data instantly.

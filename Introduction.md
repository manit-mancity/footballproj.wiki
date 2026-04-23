# Introduction

## 📖 Background

Football has grown into a data-driven sport. Professional clubs employ entire analytics departments to scout players, evaluate opponents, and make transfer decisions. Tools like Wyscout, StatsBomb, and Opta power these decisions — but they are expensive, complex, and inaccessible to students, amateur analysts, and smaller clubs.

At the same time, the UEFA Champions League is the most-watched club competition in the world, generating enormous amounts of publicly available statistical data each season. There is a clear opportunity to build a streamlined, open-source platform that makes UCL data browsable, comparable, and actionable for anyone.

---

## 💡 Motivation

The project was motivated by three observations:

1. **Fragmented data** — UCL statistics are scattered across UEFA's website, Wikipedia, and third-party aggregators. There is no single interface to track, compare, and analyse them together.
2. **Accessibility gap** — Existing analytics platforms require paid subscriptions or technical expertise (e.g., Python notebooks, R scripts) to use meaningfully.
3. **Learning opportunity** — Building a full-stack analytics tool provides hands-on experience with Django ORM, relational data modelling, form handling, CSV processing, and front-end design — all in one project.

---

## 🔍 Existing Systems

| Tool | What it does | Limitation |
|------|-------------|------------|
| **Wyscout** | Professional video & stats platform | Expensive subscription, no UCL-specific focus |
| **SofaScore** | Live scores and basic stats | Read-only, no custom tracking or comparison |
| **FBref** | Deep statistical database | Complex UI, no personalised dashboard |
| **Football Manager** | Simulation with player data | Game, not an analytics tool |
| **Google Sheets** | Manual stat tracking | No automation, no visualisation, error-prone |

---

## ⚠️ Limitations of Existing Systems

- High cost of professional tools puts them out of reach for most users.
- Read-only platforms do not allow users to curate their own team/player watchlists.
- No existing free tool combines team tracking, bulk player import, performance rating calculation, and head-to-head comparison in one place.
- Most tools require an internet connection to a live data API; there is no self-hosted, offline-capable alternative.

---

## ✅ Proposed Solution

Pinnacle Football Analytics is a **self-hosted Django web application** that:

- Stores team and player data in a local SQLite database.
- Pre-loads all 36 UCL 2024/25 clubs with realistic season statistics via a single management command.
- Lets users import players in bulk via CSV upload with live preview and validation.
- Automatically computes performance ratings using a weighted formula.
- Provides a fully interactive comparison tool for any two teams or players, rendered entirely client-side with no additional API calls.

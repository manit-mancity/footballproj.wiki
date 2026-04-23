# System Architecture

## 🗺️ Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        Browser (Client)                      │
│   HTML Templates  ·  Vanilla CSS  ·  Vanilla JavaScript      │
└────────────────────────┬────────────────────────────────────┘
                         │  HTTP Request / Response
┌────────────────────────▼────────────────────────────────────┐
│                    Django Application                        │
│                                                              │
│  config/urls.py  ──►  backend/urls.py  ──►  views.py        │
│                                               │              │
│                         ┌─────────────────────┤             │
│                         │                     │             │
│                    forms.py              models.py           │
│                         │                     │             │
│                    templates/           Django ORM           │
│                    (HTML files)               │              │
└────────────────────────────────────────┬──────┘             │
                                         │
┌────────────────────────────────────────▼───────────────────┐
│                       SQLite Database (db.sqlite3)          │
│                                                              │
│   ┌──────────┐    ┌──────────┐    ┌───────────────┐        │
│   │  Team    │◄───│  Player  │    │  TrackedTeam  │        │
│   │          │    │ (FK:team)│    │               │        │
│   └──────────┘    └──────────┘    └───────────────┘        │
└─────────────────────────────────────────────────────────────┘

CSV File ──► add_player view ──► Preview ──► Confirm ──► Player table
```

> 📌 **Upload the architecture diagram image here** once exported from draw.io or Excalidraw.

---

## 🏗️ Architecture Explanation

Pinnacle follows the standard **MTV (Model-Template-View)** pattern used by Django:

- **Model** — Defines the database schema. Django ORM translates Python class definitions into SQL tables and handles all queries.
- **Template** — HTML files with Django template tags (`{% %}`, `{{ }}`). All styling is inline CSS; JavaScript is vanilla and embedded in the same file.
- **View** — Python functions that receive HTTP requests, query the database via models, and return rendered templates.

The application is entirely server-side rendered. There is no REST API or SPA framework. The compare page is the only exception — it uses JavaScript to read `data-*` attributes on `<option>` elements (populated at render time by Django) and builds the comparison table client-side, avoiding a round-trip to the server.

---

## 📦 Modules / Components

### `config/`
| File | Purpose |
|------|---------|
| `settings.py` | Django configuration: installed apps, database, templates, static files |
| `urls.py` | Root URL dispatcher — includes `backend/urls.py` |
| `wsgi.py` / `asgi.py` | WSGI/ASGI entry points for deployment |

### `backend/`
| File | Purpose |
|------|---------|
| `models.py` | `Team`, `Player`, `TrackedTeam` model definitions |
| `views.py` | All view functions: `dashboard`, `compare`, `player_detail`, `add_team`, `add_player`, `select_teams` |
| `forms.py` | `TeamForm` and `PlayerForm` using Django ModelForm |
| `urls.py` | URL patterns mapping paths to view functions |
| `admin.py` | Django admin registration |

### `backend/templates/`
| File | Page |
|------|------|
| `dashboard.html` | Main dashboard with stats strip, team list, player list |
| `compare.html` | Head-to-head team and player comparison |
| `player.html` | Individual player analytics card |
| `add_team.html` | Manual team entry form |
| `add_player.html` | CSV upload and preview for player import |

### `backend/management/commands/`
| Command | Purpose |
|---------|---------|
| `seed_ucl_teams.py` | Creates `Team` records for all 36 UCL 2024/25 clubs |
| `seed_team_stats.py` | Populates all statistical fields with realistic UCL data |
| `reset_db.py` | Clears all Team and Player records for a clean slate |

### `data/`
| File | Purpose |
|------|---------|
| `sample players.csv` | 70+ real UCL players with goals, assists, matches, tackles, key passes, discipline stats |
| `ucl_teams.xlsx` | Source spreadsheet used when building the seed command |

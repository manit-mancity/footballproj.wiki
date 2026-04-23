# Methodology

## ⚙️ Step-by-Step Working

### Step 1 — Application Startup
The user runs `python manage.py runserver`. Django loads `config/settings.py`, connects to `db.sqlite3`, and starts listening on port 8000.

### Step 2 — Dashboard Load
A GET request to `/` triggers `views.dashboard()`. It queries all `Team`, `Player`, and `TrackedTeam` records from the database, computes aggregate stats, and passes them to `dashboard.html` as template context.

### Step 3 — Team Selection
The user navigates to `/select-teams/`. The view loads the hardcoded `UCL_TEAMS` list and the set of currently tracked team names from `TrackedTeam`. The template renders a filterable table. On POST, the view wipes `TrackedTeam` and re-creates it from the submitted checkbox values.

### Step 4 — Player Import (CSV)
1. User uploads a `.csv` file → POST with `action=preview`.
2. View reads and decodes the file in memory using `io.StringIO`.
3. Each row is validated (name present, numbers parseable, team exists in DB).
4. Performance stats are calculated per row and returned to `add_player.html` as `preview_players`.
5. User reviews the table and clicks **Save All Players** → POST with `action=confirm`.
6. View iterates the hidden input fields and creates `Player` objects for all valid rows.

### Step 5 — Player Detail
GET `/player/<id>/` → `views.player_detail()` loads the player dict from the CSV by index, computes derived stats, and renders `player.html`.

### Step 6 — Compare
GET `/compare/` → `views.compare()` annotates every `Team` queryset with `player_count`, `squad_goals`, and `squad_assists` using Django's `annotate()` + `Coalesce`. All team data is embedded into `<option data-*>` attributes in the HTML. JavaScript reads these attributes client-side when the user picks two teams and clicks **Compare Teams** — no additional server request is needed.

---

## 📐 Algorithms Used

### Player Performance Rating

```
safe_matches = matches_played if matches_played > 0 else 1

goals_per_game   = goals   / safe_matches
assists_per_game = assists / safe_matches
contrib_per_game = (goals + assists) / safe_matches

raw_rating = (goals_per_game * 4) + (assists_per_game * 3) + (contrib_per_game * 3)
rating     = min(round(raw_rating, 1), 10.0)
```

**Rating bands:**

| Rating | Label |
|--------|-------|
| ≥ 7.0 | Excellent |
| ≥ 5.0 | Good |
| ≥ 3.0 | Average |
| < 3.0 | Poor |

The weighting (4 / 3 / 3) prioritises goalscoring while rewarding consistent all-round contribution. The cap at 10.0 prevents outliers (e.g., a player with 5 goals in 1 game) from inflating scores beyond the scale.

---

## 🔄 Data Flow Diagram

```
User Action          View Function          Template / Response
──────────           ─────────────          ───────────────────

GET /                dashboard()     ──►    dashboard.html
                     └─ queries:            (stats strip, teams,
                        Team, Player,        top players)
                        TrackedTeam

POST /select-teams/  select_teams()  ──►    redirect → /
                     └─ deletes all
                        TrackedTeam,
                        re-creates from
                        POST data

POST /add-player/    add_player()    ──►    add_player.html
  action=preview     └─ reads CSV           (preview table)
                        validates rows
                        computes stats

POST /add-player/    add_player()    ──►    redirect → /
  action=confirm     └─ creates Player
                        objects for
                        valid rows

GET /compare/        compare()       ──►    compare.html
                     └─ annotates           (JS does comparison
                        Team queryset        client-side using
                        with squad stats     data-* attributes)

GET /player/<id>/    player_detail() ──►    player.html
                     └─ loads from          (analytics card)
                        CSV by index
```

---

## 🗃️ Flowchart — CSV Import Pipeline

```
Start
  │
  ▼
User uploads .csv file
  │
  ▼
Is file a .csv? ──No──► Show error message
  │
 Yes
  │
  ▼
Read & decode file with csv.DictReader
  │
  ▼
For each row:
  ├─ name present?  ──No──► mark error = "Missing name"
  ├─ numbers valid? ──No──► mark error = "Invalid numbers"
  └─ team in DB?    ──No──► mark error = "Team not found"
  │
  ▼
Calculate stats (gpg, apg, rating)
  │
  ▼
Render preview table (valid rows: ✓ Ready, invalid: ⚠ error)
  │
  ▼
User clicks "Save All Players"
  │
  ▼
For each valid row → Player.objects.create(...)
  │
  ▼
Flash success message → Redirect to dashboard
  │
 End
```

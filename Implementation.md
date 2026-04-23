# Implementation

## 🚀 Project Setup

### Prerequisites
- Python 3.10 or higher
- pip
- Git

### Installation Steps

```bash
# 1. Clone the repository
git clone https://github.com/username/pinnacle4football.git
cd pinnacle4football

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows

# 3. Install Django
pip install django

# 4. Apply database migrations
python manage.py migrate

# 5. Seed UCL teams into the database
python manage.py seed_ucl_teams

# 6. Seed realistic UCL 2024/25 statistics
python manage.py seed_team_stats

# 7. Run the development server
python manage.py runserver
```

Open your browser and go to: **http://127.0.0.1:8000**

### Importing Players
1. Navigate to **Import Players** from the dashboard.
2. Upload the included `data/sample players.csv` file.
3. Review the preview table and click **Save All Players**.

---

## 📁 Code Structure

```
pinnacle4football/
│
├── config/                     # Django project configuration
│   ├── settings.py             # App settings, database config
│   ├── urls.py                 # Root URL dispatcher
│   ├── wsgi.py                 # WSGI entry point
│   └── asgi.py                 # ASGI entry point
│
├── backend/                    # Main application
│   ├── models.py               # Team, Player, TrackedTeam models
│   ├── views.py                # All view functions
│   ├── forms.py                # TeamForm, PlayerForm
│   ├── urls.py                 # URL patterns for backend
│   ├── admin.py                # Django admin registration
│   │
│   ├── templates/              # HTML templates
│   │   ├── dashboard.html      # Main dashboard
│   │   ├── compare.html        # Head-to-head comparison
│   │   ├── player.html         # Player analytics card
│   │   ├── add_team.html       # Manual team entry form
│   │   ├── add_player.html     # CSV import page
│   │   └── select_teams.html   # UCL team selector
│   │
│   └── management/
│       └── commands/
│           ├── seed_ucl_teams.py   # Creates Team records
│           ├── seed_team_stats.py  # Populates stats fields
│           └── reset_db.py         # Clears all data
│
├── data/
│   ├── sample players.csv      # 70+ UCL players
│   └── ucl_teams.xlsx          # Source data spreadsheet
│
├── db.sqlite3                  # SQLite database (auto-created)
└── manage.py                   # Django CLI entry point
```

---

## 🔑 Key Code Snippets

### 1. Player Performance Rating Formula
**File:** `backend/views.py`

```python
safe_matches = player['matches_played'] if player['matches_played'] > 0 else 1
gpg = round(goals / safe_matches, 2)
apg = round(assists / safe_matches, 2)
gc  = goals + assists
raw = (gpg * 4) + (apg * 3) + (round(gc / safe_matches, 2) * 3)
rating = min(round(raw, 1), 10.0)
```
Goals are weighted at 4×, assists at 3×, and total contributions per game at 3×. The result is capped at 10.

---

### 2. CSV Import — Preview Step
**File:** `backend/views.py`

```python
def add_player(request):
    if request.method == 'POST' and request.POST.get('action') == 'preview':
        csv_file = request.FILES.get('csv_file')
        decoded  = csv_file.read().decode('utf-8')
        reader   = csv.DictReader(io.StringIO(decoded))

        for row in reader:
            error = None
            try:
                team_obj = Team.objects.get(name__iexact=row['team'])
            except Team.DoesNotExist:
                error = f'Team "{row["team"]}" not found'
            # ... compute stats, append to preview_players ...
```
The file is decoded in memory — no temporary file is written to disk. `name__iexact` makes the team name match case-insensitive.

---

### 3. Team Comparison — Data Embedding
**File:** `backend/templates/compare.html`

```html
{% for t in all_teams %}
<option value="{{ t.id }}"
    data-mp="{{ t.matches_played }}"
    data-wins="{{ t.wins }}"
    data-gs="{{ t.goals_scored }}"
    data-poss="{{ t.possession }}"
    data-players="{{ t.player_count }}"
    data-sqgoals="{{ t.squad_goals }}">{{ t.name }}</option>
{% endfor %}
```
All stats are embedded as `data-*` attributes at render time. JavaScript reads them when the user selects teams, avoiding a second server request.

---

### 4. TrackedTeam Selection
**File:** `backend/views.py`

```python
def select_teams(request):
    if request.method == 'POST':
        selected = request.POST.getlist('teams')
        TrackedTeam.objects.all().delete()        # wipe old selections
        for team_name in selected:
            match = next((t for t in UCL_TEAMS if t['name'] == team_name), None)
            if match:
                TrackedTeam.objects.create(
                    name=match['name'],
                    country=match['country'],
                    league='UEFA Champions League'
                )
        return redirect('dashboard')
```
The full delete-then-recreate approach keeps the logic simple: the POST is always treated as the definitive new state.

---

### 5. Squad Stats Annotation
**File:** `backend/views.py`

```python
from django.db.models import Count, Sum, Value, IntegerField
from django.db.models.functions import Coalesce

teams = Team.objects.annotate(
    player_count=Count('player'),
    squad_goals=Coalesce(Sum('player__goals'), Value(0), output_field=IntegerField()),
    squad_assists=Coalesce(Sum('player__assists'), Value(0), output_field=IntegerField()),
)
```
`Coalesce` prevents `None` being returned for teams with no players — it falls back to `0`.

---

## 🔗 Repository Link

[https://github.com/username/pinnacle4football](https://github.com/username/pinnacle4football)

> Replace `username` with your actual GitHub username.

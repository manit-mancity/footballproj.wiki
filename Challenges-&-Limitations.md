# Challenges & Limitations

## 🧱 Problems Faced During Development

### 1. Duplicate View Function
During development, the `add_player` view was defined twice in `views.py` — once as a simple form view and again as the full CSV import view. Python silently used the second definition, causing the first to be ignored entirely. This was only discovered when the manual form stopped responding. The fix was to delete the first definition and consolidate all logic into the CSV-based view.

### 2. Template Name Mismatch
The `select_teams` view was rendering `select_teams.html`, but the actual file on disk was named `add_team.html` — causing a `TemplateDoesNotExist` error in production. The `add_team.html` file contained the UCL team picker UI, not a team form, which further confused navigation. This required renaming the file and creating a separate `add_team.html` for the manual entry form.

### 3. Dashboard Showing No Data
The dashboard template had hardcoded "No teams tracked yet" / "No players added yet" messages that were never replaced with template loops. Even after teams and players were added to the database, the dashboard always showed empty states. The fix was adding `{% if %}` / `{% for %}` blocks using the context variables already passed by the view.

### 4. JavaScript Counter Running Before DOM
The stats counter animation script was placed inside `<head>`, before `<body>` existed. `document.querySelectorAll('.stat-number')` returned an empty NodeList every time, so the animation never ran. Moving the script to just before `</body>` and wrapping it in `DOMContentLoaded` fixed the issue.

### 5. CSV Team Name Matching
Players in the CSV reference teams by name (e.g., `"Manchester City"`). If the case didn't match exactly (e.g., `"manchester city"`), `Team.objects.get(name=team)` raised `DoesNotExist`. Switching to `name__iexact` made the lookup case-insensitive and eliminated false validation errors.

### 6. Null Squad Stats in Compare
Using `Sum('player__goals')` on a team with no players returns `None` in Django, not `0`. The compare page's JavaScript expected a number and would render `NaN` in the stat rows. Wrapping all `Sum` annotations in `Coalesce(..., Value(0))` fixed the null-to-zero conversion.

### 7. Duplicate Country Options in Dropdown
The country filter on the select-teams page was built by looping over all 36 teams, producing multiple duplicate entries (e.g., "England" appearing 5 times). A JavaScript deduplication pass on the `<select>` options at page load solved this without changing the Django template.

---

## ⚠️ Limitations of the System

| Limitation | Impact | Potential Fix |
|-----------|--------|---------------|
| No user authentication | Anyone with access to the server URL can modify data | Add Django's built-in auth system |
| Single-user session model | Team/player selections are server-side global, not per-user | Tie selections to user accounts |
| SQLite not suitable for concurrent writes | Would break under multiple simultaneous users | Switch to PostgreSQL for multi-user deployment |
| Static statistics | Stats do not update automatically from a live source | Integrate with a football data API |
| Performance rating is goals/assists only | Does not capture defending, passing, or physical contribution | Add more player stat fields (tackles, key passes, etc.) |
| CSV is the only import method | No direct form to add a single player manually | Add a single-player form as an alternative to CSV |
| No data export | Users cannot download their tracked data | Add CSV/PDF export for dashboard and player lists |
| No pagination | With hundreds of players, the dashboard list becomes unwieldy | Add paginator to player and team lists |

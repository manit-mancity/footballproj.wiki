# Technologies Used

## 🐍 Programming Languages

| Language | Version | Usage |
|----------|---------|-------|
| **Python** | 3.13 | Backend logic, ORM, CSV parsing, management commands |
| **HTML5** | — | Page structure and Django template markup |
| **CSS3** | — | Styling, dark theme, responsive layout, animations |
| **JavaScript (ES6+)** | — | Client-side compare logic, filter/search, drag-and-drop CSV |

---

## 🧱 Frameworks & Libraries

| Name | Version | Role |
|------|---------|------|
| **Django** | 6.0.2 | Web framework — routing, ORM, templates, forms, sessions, admin |
| **Google Fonts (Inter)** | CDN | UI typography |

> No front-end framework (React, Vue, Angular) is used. All interactivity is vanilla JavaScript.

---

## 🗄️ Database

| Name | Type | Usage |
|------|------|-------|
| **SQLite3** | Embedded relational DB | Development database (`db.sqlite3`). Managed entirely through Django ORM and migrations. |

---

## 🛠️ Tools

| Tool | Purpose |
|------|---------|
| **Git** | Version control |
| **GitHub** | Repository hosting, issue tracking, wiki |
| **Django Admin** | Built-in admin UI for direct database management |
| **Django Migrations** | Schema versioning (`0001_initial.py` through `0008`) |
| **Django Management Commands** | Custom CLI scripts for seeding and resetting data |
| **VS Code / PyCharm** | Code editor (team preference) |
| **Postman / Browser DevTools** | Manual API and template debugging |
| **draw.io / Excalidraw** | Architecture diagram creation |

---

## 📁 Python Standard Library Modules Used

| Module | Where used |
|--------|-----------|
| `csv` | Parsing uploaded CSV files in `add_player` view |
| `io.StringIO` | Decoding CSV bytes in memory without writing to disk |
| `os.path` | Resolving the `data/` directory path in `_load_csv_players()` |

---

## 💻 Hardware

No specialised hardware is required. The application runs on any machine with Python 3.10+ installed.

| Spec | Minimum |
|------|---------|
| OS | Windows 10 / macOS 12 / Ubuntu 20.04 |
| RAM | 512 MB |
| Storage | 50 MB (excluding Python environment) |
| Network | Not required (fully offline capable) |

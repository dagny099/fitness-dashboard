# Fitness Dashboard

A personal web application that analyzes a workout history to help understand patterns, track progress over time, and explore the data. It was built around one runner's ~12-year MapMyRun history and doubles as a portfolio project demonstrating machine learning, statistical analysis, and data visualization.

> **Scope, honestly:** This is a single-user project tuned to one person's data and habits. It runs locally against a MySQL database you set up yourself — it is not a hosted, sign-up service. Several defaults (see *The Choco Effect* below) reflect that specific history and won't automatically fit someone else's.

## What It Does

The dashboard imports a workout history exported from a fitness app (MapMyRun) and provides:

- **Automatic workout categorization** — sorts each workout into running, dog-walking, mixed, or outlier using a machine learning model, rather than trusting the app's original label
- **Trend analysis** — statistical detection of how pace, distance, and frequency change over time
- **Consistency scoring** — a multi-dimensional look at how regular the workout routine is
- **Interactive visualizations** — charts, a calendar view, and a map of routes
- **A SQL query interface** — for asking specific questions of the data directly
- **Transparency into the AI** — every classification comes with a confidence score and an explanation of how it was reached

## Why the categorization matters

The fitness app labeled almost everything the same way: of ~2,800 workouts in the sample dataset, **2,665 were simply tagged "Run"** — even long dog-walks. That single label hides the real story, so the dashboard re-derives categories from each workout's **pace, distance, and duration** using k-means clustering:

| Category | Typical pattern |
|---|---|
| `real_run` | Faster pace, focused running effort |
| `pup_walk` | Slower pace, dog-walking / strolling |
| `mixed` | Variable pace, combined activities |
| `outlier` | Extreme values worth a manual look |

**A limitation worth stating plainly:** this is *unsupervised* learning — there is no hand-labeled "correct answer" dataset, so there is no formal accuracy percentage. Categories are inferred from patterns and can be wrong, especially for workouts that fall between categories or when there's little data. That's exactly why each result shows a confidence score and can be reviewed.

### The Choco Effect

In mid-2018 the owner adopted a dog (Choco), and daily activity shifted from running toward dog-walking. The app uses a configurable cutoff date (default **June 1, 2018**) as a sensible fallback when the model has too little data to decide: workouts before it lean "run," workouts after it lean "walk." This is a deliberately opinionated default built around one person's history — useful here, but not a general rule.

## How Your Data Flows

```mermaid
flowchart LR
    A[Export CSV from<br/>Fitness App] --> B[Import to<br/>MySQL Database]
    B --> C[Classify &<br/>Analyze]
    C --> D[View Insights<br/>on Dashboard]

    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#e8f5e9
    style D fill:#fff3e0
```

## The Pages

```mermaid
graph TB
    A[AI Intelligence<br/>Daily insights & recommendations] --> B[Monthly Dashboard<br/>Calendar & statistics]
    A --> C[Trends<br/>Performance over time]
    A --> D[The Choco Effect<br/>Before/after behavior analysis]
    A --> E[Model Management<br/>Inspect & control classification]
    A --> F[SQL Query Interface<br/>Ask the data directly]

    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:3px
    style B fill:#f9fbe7,stroke:#689f38,stroke-width:2px
    style C fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style D fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style E fill:#ede7f6,stroke:#5e35b1,stroke-width:2px
    style F fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
```

![AI Intelligence dashboard](docs/assets/screenshots/pages/intelligence-dashboard-full.png)

*More screens: [The Choco Effect](docs/assets/screenshots/pages/choco-effect-dashboard.png) · [Trends](docs/assets/screenshots/pages/trends-analysis.png) · [Monthly view](docs/assets/screenshots/pages/dashboard-monthly-view.png)*

## Quick Start

### Prerequisites
- Python 3.12+
- A running MySQL server
- Git
- [Poetry](https://python-poetry.org/) for dependency management

### Setup
```bash
# 1. Clone and install
git clone https://github.com/dagny099/fitness-dashboard.git
cd fitness-dashboard
poetry install

# 2. Set database credentials (development, macOS)
export MYSQL_USER=your_mysql_user
export MYSQL_PWD=your_mysql_password

# 3. Initialize the database and tables
python scripts/init.py

# 4. Import workout data
#    The repo ships with a real ~12-year sample CSV, so this works out of the box.
#    To use your own data, replace src/user2632022_workout_history.csv with a
#    MapMyRun export first.
python scripts/update_db.py

# 5. Start the dashboard
streamlit run src/streamlit_app.py
```

Then visit `http://localhost:8501`.

> **Heads up — environment detection:** The app auto-detects macOS and uses your local database settings. On **Linux or Windows**, set `export FITNESS_DASHBOARD_ENV=development` to force local credentials, or provide `RDS_*` credentials (`RDS_ENDPOINT`, `RDS_USER`, `RDS_PASSWORD`) so the app knows how to connect.

> **Tip:** To skip the login screen while developing or testing, start with
> `STREAMLIT_DEV_MODE=true streamlit run src/streamlit_app.py`.

## Key Features

### Analysis
- **Workout classification** — k-means clustering on pace, distance, and duration, with a rule-based and era-based fallback when data is sparse
- **Trend detection** — statistical trend analysis with confidence intervals
- **Consistency scoring** — frequency, timing, performance, and streak patterns combined into one view
- **Outlier detection** — flags unusual workouts using IQR and z-score methods (useful for spotting data-entry errors too)

### Interactive Tools
- **Multiple dashboard views** — daily-insight, monthly-calendar, and trend perspectives
- **SQL interface** — write your own queries against the workout table
- **Route mapping** — geographic visualization of workouts with location data
- **Model management** — inspect classifications and the model behind them

### Data Handling
- **CSV import** — built around MapMyRun exports (adaptable to similar formats)
- **Basic validation** — checks for common issues during import
- **Local-only** — your data stays on your machine and your own database

## Technical Details

- **Language / framework:** Python with the [Streamlit](https://streamlit.io/) web framework
- **Database:** MySQL
- **Machine learning & statistics:** scikit-learn (k-means) and SciPy
- **Visualization:** Plotly (interactive charts), plus map rendering
- **Data format:** CSV import, optimized for MapMyRun
- **Configuration:** environment-aware — local MySQL in development, AWS RDS in production
- **Tests:** 139 test methods across 12 files (`pytest`)

### Sample dataset

The repository includes a real workout history so the app is usable immediately:

- **~2,800 workouts** spanning **June 2013 – October 2025** (about 12 years)
- Overwhelmingly running-tagged by the source app (2,665 "Run" entries), which is the motivation for the re-classification step described above

## Documentation

### Getting Started
- **[Complete User Guide](docs/index.md)** — full documentation site
- **[Quick Reference](docs/user-guide/quick-reference.md)** — cheat sheet for common tasks
- **[Installation Guide](docs/getting-started/installation.md)** — detailed setup instructions

### Daily Use
- **[Dashboard Guide](docs/user-guide/dashboard-overview.md)** — understanding the interface
- **[Data Import](docs/user-guide/data-import.md)** — adding your workout data
- **[Model Management](docs/user-guide/model-management.md)** — controlling workout classification

### Advanced / Developer
- **[Custom Analysis](docs/user-guide/sql-queries.md)** — writing your own queries
- **[Visualizations](docs/user-guide/visualizations.md)** — understanding the charts
- **[Architecture](docs/developer/architecture.md)** — how the code is organized
- **[AI Services](docs/developer/ai-services.md)** — how classification and insights work
- **[Audit & Versioning](docs/developer/audit-and-versioning-guide.md)** — classification history and model tracking
- **[Troubleshooting](docs/reference/troubleshooting.md)** — common issues and solutions

## Live Demo

A running instance is hosted at **[workouts.barbhs.com](https://workouts.barbhs.com)** (behind a login screen).

## Known Limitations

- **Personal project, one dataset.** Behavior and defaults are tuned to a single user's ~12-year history; other datasets may need re-tuning.
- **No formal classification accuracy.** Categorization is unsupervised, so results are best-effort pattern matches, not validated predictions.
- **Local setup required.** You need a MySQL server and some command-line comfort; there's no one-click install.
- **Import is MapMyRun-shaped.** Other export formats will likely need mapping adjustments.

## Contributing

This is primarily a personal project, but suggestions and issues are welcome. See the [contributing guidelines](docs/developer/contributing.md), or open a [GitHub Issue](https://github.com/dagny099/fitness-dashboard/issues).

## License

MIT License — see [LICENSE](LICENSE) for details.

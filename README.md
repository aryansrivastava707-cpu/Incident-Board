<div align="center">

# IncidentBoard

### Issue Reporting & Resolution Tracker

**IncidentBoard** is a lightweight issue-tracking web application built with Python, Flask, and SQLite. It provides a central board for creating issues, setting priorities, assigning team members, updating issue statuses, filtering the issue list, and viewing a timestamped activity history.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-black?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

## Features

- Create issues with a title, description, category, priority, and optional assignee.
- Set priority to Low, Medium, High, or Critical.
- Update an issue's status to Open, In Progress, Resolved, or Closed.
- Change an issue's priority and assignee.
- Filter the issue list by status and priority.
- View a timestamped activity history for each issue, including creation and tracked changes.
- View dashboard counts grouped by issue status.
- Delete issues and their associated activity records.

## How It Works

1. Submit an issue with a title and optional description, category, priority, and assignee.
2. Review issues on the board, ordered by priority and most recently updated.
3. Update the issue's status, priority, or assignee as work progresses.
4. Open the issue history to review recorded changes.
5. Use the status and priority filters to narrow the board.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend application logic |
| Flask | Web framework and HTTP routes |
| SQLite | Local relational database |
| HTML | Page structure |
| CSS | Application styling |
| JavaScript | Browser-side interactions and API requests |
| pytest | Automated tests |

## Getting Started

### Prerequisites

- Python 3.10 or newer
- pip

### 1. Clone the repository

```bash
git clone https://github.com/aryansrivastava707-cpu/Incident-Board.git
cd Incident-Board
```

### 2. Create a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the application

```bash
python app.py
```

Open **http://127.0.0.1:5000** in your browser.

The application initializes its SQLite database automatically. The database filename can be changed with the `DATABASE` environment variable.

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Render the issue board. |
| `GET` | `/api/issues` | List issues; optionally filter with `status` and `priority` query parameters. |
| `POST` | `/api/issues` | Create an issue. |
| `PATCH` | `/api/issues/<issue_id>` | Update status, priority, and/or assignee. |
| `GET` | `/api/issues/<issue_id>/activity` | Return an issue's activity history. |
| `DELETE` | `/api/issues/<issue_id>` | Delete an issue and its activity history. |
| `GET` | `/api/stats` | Return issue counts grouped by status. |

## Run Tests

```bash
pytest -q
```

## Project Structure

```text
IncidentBoard/
├── app.py
├── requirements.txt
├── .gitignore
├── README.md
├── static/
│   └── style.css
├── templates/
│   └── index.html
└── tests/
    └── test_app.py
```

## Current Scope & Limitations

The current implementation supports issue creation, status/priority/assignee updates, status and priority filtering, activity history, status summaries, and deletion. It does not currently provide user authentication, role-based permissions, email notifications, file attachments, comments, or a separate issue-editing form for title and description.

## Author

**Aryan Srivastava**

- GitHub: [@aryansrivastava707-cpu](https://github.com/aryansrivastava707-cpu)
- Portfolio: [aryansrivastava-portfolio-dev.netlify.app](https://aryansrivastava-portfolio-dev.netlify.app)
- LinkedIn: [Aryan Srivastava](https://www.linkedin.com/in/aryan-srivastava-4a2467442)

---


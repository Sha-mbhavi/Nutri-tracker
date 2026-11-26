# NutriTrack

NutriTrack is a Flask wellness application for recording meals, nutrition targets, water intake, and reminders. It is not a medical diagnosis or treatment system.

## Features

- Registration, login, secure password hashing, logout, and protected pages
- Food search from a seeded nutrition catalog
- Meal and gram-based portion logging with calculated totals
- Water and goal tracking
- Daily dashboard and rule-based wellness prompts
- Reminders, profile management, and restricted administrator view
- Neon PostgreSQL database and SQLAlchemy models

## Local setup

```powershell
# Windows
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1

# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies
```powershell
python -m pip install -r requirements.txt
```

### 4. Configure Environment
```powershell
Copy-Item .env.example .env
```

### 5. Launch the Web Application
```powershell
python app.py
```

Set `DATABASE_URL` in the root `.env` file to a Neon PostgreSQL connection URL before starting the app. Open http://127.0.0.1:5000. Tables are created automatically and a small sample catalog is seeded. The app does not migrate data from an existing SQLite database.

## Configuration

- `SECRET_KEY`: replace the development key in production.
- `DATABASE_URL`: required Neon PostgreSQL connection URL. The app rejects missing or non-Neon database URLs outside tests.
- `SESSION_COOKIE_SECURE`: set to `true` in production when the application is served over HTTPS.

Production deployments must use HTTPS and secure session-cookie settings. Tests use an isolated in-memory SQLite database; the application does not use SQLite at runtime.

## Tests

```powershell
# Execute the DDL schema
sqlite3 instance/nutritrack.db < database/schema.sql

# Execute multi-table joins, transactions, views, and index verification
sqlite3 instance/nutritrack.db < database/queries.sql
```

---

## Cloud Deployment (Microsoft Azure)

To deploy NutriTrack to Microsoft Azure:

1. **Azure Database for PostgreSQL Flexible Server:**
   - Create Flexible Server in your resource group.
   - Configure Firewall: allow Azure Services and your client IP.
   - Run `database/schema.sql` to initialize the 3NF schema.

2. **Azure Blob Storage:**
   - Create Storage Account `nutritrackstorage`.
   - Create private container `nutrition-reports`.
   - Obtain Connection String and add to Azure Key Vault.

3. **Azure App Service (Linux Web App):**
   - Runtime: Python 3.10.
   - Application Settings:
     - `SECRET_KEY`: `<secure-random-key>`
     - `DATABASE_URL`: `postgresql://<user>:<password>@<host>:5432/nutritrack?sslmode=require`
     - `SESSION_COOKIE_SECURE`: `true`
     - `AZURE_STORAGE_CONNECTION_STRING`: `<connection-string>`
   - Deploy using GitHub Actions or Azure CLI:
     ```bash
     az webapp up --name nutritrack-app --resource-group nutritrack-rg --runtime "PYTHON:3.10"
     ```

---

## Project Documentation Index

- **Master Project Report:** [`docs/PROJECT_REPORT.md`](docs/PROJECT_REPORT.md)
- **System Design Document:** [`docs/system_design.md`](docs/system_design.md)
- **RDBMS Normalization & Schema Document:** [`docs/rdbms_design.md`](docs/rdbms_design.md)
- **DP-900 Data Classification & Azure Cloud Architecture:** [`docs/dp900_data_classification_and_azure.md`](docs/dp900_data_classification_and_azure.md)
- **Cloud Security Threat Model (STRIDE) & Checklist:** [`docs/threat_model_and_security_checklist.md`](docs/threat_model_and_security_checklist.md)
- **Schema Script:** [`database/schema.sql`](database/schema.sql)
- **Query File:** [`database/queries.sql`](database/queries.sql)
- **ER Diagram:** `Nutri Tracker ER Diagram.jpg`
- **Threat Model Diagram:** `threat model nutri.png`

================================================================================

GLOBAL ENERGY GENERATION & CARBON INTENSITY COMPARISON PLATFORM

================================================================================

Project Type   : Multi-Country Energy Production, Carbon Intensity & 2025 ML Forecast

Tech Stack     : SQL (SQL Server / SQLite / DuckDB), Python 3.11+, Power BI, Tableau

Visual Theme   : Vivid Nightfall (#10002B, #240046, #3C096C, #5A189A, #7B2CBF, #9D4EDD, #C77DFF, #E0AAFF)

Version        : 1.0.0

================================================================================



TABLE OF CONTENTS

1. Project Overview

2. System Requirements (Hardware & Software Dependencies)

3. Installation Steps

4. Configuration Instructions

5. Execution Guide (Local Pipeline & Deployed BI Dashboards)

6. Analytical Data Contract & API Documentation

7. Executable Files, Packaged Deliverables & Deployment Links



--------------------------------------------------------------------------------

1. PROJECT OVERVIEW

--------------------------------------------------------------------------------

This data analysis and business intelligence solution evaluates historical

electricity generation across multiple countries and fuel sources (Coal, Natural

Gas, Oil, Nuclear, Hydro, Wind, and Solar) alongside lifecycle carbon intensity

(gCO2e/kWh). 



The pipeline ingests flat raw generation tables into a normalized SQL database,

runs a Python machine learning model to forecast 2025 country-level energy

production, and serves a unified dataset (`vw_unified_energy_bi`) to two linked

dashboards in Tableau and Power BI:

  - Dashboard 1: Executive Global Overview & Country Comparison (KPIs, Choropleth Map)

  - Dashboard 2: Fuel Mix Transition & 2025 ML Forecast Deep Dive



--------------------------------------------------------------------------------

2. SYSTEM REQUIREMENTS (HARDWARE & SOFTWARE DEPENDENCIES)

--------------------------------------------------------------------------------

2.1 Minimum Hardware Requirements

  - Processor : Dual-core 2.0 GHz CPU (Intel Core i5 / AMD Ryzen 5 or higher recommended)

  - Memory    : 8 GB RAM minimum (16 GB RAM recommended for simultaneous Python + BI)

  - Storage   : 2 GB free disk space for SQL database files, extracts, and BI workbooks

  - Display   : 1366 x 768 resolution minimum (1920 x 1080 Full HD recommended)



2.2 Software & Runtime Dependencies

  - Operating System : Windows 10 / Windows 11 (64-bit)

  - Python Runtime   : Python 3.10 or 3.11+

  - Python Libraries : pandas (>= 2.0), numpy (>= 1.24), scikit-learn (>= 1.3),

                       sqlalchemy (>= 2.0), pyodbc or sqlite3 / duckdb

  - Database Engine  : Microsoft SQL Server Express / LocalDB with SQL Server

                       Management Studio (SSMS), OR lightweight SQLite / DuckDB

  - BI Clients       : Tableau Desktop / Tableau Public (v2023.2+) AND/OR

                       Microsoft Power BI Desktop (latest release)

  - Web Browser      : Chrome, Edge, or Firefox (for landing page & cloud dashboards)



--------------------------------------------------------------------------------

3. INSTALLATION STEPS

--------------------------------------------------------------------------------

Step 1: Set Up the Project Directory

  Create a dedicated, fixed folder on your drive (do not move files afterward,

  as BI connections rely on static file paths):

    mkdir C:\EnergyIntensityProject

    cd C:\EnergyIntensityProject



Step 2: Clone or Extract Project Source Files

  Place the raw dataset (`raw_electricity_data.csv`), SQL schema scripts

  (`schema_setup.sql`), Python forecasting script (`forecast_2025.py`), custom

  Vivid Nightfall background assets, and BI workbook files (`.twbx` / `.pbix`)

  inside `C:\EnergyIntensityProject\`.



Step 3: Install Python Dependencies

  Open Command Prompt or PowerShell in the project folder and run:

    python -m venv venv

    venv\Scripts\activate

    pip install pandas numpy scikit-learn sqlalchemy pyodbc duckdb



Step 4: Install Database & BI Tools (If Not Already Installed)

  - SQL Option A (Microsoft Stack): Install SQL Server Express / LocalDB and

    SQL Server Management Studio (SSMS) via `winget install Microsoft.SQLServerManagementStudio.22`.

  - SQL Option B (Zero-Server Local): Use built-in Python `sqlite3` or `duckdb`

    to generate `EnergyProjectDB.db` directly in the project directory.

  - BI Tools: Install Power BI Desktop and Tableau Desktop / Tableau Public.



--------------------------------------------------------------------------------

4. CONFIGURATION INSTRUCTIONS

--------------------------------------------------------------------------------

4.1 Folder Structure Configuration

  Ensure your project directory matches the following layout before execution:

    C:\EnergyIntensityProject\

    ├── data\

    │   ├── raw_electricity_data.csv       # Source flat dataset

    │   └── unified_energy_bi.csv          # Curated export for Tableau Public

    ├── database\

    │   ├── EnergyProjectDB.db             # Local SQLite/DuckDB warehouse

    │   └── schema_setup.sql               # DDL for tables & BI views

    ├── ml\

    │   └── forecast_2025.py               # ML feature prep & 2025 predictor

    ├── dashboards\

    │   ├── Energy_Comparison.twbx         # Packaged Tableau workbook

    │   └── Energy_Comparison.pbix         # Power BI Desktop report

    ├── assets\

    │   ├── dashboard_wallpaper.png        # Vivid Nightfall background

    │   └── renewable_icon.png             # Custom KPI/navigation icon

    └── index.html                         # Landing portal page



4.2 Database Connection String Setup

  Update the connection string inside `ml/forecast_2025.py` to match your

  selected SQL engine:

    - For SQLite:

        DB_URI = "sqlite:///C:/EnergyIntensityProject/database/EnergyProjectDB.db"

    - For SQL Server LocalDB:

        DB_URI = "mssql+pyodbc://(localdb)\\MSSQLLocalDB/EnergyProjectDB?driver=ODBC+Driver+17+for+SQL+Server"



4.3 Tableau & Power BI Visual Configuration

  - Dashboard Canvas Size: Set to Fixed Size `1366 x 768` or `1920 x 1080`.

  - Background Wallpaper : Dashboard -> Format -> Shading -> Image -> Select

                           `assets/dashboard_wallpaper.png` (Fit & Center).

  - Transparent Cards    : Set worksheet/container Shading to `None` so the

                           Vivid Nightfall background shows cleanly behind KPIs.



--------------------------------------------------------------------------------

5. EXECUTION GUIDE (RUNNING LOCALLY & ACCESSING DEPLOYED VERSIONS)

--------------------------------------------------------------------------------

5.1 Running the Local ETL & 2025 ML Pipeline

  1. Activate your Python virtual environment:

       cd C:\EnergyIntensityProject

       venv\Scripts\activate

  2. Initialize the SQL schema and load cleaned historical records:

       python ml/forecast_2025.py --init-db --source data/raw_electricity_data.csv

  3. Run the 2025 forecast generator and update the unified BI view:

       python ml/forecast_2025.py --predict-2025 --export-csv data/unified_energy_bi.csv

  4. Verify output: Confirm that `vw_unified_energy_bi` and `data/unified_energy_bi.csv`

     contain rows tagged with `data_type = 'Actual'` (2000-2024) and

     `data_type = 'Predicted 2025'`.



5.2 Running the BI Dashboards Locally

  - Power BI Desktop:

      1. Open `dashboards/Energy_Comparison.pbix`.

      2. Click Home -> Refresh to pull the latest SQL table / CSV records.

      3. Use the Country, Energy Type, and Year slicers to filter views.

  - Tableau Desktop / Tableau Public:

      1. Open `dashboards/Energy_Comparison.twbx`.

      2. Go to Data -> Refresh All Extracts if updated CSV/SQL data was generated.

      3. Hold `Alt + Click` (in edit mode) or click normally (in Presentation

         Mode / F7) on the top navigation buttons to switch between Dashboard 1

         and Dashboard 2.



5.3 Accessing the Deployed Cloud Version

  1. Open `index.html` in any web browser (or visit the hosted GitHub Pages /

     Netlify landing portal URL) to view project documentation and KPIs.

  2. Click "Dashboard 1: Global Overview" or "Dashboard 2: Mix & 2025 Forecast"

     to launch the interactive cloud-hosted Tableau Public / Power BI Service

     dashboards directly in your browser.



--------------------------------------------------------------------------------

6. ANALYTICAL DATA CONTRACT & API DOCUMENTATION

--------------------------------------------------------------------------------

6.1 Primary SQL View Interface (`vw_unified_energy_bi`)

  Both Power BI and Tableau query this standardized relational view:

    SELECT

        country_name,       -- VARCHAR(100): Standardized country label

        iso3_code,          -- CHAR(3): ISO-3166 country code for map geocoding

        region_name,        -- VARCHAR(60): Geographic region grouping

        source_name,        -- VARCHAR(40): Coal, Gas, Oil, Nuclear, Hydro, Wind, Solar

        is_renewable,       -- BIT: 1 = Renewable/Clean, 0 = Fossil/Conventional

        year_val,           -- INT: 2000 through 2025

        generation_gwh,     -- DECIMAL(14,3): Electricity generated in GWh

        carbon_intensity,   -- DECIMAL(8,2): Lifecycle emissions in gCO2e/kWh

        data_type           -- VARCHAR(20): 'Actual' or 'Predicted 2025'

    FROM vw_unified_energy_bi;



6.2 Optional Local REST API Endpoints (FastAPI Wrapper)

  If running the optional REST service (`uvicorn api.main:app --reload`):

    - GET /api/v1/health

        Description : Verifies SQL warehouse connectivity and row counts.

        Response    : {"status": "ok", "database": "EnergyProjectDB", "years": "2000-2025"}



    - GET /api/v1/energy/summary?country={ISO3}&year={YEAR}

        Description : Returns headline KPIs for a specific country and year.

        Parameters  : country (e.g., "USA", "DEU", "EGY"), year (e.g., 2025)

        Response    : {

                        "country": "Germany",

                        "year": 2025,

                        "data_type": "Predicted 2025",

                        "total_generation_gwh": 512400.5,

                        "majority_energy_source": "Wind",

                        "renewable_share_pct": 58.4,

                        "carbon_intensity_gco2e_kwh": 265.2

                      }



--------------------------------------------------------------------------------

7. EXECUTABLE FILES, PACKAGED DELIVERABLES & DEPLOYMENT LINKS

--------------------------------------------------------------------------------

Because this is a Business Intelligence and Data Analytics platform rather than

a standalone compiled desktop binary (`.exe` / `.jar` / `.apk`), the packaged

deliverables and deployment endpoints are distributed in the following formats:



7.1 Packaged BI & Data Artifacts

  - Packaged Tableau Workbook : `dashboards/Energy_Comparison.twbx`

    (Self-contained archive bundling the `.twb` XML layout, `.hyper` data

    extract, Vivid Nightfall background images, and custom navigation icons).

  - Power BI Report Package   : `dashboards/Energy_Comparison.pbix`

    (Self-contained Power BI model bundling Power Query transforms, DAX KPI

    measures, and themed visual report pages).

  - Standalone ETL Runner     : `ml/forecast_2025.py` (Can optionally be bundled

    into a Windows executable via `pyinstaller --onefile ml/forecast_2025.py`

    -> `dist/forecast_2025.exe` for one-click pipeline refreshes).



7.2 Live Deployment Links (Placeholders — Update With Your Published URLs)

  - Landing Page Portal       : https://<your-username>.github.io/energy-carbon-portal/

  - Tableau Public Dashboard 1: https://public.tableau.com/app/profile/<user>/viz/GlobalEnergyOverview

  - Tableau Public Dashboard 2: https://public.tableau.com/app/profile/<user>/viz/EnergyMix2025Forecast

  - Power BI Service Report   : https://app.powerbi.com/view?r=<your-published-report-token>

  - Source Repository         : https://github.com/<your-username>/global-energy-carbon-intensity

================================================================================

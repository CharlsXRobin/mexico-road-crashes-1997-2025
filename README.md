# mexico-road-crashes-1997-2025
Consolidated and cleaned 11M records from 29 INEGI datasets with Python (Pandas) into a MySQL database; building a Power BI dashboard with KPIs and geospatial analysis to map crash hotspots.
# --- Data (too large for GitHub; download from INEGI) ---
data/raw/
data/processed/
*.csv
*.parquet
!data/sample/*.csv

# --- Credentials ---
.env

# --- Python / Jupyter ---
__pycache__/
*.pyc
.ipynb_checkpoints/
.venv/
venv/

# --- Power BI (cache and local settings) ---
**/.pbi/localSettings.json
**/.pbi/cache.abf

# --- OS ---
.DS_Store
Thumbs.db

# Road Crashes in Mexico, 1997–2025: End-to-End Analysis with Python, MySQL and Power BI

![Python](https://img.shields.io/badge/Python-pandas%20·%20PyArrow-3776AB?logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-SQL%20analysis-4479A1?logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX%20dashboard-F2C811?logo=powerbi&logoColor=black)

I took 29 years of official road-crash records from INEGI (**10,999,723 rows**), checked and cleaned them in Python, loaded them into MySQL, and built a 6-page Power BI dashboard on top. I'm a civil engineer with about 12 years in traffic engineering and urban mobility, and I wanted a single, auditable base that shows **where, when and to whom** road crashes happen in Mexico and how far the data can be trusted.

![Power BI · Executive summary](images/powerbi/01_executive_summary.jpg)

---

## Project at a glance

| Item | Detail |
|---|---|
| **Source** | INEGI, *Accidentes de Tránsito Terrestre en Zonas Urbanas y Suburbanas* (ATUS) |
| **Coverage** | 1997–2025 · 29 annual CSV files · 32 states |
| **Records** | 10,999,723 crashes · 46 original columns → 76 after ETL (30 new) |
| **Records deleted** | **0**: every row kept, issues flagged instead of removed |
| **Storage** | 2,722.53 MiB of CSV → 238.37 MiB of Parquet (**−91.24 %**) |
| **Totals** | 21,296,296 vehicles · 154,152 deaths · 3,347,122 injured |
| **Validation** | 9/9 ETL checks passed · Python, MySQL and Power BI totals match exactly |
| **Stack** | Python (pandas, NumPy, PyArrow, Matplotlib, Seaborn) · MySQL + SQLAlchemy/PyMySQL · Power BI (Power Query, DAX) |

---

## Key findings

1. **Crashes almost doubled, then fell back.** Recorded crashes rose 92 % from 1997 (248,114) to a peak in 2007 (476,279). In 2025 there were 380,391, 20 % below that peak.
2. **Deaths fell faster than crashes.** Recorded deaths peaked at 7,994 in 2011 and dropped to 4,571 in 2025 (−43 %). On average there were 1.58 deaths per 100 crashes in 1997–2011, against 1.26 in 2012–2025.
3. **2020 had fewer crashes, but they were more severe.** Crashes fell 16.8 % compared with 2019, while deaths fell only 7.3 %. Deaths per 100 crashes therefore rose from 1.14 to 1.27.
4. **Most crashes are minor.** 77.9 % caused property damage only, and only 1.19 % were fatal.
5. **Who dies:** drivers account for 41.4 % of deaths, passengers 28.6 %, pedestrians 23.3 % and cyclists 4.5 %.
6. **Nights are deadlier.** Crashes between 22:00 and 05:59 are 20.1 % of all crashes with a valid time but 30.0 % of deaths: 2.03 deaths per 100 crashes, against 1.19 during the day. The deadliest slot is Sunday from 19:00 to 21:00, at about 2.4 deaths per 100 crashes.
7. **Crash volume does not equal danger.** Nuevo León has 18.8 % of all recorded crashes but only 0.37 deaths per 100. Estado de México has the most deaths (16,595) with just 4.2 % of crashes (3.64 per 100). This points to big differences in how many minor crashes each state reports, so states should be compared on severity, not on counts alone.
8. **Several data-quality issues can bias any analysis** (details in [section 2](#2-python--cleaning-standardization-and-quality-rules-notebook-02)):
    - The driver's age is missing in 17.1 % of crashes (the driver fled or the age was not recorded), and those crashes account for 29.5 % of deaths.
    - An unusual spike of drivers recorded as exactly 18 years old lasts until 2008.
    - Vehicles per crash drop from about 2.10 to 1.89 starting in 2004.

> Figures are *recorded* events in ATUS. They are not population rates and do not include 30-day mortality.

---

## Pipeline

```mermaid
flowchart LR
    A[29 INEGI CSVs<br/>1997–2025<br/>2.7 GB] --> B[Notebook 01<br/>Consolidation &<br/>diagnosis]
    B --> C[Notebook 02<br/>ETL: cleaning,<br/>rules, flags]
    C --> D[(29 Parquet files<br/>238 MB · 76 cols)]
    D --> E[Notebook 03<br/>Load to MySQL<br/>SQLAlchemy + PyMySQL]
    E --> F[(MySQL<br/>fact_siniestros<br/>11 M rows)]
    F --> G[SQL analysis &<br/>aggregated tables]
    G --> H[Power BI<br/>6 pages · 33 DAX measures]
```

| Stage | File | Output |
|---|---|---|
| 1. Consolidation & diagnosis | `notebooks/01_Siniestros_Viales_Mex.ipynb` | Structure, nulls, special codes, repeated rows, encoding check |
| 2. Cleaning & standardization | `notebooks/02_Limpieza_Estandarizacion.ipynb` | 29 Parquet files + 4 data-quality files |
| 3. Load to MySQL | `notebooks/03_Importacion_MySQL.ipynb` | Schema `siniestros_viales`, table `fact_siniestros` (PK `ID_REGISTRO`) |
| 4. SQL analysis | `sql/` | KPIs, rankings, seasonality, Power BI summary tables |
| 5. Dashboard | `powerbi/` | 6-page report, 33 DAX measures |

---

## Repository structure

```
├── README.md
├── notebooks/
│   ├── 01_Siniestros_Viales_Mex.ipynb
│   ├── 02_Limpieza_Estandarizacion.ipynb
│   └── 03_Importacion_MySQL.ipynb
├── sql/
│   ├── 00_Configuracion_Inicial.sql
│   ├── 01_Creacion_Tablas.sql
│   ├── 02_Parametros_conexion_MySQL.sql
│   ├── 03_Consultas_SQL_seguridad_vial.sql
│   └── Consultas_de_Siniestros.sql
├── powerbi/
│   └── Seguridad_Vial.pbix
├── images/
│   ├── python/      # charts generated in the notebooks
│   └── powerbi/     # dashboard pages
└── data/            # not versioned: download from INEGI (see "How to reproduce")
```

---

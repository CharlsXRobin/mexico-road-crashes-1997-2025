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

## 1. Python · Diagnosis (Notebook 01)

I read the 29 files and confirmed they share the same 46 columns, in the same order and with the same data types. Then I profiled nulls, special codes (e.g. `99` = not specified) and identical rows.

One finding changed how the files are read: I first loaded them as Latin-1, but all 29 are **UTF-8**. Reading them as Latin-1 turns *Sábado* into *SÃ¡bado* and *Miércoles* into *MiÃ©rcoles*. Every later step reads UTF-8.

![Crashes per year](images/python/01_crashes_per_year.png)

---

## 2. Python · Cleaning, standardization and quality rules (Notebook 02)

**Principle:** keep every original value, add a *clean* version next to it, and flag doubtful records instead of deleting them. Each rule was tested on small samples first and then run on the full history.

### What the ETL does

| Step | Treatment |
|---|---|
| Geographic keys | `CVEGEO`, `CVE_ENT`, `CVE_MUN` standardized as zero-padded text |
| Data types | Downcast integers and categoricals; values outside a type's range stop the process |
| Special codes | Day `32`, hour `99`, minute `99`, age `0` (driver fled) and `99` (unknown), and "not specified" weekday, sex, alcohol and seatbelt → `NA` in new clean columns (`HORA_LIMPIA`, `EDAD_LIMPIA`, `SEXO_LIMPIO`…) |
| Dates | `FECHA_LIMPIA` built and cross-checked against the weekday: 10,966,094 valid dates, 33,629 not available, 0 inconsistent |
| Vehicles | `TOTAL_VEHICULOS` plus a quality class (32 crashes with 0 vehicles, 1 with 110) |
| Victims | Business rules **RN-01** (negative injured pedestrians → 0) and **RN-02** (1 bicycle + 1 cyclist killed → 0 cyclists injured): 94 records adjusted, originals kept |
| Cross-checks | 4 vehicle-vs-victim alerts (**RVV-01…04**) on 12,180 records (0.11 %), kept as flags |
| Repeated rows | 75,473 extra copies in 44,040 groups of identical rows (0.69 %): flagged, **not deleted** |
| Traceability | `ARCHIVO_ORIGEN`, `INDICE_ORIGEN`, `ID_REGISTRO` on every row |

**Why repeated rows were not removed.** ATUS has no official crash ID, so two identical rows may be two real crashes, for example at the same corner and hour with the same vehicle types. Deleting them could bias the indicators, so they are flagged (`ALERTA_DUPLICIDAD`, `REPETIDO_ADICIONAL`) and every analysis can decide what to do with them.

### Main ETL function (condensed)

```python
def procesar_archivo_atus(archivo):
    """Process one annual ATUS file and return a 76-column DataFrame."""
    # 1. Extract: read as UTF-8 and keep geographic keys as text
    df = pd.read_csv(archivo, encoding="utf-8", low_memory=False,
                     dtype={"CVEGEO": "string", "CVE_ENT": "string", "CVE_MUN": "string"})
    registros_originales = len(df)
    indices_originales = df.index.copy()
    if set(df.columns) != set(columnas_originales_atus):
        raise ValueError(f"Unexpected structure: {archivo.name}")

    # 2-3. Geographic keys and data types
    df = estandarizar_claves_geo(df)
    # (type casting against a reference schema, with range checks)

    # 4. Special codes -> NA in new clean columns
    for f in (limpiar_dia, limpiar_hora, limpiar_minuto, limpiar_edad,
              limpiar_diasemana, limpiar_aliento, limpiar_cinturon, limpiar_sexo):
        df = f(df)

    # 5. Dates
    df = construir_fecha(df)
    df = validar_diasemana(df)

    # 6. Vehicles
    df = calcular_total_vehiculos(df)
    df = clasificar_vehiculos(df)
    df = validar_congruencia_vehicular(df)
    df = clasificar_calidad_vehiculos(df)

    # 7. Victims (applies business rules RN-01 and RN-02)
    df = limpiar_victimas(df)
    df = calcular_total_victimas(df)

    # 8-9. Traceability and duplicate flags
    if not df.index.equals(indices_originales):
        raise ValueError("Original row positions changed.")
    df = generar_trazabilidad(df, archivo)
    df = incorporar_indicadores_duplicidad(df, df_auxiliar_duplicidad)

    # 10-11. Final structure and export checks
    df = df[columnas_finales]
    assert len(df) == registros_originales      # no rows lost
    assert df.shape[1] == 76                     # 46 original + 30 new
    assert df["ID_REGISTRO"].is_unique
    return df
```

<details>
<summary><b>Example: cleaning a special code</b> (hour <code>99</code> → NA)</summary>

```python
def limpiar_hora(df):
    df = df.copy()
    # Int8 allows missing values; code 99 = hour not specified
    df["HORA_LIMPIA"] = (
        df["ID_HORA"].astype("Int8").mask(df["ID_HORA"].eq(99), pd.NA)
    )
    return df
```
</details>

<details>
<summary><b>Example: business rule RN-02 with traceability</b></summary>

```python
def corregir_ciclistas(df):
    """If 1 bicycle and 1 cyclist killed are recorded, injured cyclists = 0."""
    df = df.copy()
    validos = (df["CICLHERIDO"].between(0, 99) & (df["CICLHERIDO"] % 1 == 0)).fillna(False)
    df["CICLHERIDO_LIMPIO"] = df["CICLHERIDO"].where(validos, pd.NA).astype("Int8")

    regla = (
        df["BICICLETA"].eq(1) & df["CICLMUERTO"].eq(1)
        & df["CICLHERIDO"].notna() & df["CICLHERIDO"].ne(0)
    ).fillna(False)

    df.loc[regla, "CICLHERIDO_LIMPIO"] = 0
    df["CORRECCION_CICLHERIDO"] = regla.astype("int8")   # 1 = adjusted by rule
    return df
```
</details>

<details>
<summary><b>Example: flagging identical rows without deleting them</b></summary>

```python
# keep="first" marks only the extra copies; keep=False marks every member of a group
mascara_repetidos = df_anual.duplicated(keep="first")   # -> REPETIDO_ADICIONAL
mascara_grupos    = df_anual.duplicated(keep=False)     # -> ALERTA_DUPLICIDAD

# In the ETL the flags are joined back by file + original row position
df = incorporar_indicadores_duplicidad(df, df_auxiliar_duplicidad)
```
</details>

### Quality alerts kept as flags

| Rule | What it checks | Records | Decision |
|---|---|---:|---|
| RVV-01 | More drivers affected than vehicles recorded | 358 | Keep and flag |
| RVV-02 | Cyclist victims with no bicycle recorded | 9,526 | Keep and flag |
| RVV-03 | More cyclist victims than bicycles | 1,786 | Keep and flag |
| RVV-04 | Unusually many passengers when only cars are involved | 512 | Keep and flag |

### What the charts showed

| | |
|---|---|
| ![Crashes by severity](images/python/02_crashes_by_severity.png) | ![Victims by severity](images/python/03_victims_by_severity.png) |
| ![Age code distribution](images/python/04_age_code_distribution.png) | ![Drivers aged 17-19](images/python/05_drivers_aged_17_18_19.png) |
| ![Vehicles per crash](images/python/06_vehicles_per_crash.png) | ![Repeated records](images/python/07_repeated_records_pct.png) |

- **Age codes `0` (driver fled) and `99` (unknown)** cover 10.4 % and 6.6 % of records, and **age 18** has an abnormal peak until 2008. These are treated as data-capture artifacts, so age analyses should be read with care.
- **Vehicles per crash** drop from about 2.10 to 1.89 in 2004 and stay there, which suggests a change in how crashes were recorded rather than a real change on the road.
- **Repeated rows** peak at 2.43 % in 1999 and have stayed below 0.25 % every year since 2016.

---

## 3. Python → MySQL (Notebook 03)

The 29 Parquet files were loaded into `siniestros_viales.fact_siniestros` with these safeguards:

- 5,000-row chunks and **one transaction per year**: if a year fails, it rolls back without touching the others.
- **A guard against loading the same year twice.**
- Column names, text lengths and `NOT NULL` constraints checked against `information_schema` before inserting.
- Row counts checked after inserting.
- The password is entered with `getpass()` and never stored in the code.

```python
url_conexion = URL.create(
    drivername="mysql+pymysql", username=usuario, password=getpass("MySQL password: "),
    host="127.0.0.1", port=3306, database="siniestros_viales",
    query={"charset": "utf8mb4"},
)
engine = create_engine(url_conexion, pool_pre_ping=True)

for archivo in archivos_parquet:
    anio = int(archivo.stem.split("_")[-1])
    df_importar = pd.read_parquet(archivo)[columnas_mysql]
    # ... structure, ID and text-length checks ...

    with engine.begin() as conexion:                       # one transaction per year
        existentes = conexion.execute(
            text("SELECT COUNT(*) FROM fact_siniestros WHERE ANIO = :anio"),
            {"anio": anio}).scalar_one()
        if existentes > 0:
            raise ValueError(f"{anio} already loaded: stopping to avoid duplicates")

        df_importar.to_sql("fact_siniestros", con=conexion, schema="siniestros_viales",
                           if_exists="append", index=False, chunksize=5000)

        registros_mysql = conexion.execute(
            text("SELECT COUNT(*) FROM fact_siniestros WHERE ANIO = :anio"),
            {"anio": anio}).scalar_one()
        if registros_mysql != len(df_importar):
            raise ValueError("Row count mismatch")              # rolls back this year
```

**Result:** 29 files, 10,999,723 rows and 76 columns in MySQL. The 10 headline indicators match the ETL output exactly.

---

## 4. SQL analysis

All queries are in [`sql/Consultas_de_Siniestros.sql`](sql/Consultas_de_Siniestros.sql). Some highlights:

**Year-over-year change with a window function**
```sql
WITH anual AS (
    SELECT ANIO, COUNT(*) AS Siniestros
    FROM fact_siniestros GROUP BY ANIO
), comparacion AS (
    SELECT ANIO, Siniestros,
           LAG(Siniestros) OVER (ORDER BY ANIO) AS Anterior
    FROM anual
)
SELECT *, Siniestros - Anterior AS Delta,
       ROUND(100.0 * (Siniestros - Anterior) / NULLIF(Anterior, 0), 2) AS Variacion_Pct
FROM comparacion ORDER BY ANIO;
```

**Top 5 municipalities in each state**
```sql
WITH municipal AS (
    SELECT CVE_ENT, CVEGEO, COUNT(*) AS Siniestros,
           SUM(TOTAL_FALLECIDOS) AS Fallecidos
    FROM fact_siniestros GROUP BY CVE_ENT, CVEGEO
), ranking AS (
    SELECT *, DENSE_RANK() OVER (PARTITION BY CVE_ENT ORDER BY Siniestros DESC) AS Posicion
    FROM municipal
)
SELECT * FROM ranking WHERE Posicion <= 5
ORDER BY CVE_ENT, Posicion, CVEGEO;
```

**Severity by state with a lookup table (2020–2025), plus a quality check**
```sql
SELECT d.ENTIDAD, d.REGION, COUNT(*) AS Siniestros,
       SUM(f.TOTAL_FALLECIDOS) AS Fallecidos,
       ROUND(100.0 * SUM(CASE WHEN f.CLASACC = 'Fatal' THEN 1 ELSE 0 END) / COUNT(*), 2)
           AS Porcentaje_Fatales
FROM fact_siniestros f
JOIN dim_entidad d ON d.CVE_ENT = f.CVE_ENT
WHERE f.ANIO BETWEEN 2020 AND 2025
GROUP BY d.ENTIDAD, d.REGION
ORDER BY Siniestros DESC;

-- LEFT JOIN as a control: state keys with no match in the lookup table
SELECT f.CVE_ENT, COUNT(*) AS Registros
FROM fact_siniestros f
LEFT JOIN dim_entidad d ON d.CVE_ENT = f.CVE_ENT
WHERE d.CVE_ENT IS NULL
GROUP BY f.CVE_ENT;
```

**Seasonal index (average month = 100)**
```sql
WITH mensual AS (
    SELECT MES, COUNT(*) AS Siniestros
    FROM fact_siniestros
    WHERE ANIO BETWEEN 2015 AND 2025 AND MES BETWEEN 1 AND 12
    GROUP BY MES
)
SELECT MES, Siniestros,
       ROUND(100.0 * Siniestros / AVG(Siniestros) OVER (), 1) AS Indice_Estacional
FROM mensual ORDER BY MES;
```

**Summary tables for Power BI.** Power BI does not read the 11 M-row fact table directly. Three aggregated tables feed the model: `pbi_resumen_mensual` (1,285,455 rows), `pbi_dia_hora` (375,661 rows) and `pbi_victimas` (7,345 rows). Their totals are cross-checked against the fact table and against each other.
```sql
CREATE TABLE pbi_resumen_mensual AS
SELECT ANIO, MES,
       CASE WHEN MES BETWEEN 1 AND 12
            THEN MAKEDATE(ANIO, 1) + INTERVAL (MES - 1) MONTH END AS FECHA_MES,
       CVE_ENT, CVEGEO, TIPACCID, CLASACC,
       COUNT(*)               AS SINIESTROS,
       SUM(TOTAL_VEHICULOS)   AS VEHICULOS,
       SUM(TOTAL_FALLECIDOS)  AS FALLECIDOS,
       SUM(TOTAL_LESIONADOS)  AS LESIONADOS,
       SUM(REPETIDO_ADICIONAL) AS REPETIDOS
FROM fact_siniestros
GROUP BY ANIO, MES, CVE_ENT, CVEGEO, TIPACCID, CLASACC;

CREATE INDEX idx_pbi_fecha_ent ON pbi_resumen_mensual (FECHA_MES, CVE_ENT);
```

---

## 5. Power BI dashboard

**Model:** 3 aggregated fact tables from MySQL, shared dimensions (year, month, weekday, state, driver age group), a disconnected *road user* table for a `SWITCH` measure, 10 relationships and **33 DAX measures** organized in display folders.

#### 1 · Executive summary (default view: 2025)
KPIs, monthly crashes vs. previous year, crash types, states and severity.

![1 · Executive summary](images/powerbi/01_executive_summary.jpg)

#### 2 · Trends and seasonality (1997–2025)
Annual crashes and deaths, month-of-year pattern and a year-over-year table.

![2 · Trends and seasonality](images/powerbi/02_trends_seasonality.jpg)

#### 3 · Territory and priorities (default view: 2025)
Volume vs. severity by state, plus municipal detail to prioritize locations.

![3 · Territory and priorities](images/powerbi/03_territory.jpg)

#### 4 · Day and hour (default view: 2025)
Weekday × hour heat map, crashes by hour and deaths by weekday.

![4 · Day and hour](images/powerbi/04_day_hour.jpg)

#### 5 · Road users and driver (default view: 2025)
Deaths by road user and crashes by age group of the driver presumed responsible.

![5 · Road users and driver](images/powerbi/05_road_users_driver.jpg)

#### 6 · Data quality and methodology (1997–2025)
Repeated rows, time coverage, cross-table controls and how to read each indicator.

![6 · Data quality and methodology](images/powerbi/06_data_quality.jpg)

### Selected DAX measures

```dax
-- Severity ratio (not a population rate)
Fallecidos por 100 siniestros = DIVIDE([Fallecidos] * 100, [Siniestros])

-- Year-over-year change
Siniestros anio anterior =
IF ( HASONEVALUE ( 'Dim Anio'[Anio] ),
     VAR a = SELECTEDVALUE ( 'Dim Anio'[Anio] )
     RETURN CALCULATE ( [Siniestros], REMOVEFILTERS ( 'Dim Anio' ), 'Dim Anio'[Anio] = a - 1 ) )

Variacion siniestros % =
DIVIDE ( [Siniestros] - [Siniestros anio anterior], [Siniestros anio anterior] )

-- Deaths by road user from a disconnected table (SWITCH pattern)
Fallecidos por usuario =
SUMX ( VALUES ( 'Usuario Vial'[Usuario] ),
    SWITCH ( 'Usuario Vial'[Usuario],
        "Conductor",       SUM ( 'siniestros_viales pbi_victimas'[F_CONDUCTOR] ),
        "Pasajero",        SUM ( 'siniestros_viales pbi_victimas'[F_PASAJERO] ),
        "Peatón",          SUM ( 'siniestros_viales pbi_victimas'[F_PEATON] ),
        "Ciclista",        SUM ( 'siniestros_viales pbi_victimas'[F_CICLISTA] ),
        "Otro",            SUM ( 'siniestros_viales pbi_victimas'[F_OTRO] ),
        "No especificado", SUM ( 'siniestros_viales pbi_victimas'[F_NO_ESPEC] ) ) )

-- Quality control: both fact tables must give the same total (expected = 0)
Diferencia siniestros tablas = [Siniestros] - [Siniestros perfil conductor]
```

**Controls in the report:** the cross-table differences for crashes and deaths are **0**. 35,151 crashes have no valid day or hour, which gives **99.68 %** time coverage.

---

## Limitations

- **Coverage:** ATUS records crashes reported by state and municipal authorities in urban and suburban areas. It does not include crashes on federal highways, which the National Guard records ([INEGI](https://www.inegi.org.mx/contenidos/saladeprensa/boletines/2021/accidentes/ACCIDENTES_2021.pdf)).
- **Reporting differences:** crash counts depend on how many minor crashes each state reports, as the gap between Nuevo León and Estado de México suggests. Compare states on severity ratios, not raw counts.
- **No exposure data:** there are no population, fleet or kilometres-travelled figures yet, so the indicators are not risk rates.
- **Historical breaks:** the age-18 spike before 2009, the vehicles-per-crash drop in 2004 and a higher share of repeated rows before 2016 all affect long-term comparisons.
- **Flags are not confirmed errors:** RVV alerts and repeated rows are review criteria. RN-01 and RN-02 are project rules, not official INEGI corrections.
- **Deaths** are those recorded in ATUS, not 30-day mortality.

---

## How to reproduce

1. **Download the data.** Get the annual ATUS files (1997–2025) from [INEGI's ATUS page](https://www.inegi.org.mx/programas/accidentes/) and place the CSVs in `data/conjunto_de_datos/`.
2. **Install dependencies.**
   ```bash
   pip install pandas numpy pyarrow matplotlib seaborn sqlalchemy pymysql
   ```
3. **Prepare MySQL.** Create the schema and the `fact_siniestros` table with `sql/00_Configuracion_Inicial.sql` and `sql/01_Creacion_Tablas.sql`.
4. **Run the notebooks in order:** `01` → `02` → `03`. Update the project path in each notebook first. Notebook 03 asks for your MySQL password at runtime.
5. **Build the analysis tables.** Run `sql/Consultas_de_Siniestros.sql` to create the `dim_entidad` lookup table and the `pbi_*` summary tables.
6. **Open the report** in `powerbi/` and point the MySQL connection to your server.

## Next steps

- [ ] Add population and registered-vehicle data to compute rates per 100,000 inhabitants and per 10,000 vehicles
- [ ] Add municipality names to the model (currently identified by `CVEGEO`)
- [ ] Turn the notebooks into scheduled Python scripts (extract → clean → load)
- [ ] Publish the report to Power BI Service

---

**Data source:** INEGI, *Accidentes de Tránsito Terrestre en Zonas Urbanas y Suburbanas (ATUS)*, 1997–2025, used under INEGI's *Términos de Libre Uso de la Información*. All cleaning, transformations and analysis are my own and are not endorsed by INEGI.

**Author:** Carlos Alberto Patiño Romero, data analyst with a background in traffic engineering and road safety (Puebla, Mexico)<br>
[LinkedIn](www.linkedin.com/in/carlos-patino-bi) · [Email](carlosapatinor@gmail.com)

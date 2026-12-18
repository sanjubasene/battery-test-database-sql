# Battery Test Database (SQL)

A small SQLite database built from NASA Li-ion battery aging data, with SQL queries that answer typical battery test questions: cell performance, degradation, end of life and impedance.

## Objective

Show how battery test data can be stored in a relational database and analysed with SQL.

## Data

NASA Ames Prognostics Center of Excellence – Li-ion Battery Aging Dataset (CSV version on Kaggle).
Eight cells with clean data were used: B0005, B0006, B0007, B0018 (24 °C) and B0029–B0032 (43 °C).
See `data_README.md` for how to download the file.

## Database structure

| Table | Rows | Columns |
|---|---|---|
| `batteries` | 8 | battery_id, ambient_temperature |
| `discharge_cycles` | 796 | battery_id, test_id, Capacity |
| `impedance_tests` | 955 | battery_id, test_id, Re, Rct |

## Queries

**1. Battery performance**
- List all batteries and their test temperature (`SELECT`)
- Capacity of one battery over all cycles (`WHERE`)
- Capacity summary per battery (`GROUP BY`, `COUNT`, `MAX`, `MIN`, `AVG`)
- Ranking by capacity loss (`ORDER BY`)

**2. Degradation and SOH**
- Fair temperature comparison over the first 40 cycles (`WITH`, `ROW_NUMBER`, `JOIN`)
- End of life: first cycle below 80% SOH (window functions, `CASE WHEN`)

**3. Resistance and impedance**
- Capacity loss combined with average Re and Rct (subqueries, multi-table `JOIN`)

## Key results

- B0006 lost the most capacity (43.3%); B0007 the least among the 24 °C cells (25.9%).
- Over the first 40 cycles, cells at 43 °C lost 11.9% capacity vs 8.8% at 24 °C, which suggests faster degradation at higher temperature (only four cells per group).
- Four of the eight cells reached 80% SOH, between cycle 61 (B0006) and cycle 124 (B0007). The 43 °C cells were tested for only 40 cycles.
- B0006 also has the highest average Rct (0.093 Ω), which shows an association between average Rct and capacity fade.

## Limitations

- SOH uses the highest measured capacity of each cell as reference, because the first cycle of the 43 °C cells was unusually low.
- Capacity loss is the drop from the highest to the lowest measured capacity: (max − min) / max × 100. Because of small capacity recovery after rest periods, the last cycle can be slightly above the minimum, so end-to-end loss would be a little lower (e.g. B0006: about 41.7 % instead of 43.3 %).
- Only eight cells are included, so the results should be interpreted with caution.

## Tools

SQL (SQLite), Python (pandas, sqlite3), Google Colab

## How to run

1. Download `metadata.csv` as described in `data_README.md`
2. Install pandas: `pip install -r requirements.txt`
3. Open `Battery_Test_Database.ipynb` and run all cells

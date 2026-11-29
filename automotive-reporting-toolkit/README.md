# automotive-reporting-toolkit

Reusable reporting tools built with Power BI, Excel VBA and SQL.

## Folder structure

| Folder | Contents |
|---|---|
| `power-bi/` | DAX measures, Power Query (M) code, data model notes |
| `excel-vba/` | Exported VBA modules (`.bas`) and automation notes |
| `sql/` | Queries and data-quality checks |
| `docs/` | KPI definitions and process notes |

## Standards

- **Data model:** star schema
- **DAX:** `VAR` / `RETURN` blocks for readability and performance
- **VBA:** `Option Explicit` and structured error handling
- **Data quality:** validate inputs before reporting

## Data protection

Do not commit company data, dealer or staff contact details, passwords, API keys, or `.xlsx`, `.xlsm`, `.csv` or `.pbix` files that contain real data. Use made-up sample data only.

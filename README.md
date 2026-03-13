# Sales-Dashboard-Power-BI

Power BI sales analytics project built from the report file:
`Mahaba Entreprises Sales Dashboard.pbix`.

## PBIX Metadata

- PBIX internal version: `1.28`
- Metadata version: `5`
- Created from: `Cloud`
- Created from release: `2026.02`
- Queries settings version: `2.151.377.0`
- Type detection: `Enabled`
- Relationship import: `Enabled`

## Project Structure

```text
.
|-- Mahaba Entreprises Sales Dashboard.pbix
|-- README.md
`-- assets
	|-- Data
	|   |-- FactBudget.csv
	|   `-- Sales.csv
	`-- img
		|-- dashboard.png
		|-- modellingAlltables.png
		|-- sales modelling.png
		|-- budget modelling.png
		|-- Cost_.png
		|-- customer.png
		|-- profit.png
		|-- revenue.png
		`-- logo-removebg-preview.png
```

## Data Files

### `assets/Data/Sales.csv`

Main transactional sales table used in the dashboard.

Columns:
`ProductID, Date, CustomerID, CampaignID, Units, Product, Category, Segment, ManufacturerID, Manufacturer, Unit Cost, Unit Price, ZipCode, Email Name, City, State, Region, District, Country`

### `assets/Data/FactBudget.csv`

Budget and forecast table used for variance and planning analysis.

Columns:
`Category, Segment, Scenario, Date, Value`

## Dashboard And Model Images

### Dashboard View

![Dashboard](assets/img/dashboard.png)

### Data Model Views

![All Tables Modeling](assets/img/modellingAlltables.png)
![Sales Modeling](assets/img/sales%20modelling.png)
![Budget Modeling](assets/img/budget%20modelling.png)

### KPI / Theme Assets

![Revenue](assets/img/revenue.png)
![Cost](assets/img/Cost_.png)
![Profit](assets/img/profit.png)
![Customer](assets/img/customer.png)
![Logo](assets/img/logo-removebg-preview.png)

## How To Use

1. Open `Mahaba Entreprises Sales Dashboard.pbix` in Power BI Desktop.
2. If prompted, validate data source paths for files in `assets/Data`.
3. Refresh the model to update visuals and measures.
4. Publish to Power BI Service if needed.

## Notes

- This repository includes the PBIX file, source CSV data, and supporting image assets.
- Keep file/folder names unchanged to avoid broken local references.

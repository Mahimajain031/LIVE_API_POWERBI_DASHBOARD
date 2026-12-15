# Real-Time Weather Analytics Dashboard | Power BI & Weather API

An interactive Power BI dashboard built to explore current weather conditions and a seven-day forecast for selected cities.

## Project overview

This project uses a Weather API as its data source and Power BI to turn weather data into an interactive report. Power Query was used for data extraction and transformation, while DAX was used to support KPI calculations and report analysis.

The report uses a navy-and-teal visual theme.

## Project goals

- Present current weather information in an easy-to-read dashboard.
- Show a seven-day weather forecast.
- Use Power BI to organize weather data into useful KPIs and visualizations.
- Practise working with API-sourced data, Power Query, and DAX.

## Tools and technologies

- **Power BI Desktop** — report building and visualization
- **Power Query** — data extraction, transformation, and cleaning
- **DAX** — measures and KPI calculations
- **Weather API** — weather data source (provider not yet identified)

## Repository contents

```text
LIVE_API_POWERBI_DASHBOARD/
├── README.md
├── Weather API Dashboard.pbix
├── documentation/
│   ├── Project_Overview.md
│   ├── Data_Source_and_API.md
│   └── DAX_Measures.md
└── screenshots/
    └── README.md
```

The `screenshots/` folder is a place to add genuine screenshots of the finished report.

## How to view the dashboard

1. Download `Weather API Dashboard.pbix` from this repository.
2. Open the file using Power BI Desktop.
3. Review the report pages and interact with the available filters and visuals.

Some report features may depend on the API connection and refresh configuration used when the report was built. If Power BI asks for credentials or a data-source setting, configure it using your own authorized API access. Do not publish API keys or passwords in this repository.

## Data source and refresh notes

The original API provider and exact endpoint configuration have not been confirmed in this documentation. See [`documentation/Data_Source_and_API.md`](documentation/Data_Source_and_API.md) before attempting to recreate or refresh the connection.

## Project documentation

- [Project overview](documentation/Project_Overview.md)
- [Data source and API notes](documentation/Data_Source_and_API.md)
- [DAX measures](documentation/DAX_Measures.md)

## Screenshots

Screenshots are not included yet. Add clear, genuine screenshots of the report to the `screenshots/` folder, then embed them here. For example:

```md
![Dashboard overview](screenshots/dashboard-overview.png)
```

## Notes

This repository contains the Power BI report file and project documentation. Details that have not been verified—such as the API provider, exact endpoint, individual DAX formulas, and refresh schedule—are intentionally not guessed.

---
Created as an individual Power BI learning project.

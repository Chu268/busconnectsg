# BusConnectSG: Bus Demand & Service Gaps

A Singapore transport analysis that asks where early-morning or late-night passenger demand may be worth comparing with published bus availability. The project combines stop-level boardings, directional origin–destination trips, schedules, planning areas, and employment context.

## Start with the Tableau workbook

Open [busconnectsg.twbx](busconnectsg.twbx) in Tableau Desktop. It is a packaged workbook with the data extracts used by the dashboards. Start with hourly demand, then compare scheduled availability and explore directional corridors.

## How the data was prepared

The [data-wrangling notebook](bus-data-wrangling.ipynb) maps stops to planning areas, aligns demand and availability by month, day type and hour, and aggregates origin and destination areas as ordered pairs. The saved run aggregates **17.9 million** stop-pair records into **156,274** directional corridor rows.

To rerun data preparation, use Python with Jupyter, pandas, NumPy, GeoPandas, and Requests. Follow the notebook's acquisition section for the original inputs and set `LTA_DATAMALL_API_KEY` locally if you need its DataMall download step. The Tableau workbook can be viewed without rerunning acquisition.

The schedule comparison uses published route windows. A gap in those windows is a signal to investigate, rather than a measurement of actual operations or proof of unmet demand.

## Presentation and chart documentation

- [Project slides](busconnectsg-slides.pptx)
- [Tableau chart specifications](tableau-chart-specifications.docx) for chart fields, aggregations, and design decisions

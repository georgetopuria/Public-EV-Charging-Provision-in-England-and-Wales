# Public EV Charging Provision in England and Wales

This B142 Data Integration project compares public chargers per 1,000 mapped licensed plug-in vehicles across councils in England and Wales. It uses vehicle counts from june 30 and public charger counts from 1 July 2026.

Video: https://youtu.be/ra5j7QzH1P8

## Notebook and inputs

The `.dbc` archive contains the Databricks notebook, including the PySpark pipeline, the Spark SQL analysis, and saved outputs.

Filename expected by the notebook | Source and preparation 
`df_VEH0145.csv` | https://assets.publishing.service.gov.uk/media/6aad4b210420ac660805fa70/df_VEH0145.csv The analysis uses the `2026 Q2` column. 
`EVCI0102e.csv` | https://assets.publishing.service.gov.uk/media/6aff279ad367b3459e424029/evci0102_2026-10_EV_chargers_by_local_authority_UK.ods Use the CSV export of the `EVCI0102e` worksheet. The notebook filters it to 1 July 2026. 
`LSOA21_WD26_LAD26_EW_LU.csv` | https://open-geography-portalx-ons.hub.arcgis.com/maps/b199ce19005d41538b864259b05d19f5_0 The join uses `LSOA21CD` and `LAD26CD`. 

The VEH0142 https://assets.publishing.service.gov.uk/media/6aad561b086ce7c57b818707/veh0142.ods was used to cross-check the Windsor and Maidenhead vehicle total.

## Run in Databricks

1. Import the `.dbc` archive into Databricks workspace and open the notebook (on Serverless compute).
2. Upload the CSV s to a Unity Catalog volume. The notebook uses `/Volumes/data_int_ev/schema_ev/ev_project/`. If your volume has a different path, update the three input paths aand the output path in both the Parquet write and the Spark SQL query.
3. Run the cells through the creation of `councils_integrated`. Run the cell containing `councils_integrated.write.mode("overwrite").parquet(output_path)` before running the SQL ranking. The write replaces the generated output at `output_path`.
4. Run the SQL ranking  and then the Python display cells. The assignment `council_comparison = _sqldf` makes the SQL result available for the chart..

The exported n0tebook gives the output folder a name ending in `.csv`. The files inside that folder are written and read as Parquet.

## Pipeline and results

The pipeline filters the vehicle and charger data to the selected snapshot, assigns neighbourhoods to councils using the ONS lookup, and sums vehicle counts by council. A fulll outer join keeps councils from both sources visible in the audit. Spark SQL then ranks councils by public chargers per 1,000 mapped plug-in vehicless.

- 318 councils were audited. 296 were ranked and 22 were excluded because their vehicle counts were incomplete.
- The bar chart shows the ten lowest ratios. Windsor and Maidenhead ranked lowest at 0.91 public chargers per 1,000 mapped plug-in vehicles.
- The Windsor and Maidenhead vehicle total differed from the published council total by 7,145. The report discusses this limitation.

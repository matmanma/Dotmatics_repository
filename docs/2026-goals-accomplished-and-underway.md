# 2026 Goals: Accomplished and Underway

Matthew Miller, Dotmatics administration. Status as of December 25, 2026.

## Accomplished (12)

- **BioELN rollout**: Roll out BioELN to track work using Dotmatics.
- **FOG ID to MONO ID linking**: Improve linking of FOG ID compounds (real registered compounds) to MONO ID entities (monomers with R-group handles), simplifying the selection of FOG ID compounds for synthesis based on the monomer.
- **SU materialized view restructure**: Break the Screening Ultra materialized view into smaller sets, because it exceeded Oracle's 1000-column limit and columns were being added and removed as needed, which made data exports unstable.
- **Screening Ultra assay selection SOP**: Create an SOP workflow for selecting Screening Ultra assays to run, simplifying how assay selection and SOP selection connect.
- **Batch ID upload validation**: Validate all batch IDs being uploaded, since data is lost when invalid batch IDs are used.
- **Scheduled pivots replacing SQL pivots**: Replace SQL pivot and aggregation with scheduled pivots to standardize reporting and make it more reliable.
- **Wide CSV data via API for ML**: Enable wide CSV data to be collected through API processes for building ML predictive models, and potentially for other tools such as Datagrok.
- **Formulation ELN**: Create a Formulation ELN to collect experimental data and enable better content searching.
- **Single-step sequence registration**: Combine sequence registration, compound annotation and sequence alignment input into a single step.
- **AI direct database access for SQL**: Use AI that accesses the database directly to create, run and generate SQL queries without writing SQL manually.
- **Git repo for datasources and Python scripts**: Use a git repo to make it easier to roll back datasources and Python scripts.
- **Significant Dotmatics license reduction**: Reduce the number of Dotmatics licenses significantly.

## Underway (7)

- **Dotmatics upgrade (6.2 vs 7.1)**: Upgrade Dotmatics to remove known bugs, add features and improve performance of the suite. This needs significant testing to decide between 6.2 and 7.1.
- **SOPs for remaining endpoint uploads**: Assign SOPs to the remaining endpoint uploads in analytical and biochemical experiments to standardize column naming, ensure proper aggregation, and simplify reporting of experimental procedures.
- **CRO data upload extension**: Extend CRO data upload to simplify processing of experimental data and make QC more efficient.
- **IVPK data processing and upload**: Process IVPK data, upload it automatically into Dotmatics, and display it in a format that supports analysis.
- **Dotmatics work prioritization and intake**: Set up prioritization and intake for Dotmatics work to balance support with planned efforts and keep delivery moving.
- **CRO management efficiency**: Expand CRO management to work more efficiently, shown by more documentation in Jira and Notion, fewer errors on release, and better QC standards.
- **Datasource documentation**: Improve documentation in datasources to trace issues and improve quality and accountability.

## Not yet started (4)

- **Internal Vortexweb hosting**: Host Vortexweb internally so templates and scripts can be stored and controlled.
- **Data source redundancy reduction**: Reduce redundant data sources and content so data doesn't drift out of sync after the primary source of truth changes, and so the content you need is simpler to get.
- **Kaleidoscope batch registration and synthesis status**: Work with engineering and the Kaleidoscope team to enable batch registration and capture synthesis status for designed compounds.
- **AI and automation for data processing and support**: Use AI and automation to reduce manual data processing and repetitive support tasks, making workflows more efficient and speeding up delivery of Dotmatics enhancements.

## Notes

The two Dotmatics upgrade goals on the original list are combined into one item, "Dotmatics upgrade (6.2 vs 7.1)". For the Screening Ultra SOP, the closest Jira tickets are [EN-1779](https://fogpharma.atlassian.net/browse/EN-1779), [EN-1725](https://fogpharma.atlassian.net/browse/EN-1725), [EN-2861](https://fogpharma.atlassian.net/browse/EN-2861) and [EN-2938](https://fogpharma.atlassian.net/browse/EN-2938).

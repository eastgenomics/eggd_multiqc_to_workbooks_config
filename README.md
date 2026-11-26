# eggd_multiqc_to_workbooks_config

A repository for holding config files for use in eggd_qc_to_workbooks. Each config sets which QC metrics are written to the per-sample QC TSV, their labels and order, and the MultiQC files they are read from.

Present in this repository:
- MYE_config/uranus_qc_workbook_config_v3.0.0.json - for eggd_qc_to_workbooks v1.1.1: rows of the per-sample QC TSV (tsv_rows, gene_depths), including 100x coverage. Replaces v2.2.0, which set cell locations in the workbook summary sheet
- MYE_config/uranus_v2.5.0_qc_workbook_config_v1.0.0.json - this is the first created file compatible with the old capture
- MYE_config/new_workbook_format_drafts/uranus_v3.0.0_qc_workbook_config_v1.0.0.json - compatible with the old capture and new workbook format
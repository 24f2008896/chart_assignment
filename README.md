# Interactive Chart Revenue Extraction

This repository contains the extracted revenue data for the chart assignment.

## Files

- `report.json`: Assignment ID and extracted revenue values.
- `extract.txt`: Reproducible extraction script or agent instructions.
- `README.md`: Project documentation.

## Extraction process

The extraction process uses an authenticated browser session to inspect the interactive chart and retrieve exact revenue values.

All extracted date codes and revenue values are recorded in report.json.

## Data validation

- Revenue values are stored as whole-dollar integers.
- Date codes are checked for completeness.
- The JSON file is validated before publication.

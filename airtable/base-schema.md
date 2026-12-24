# Airtable Base Schema – Digitization QC Log

> The included checking service is a placeholder. The quality, defect, report, and tag fields hold sample values until you connect a real model.

This document describes the Airtable base that supports the AI + n8n + Airtable workflow.

## Base name

Digitization QC Log

## Create the base

1. In Airtable, click **+ Create**, choose a workspace, then **Build an app on your own**.
2. Rename the base to `Digitization QC Log` and its first table to `Digitized Objects`.
3. Make the table's first field `Object ID`. Delete the other fields that Airtable adds, and any empty rows.
4. Add the rest of the fields in the table below. Copy each name exactly, including capital letters and parentheses, and choose the type shown. If a name does not match, Airtable refuses the record.
5. For the single select fields, add the options listed under Notes. For `Tags`, leave the options empty. The workflow adds them.

See Airtable's guides to [creating a base](https://support.airtable.com/docs/creating-a-new-empty-base) and [field types](https://support.airtable.com/docs/supported-field-types-in-airtable-overview).

## Table: Digitized Objects

Use a single table named “Digitized Objects” with the following fields:

| Field name            | Type              | Notes                                                      |
|-----------------------|-------------------|------------------------------------------------------------|
| Object ID             | Single line text  | The file name without its extension. Staff can correct it   |
| File name             | Single line text  | Original file name                                         |
| File path or URL      | Single line text  | Where the scan was when it was checked                     |
| Scan date             | Date (with time)  | Filled in by staff. The workflow does not set it           |
| Operator              | Single select     | Filled in by staff. The workflow does not set it           |
| Status                | Single select     | New Scan, QC Pending, QC Passed, QC Failed – Needs Review, Rescan Required, Metadata Complete, Digitization Complete |
| Quality               | Single select     | High, Low. Empty if the scan was not checked               |
| Quality score         | Number            | Whole number, 0–100. Empty if the scan was not checked     |
| Defects (text summary)| Long text         | Reasons from the model, or why the scan was not checked    |
| Finger in frame       | Checkbox          | True if detected                                           |
| Skew (degrees)        | Number            | Approximate skew. Allow one decimal place                  |
| Blur level            | Single select     | None, Mild, Strong                                         |
| Glare present         | Checkbox          | True if detected                                           |
| Cutoff edges          | Checkbox          | True if any margin is cut off                              |
| AI Analysis Report    | Long text         | Turn on rich text formatting. Holds the report             |
| Tags                  | Multiple select   | Suggested content tags (e.g., High Res, Sepia)          |
| Notes                 | Long text         | Human notes / comments                                     |

The dash in `QC Failed – Needs Review` is a long dash (–), not a hyphen. Copy the name from this page.

### Recommended views

1. All records  
   - Default grid view, no filters.

2. Needs Review  
   - Filter: Status = “QC Failed – Needs Review”.

3. QC Passed  
   - Filter: Status = “QC Passed” OR Status = “Digitization Complete”.

You can add additional tables later (for example, Collections, Operators, Devices) and link them to “Digitized Objects” as needed.

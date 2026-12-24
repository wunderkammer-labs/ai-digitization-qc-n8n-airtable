# Airtable Interface Design Guide: Digitization Command Center

This guide covers practical Airtable interface layouts for the `Digitized Objects` table. Airtable's [Interface Designer overview](https://support.airtable.com/docs/interface-designer-overview) explains how to create and publish an interface.

## 1. Triage Interface (Review Queue)

Goal: let a curator review flagged items quickly.

- Layout: [Record review](https://support.airtable.com/docs/interface-layout-record-review)
- Filter: `Status` is "QC Failed – Needs Review"
- Core elements:
  - Left sidebar: `File name`, `Quality score`, and status indicators.
  - Main pane:
    - `File name` and `File path or URL`, so the reviewer can find and open the scan.
    - `AI Analysis Report` rich-text summary.
    - [Buttons](https://support.airtable.com/docs/interface-element-button) that use the **Update record** action:
      - Approve -> set status to `QC Passed`
      - Reject -> set status to `Rescan Required`

**About image previews:** Airtable shows previews only for images stored in an attachment field. This workflow sends the scan's location, not the image, so the reviewer opens the scan from the folder. To see previews, add an attachment field and drag a small copy of the scan into it.

## 2. Collection Health Dashboard

Goal: show current throughput and quality trends.

- Layout: Dashboard
- Suggested widgets:
  - Total scans processed
  - Quality split (`High` vs `Low`)
  - Defect frequency counts
  - Recent high-quality scans (`Quality score` > 90)

## 3. Metadata Enrichment View

Goal: review and refine suggested tags while items are already open.

- Layout: Grid or Gallery
- Key fields:
  - `File name`
  - `Tags`
- Workflow:
  - Review suggested tags.
  - Add or remove tags directly.
  - Save changes as part of the same review pass.

## Why this matters
Interfaces keep staff focused on review decisions instead of table mechanics. The same data model supports triage, reporting, and metadata cleanup.

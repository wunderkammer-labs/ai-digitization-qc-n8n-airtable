# Digitization Quality Control Automation Workflow (AI + n8n + Airtable)

> **Please read first: the checker included here is a placeholder.** It looks only at image size. It does not detect blur, skew, glare, cropped edges, or fingers, and it is not an AI model. It sends sample values so you can see the whole workflow run from folder to Airtable. Do not use its results to accept or reject real scans until you connect a real model.

Digitization projects generate a lot of image files, and each one needs a quick quality check before it can move into description, metadata work, and long-term preservation. When you are working through a backlog, that review step can become the bottleneck, especially when issues like blur, skew, cropped edges, uneven lighting, or an accidental hand in the frame only show up after the scan is already in the queue.

This repository documents a digitization quality control workflow developed in the Digital Heritage Innovation Lab at Michigan State University. The basic routine is simple.

- Staff place new scans into an “incoming” folder.
- The system runs an automated first-pass check. (The included placeholder checks image size only.)
- The results land in Airtable as an easy-to-read record that includes the image, any detected issues, and suggested next steps.

From there, the Airtable Interfaces guide staff through triage and review so they can approve clean scans, flag items that should be rescanned, and track progress without having to touch the automation tools behind the scenes.

In the background, n8n handles the file watching and the handoffs, and a small service provides the automated check. That service is built so you can replace the placeholder with a real computer vision model. Staff still make the final call. The automation reduces repetitive visual screening and helps keep review work more consistent and easier to manage. We moved the workflow to GitHub so museums, archives, libraries, and other cultural heritage organizations can reuse it as it is or adapt it to their own digitization setups.

## Fast Start (Copy/Paste)

This quick start is designed for users who can run Docker Desktop but do not want to manage Python or Node setup.

```bash
git clone https://github.com/MSU-DHI-Lab/ai-digitization-qc-n8n-airtable.git && cd ai-digitization-qc-n8n-airtable
cp .env.example .env
docker compose up -d --build
```

The first start builds the checking service, so it takes a few minutes.

After startup:

- n8n is available at http://localhost:5678  
- Model service health check is available at http://localhost:8000/health  
- Before production use, edit `.env` and set `AIRTABLE_PAT`, `AIRTABLE_BASE_ID`, and `MODEL_API_TOKEN`

## What You Need Before You Begin

This workflow is designed to be usable by non-technical collections staff once a small amount of initial setup is completed by someone comfortable with basic IT tasks. Before starting, you will need:

1. A designated folder on a workstation, server, shared drive, or mounted cloud drive where staff will place new scans.  
2. An Airtable account (free or paid) and permission to create a base.  
3. A machine capable of running n8n and the checking service.  
4. An Airtable Personal Access Token.  
5. Basic IT support to install and run n8n and the checking service if staff are not comfortable doing so.  

After setup is complete, day-to-day staff work exclusively in Airtable.

## How the System Works

1. Staff place new scans into the incoming folder.  
2. n8n detects each new file and sends it to the checking service.  
3. The service checks the image and returns structured results.  
4. n8n writes these results into Airtable. If you set `USE_SHELL_MOVES=true` in `.env`, it also moves the file to a processed or failed folder.  
5. Staff complete review and decision-making directly in Airtable using Interfaces.

This workflow allows staff to remain inside Airtable, while automation handles the technical steps.

## Where the Incoming Folder Lives

The incoming folder can be located on:

- A local workstation  
- A shared network drive  
- A NAS device such as Synology  
- A mounted OneDrive, SharePoint, or Dropbox directory  

The only requirement is that n8n must be able to access the folder. This is the entry point of the workflow.

## Why Airtable

Airtable was chosen because it aligns well with how collections teams work:

- Relational tables fit object and scan metadata.  
- Interfaces enable simple, guided review workflows.  
- Staff need minimal training to use it effectively.  
- The schema is flexible and can evolve over time.  
- The Airtable API integrates smoothly with n8n and the checking service.

In practice, Airtable is the command center for this workflow.

## What Is n8n and Why We Use It

n8n is an open-source automation tool that connects systems and runs background workflows. In this project, n8n:

- Watches the incoming folder  
- Sends images to the checking service  
- Updates Airtable records with results  
- Routes files into processed or failed folders  

n8n can run on a local computer, a small server, a NAS, or a cloud instance. Staff do not access n8n directly.

## The Quality Control Service

The included service is a **placeholder**. If an image has at least 6 million pixels (for example, 2000 × 3000), it returns "high" with a score of 92. Anything smaller gets "low" with a score of 55. A blank or badly blurred image still passes if it is large enough.

It returns the same kinds of information a real model would:

- A quality score
- Defect fields, such as blur, skew, and cropped edges. **These are fixed sample values, not measurements.**
- A short report

This lets you set up and test the folder, the automation, and Airtable before you choose a model. To make the checks real, replace the `dummy_quality_score` function in `model-service/app.py` and keep the same output fields. [docs/ai-experiments-notes.md](docs/ai-experiments-notes.md) lists some options. Test any model on your own scans before staff rely on it.

## Architectural Overview

### Quality Control Service  
Accepts an image and returns a structured result. The included version is a placeholder.

### n8n Orchestration  
Automates file monitoring, quality checks, and Airtable updates.

### Airtable Base and Interfaces  
Stores all scan records, check results, workflow statuses, and metadata; supports review through simple, structured Interfaces.

## Repository Contents

model-service  
Small Python service with a placeholder check

n8n/workflow-digitization-qc.json  
Complete n8n workflow definition

airtable/base-schema.md  
Airtable base schema and field descriptions

airtable/interface-design.md  
Airtable Interface layouts and user guidance

docs/ai-experiments-notes.md  
Model options to consider when you replace the placeholder

docker-compose.yml  
Known-good container deployment with version-pinned images

README.md  
This documentation

## Airtable Base Structure

Fields fall into three categories:

### Automatically generated by the checking service  
Quality score, defect flags, report text, and tags. These are sample values until you connect a real model.

### Automatically populated by n8n  
File name, file path, workflow status, timestamps.

### Entered or confirmed by staff  
Object ID or catalog number, operator metadata, final review decision, notes.

This structure makes the division of responsibility clear for staff and automation.

## Airtable Interface Design

Interfaces provide streamlined, non-technical views tailored for:

- Triage of new scans  
- Detailed review of flagged items  
- Progress monitoring and throughput tracking  

These Interfaces were refined with real staff and student workers and reduce cognitive load during high-volume review.

## Known-Good Container Tags

- `N8N_IMAGE=n8nio/n8n:1.123.112`  

The checking service is built on your own computer from the `model-service` folder, so it works on both Intel and ARM machines.

The n8n version is pinned on purpose. Update it from time to time for security fixes, and stay on version 1. Version 2 has not been tested with this workflow. Avoid using `latest` in production.

## Quick Start for Developers

1. Clone the repository and copy `.env.example` to `.env`.  
2. Fill in Airtable credentials and set a strong `MODEL_API_TOKEN` in `.env`.  
3. Start services with `docker compose up -d --build`.  
4. Open n8n at http://localhost:5678 and import `n8n/workflow-digitization-qc.json`.  
5. Open the two Airtable steps, create an Airtable access token credential, and select it in both.  
6. Turn the workflow on, then drop an image into `data/incoming` to test it.

## Quick Start for Non-Technical Teams

Once initial setup is complete:

1. Place new scans in the incoming folder.  
2. Review the results in the Airtable Interface.  
3. Approve scans or request rescans.  
4. Add or confirm metadata fields as required.  

Staff do not need to interact with n8n or the checking service.

## What Is Implemented Today

- A placeholder check based on image size
- Automated Airtable record creation
- Optional file routing into processed and failed folders
- Airtable interface designs for triage and review

## What Is Not Implemented Yet

- Real detection of blur, skew, glare, cropped edges, or fingers
- Metadata suggestions based on what is in the image. The tags sent to Airtable are sample values.

## Future Enhancements

Potential enhancements include:

- A real defect-detection model  
- Collection-specific AI models  
- More advanced metadata extraction  
- Batch review capabilities  
- Integrations with OneDrive, S3, or DAMS platforms  
- Deployment templates for partner institutions  

## Collaboration and Reuse

This repository is open for reuse and adaptation. Cultural heritage organizations often face similar digitization challenges, and this workflow aims to provide a practical foundation. We welcome feedback and collaboration as others build on this framework.

# Digitization Quality Control Automation Workflow (AI + n8n + Airtable)

> **Please read first: the checker included here is a placeholder.** It looks only at image size. It does not detect blur, skew, glare, cropped edges, or fingers, and it is not an AI model. It sends sample values so you can see the whole workflow run from folder to Airtable. Do not use its results to accept or reject real scans until you connect a real model.

Digitization projects generate a lot of image files, and each one needs a quick quality check before it can move into description, metadata work, and long-term preservation. When you are working through a backlog, that review step can become the bottleneck, especially when issues like blur, skew, cropped edges, uneven lighting, or an accidental hand in the frame only show up after the scan is already in the queue.

This repository documents a digitization quality control workflow developed in the Digital Heritage Innovation Lab at Michigan State University. The basic routine is simple.

- Staff place new scans into an “incoming” folder.
- The system runs an automated first-pass check. (The included placeholder checks image size only.)
- The results land in Airtable as an easy-to-read record that includes the image, any detected issues, and suggested next steps.

From there, the Airtable Interfaces guide staff through triage and review so they can approve clean scans, flag items that should be rescanned, and track progress without having to touch the automation tools behind the scenes.

In the background, n8n handles the file watching and the handoffs, and a small service provides the automated check. That service is built so you can replace the placeholder with a real computer vision model. Staff still make the final call. The automation reduces repetitive visual screening and helps keep review work more consistent and easier to manage. We moved the workflow to GitHub so museums, archives, libraries, and other cultural heritage organizations can reuse it as it is or adapt it to their own digitization setups.

## What You Need Before You Begin

One person comfortable with basic computer setup should do the steps below. After that, staff work only in Airtable. You will need:

1. A computer that stays on while scans are being checked, with [Docker Desktop](https://docs.docker.com/desktop/) installed and running. On a Linux server, [Docker Engine](https://docs.docker.com/engine/install/) works too.
2. An [Airtable](https://airtable.com) account and permission to create a base.
3. A folder where staff will put new scans. You can start with the one included here.

Airtable's free plan allows 1,000 records in a base and 1,000 automated requests a month. Each scan uses one record and at least one request, so a large project will need a paid plan. Check [Airtable's current limits](https://support.airtable.com/docs/airtable-plans).

## Set It Up

### Step 1: Download the files

On the [repository page](https://github.com/wunderkammer-labs/ai-digitization-qc-n8n-airtable), click **Code**, then **Download ZIP**, and unzip the file. If you use Git, run this instead:

```bash
git clone https://github.com/wunderkammer-labs/ai-digitization-qc-n8n-airtable.git
```

Then open a terminal (on Windows, PowerShell) in the folder you downloaded. The later commands only work from inside that folder.

### Step 2: Create the Airtable base

Follow the [Airtable base schema](airtable/base-schema.md) to create a base with one table named `Digitized Objects`. Field names must match exactly, including capital letters.

### Step 3: Get your base ID and token

1. **Base ID:** open your base in a browser and look at the address. The base ID is the part that starts with `app`, up to the next `/`. Copy it. Airtable's [guide to finding IDs](https://support.airtable.com/docs/finding-airtable-ids) shows other ways.
2. **Token:** go to [airtable.com/create/tokens](https://airtable.com/create/tokens) and click **Create token**. Give it a name, such as `Digitization QC`.
3. Under **Expires**, choose how long the token should last. The default is 30 days. When a token expires, new scans stop reaching Airtable, so choose a longer time and put a reminder in your calendar.
4. Click **+ Add a scope** and add these three permissions: `data.records:read`, `data.records:write` and `schema.bases:read`.
5. Click **+ Add a base** and choose only the base you made in Step 2.
6. Create the token and copy it somewhere safe, such as a password manager. Airtable shows it only once. You will paste it into n8n in Step 7.

### Step 4: Fill in your settings

Make a copy of the settings file:

```bash
cp .env.example .env
```

Open `.env` in a text editor. Its name starts with a dot, so your computer may hide it. These commands open it:

- **Mac:** `open -e .env`
- **Windows:** `notepad .env`
- **Linux:** `nano .env`

Change these two lines, then save the file:

- `AIRTABLE_BASE_ID`: paste the base ID from Step 3.
- `MODEL_API_TOKEN`: type any long, random mix of letters and numbers. You do not need to remember it.

To use your own scan folder now, see [Use a Different Scan Folder](#use-a-different-scan-folder).

### Step 5: Start it

```bash
docker compose up -d --build
```

The first start takes a few minutes, because it downloads n8n and builds the checking service. When it finishes, open [localhost:8000/health](http://localhost:8000/health) in a browser on the same computer. You should see `"status":"healthy"`.

### Step 6: Create your n8n account and import the workflow

1. Open [localhost:5678](http://localhost:5678). The first time, n8n asks you to create the owner account (**A**). It is stored on your own computer. Keep the password, because you need it to sign in again. Click **Next** (**B**).

   ![The n8n page for creating the owner account. A marks the email, name and password boxes. B marks the Next button.](images/n8n-owner-account.png)

2. n8n may ask a few questions, offer a license key and suggest its assistant. You can skip all of these.
3. Go to [localhost:5678/workflow/new](http://localhost:5678/workflow/new). Click the three dots beside the workflow's name (**A**), then **Import JSON** (**B**). Choose the file `workflow-digitization-qc.json` in the `n8n` folder. If n8n then offers to connect an AI tool, click **Skip**.

   ![A new, empty workflow in n8n with its menu open. A marks the three dots beside the workflow name. B marks Import JSON.](images/n8n-import.png)

You should now see the whole workflow. It starts on the left, where n8n watches the folder (**A**). The two Airtable steps, **Airtable (passed)** (**B**) and **Airtable (failed)** (**C**), have a red warning because you have not connected Airtable yet.

![The imported workflow. A marks the Local File Trigger step at the left. B and C mark the two Airtable steps, each with a red warning.](images/n8n-workflow.png)

### Step 7: Connect Airtable

1. Double-click the step named **Airtable (passed)**.
2. Click **Connect to Airtable Personal Access Token** (**A**). Below it, **Base** and **Table** show the message "not accessible via UI, please run node" (**B**). This is normal. n8n reads both from your `.env` file when it runs. Do not change them.

   ![The Airtable step in n8n. A marks the Connect to Airtable button. B marks the message under Base and Table, which is normal.](images/n8n-airtable-step.png)

3. Paste your token from Step 3 into **Access Token** (**A**) and click **Save** (**B**).

   ![The window for the Airtable token. A marks the Access Token box. B marks the Save button.](images/n8n-airtable-token.png)

4. Close the window. n8n adds the same connection to the **Airtable (failed)** step for you, and both red warnings disappear.

### Step 8: Turn it on

Click **Publish** at the top right. In the window that opens, click **Publish** again (**A**).

![The Publish workflow window. A marks the Publish button.](images/n8n-publish.png)

The workflow now runs by itself, even when your browser is closed. It starts again when Docker starts. In Docker Desktop's settings, check that Docker opens when you sign in to the computer.

### Step 9: Test it with a scan

1. Copy a JPEG, PNG or TIFF scan into `data/incoming`, or into your own scan folder. Only files added after you turn on the workflow are checked.
2. Wait about 15 seconds, then look at your Airtable base. A new record should appear.
3. In n8n, click **Executions** (**A**) to see each scan that was processed. **Succeeded** (**B**) means that n8n reached the end of the workflow.

   ![The Executions page in n8n. A marks the Executions tab. B marks a run that succeeded.](images/n8n-executions.png)

## Use a Different Scan Folder

The scan folder can be on this computer, a shared network drive, a NAS device such as Synology, or a synced OneDrive or Dropbox folder. This computer must be able to open it, and the files must really be there, not only online.

1. In `.env`, change `SCAN_FOLDER` to the folder's full path. Spaces are fine. On Windows, use forward slashes.

   ```
   SCAN_FOLDER=/Volumes/Shared/Incoming Scans
   ```

   ```
   SCAN_FOLDER=C:/Scans/Incoming
   ```

2. Run `docker compose up -d` again.

Docker Desktop may ask for permission to use the folder. If it reports an error, add the folder under **Settings → Resources → File sharing**. Connect network drives before you start the workflow.

## Move Finished Scans Automatically

By default, scans stay where staff put them. To move each scan after it is logged, set `USE_SHELL_MOVES=true` in `.env` and run `docker compose up -d` again. Passed scans go to `data/processed`, and the rest go to `data/failed`. Airtable keeps the original path, so look for moved scans by file name. Read the [security guidance](docs/security.md) first.

## If Something Goes Wrong

- **Airtable says "Not checked: the file is larger than the limits set in .env."** Raise `MAX_UPLOAD_MB` (megabytes) or `MAX_PIXELS` (width × height) in `.env`, then run `docker compose up -d`. Remove the scan from the folder, wait a few seconds, and add it again.
- **Airtable says "Not checked: the file is damaged, or is not a JPEG, PNG or TIFF image."** Try to open the file yourself. Save other formats, such as PDF, as one of those three.
- **Airtable says "Not checked: the checking service did not return a result."** Run `docker compose ps`. The model service should say `healthy`. If the message mentions status 401, run `docker compose up -d --force-recreate` so that both services read the same `MODEL_API_TOKEN`.
- **Nothing reaches Airtable.** In n8n, open **Executions**. If there is a failed run, open it to see which step stopped. If an Airtable step failed, check that your token has not expired, that it has all three permissions, and that the field names match. If there is no run at all, check that the workflow is published and that the scan is in the right folder.
- **A step shows a question mark.** You are using an older copy of `docker-compose.yml` with a newer n8n. Download the current files.

## Update From an Earlier Version

Earlier copies of this repository used n8n version 1, which n8n supports only until January 31, 2027. To update:

1. In your current folder, run `docker compose down`. Do not add `-v`, which would delete your n8n account and workflows.
2. Back up the folder and your `.env` file.
3. Copy the new files over the old ones, in the same folder. Keep your `.env` file for reference.
4. Copy the new `.env.example` to `.env` and put your own values back in. The Airtable token is no longer kept there. It belongs only in n8n.
5. Run `docker compose up -d --build` and sign in to n8n.
6. Import the new workflow file (Step 6) and connect Airtable (Step 7). Unpublish the old workflow before you publish the new one (Step 8), or each scan will be logged twice.

## How the System Works

1. Staff place new scans into the incoming folder.  
2. n8n detects each new file and sends it to the checking service.  
3. The service checks the image and returns structured results.  
4. n8n writes these results into Airtable. You can also have it [move finished scans](#move-finished-scans-automatically).  
5. Staff complete review and decision-making directly in Airtable using Interfaces.

This workflow allows staff to remain inside Airtable, while automation handles the technical steps.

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
- Can move files into processed or failed folders  

n8n can run on a local computer, a small server, or a NAS. Staff do not access n8n directly.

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
Object ID (from the file name), file name, file path, workflow status.

### Entered or confirmed by staff  
Corrected object ID or catalog number, scan date, operator, final review decision, notes.

This structure makes the division of responsibility clear for staff and automation.

## Airtable Interface Design

Interfaces provide streamlined, non-technical views tailored for:

- Triage of new scans  
- Detailed review of flagged items  
- Progress monitoring and throughput tracking  

These Interfaces were refined with real staff and student workers and reduce cognitive load during high-volume review.

## Known-Good Container Tags

- `N8N_IMAGE=n8nio/n8n:3.7.6`  

The checking service is built on your own computer from the `model-service` folder, so it works on both Intel and ARM machines.

The n8n version is pinned on purpose. Update it from time to time for security fixes, and test with a few scans afterward. Avoid using `latest` in production.

n8n turns off three things by default that this workflow needs. `docker-compose.yml` turns them on. The [security guidance](docs/security.md) explains what they do.

## Daily Use

Once setup is complete:

1. Place new scans in the scan folder.  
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

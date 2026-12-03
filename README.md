# Snipe-IT Bulk Asset Importer

A lightweight Windows desktop application designed to simplify bulk hardware onboarding in [Snipe-IT](https://snipeitapp.com/).

The tool automates asset creation through the Snipe-IT REST API, combining batch processing, automatic asset naming, data validation and duplicate detection into a single workflow.

> **Project showcase:** This repository demonstrates the project's functionality and technical approach. Source code is proprietary and is not publicly available.

---

## Why this project exists

Creating multiple hardware assets manually in Snipe-IT is repetitive and increases the risk of missing required information or entering inconsistent data.

This tool was built to streamline the process, reduce manual work and improve data quality during hardware onboarding.

Instead of creating assets one by one, IT staff can prepare and validate an entire batch before submitting it to Snipe-IT.

## Key features

- **Bulk asset creation** – import up to 30 devices in a single batch.
- **Excel integration** – paste multiple serial numbers directly from Excel using `Ctrl+V`.
- **Automatic asset naming** – generate asset names based on office-specific naming conventions.
- **Editable data grid** – review and modify individual asset details before submission.
- **Pre-import validation** – validate required fields and data formats before making any API requests that create assets.
- **Duplicate detection** – identify duplicate serial numbers within the current batch and check whether assets already exist in Snipe-IT.
- **Purchase date validation flag** – apply a validation status to newly created assets.
- **CSV export** – generate an Excel-friendly report of assets that have not yet been validated.
- **Per-asset API feedback** – display individual success, duplicate and error statuses alongside import progress.
- **Dark-mode interface** – native Windows Forms UI with no additional installation requirements.

## Workflow

```text
     Excel
       |
       v
  Serial Numbers
       |
       v
  Importer UI
       |
       v
  Data Preparation
       |
       v
  Validation & Duplicate Checks
       |
       v
  Snipe-IT REST API
       |
       v
  Import Results & CSV Export
```

### How it works

1. **Connect** – authenticate with a Snipe-IT API token.
2. **Load reference data** – retrieve available models, locations and status labels.
3. **Prepare the batch** – select shared asset details and paste serial numbers.
4. **Review** – automatically generate asset names and review individual records.
5. **Validate** – check required fields, data formats and duplicate serial numbers.
6. **Import** – submit valid batches and process individual API responses.
7. **Export** – generate a report of assets requiring further validation.

The application communicates with Snipe-IT using its REST API. API credentials are provided at runtime and are not persisted to disk.

## Requirements

- Windows 10 / 11
- Windows PowerShell 5.1
- Network access to a Snipe-IT instance
- Snipe-IT API token with appropriate asset permissions

## Deployment

The application is distributed as a PowerShell script launched through a lightweight launcher from a shared network location.

This approach allows IT staff to use the latest version without installing additional software or managing individual deployments.

## Screenshots

| Main interface | Validation | Export |
|---|---|---|
| `screenshots/main.png` | `screenshots/validation.png` | `screenshots/export.png` |

*Screenshots should use anonymized or synthetic asset data.*

## Security & Data Integrity

- API credentials are entered at runtime and are not stored in the application or log files.
- Asset creation is blocked until the entire batch passes pre-import validation.
- Existing assets are not overwritten.
- Duplicate serial numbers within a batch are detected.
- API operations return individual results for each processed asset.

## Roadmap

- [ ] Import serial numbers and asset details from CSV.
- [ ] Individual validation flag overrides.
- [ ] Optional automatic asset checkout to a user.
- [ ] Import history and logging.
- [ ] Improved reporting and error handling.

## Tech Stack

- **PowerShell 5.1** – application logic and API integration.
- **Windows Forms (.NET)** – desktop graphical interface.
- **Snipe-IT REST API** – asset management and data synchronization.
- **JSON** – API communication and response processing.
- **CSV** – reporting and data export.

## Author

Designed and developed as an internal IT automation project to improve hardware onboarding efficiency, data consistency and asset lifecycle management.

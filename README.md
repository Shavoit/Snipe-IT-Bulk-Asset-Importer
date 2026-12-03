Snipe-IT Bulk Asset Importer

A lightweight Windows desktop tool that lets IT teams add many hardware assets to Snipe-IT in one go, with built-in data-quality checks, instead of creating them one by one in the web UI.

Note: This repository is a project showcase. The source code is internal and is not published here.

Why this exists

Onboarding a batch of new laptops in Snipe-IT meant repeating the same clicks for every device and made it easy to forget required data (PO number, purchase date, validation flag). This tool turns that into a single, guided workflow:

Connect to Snipe-IT
Pick the model, office and batch details once
Paste a column of serial numbers from Excel
Review everything in a grid and import
Key features
Bulk import of up to 30 devices per batch
Paste from Excel: paste a whole column of serial numbers with Ctrl+V
Automatic asset naming based on the selected office, following each office's naming convention
Per-row visibility: asset name, serial, model, office, PO number, purchase date and validation status are all visible and editable in the grid
Strict pre-import validation: if any required field (e.g. PO number or purchase date) is missing or malformed, the whole import is blocked and nothing is sent to Snipe-IT
Duplicate protection: duplicate serials within the batch and assets that already exist in Snipe-IT are detected and skipped
"Purchase date validated" switch: a simple YES / NO toggle applied to the imported assets
Export of non-validated assets: one click exports every asset that has not been validated yet to a CSV (Excel-friendly)
Live status per row: success, already exists or error details shown next to each device, with a progress bar
Dark-mode UI built with native Windows Forms, so no extra installation is needed
How it works
 Snipe-IT API  <------>  Importer UI  <------  Serial numbers pasted from Excel
 (models, locations,      (validation,
  status labels,           naming rules,
  assets)                  per-row review)
Talks to Snipe-IT through its REST API using a personal API token
Reference data (models, locations, status labels) is loaded live after connecting
The API token is entered at runtime and is never stored on disk
Requirements
Windows 10 / 11
Windows PowerShell 5.1 (included with Windows)
Network access to your Snipe-IT instance
A Snipe-IT API token with permission to create and view assets
Deployment

The tool runs as a single script launched from a shared network folder through a small launcher, so team members need no installation and always get the latest version.

Screenshots
<!-- Replace with your own (blur or crop any real data) -->
Main window	Validation error	Export
main	validation	export
Safety by design
Nothing is sent to the API until all rows pass validation
Existing assets are never overwritten; duplicates are skipped
No credentials are stored in the script or in logs
Roadmap
[ ] Import from CSV file
[ ] Per-row override of the validation flag
[ ] Optional check-out of newly created assets to a user
[ ] Log file of imports
Tech stack

PowerShell, Windows Forms (.NET), Snipe-IT REST API

Author

Built by the IT team to make asset onboarding faster and less error-prone.

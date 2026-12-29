# GradPath Desk

A standalone, local admissions planner. It reads an exported GradPath shortlist and produces a prioritized worklist, a Markdown report and a Willowbrook briefing file. It requires Python 3.12 and uses only the standard library at runtime.

## Start

From the project root run `python desk.py`. Open the full private URL printed in the terminal on that computer. Stop with Ctrl+C. Each restart generates a new launch key. Try the fictional example or use **Export CSV** in GradPath, select that file, enter the annual USD ceiling and save. A replacement import removes omitted programs from the active list. Matching school, program and campus retain progress. Changed inputs reopen the item. Save a note before switching tabs or saving another card. The history retains prior notes.

## How work moves

- The owner sets the shortlist and budget. Chief of Staff prioritizes confirmed dates within 30 days, then unresolved blockers and remaining dates. Finished tasks go last.
- Calendar evaluates the exported date basis. Source Review checks for HTTPS links. Admissions combines their output. Missing, recurring and estimated dates require verification. Confirmed means labeled as such in the file. Check linked sources yourself before relying on them.
- Cost Review subtracts the annual ceiling from each sheet total using integer cents. Finance flags missing costs or overruns. These are alternative annual scenarios. They are never added together.
- Historian writes changes to local SQLite. The latest 100 events appear in the report.

These are seven deterministic processing roles. They run when you load or update the plan. No model, credentialed university account or external service is needed. Reload after midnight for updated countdowns.

## Handoff

Use **Save Markdown** for a readable report or **Export brief** for a structured JSON handoff. For the same export at the command line, run `python desk.py --brief > gradpath-brief.json`. The optional Willowbrook consumer runs separately.

The brief passes shortened summaries to Chief, Admissions, Research and Funding. It leaves the structured program list empty so unofficial dates and unknown aid cannot become firm deadlines or award amounts. No office expenses are assumed.

## Privacy and verification

Bind only to loopback. Do not expose this development server to a network. Anyone with the launch URL on this computer can access the plan. Data in runtime/desk.sqlite is unencrypted. Keep CSV files, reports, exported JSON and backups private. Only open source links you trust. Use `python desk.py --report` for Markdown.

For tests, install Node 24 and Chrome or Chromium, then run the following from this directory on Linux.

    python -m pip install pytest==9.2.0
    npm ci --ignore-scripts
    CHROMIUM_PATH="$(command -v chromium)" npm test

Set CHROMIUM_PATH to your browser executable if named differently. The browser test uses a temporary copy.

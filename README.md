# RAMP (Resource Application Management People) – Attendance Tracking

Attendance tracking system built with **Microsoft Power Apps**, **Power Automate**, and **SharePoint** (Dataverse-ready design), for up to **200 members**.

## Features
- Mark daily attendance (Present / Absent / Leave) in a Power Apps canvas app
- Member roster with search and team filtering
- Attendance stored in a SharePoint list (`RAMPAttendance`)
- **Power Automate daily report** at 6:00 PM IST summarising the day's attendance by email
- Dashboard counts: total members, present, absent, on leave, attendance %

## Architecture
```
Power Apps (Canvas App)
        │  Patch / SubmitForm
        ▼
SharePoint List: RAMPAttendance  ──►  Power Automate (scheduled 18:00 IST)
        │                                      │
        ▼                                      ▼
  Attendance history                    Daily email report
```
Dataverse alternative: replace the SharePoint list with Dataverse tables `cr_rampmember` and `cr_rampattendance` (see `docs/dataverse-schema.md`); app formulas stay the same apart from the data source name.

## Live app
- Power Apps: https://apps.powerapps.com/play/e/default-1cdf34f3-08f9-43eb-9d4f-2ba4a1d20a6f/a/e7d2cf77-8380-417a-8aae-7ccb15a2cca0?tenantId=1cdf34f3-08f9-43eb-9d4f-2ba4a1d20a6f
- SharePoint list: `RAMPAttendance` on the Interns App Site

## Setup
1. Create the SharePoint list using `sharepoint/list-schema.md`.
2. Import/build the canvas app following `power-apps/app-build-guide.md` and `power-apps/formulas.md`.
3. Create the scheduled flow from `power-automate/daily-report-flow.md`; set the report recipient to the Director/team email.
4. Share the app with your team (capacity tested to 200 members).

## Repository contents
- `power-apps/` – app build guide and Power Fx formulas
- `power-automate/` – daily report flow design
- `sharepoint/` – list schema
- `docs/` – architecture and Dataverse schema
- `index.html` – web demo of the attendance dashboard

## Author
Ashish Baratam — Power Automation Developer | Data Analyst
Portfolio: https://ashub207.github.io

## Licence
MIT — see [LICENSE](LICENSE).

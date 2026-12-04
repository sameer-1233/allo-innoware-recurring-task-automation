# Allo Innoware – Recurring Task Tracking & Escalation Automation

## Project Overview

A Google Sheets-based operational task management prototype developed using Google Apps Script.

The system automates recurring operational tasks, employee completion tracking, proof collection, manager acknowledgement and leadership escalation.

## Technology Stack

- Google Sheets
- Google Apps Script
- Google Apps Script Time-driven Triggers
- Google MailApp
- Google Drive

## Core Features

1. Recurring tasks: Daily, every 7 days, every 15 days and every 30 days.
2. Employee Workbench: Centralized pending-task and completion interface.
3. Proof Tracking: Ticket ID and evidence-link submission.
4. Automatic Recurrence: Creates the next task cycle after completion.
5. Completion Log: Records completion time, employee and evidence.
6. Manager Dashboard: Consolidated pending and overdue task visibility.
7. Manager Acknowledgement: Records acknowledgement and timestamp.
8. Escalation Tracker: Records manager alerts and leadership escalation events.
9. Scheduled Automation: Runs through a 15-minute time-driven trigger.
10. Duplicate Prevention: Uses cycle identifiers and event identifiers to avoid repeated records.

## Proposed SLA

| Event | Timing |
|---|---|
| Task deadline | 5:00 PM |
| Manager notification | 5:30 PM |
| Manager acknowledgement | Within 2 hours |
| Leadership escalation | 4 hours after task deadline |

## Daily Task Completion

The employee shares an operational update in the designated WhatsApp group, uploads a screenshot to Google Drive, submits the evidence link and marks the task complete.

## Testing Status

- Recurring cycle creation: Tested.
- Ticket ID completion: Tested.
- Completion logging: Tested.
- Automatic next-cycle creation: Tested.
- Manager acknowledgement: Tested.
- Simulated manager and leadership escalation: Tested.
- Live email delivery: Pending actual recipient configuration.
- Daily evidence workflow: Proposed; final demonstration pending.
- Duplicate prevention: Requires final repeated-run verification.

## Configuration Notes

Sample employee names are used because actual employee details were not supplied. Email notifications remain in Test Mode pending recipient confirmation.

## Repository Contents

- `apps-script/Code.gs`: Automation source code.
- `documentation/`: Architecture, recurrence, SLA and testing documentation.
- `screenshots/`: Demonstration screenshots.

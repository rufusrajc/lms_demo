# Kiran Nexus Lead Management — End-to-End Demo

A fully interactive, browser-based demonstration of the proposed Kiran Nexus LMS. It covers the complete presentation journey from enquiry intake through routing, assignment, follow-up, workflow progression, closure, reporting, deletion and restoration.

## Run locally

No build step or dependencies are required. Open `index.html` directly, or serve the directory:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Complete demo functionality

- Role selection for Owner/Admin, BDM/Manager, HR/Recruiter and Sales Executive.
- Role-scoped dashboards, records and navigation.
- Manual lead entry with category, source, product/vacancy, division, campaign, owner, value and next follow-up.
- Automatic product-to-division routing suggestions.
- Contacts matched by normalized phone number with multiple independent enquiries.
- Separate configurable-style workflows for Software Sales, Hiring, Marketing and General leads.
- Drag-and-drop pipeline stage progression.
- Complete lead details with ownership, financial fields, next action and audit timeline.
- Notes, stage changes, reassignment and follow-up scheduling with recorded actor and time.
- Simulated WhatsApp intake, duplicate webhook protection and dashboard replies.
- CSV lead import with duplicate/invalid-row summary.
- Follow-up, overdue, unassigned and missing-action queues.
- Hiring-to-staff handoff simulation with stable employee reference and `Login Pending` status.
- Soft deletion with reason and Admin restoration.
- Reports and CSV export.
- Browser persistence and demo-data reset.

## Suggested presentation walkthrough

1. Select **Owner / Admin** at login.
2. Open **WhatsApp Inbox** and click **Simulate incoming**. A healthcare enquiry is created and routed once; clicking it again demonstrates webhook deduplication.
3. Open **Leads**, create a Software Sales or Hiring enquiry, and show the routing result.
4. Open the record, schedule a follow-up, reassign it, add a note and change its stage.
5. Open **Pipeline** and drag a record across category-specific stages.
6. Open **Contacts** to show several enquiries can remain attached to one phone number.
7. Delete a lead with a reason, then restore it from **Deleted leads**.
8. Switch roles to demonstrate scoped views for HR and Sales.
9. Show **Reports**, export the CSV and finish with **Settings → Production readiness**.

## Demo acceptance coverage

| Requirement | Demo implementation |
|---|---|
| WhatsApp intake and reply | Simulated webhook, safe duplicate replay and shared-inbox reply |
| Separate enquiries per contact | Phone-normalized Contacts view with linked enquiry records |
| Ad tracking | Source, campaign and referral-style attribution fields |
| Sales workflow | Division routing, stages, values, demos and timeline |
| Hiring workflow | Candidate stages and joined-to-staff handoff simulation |
| Permissions and recovery | Role-scoped UI plus soft delete and Admin restore |
| Follow-ups and reports | Scheduling, action queues, dashboard metrics and CSV export |

## What production will require

This demo intentionally stores its data in the browser. A production system must replace that layer with:

### Application and data

- Backend API (Laravel, Node/NestJS or the existing Kiran Nexus backend).
- MySQL/PostgreSQL schema, migrations, rollback scripts, indexes and automated backups.
- Migration mapping for existing contacts, leads, notes, assignments and quotations.
- Object storage for attachments and candidate documents.
- Queue workers and a scheduler for webhooks, retries, reminders and notifications.

### Identity and security

- Integration with existing staff accounts, departments and reporting hierarchy.
- Server-side authorization on every record, attachment, report and export.
- Secure sessions, password policy/MFA where appropriate and rate limiting.
- Encryption for credentials, secrets manager usage, audit retention and privacy controls.
- Production soft deletion, restore permissions and immutable audit events.

### WhatsApp and Meta

- Verified Meta Business Portfolio and an approved WhatsApp Business number.
- WhatsApp Cloud API system-user token, phone-number ID and business-account ID.
- Public HTTPS webhook endpoint, verify token and app-secret signature validation.
- Approved message templates, opt-in/opt-out process and 24-hour-window handling.
- Media storage, delivery/read events, retry/dead-letter handling and provider-ID deduplication.
- Meta app access and page/form permissions for Lead Forms and campaign attribution.

### Operations and hosting

- A production host supporting HTTPS, background workers, scheduled jobs and persistent storage; basic free hosting may be insufficient.
- Production domain/DNS, SSL, transactional email/SMS or in-app notification provider.
- Error monitoring, application logs, uptime checks, backup restoration tests and incident alerts.
- Staging environment and real-device acceptance tests before launch.

## Production inputs needed from the client

- Existing Kiran Nexus source code and a sanitized database copy/schema.
- Access to the current Leads, Staff/HR, Quotation and authentication modules.
- Meta Business Admin access and details of the current WhatsApp number setup.
- Approved role/department matrix, product catalogue, divisions, territories and routing rules.
- Lead CSV samples, website form fields, hiring vacancies and required reports.
- Hosting/domain access and decisions on backups, retention and notification channels.

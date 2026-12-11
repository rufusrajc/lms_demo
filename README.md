# Kiran Nexus Lead Management Demo

A responsive, presentation-ready prototype for the Kiran Nexus Lead Management System. It demonstrates lead capture, category-specific pipelines, assignment, follow-ups, a shared WhatsApp-style inbox, team access, reporting, and settings.

## Run locally

No build step or dependencies are required. Open `index.html` directly, or serve the directory:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Demo flows

- Create a lead from the top-right button; records persist in browser local storage.
- Filter leads by department and search globally by pressing Enter.
- Drag sales lead cards between pipeline columns.
- Send a simulated reply from the WhatsApp inbox.
- Review due/overdue follow-ups and dashboards.
- Export the reports view as CSV.
- Reset sample records under Settings.

## Scope

This repository is a front-end demonstration. WhatsApp Cloud API, Meta Lead Forms, authentication, server-side permissions, databases, webhooks, scheduled reminders, and production audit logs are represented in the interface but require backend implementation and platform credentials for production use.

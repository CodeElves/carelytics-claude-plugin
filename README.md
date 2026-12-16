# Carelytics

Ask Claude about your dental clinics in plain language, using the data you already see in [Carelytics](https://carelytics.io): KPIs, the morning huddle, the staff schedule, your own time off and to-dos, and your clinics' approved policies. The connection is read-only. It sees only the clinics you choose when you connect, and only what your access level already shows you in Carelytics.

## Before you start

- Connected Apps must be turned on for your organization. If you don't see it, ask your organization admin or [contact Carelytics](https://carelytics.io/contact).
- Your organization admin chooses which access levels may use it (the **Use Connected Apps** permission).
- You need a Carelytics account with access to at least one clinic.

## Use it

1. Install the plugin. The first time Claude calls Carelytics, it opens the Carelytics sign-in page (OAuth).
2. Sign in, pick your organization and the clinics Claude may read, then approve.
3. Ask things like:
   - "What are this month's production and collections?"
   - "Compare new patients this quarter with last quarter."
   - "How did yesterday's huddle numbers look?"
   - "Who is on the schedule this week?"
   - "How much time off do I have left?"
   - "What are my open to-dos?"
   - "What is our sterilization policy?"

## What it can read

| Capability | What Claude gets | Tool |
| --- | --- | --- |
| KPIs | Production, collections, new patients, hygiene per hour, treatment acceptance and the rest of the KPI catalog, over any date range, with comparison to the previous period | `get_kpis` |
| Procedure stats | Procedure counts or production for a procedure group, optionally by patient age | `get_procedure_stats` |
| Accounts receivable | A/R aging buckets and patient vs insurance portions per clinic, totals only | `get_ar_summary` |
| Morning huddle | Yesterday, today and tomorrow overview cards: production, collection, appointment counts, forecast | `get_huddle_summary` |
| Staff schedule | Who works when, holidays and time off, for up to 31 days | `get_staff_schedule` |
| My time off | Your own vacation and personal leave balances | `get_my_time_off_balances` |
| My to-dos | Your own open to-dos, with title, due date and list | `list_my_todos` |
| Clinic documents | Excerpts from your clinics' approved policies, procedures and handbooks | `search_clinic_documents` |

## What it can't do

- No patient names, chart rows or appointment lists. Answers are aggregates and your own staff records.
- No changes: it can't create, edit or delete anything in Carelytics.
- No other employees' time off or to-dos, and no notes or reasons on schedule items.
- Nothing outside the clinics you picked when connecting, and nothing your access level doesn't already show you.

Don't type patient names or other patient details into the conversation.

## Data

The plugin connects Claude to one remote MCP server, `https://carelytics.app/mcp`, operated by Carelytics. It ships no code of its own and stores nothing itself.

- **Sent to Carelytics:** the parameters of each tool call (date ranges, clinic, procedure group, search text for clinic documents) and your OAuth access token.
- **Returned to Claude:** the read-only results listed above.

Answers are processed by Anthropic under Claude's privacy terms. See the Carelytics [privacy policy](https://carelytics.io/privacy) and [terms of service](https://carelytics.io/terms).

## You stay in control

- **Disconnect any time** in Carelytics under **Settings → Connected Apps**. Organization admins can see and revoke every connection in the organization and review the call log.
- **Access follows Carelytics.** If you lose access to a clinic, your access level loses the permission, or your organization turns Connected Apps off, the connection is revoked automatically.

## Support

[carelytics.io/contact](https://carelytics.io/contact) · More about Carelytics and AI assistants: [carelytics.io/ai](https://carelytics.io/ai)

---
name: setup
description: Gets Pando working in Claude in one conversation — connects every connector the plugin has (Pando, Canva, Supabase, PostHog) and the accounts its agents use (Gmail, Google Calendar) one at a time with the exact clicks, checks each one answers, sets Pando's read tools to Allow, schedules the briefs and shows one real number. Use for "set up Pando", "get started", "connect everything", "підключи Pando", right after the plugin is installed, or when a connector stopped working.
---

# Set up Pando

Rules: [../../shared/safety.md](../../shared/safety.md).

One conversation from "set up Pando" to a working plugin. Claude cannot sign in for anyone: each
connector opens its own sign-in window, and the person signs in there with their own account. This
skill says exactly where to click, waits for "done", checks, and goes on. It changes nothing in Pando
and can be run again at any time — it only checks and guides.

Where the person clicks depends on the app; give the line for theirs (ask if unsure):

- **Claude (desktop app / claude.ai, Cowork):** Customize → Plugins → **Pando** → **Connectors** →
  the connector → **Connect**. Gmail and Google Calendar: Customize → **Connectors**.
- **Claude Code:** type `/mcp`, pick the connector by its exact name — `plugin:pando:Pando`,
  `plugin:pando:canva`, `plugin:pando:supabase`, `plugin:pando:posthog` — and **Authenticate**. Gmail and
  Google Calendar come from the person's claude.ai account (`claude.ai Gmail`, `claude.ai Google Calendar`).

## 1. Check every connector

Try each one with one small read, at most three at a time. A connector whose tools are not there, or
whose call says it needs sign-in, is **not connected**. Read nothing more than the check needs.

| Connector | Check | Signs in with |
| --- | --- | --- |
| **Pando** | `pando_overview` | the person's Pando admin login (an admin creates it at pando.is) |
| **Canva** | one Canva read tool, e.g. `search-designs` | their own Canva account |
| **Supabase** | `list_tables` | their own Supabase account with access to Pando's project |
| **PostHog** | one PostHog read tool that lists projects or insights | their own PostHog account with access to Pando's organisation |
| **Gmail** | only whether its tools are there — read no mail | Pando's own sources mailbox (the newsletters are subscribed to it), not a personal one |
| **Google Calendar** | only whether its tools are there — read no events | their own Google account |

Show the result as one short table: connector · ✅ connected / ❌ not yet · what it is for (Pando: every
number and record · Canva: Marketing designs the posts · Supabase and PostHog: raw data the Pando tools
do not give, read-only · Gmail: partner replies · Calendar: the day beside the morning brief).

Gmail is for Pando's sources: connect the mailbox the newsletters and providers' updates go to — one that
receives nothing else. The Source agent reads it, read only; it stops if the mailbox looks personal.

Pando answering "switched off": an admin turns Pando MCP on at pando.is/admin/mcp — say so and go on
with the others.

## 2. Connect what is missing, one at a time

Offer every connector that is not connected — all of them, to everyone. For each, in turn:

1. One line: what it is for, and the exact clicks for their app (above), signing in with the account in
   the table.
2. Wait for the person to say it is done (or to skip it).
3. Check it again with the same call. Answering: ✅ and the next one. Still not: the most likely reason
   in one line (signed in with another account, no access to Pando's project, the window was closed)
   and one more try; then let them skip it and go on.

Never ask for a password, code or token in the chat: sign-in happens only in the connector's own window.

## 3. Let Pando's reads run without asking

Scheduled briefs stop when a tool asks for permission. For the **Pando** connector, set every tool of
kind **read** in the `pando-data` catalogue to **Allow** — today:

`pando_overview`, `parents_totals`, `questions_totals`, `records_totals`, `impact_totals`,
`daily_activity`, `what_went_wrong`, `delivery_health`, `demand_by_place`, `unanswered_questions`,
`digest_weeks`, `digest_candidates`, `list_proposals`, `costs_summary`, `messages_summary`, `find_places`,
`contributor_load`, `search_records`, `get_record`, `list_sources`, `read_plugin`.

Where: Claude — Customize → Connectors (or the plugin's Connectors tab) → **Pando** → each tool →
**Allow**. Claude Code — allow them when first asked, "for this session" or "always".

If the daily source check will be scheduled, `record_source_check` too (it only records that a source was
read and how), and Gmail's reading tools. Keep on **Ask**: the `propose_*` tools, `propose_plugin_change`, and every tool
that decides (shared rule 3). Say in one line why: a change to Pando is the person's own click.

## 4. Schedule the briefs

Follow `/pando:setup-schedules` from its step 2: the daily source check at 7:00, the daily brief at 8:00
and the weekly review on Monday (the monthly review rides on the first Monday). Skip it if the person does not want them now.

## 5. Show it works

One real number from Pando: `parents_totals` `{"weeks": 2}` — "N parents joined Pando in the last
7 days (M the week before)". If Canva is connected, say Marketing can now design posts
(`/pando:content-ideas`) — create nothing here.

## 6. Hand over

A short summary: each connector ✅ / skipped, the read tools set to Allow (or not yet), the briefs
scheduled (or not), and one line: "Say **set up Pando** again any time something stops working."

## Never

- Never sign in for anyone, and never ask for a password, code or token.
- Never read mail, calendar events, designs or data beyond the one check per connector.
- Never create, change, propose or send anything in this skill.
- Never set a tool that proposes or decides to **Allow**, even if asked to "make everything automatic".

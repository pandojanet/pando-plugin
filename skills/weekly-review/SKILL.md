---
name: weekly-review
description: "Writes Pando's weekly review for the founder — last week's sign-ups and questions against the seven before, the topics Pando could not answer, how the Saturday digest did, cost per useful answer, and up to three experiments to decide — and on the first Monday of a month adds the monthly review; delivered as one page in Pando's look (the same page, updated each week). Use for \"the weekly review\", \"how was the week\", or when a scheduled task runs /pando:weekly-review."
---

# Weekly review

Rules: [../../shared/safety.md](../../shared/safety.md). Context and definitions (cost per useful answer,
what is not tracked): [../../shared/pando-context.md](../../shared/pando-context.md).

One page on last week (Monday–Sunday, Pasadena) that ends in decisions. Read tools only; at most fifteen
calls (a retry included), at most three at a time (a larger burst can time out); a tool that fails or times out is retried once, then named and skipped.

## Steps

Call these with exactly these arguments:

| # | Call | What to read from it |
| --- | --- | --- |
| 1 | `parents_totals` `{"weeks": 9}` | `joined_by_week` (sign-ups, each with `by_channel`); `by_channel`, `group_links`, `parent_links`; totals `phone_verified`, `contributors`, `digest_on`, `opted_out` |
| 2 | `questions_totals` `{"weeks": 9}` | `asked_by_week` — per week `asked`, `sent` (answered), `held`, `helped_yes`, `helped_no`; `held_by_reason` and `answered_from_public_only` are all-time totals, say so; `seed_tool_questions_by_category` |
| 3 | `impact_totals` `{"from": "<last Monday>", "to": "<last Sunday>"}` | `answered_yes`, `answered_no`, `awaiting`, `unasked` (never asked "did it help"), `sent` — last week's answers |
| 4 | `unanswered_questions` `{"days": 7, "limit": 30}` and `demand_by_place` `{}` | the questions' topics; where people and questions are |
| 5 | `digest_weeks` `{"week": "<last Saturday, YYYY-MM-DD>"}` | `totals` only: `groups`, `families_texted`, `items`, `item_sends`, `reminders_waiting`, `reminders_sent`, `loved`, `ok`, `didnt_go`; and any group whose `status` is not ready |
| 6 | `costs_summary` `{"from": "<last Monday>", "to": "<last Sunday>"}` | `sms.total`, `ai.total_usd`, `useful_answers`, `cost_per_useful_answer` |
| 7 | `records_totals` `{}` | `approved_by_freshness` (a missing key is 0), records waiting for review |
| 8 | `delivery_health` `{"days": 7}` and `what_went_wrong` `{"days": 7}` | a `null` rate means "no delivery reports yet" |
| 9 | `pando_overview` `{}` | `drop_off`: the sign-up steps |
| 10 | `list_sources` `{"role": "source"}` and `list_sources` `{"role": "partner"}` | every active source's `last_check` and `last_checked_at`; how many partners, and which were `added_at` last week |
| 11 | `contributor_load` `{"days": 7}` | requests by kind, contributors asked, replies, `reply_rate`, `passes`, `resting_now`, `ceiling_lowered_by_governor`, `opted_out_after_a_request` |

Rules:
- **The weeks.** The weekly lists end with the current week, which is not over: leave it out. "Last week"
  is the one before it, and its baseline is the average of the seven weeks before that.
- **The drop-off.** The step with the biggest fall from the step before; a step that shows 0 at the
  start ("Opened the link") is not tracked — skip it.
- Phones verified and contributors have totals only: give the totals, not a week.
- `what_went_wrong` counts the connector's own problems in its window; ignore `relay` in `delivery_health`.
- If `unanswered_questions` is empty, the demand gaps come from `seed_tool_questions_by_category` and
  `demand_by_place`, and say so.

## The review (strict template)

**Pando — week of {Monday date}**

1. **Growth.** Sign-ups, phones verified, contributors: last week, the 7-week average, the trend in one line.
   The sign-up step where most people stopped. Then **channels**: last week's sign-ups by channel (texted,
   a parent's link, a group's link, QR, website), and from `by_channel` the channel whose parents most often
   go on to ask by text — one line. A group by its label; a parent's own link only as a count. There is no
   campaign data: never guess which post or flyer worked.
2. **Questions and answers.** Asked, answered, held for a person, answered from public information only;
   "did it help" yes/no. One line on what changed.
3. **Demand gaps.** Group the unanswered questions into at most five topics (a topic, never a parent), each
   with a count and the area if `demand_by_place` shows one. For each, one line: what kind of source or
   partner would answer it. This is the playbook's demand loop. At most five lines.
4. **The digest.** From `totals`: families texted, items and how many times they went out, reminders sent,
   "loved" / ok / didn't go; groups that failed or waited for approval. Test editions are not in
   `digest_weeks`.
5. **Unit economics.** SMS + AI cost for the week and the **cost per useful answer** (definition in the
   shared context). A half "not configured" is said so.
6. **Records.** Approved records that went stale; records waiting for review.
7. **What went wrong this week.** Problems by severity, each with its owner (QuitCode for technical,
   Janet for content and approvals) and whether it is fixed.
8. **Sources and partners.** Every active source accounted for: how many read last week and how each went
   (ok, changed, failed, gone), and **missed** — not read at all last week, which counts as a failure.
   Name each that failed, went or was missed, with its next step (the Source checks workflow, or pausing
   it — the founder decides). Then how many partners are on the list and which were added last week.
   **Contributors:** requests last week by kind, how many were asked, the reply rate, PASSes, and who is
   resting now and why — a rising number at their ceiling or lowered by the governor is fatigue: say so.
   Signed partnerships, attribution,
   cohort retention and cash are not in Pando yet: say so.
9. **Not tracked yet.** The list in the shared context, said plainly.
10. **Experiments to decide.** At most three small, cheap experiments for next week, each tied to a number
   above: what to try, what would count as success, what it costs. Then, when the numbers say so, one
   thing to stop — the playbook's roadmap challenge. Janet decides; nothing starts here.

## On the first Monday of a month

Cowork schedules daily or weekly, not monthly. So when this review runs on the first Monday of a month
(the date is 1–7), finish it, then follow the `monthly-review` skill for the month that just ended and
put it below, under its own heading.

## Deliver it as a page in Pando's look

The template above is the content. Write it first; then deliver it as one designed page.

1. **Where.** If this session has the Artifact tools (`list_artifacts`, `get_artifact`, `publish_version`),
   keep ONE artifact per report and publish each new review as its next version:
   `list_artifacts` with query "Pando — Weekly review"; when one of yours is listed, `get_artifact` for its live version
   and `publish_version` with that `base_version` (and `shared_live` exactly as `get_artifact` reports it);
   when none is listed, create it with title "Pando — Weekly review" and icon "chart". The page always shows the latest
   review, with its date in the header.
2. **The page.** One self-contained HTML document: inline CSS, no external fonts, images or scripts.
   - Colours: warm paper #F7F6F0 background, deep moss #26331D text, green #587A4A, gold #D9A31C as the
     highlight; cards in white with a soft border. Font: a rounded system sans stack. Max width ~760px,
     comfortable on a phone.
   - Header: the Pando leaf mark drawn in inline SVG, "Pando — Weekly review", the week it covers (Monday–Sunday dates) and "Pasadena time".
     In the holiday season (Nov 25 – Jan 6) add a thin festive band to the header — string-light dots, a
     small pine sprig, gold sparkle, drawn in inline SVG/CSS — decoration only, never behind a number.
   - **Growth:** number tiles for sign-ups, questions asked and answered — last week, with the 7-week average beneath — and a small bar row of the last 8 complete weeks' sign-ups drawn in CSS from `joined_by_week`, each bar labelled with its exact count. Then one card per numbered section, in the template's order; **Demand gaps** as topic chips with their counts; **Experiments** as cards with Try · Success means · Cost. On the first Monday of a month the monthly review follows as its own section, under its own heading.
   - **What went wrong:** one card per problem with a severity pill (critical #B3263A, high amber, low
     grey) and rows Owner · Next step · By when · Cost · Founder's yes. Nothing went wrong: one green line.
   - **Needs you:** each item with its count, its age when it has one, and a link to its page
     (pando.is/admin/...).
   - **Decisions:** numbered yes/no questions in a highlighted card at the end.
   - Footer: "Read-only · numbers from Pando's tools at <time, Pasadena> · nothing was changed".
   - Every number on the page is the review's own number; no chart, total or trend the template does
     not have. Never a parent's name, phone or email, and no parent's words beyond what the template
     already quotes.
3. **The message.** In the chat — or with `SendUserMessage` in a scheduled run — the page link and the
   three lines that matter most: last week's sign-ups and questions against their averages, the biggest problem, and the first decision.
4. **No Artifact tools, or publishing fails:** give the full text review from the template, then one line
   saying the page could not be made and why. Never stop the review for it.

## Done when

Every section has numbers from the tools or says why not, and the review ends with at most three decisions. When the Artifact tools are there, the page is published and its link given.

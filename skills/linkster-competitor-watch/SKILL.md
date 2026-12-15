---
name: linkster-competitor-watch
description: Watches the customer's Linkster CRM (rolodex) for competitor activity - flags creators who start mentioning a competitor, and creators the brand is not working with who stopped mentioning a competitor they promoted regularly (exclusivity may have ended). Outputs email addresses and, after confirmation, puts the creators into a selection and updates their pipeline status. Use for "competitor alert", "who works with our competitors", "which creators are free again", "Konkurrenz-Check". Uses only the Linkster MCP.
summary: Shows which creators in your CRM have started mentioning a competitor, and which have stopped and may be free again.
---

# Linkster: Competitor watch

Two alerts for creators in the customer's own CRM, based on brand mentions in Linkster Discovery (Instagram, data for the last 12 months):

1. **Started:** a creator from the rolodex mentions a competitor for the first time (or again after a long break).
2. **Stopped:** a creator the brand is **not** working with mentioned a competitor regularly and has gone quiet. Often an exclusive contract has ended, so the creator may be free again.

A mention is a signal, not proof of a paid partnership: creators also tag brands they simply wear or use, and "stopped" can also mean a break. Say this once in every result.

## Credits (applies to every run)

The skill spends the customer's **Discovery credits** (separate balance, `get_account` → `discovery-credit-balance-lcu`), 1 credit per creator looked up by exact handle, 20 credits per page of a brand list.

- **No Discovery call before the cost check (Step 4) is done and the user said yes.** Two exceptions: one `discovery_search_brands` call per competitor in Step 1, and the first list page of way B in Step 4, which has its own question.
- If the estimate is higher than the remaining balance, say so and suggest fewer competitors or a narrower filter.
- During the run, check `get_account` after every 25 Discovery calls. If the spend is more than 50 % above the estimate, stop, show the results so far and ask before continuing.

## Step 1: Competitors (once, then reuse)

Ask for the competitor brands (proposal: 3 to 5). Resolve each name with `discovery_search_brands` and confirm the match (name, category, total mentions). If several brands match, show them and let the user choose; the catalog sometimes has the same brand twice under different names, in that case take both slugs.

## Step 2: Pre-filter in the CRM (optional, costs no Discovery credits)

Ask all at once, with proposals:
- **Pipeline status:** from `list_influencer_statuses`, grouped by stage. Proposal: all statuses including creators without a status, without the deactivation stage (e.g. Blacklisted).
- **Size, country / language:** proposal: the brand's main market; sizes the brand works with.
- **What counts as "working with us":** a cooperation in the last X months or a planned one. Proposal: 6 months.
- **Optional:** a selection as source (`list_selections`, `get_selection`), label, assignee.

All filters are optional. If the user wants no filter, that is fine; point out once that every creator checked costs Discovery credits (the exact estimate follows in the cost check).

## Step 3: Build the lists (general credits only)

1. `list_influencers` with the filters (`status_id`; `NONE` = no status), all pages. Keep creators with an Instagram username; collect handle, id, status and default contact email. Drop the "Linkster Testinfluencer".
2. `list_cooperations` with `from` = today minus X months and no `to`, all pages; ignore `canceled`. Mark every influencer id found as **working with us**.

## Step 4: Choose the cheapest way and check the cost

Per competitor there are two ways to find mentions. Pick the cheaper one per competitor:

- **A, per creator:** `discovery_brand_occurences_by_instagram_profile` with `brand_slug`, `username` = the creator's exact handle (no `LIKE(...)`, that costs 20 credits), `from` = 12 months ago, `include_timeline: true`. One call per creator; returns that creator's weekly timeline for the brand (or nothing). Cost: N calls × 1 credit, also without a result.
- **B, per brand list:** the same tool without `username`, with `location` = the countries of the candidates (all of them, also if no country filter was set) and `size` from the pre-filter, `include_timeline: false`, all pages; then match the handles against the CRM list and run A only for the matches. Ask before opening the first page (20 credits) and read the page count from it (`meta.pagination.pages`). Only 5 pages (100 creators) can be read: with more than 5 pages take A for this competitor. Every list page costs 20 credits, including this first one. Cost: pages × 20 + matches × 1. The matches are only known after the last page, so estimate with the maximum: 20 per page.

Rule of thumb: A is usually cheaper. With fewer than about 20 candidates always take A, without opening a list page. B only pays off if pages × 20 + matches is smaller than N.

For the **stopped** alert only creators who are **not working with us** count, so A runs only for them.

Show in a few lines: candidates (N, of which not working with us), competitors, the chosen way per competitor, estimated calls and credits, Discovery balance and the share of it. Ask "Start for about X credits?" and continue only after a yes. If the user wants it cheaper, suggest fewer competitors or a narrower filter (sizes, countries, statuses, with counts from `list_influencers` `meta.pagination.count`, general credits only).

## Step 5: Classify (from the weekly timeline)

Use `occurences-grouped-by-date` (days with a mention) rather than raw counts, because one story sequence produces several mentions on the same day.

- **Regular partner:** mentions in at least 3 different months within the last 12 months.
- **Started:** at least one mention in the last 8 weeks and none in the weeks before (within the 12 months of data). If there were mentions before but a break of at least 6 months: **started again**. With only one day of mentions, label it "single mention, possibly organic".
- **Stopped:** regular partner, **not working with us**, and silent for at least 8 weeks **and** at least 1.5 × the longest gap between mentions before. Silent for 6 weeks or more but below that: **watch** (list separately, no alert).
- Everything else (ongoing, sporadic single mentions) is not reported individually; give the count.

## Step 6: Output

Two tables, most relevant first.

**Started with a competitor**

| Creator | Handle | Competitor | First mention (week) | Days with mentions | Works with us? | Status | Email |

Put creators who **work with us** at the top and mark them clearly: the brand should know right away.

**Stopped with a competitor (not working with us)**

| Creator | Handle | Competitor | Mentions over the year (months) | Last mention | Silent for (weeks) | Status | Email |

Below: the "watch" list (short), counts for ongoing and sporadic, number of creators checked, Discovery credits used (balance before minus after). Note once: mentions are a signal, not proof; "stopped" can also be a break.

No email in the CRM: write "no email" and point to the CRM email check.

## Step 7: Selection and status (always ask both)

1. **Selection:** put the creators into a selection? Which ones (e.g. only "stopped", only with email)? New (`create_selection`, `source: influencer`, name proposal `Competitor watch <Month Year>`) or existing (`list_selections`, `add_selection_members`).
2. **Status:** change their pipeline status, e.g. to "Reach out"? Show the customer's statuses (`list_influencer_statuses`). Default: unchanged. Never change the status of creators in an activation stage without naming them explicitly.

Show what will happen and act only after a clear yes (`update_influencer` with `influencer_status_id`, one call per creator). Report the selection with its count and the number of status changes. Do not send emails in this skill.

## Scheduled run

Recommended: once a month (mentions change slowly; weekly runs cost four times as much). Uses the competitors and scope stored when scheduling (filters optional). When setting it up, show the estimated Discovery credits per run and get a yes; that yes covers the scheduled runs. Each run reports the credits used. Output the tables; no selection, no status change.

## Rules
- Only the Linkster MCP. Instagram only (TikTok is not covered by Discovery).
- Read-only except for the selection and the status change, both only after confirmation.
- Never spend Discovery credits without the cost check and a yes.
- Never present a mention as a confirmed paid partnership or a contract end.
- Reply in the language the user writes in.

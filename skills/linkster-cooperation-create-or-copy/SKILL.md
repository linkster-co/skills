---
name: linkster-cooperation-create-or-copy
description: Copies selected creators and their cooperations from one Linkster campaign into another (e.g. some of last month's creators into this month's campaign, same conditions, labels reset to open), or adds creators from a pipeline status, a selection, a list or usernames to a campaign as new cooperations. Use for "copy the June campaign to July", "same creators again next month", "add these influencers to campaign X", "Kampagne kopieren", "Influencer in Kampagne anlegen". Uses only the Linkster MCP.
summary: Copies creators and their cooperations from one campaign to another, or adds new creators to a campaign.
---

# Linkster: Create or copy cooperations

Two modes:

1. **Copy:** take cooperations of a source campaign and create them again in a target campaign with the same conditions. Usually only **some** of the creators are taken over, not the whole campaign.
2. **Add:** create cooperations for new creators in a campaign, usually from a **pipeline status** or a **selection**, or from a list / usernames the user gives.

In Linkster a creator joins a campaign through a cooperation, so both modes create cooperations with `create_cooperation`.

## Step 1: Source and target

**Copy mode**
- **Source campaign:** find it with `list_campaigns` (`campaign_type: cooperation`, `name` LIKE or `search`). Show name, dates, number of cooperations.
- **Target campaign:** existing (pick from `list_campaigns`) or new. For a new one, propose the name (e.g. next month's name in the source's naming style) and dates, and create it with `create_campaign` in the **same partner program** as the source (`partner_programm_id` from `get_campaign`). Pass `status: active` with start and end date right away, so creators can be added in the same run (a draft campaign does not accept them).
- **Only active campaigns accept new creators.** If the target is a draft or not yet active, say so; activate it only after a yes, with `update_campaign` (`status: active`, needs start date plus end date or continuous). Expired or stopped campaigns cannot take new cooperations; suggest a new campaign instead.

**Add mode**
- **Creators**, ask where they come from:
  - **Pipeline status** (often): show the statuses from `list_influencer_statuses`, then `list_influencers` with `status_id` (all pages).
  - **Selection** (often): `list_selections` (source `influencer`), then `get_selection` (all pages).
  - **List or usernames:** pasted, uploaded (e.g. CSV/Excel) or typed. Resolve each with `list_influencers` `search` (handle or name); if several or none match, ask.
  Show the resulting creators and let the user remove some before going on. Creators not in the CRM are not created by this skill; name them.
- **Target campaign:** as above.

## Step 2: What to copy (ask once, with proposals)

Load the source cooperations with `list_cooperations` (`campaign_id`, all pages) and, if needed, `get_cooperation` for the briefing.

- **Which creators (ask once):** show the source cooperations as a numbered list (creator, content type, date, commission, status; `canceled` left out) and ask which to take over, e.g. "1, 3, 5–7", "all with status done" or "all". Do not assume the whole campaign.
- **Dates:** ask whether exact dates already exist. If yes, use them. If not, propose and let the user change freely, e.g. same day of the month in the target period (14 June → 14 July; if the day does not exist, the last day of the month), one date for all, or spread evenly over the period. A date is required for every cooperation, so a proposed date is a placeholder the team can move later. Dates must lie within the target campaign's period; if not, say which ones and ask.
- **Kept as in the source:** creator, content type (`cooperation_type`), cash and non-cash commission with descriptions, performance commission (`commission_dynamic_factor` and `_type`), assignee, briefing (or the target campaign's briefing if the user prefers), reference and custom attributes only if the user wants them.
- **Status:** always `created` in the target (the work starts fresh).
- **Labels: always reset to the start value.** For every scoped label group on the source cooperation (e.g. "00 Briefing", "Contract"), set that group's `open` label from `list_labels`, whatever the source value was (sent, accepted, done …). Groups without an `open` value get no label. Unscoped labels (e.g. "REMINDER") are not copied.
- **Links and voucher codes are not copied** (codes must be unique and belong to the new period). On request: one new tracking link per cooperation with the same destination URL as in the source (`link_url`), and/or a new code from a pattern the user gives (`voucher_code_code`, gap variables like `%influencer_name%` are allowed, end date proposal: end of the campaign). Otherwise point to the links & codes skill.

In **add mode** ask instead for: content type, date(s) (same rules as above: exact or proposed), commissions, assignee (proposal: the assignee stored on the creator in the CRM, otherwise none), briefing, optional link/code. If the user only picks the creators, propose defaults for everything else (e.g. Instagram Story, dates spread over the period, no commission, CRM assignee, no link/code) in the preview instead of asking each point. **Labels:** the `open` value of every label group used in the target campaign's existing cooperations; if the campaign has none yet, of every group that has an `open` value in `list_labels` (show them once).

## Optional: reminder stories

Some customers book a second, shorter story as a reminder. Ask once whether reminders are wanted (in copy mode: also when a source cooperation carries the reminder label).

- **Setup in the customer's account:** a label for reminders (find it with `list_labels`, e.g. "REMINDER") and a custom attribute of type date on cooperations for the reminder date (`list_custom_attributes`, target `cooperation`, e.g. "Reminder date"). If the label is missing, say so and continue without it.
- **If the date attribute is missing, recommend having Linkster create it** (request via Linkster support): it stores the reminder date in the main posting, and the briefing can then refer to it through a variable, so the creator sees the reminder date directly in the briefing. Until it exists, the skill creates the reminder cooperation only and names the reminder dates in the report.
- **Date:** fixed per creator, or an offset from the main story (proposal: +7 days), within the campaign period.
- **Reminder cooperation:** `create_cooperation` with the same creator, content type and assignee as the main story, status `created`, no commission, and **only the reminder label** (no scoped start labels).
- **Main story:** `update_cooperation` on the main cooperation with `custom_attributes` = {date attribute slug: reminder date}.
- In copy mode, a source cooperation with the reminder label is copied as a reminder (only the reminder label) and its date is written into the date attribute of the copied main story of the same creator.
- Show reminders as their own rows in the preview.

## Step 3: Check for duplicates

`list_cooperations` with `campaign_id` = target (all pages). Skip any planned cooperation where the same creator already has a cooperation of the same type on the same date, and list it as "already there".

## Step 4: Preview and confirm

Show one table: creator, content type, date (source → target), commission, labels, link/code yes/no. Below: number to create, number skipped (and why). Create nothing before a clear yes.

## Step 5: Create

One `create_cooperation` per row (commissions in cents); for reminders, the reminder cooperation first, then `update_cooperation` on the main story. Writes are not idempotent: if a call fails or times out, check with `list_cooperations` (target, creator) before retrying, then continue with the next row.

## Step 6: Report

- created: N, with creator, type and date,
- skipped: N (already there, outside the period, creator not found),
- errors, if any,
- next steps: briefings or emails are not sent by this skill; point to the cooperation status check or the bulk mailing in Linkster.

## Rules
- Only the Linkster MCP.
- Writes only after confirmation: new campaign, activating a campaign, cooperations.
- Never change or delete the source campaign or its cooperations.
- Never send emails or fire activities in this skill.
- Reply in the language the user writes in.

---
name: linkster-rolodex-hotlist
description: Builds a hotlist of creators from the customer's Linkster CRM (rolodex) who have developed well over the last months - follower growth, rising engagement, more recurring brand partnerships - optionally only creators the brand has not worked with recently. Outputs email addresses and, on request, puts the creators into a selection and updates their pipeline status. Use for "hotlist", "who in our rolodex is growing", "which creators should we reactivate", "rising creators in our CRM". Uses only the Linkster MCP.
summary: Finds creators in your CRM who are on the rise: more followers, higher engagement and more recurring brand partnerships.
---

# Linkster: Rolodex hotlist

Finds creators in the customer's own CRM who are on the rise, so the brand can (re)approach them. Three signals, all from Linkster Discovery, comparing the **recent window** (default: last 6 months) with the **previous window** (the 6 months before):

1. **Follower growth**
2. **Engagement** (only weeks with posts or reels)
3. **Recurring brand partnerships** (brands mentioned at least 3 times in a window)

Clicks and ROAS are deliberately not used: Linkster only has a current snapshot for them, no history.

## Credits (applies to every run)

The skill spends the customer's **Discovery credits** (separate balance, `get_account` → `discovery-credit-balance-lcu`). Each creator costs **3 Discovery calls at 5 credits each, so 15 credits**.

- **No Discovery call before the cost check (Step 3) is done and the user said yes.**
- **Never shorten the list silently.**
- During the run, check `get_account` after every 25 creators. If the spend is more than 50 % above the estimate, stop, show what was spent and the results so far, and ask before continuing.

## Step 1: Pre-filter in the CRM (optional, costs no Discovery credits)

Ask all of these at once, with proposals. The goal is a short, relevant list before any Discovery call.

- **Pipeline status:** load with `list_influencer_statuses`, show grouped by stage. Proposal: all statuses including creators without a status, **without the deactivation stage** (e.g. Blacklisted, Declined).
- **Only creators without a recent cooperation?** Proposal: yes, 6 months (the hotlist is about creators to (re)activate).
- **Size:** nano / micro / macro / mega. No proposal; ask which sizes are relevant for the brand.
- **Country / language:** proposal: the brand's main market(s).
- **Existing selection as source** (optional): e.g. "Food creators", via `list_selections` (source `influencer`) and `get_selection`.
- **Further optional filters:** label, assignee, minimum followers.
- **Windows:** last 6 months vs. the 6 months before (Discovery data only goes back one year).

All filters are optional. If the user wants no filter, that is fine; point out once that every creator checked costs Discovery credits, so a large rolodex without filters uses a lot of them (the exact estimate follows in the cost check).

## Step 2: Build and count the candidate list (general credits only)

1. `list_influencers` with the agreed filters (`status_id` for the chosen statuses; `NONE` covers creators without a status); page through all pages. If a selection is the source, take its member ids and drop members outside the chosen statuses. The response includes the default contact person with emails, so no extra call per creator is needed.
2. Keep only creators with an **Instagram username**. List the others (YouTube/TikTok only) at the end as "not checked".
3. Always drop the "Linkster Testinfluencer" and obvious test or agency placeholders.
4. **Recent cooperation filter (if chosen):** `list_cooperations` with `from` = today minus the period and no `to` (so planned future cooperations count too), all pages. Ignore cooperations with status `canceled`. Remove every influencer id that appears.

## Step 3: Cost check (always, before any Discovery call)

Call `get_account` and show in two lines:
- **Candidates after the pre-filter:** N creators
- **Estimated cost:** N × 15 = X Discovery credits (of balance Y, = Z %)

Ask "Start with N creators for about X credits?" and continue only after a yes. If the user wants it cheaper, or the estimate is higher than the balance, show how the candidates split by size and by country (counts from `list_influencers` `meta.pagination.count` with the extra filter, general credits only) and suggest a narrower cut, e.g. "only micro in DE: 64 creators = 960 credits". These counts come before the cooperation filter and the Instagram check, so say "up to".

## Step 4: Collect the signals (Discovery credits)

For each candidate:

1. `discovery_profile_week_statistics` with `username` and `from` = start of the previous window. If the profile is not in the Discovery catalog or returns no data, mark "no data" and skip it.
2. `discovery_profile_occurences_by_brands` with `username`, `include_timeline: false`, once with `from`/`to` = previous window and once = recent window (first page is enough; it is sorted by mention count).

Compute:

- **Follower growth (recent window):** first and last week of the window that have an `avg-follower-count` → change in percent and in absolute followers. Do the same for the previous window to see if growth is accelerating.
- **Engagement:** median of `avg-engagement-rate` (already in percent, e.g. 1.25 = 1.25 %) over weeks where `posts-count + reels-count > 0` and the value is above 0. Weeks without posts show 0.0 and must be ignored. Needs at least 6 such weeks per window, otherwise "too few posts".
- **Recurring brands:** number of brands with `occurences-count >= 3` in each window. Keep the names of the top 3 recurring brands of the recent window.

## Step 5: Decide who is hot

A creator gets a ✅ for each signal:

- **Followers:** growth in the recent window ≥ +5 %, or at least 3 percentage points faster than in the previous window and positive.
- **Engagement:** recent median ≥ previous median × 1.2.
- **Recurring brands:** recent count ≥ previous count + 2 and at least 3 in the recent window.

The hotlist contains every creator with at least one ✅, sorted by number of ✅, then by follower growth. Creators with a clear decline (followers shrinking and engagement down by more than 20 %) are not listed individually; just give their number.

Caveats to state once under the table:
- Brand mentions include organic mentions (e.g. dm, Rossmann, Vinted) and the catalog sometimes lists one brand twice. The recurring-brands signal is an indication, which is why the top brands are shown.
- Engagement weeks fluctuate a lot; the median of many weeks is used for that reason.

## Step 6: Output

One table, hottest first:

| Creator | Handle | Followers now | Followers Δ recent window | ER previous → recent | Recurring brands previous → recent (top 3) | Signals | Email | Last cooperation |

- Email: from the default contact person. If none, write "no email" and point to the CRM email check.
- Last cooperation: only if known from Step 2, otherwise leave empty.

Below: number checked, number hot, number declining, number without Discovery data, number not checked (no Instagram), Discovery credits used (balance before minus balance after, from `get_account`).

## Step 7: Selection and status (always ask both)

After the table, ask two questions together:

1. **Selection:** Should the hot creators go into a selection? All, or only some (e.g. only those with 2+ signals or with email)? New selection or an existing one?
   - New: `create_selection` with `source: influencer`, name proposal `Hotlist <Month Year>`, and the influencer ids.
   - Existing: find it with `list_selections`, then `add_selection_members`.
2. **Status:** Should their pipeline status change, e.g. to "Reach out", so the team sees them in the pipeline? Show the customer's statuses from `list_influencer_statuses` (the names differ per customer). Default: leave the status unchanged. Never change the status of creators in an activation stage (e.g. in negotiation, contract signed) without naming them explicitly in the question.
   - Change with `update_influencer` (`id`, `influencer_status_id`), one call per creator.

Show what will happen (selection name, number of creators, new status) and act only after a clear yes. Afterwards name the selection with its count and the number of status changes; report failed calls. Do not send emails in this skill; for outreach the customer can use the selection in Linkster's bulk mailing or the segment outreach skill.

**Scheduled run (nobody in the chat):** use the scope stored when scheduling (filters optional). When setting it up, show the estimated Discovery credits per run and get a yes; that yes covers the scheduled runs. Each run reports the credits used. Output the hotlist, create no selection and change no status.

## Rules
- Only the Linkster MCP.
- Read-only except for the selection and the status change, both only after confirmation.
- Never spend Discovery credits without the cost check and a yes.
- Never invent a value: missing data is shown as "no data" or "too few posts".
- Reply in the language the user writes in.

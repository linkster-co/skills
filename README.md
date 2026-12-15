# Linkster skills

Ready-made workflows for Linkster. Ask your AI assistant for a posting check or a monthly cooperation review, and it works through the steps in your Linkster account for you. The same skills work in Claude, Claude Code, Codex and ChatGPT.

## Before you start

The skills read and change your data in Linkster, so your AI app needs to be connected to Linkster first.

1. AI connections must be enabled for your company in Linkster. Your Linkster contact can switch them on.
2. Connect Linkster to your AI app: add a custom connector (some apps call it a custom MCP server) and enter the address `https://serv.linkster.co/mcp/rpc`.
3. The first time you use it, sign in to Linkster and choose what the assistant may do: **read only** to look things up, or **read and write** to also create and change things for you.
4. You can disconnect at any time in your Linkster settings.

## Skills

| Skill | What it does |
|---|---|
| [linkster-affiliate-lookup](skills/linkster-affiliate-lookup/) | Shows which program and promotion a creator is in, with their codes and links, or who is in a promotion. |
| [linkster-affiliate-segment-update](skills/linkster-affiliate-segment-update/) | Tags your affiliates as Top 10% Earner or Inactive each month, so you can filter and email each segment in Linkster. |
| [linkster-competitor-watch](skills/linkster-competitor-watch/) | Shows which creators in your CRM have started mentioning a competitor, and which have stopped and may be free again. |
| [linkster-content-radar](skills/linkster-content-radar/) | Counts how many stories, posts and reels in a campaign picked up a topic, and how many creators posted them. |
| [linkster-cooperation-create-or-copy](skills/linkster-cooperation-create-or-copy/) | Copies creators and their cooperations from one campaign to another, or adds new creators to a campaign. |
| [linkster-cooperation-review](skills/linkster-cooperation-review/) | Shows which paid cooperations paid off last month and recommends per creator: renew, renegotiate or end. |
| [linkster-cooperation-status-check](skills/linkster-cooperation-status-check/) | Lists per campaign which briefings are due, which content is waiting for approval and where you can request insights. |
| [linkster-crm-email-check](skills/linkster-crm-email-check/) | Finds creators in your CRM without an email address, looks the email up and adds it after your OK. |
| [linkster-inactive-affiliates](skills/linkster-inactive-affiliates/) | Finds affiliates who have not posted or sold anything and, after your OK, sends them an activation email. |
| [linkster-insights-views-entry](skills/linkster-insights-views-entry/) | Reads the views from the insight screenshots your creators uploaded and enters them in their cooperations. |
| [linkster-posting-check](skills/linkster-posting-check/) | Shows which agreed postings have not appeared on Instagram yet and, after your OK, sends the creators a reminder. |
| [linkster-rolodex-hotlist](skills/linkster-rolodex-hotlist/) | Finds creators in your CRM who are on the rise: more followers, higher engagement and more recurring brand partnerships. |
| [linkster-voucher-code-export](skills/linkster-voucher-code-export/) | Exports your active voucher codes as an Excel file for Shopify or another shop, and points out codes that need fixing. |
| [linkster-watchlist-outreach](skills/linkster-watchlist-outreach/) | Moves the creators of a Discovery watchlist into your CRM and, after your OK, sends them your outreach email. |

## Download

Open the [Releases](../../releases) page and download `linkster-skills-v<version>.zip`. It holds every skill in a `skills/` folder, one subfolder per skill, and can be uploaded to Claude or ChatGPT as a custom plugin.

## License

Apache License 2.0. Linkster and the Linkster logo are trademarks of Linkster GmbH. The license does not grant rights to use them.

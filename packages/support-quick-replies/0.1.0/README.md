# Customer Support Quick Replies

20 plain-text customer support reply templates covering ticket triage, troubleshooting, billing, and escalations for Front, Zendesk, Intercom, Help Scout, Jira Service Management, Gmail, Outlook, and Slack Connect.

Every trigger starts with `:sup-` so it will not collide with ordinary words or slash commands, and uses `[bracketed blanks]` with no shell scripts or external commands.

## Triggers

| Trigger | Reply | When to use |
| --- | --- | --- |
| `:sup-received` | Acknowledge a new ticket | First response in Front, Zendesk, Intercom, or JSM |
| `:sup-details` | Request repro steps and error text | When a ticket lacks steps or context |
| `:sup-update` | Share an active progress update | While an investigation is still open |
| `:sup-resolved` | Confirm a fix and ask for verification | After shipping or applying a fix |
| `:sup-closecheck` | Gentle bump before auto-closing | No reply for 3 to 5 days |
| `:sup-docguide` | Share relevant help article and steps | Standard setup or how-to question |
| `:sup-cachechk` | Clear cache and test in a private window | Stale session or UI rendering glitch |
| `:sup-ssohelp` | Sign-in or SSO troubleshooting | Login, magic link, or SAML issue |
| `:sup-workaround` | Known bug with temporary workaround | Confirmed defect while engineering works on a fix |
| `:sup-featurereq` | Log a feature request honestly | Customer asks for a capability not built yet |
| `:sup-refundok` | Confirm refund issued | After processing a refund in Stripe |
| `:sup-invcopy` | Send invoice, receipt, or VAT update link | Customer needs PDF invoice or tax details |
| `:sup-payretry` | Failed card payment retry | Renewal charge declined |
| `:sup-planchg` | Seat or plan change confirmation | Upgrade, downgrade, or renewal cycle switch |
| `:sup-cancelok` | Cancellation confirmed cleanly | Customer requests cancellation |
| `:sup-handoff` | Warm handoff to specialist or Tier 2 | Transferring a conversation in Front, Zendesk, or JSM |
| `:sup-escalate` | Internal bug escalation note for engineering | Internal note in Jira, Linear, Front, or Slack |
| `:sup-incident` | Active outage or incident acknowledgment | Service degradation or incident response |
| `:sup-secpack` | Security, DPA, and privacy packet | Enterprise or IT security review request |
| `:sup-slahours` | After-hours or SLA expectation reply | Setting clear response hours or holiday coverage |

## License & Source

Released under CC BY 4.0 from [founden-bot/team-snippet-packs](https://github.com/founden-bot/team-snippet-packs) (maintained by [Slashtype](https://slashtype.co/support-reply-snippets?utm_source=espanso-hub&utm_medium=package&utm_campaign=support-replies)).

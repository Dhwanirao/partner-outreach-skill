# Partner Outreach Skill

A Claude skill that helps a partner manager build relationships with key
contacts at a partner organization: map who matters, send a first email that
names relevant customer accounts and ties your work to their KPI, follow up
with value.

**Who it's for:** partner managers and partnerships leaders at system integrators, services firms or consulting companies who work with cloud, data platform, and Frontier AI partners.

## Install
**Option A: git clone (simplest)**
```bash
git clone https://github.com/Dhwanirao/partner-outreach-skill ~/.claude/skills/partner-outreach-skill
```

**Option B: download ZIP**
1. Click the green **Code** button on this page, then **Download ZIP**, and unzip it.
2. Rename the unzipped folder to `partner-outreach-skill` and move it into your
   Claude skills folder (for Claude Code: `~/.claude/skills/`).

Then start a new Claude session and say: "Map the key contacts at
[partner] and draft outreach."

## What it does
1. **Map** the contacts by tier: executive sponsor, partner sales, field rep, technical.
2. **First outreach** naming three mutual or same-vertical customers, the services work done, and the partner's KPI, ending with an ask to discuss upsell or joint net-new opportunities.
3. **Follow up** with a 3-touch sequence (day 5, 12, 25) that adds value each time. It is drafted together with the first email, so you get all four emails in one pass.
4. Keep a contact log.

## What's inside
- `SKILL.md`: when Claude uses it, and the steps it follows.

No contact data or customer names are included. You supply your own.

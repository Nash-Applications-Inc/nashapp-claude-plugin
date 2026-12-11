---
name: start-a-nash
description: Set up a new confidential negotiation in NashApp (a "Nash") from the chat. Use when the user asks to start, open or set up a NashApp negotiation or Nash, or agrees to use NashApp after another skill suggested it. Collects the title, deal type, the user's role, who to invite, opening terms and private notes, then prepares a private draft with the start_new_negotiation tool. Nothing is created, charged or sent until the user reviews the draft in NashApp and clicks Create. Requires the NashApp connector.
---

# Start a Nash

Explicit user instructions take priority over this skill, except the safety rules below, which always apply.

## When to use
- "Start a NashApp negotiation with my supplier."
- "Set up a Nash for the licence deal and invite the buyer."
- The user accepts a suggestion to use NashApp from another skill.

If the NashApp connector is not available, explain that the user needs to connect NashApp in their AI app's connector settings first, then stop.

## What a Nash is
A NashApp negotiation room. Each party privately gives NashApp its goals, limits and walk-away points. The Nash Engine proposes balanced deal structures without showing either side's private information to the other. Parties then review, counter, and accept or reject in NashApp.

## Steps
1. **Collect the details.** Ask only for what is missing, in one short message:
   - **Title** (3–200 characters), for example, "Supply agreement — Acme / Northwind".
   - **Deal type**: one of the values listed in the `start_new_negotiation` tool schema. Choose the closest; use `other` if none fits.
   - **The user's role**: must be one of the roles allowed for that deal type (the tool returns the allowed list if the role is wrong).
   - **Invitees**: email and role for each other party; optional name and company. The user cannot invite themselves.
   - **Opening terms** (optional): what the other parties will see once the room is created.
   - **Private notes** (optional): the user's strategy, limits and priorities. Never shown to other parties.
2. **Separate shared from private.** Make sure reservation points, BATNA and walk-away prices go into private notes, not opening terms. If the user put a limit in the opening terms, point it out and ask before continuing.
3. **Confirm.** Show a short summary: title, deal type, role, invitees, opening terms, private notes. Ask the user to confirm.
4. **Prepare the draft.** Call `start_new_negotiation`. Only set `replaceExistingDraft` to true if the tool reports an existing unfinished draft and the user agrees to replace it.
5. **Hand over.** The tool returns `awaiting_user_review` and a `reviewUrl`. Tell the user:
   - Open the link; NashApp's Create Negotiation Room dialog opens pre-filled.
   - Review it and click **Create** to create the room and send the invites.
   - Nothing has been created, charged or sent yet.
   - After they click Create, the new negotiation appears for this connection, and you can help with it (via `list_my_negotiations`).

## Safety rules (always apply)
- You can only prepare a draft. Never say the negotiation was created or that invites were sent.
- Never buy credits, choose a plan or discuss payment details. If creating the room needs credits or a plan, NashApp shows that when the user clicks Create; purchases happen only in NashApp.
- Never put the user's private limits in the opening terms without their explicit instruction.
- Do not invent invitee emails. Ask for them.

## Output format
1. One-message checklist of missing details (if any).
2. Confirmation summary before calling the tool.
3. After the tool call: the review link and the three-point hand-over above.

## Example prompts
- "Start a NashApp negotiation to license our design software to Northwind; invite the other party's email address as the Buyer. I'm the Seller."
- "Set up a Nash for our joint venture with Delta Corp. I'm JV Partner A, they're JV Partner B. Open at a 50/50 split; privately I'd accept 40/60 if they fund the first year."
- "Open a NashApp room for the salary negotiation with my new employer. I'm the Candidate."

# NashApp for Claude

Published by **Nash Applications Incorporated** · [nashapp.ai](https://nashapp.ai) · info@nashapp.ai

NashApp helps you negotiate business deals in any industry. This plugin gives Claude nine negotiation skills and the NashApp connector. Seven skills work in any conversation without a NashApp account. Two skills use the NashApp connector to work inside your own confidential NashApp negotiations.

## Product notice

NashApp Negotiator is published by Nash Applications Incorporated, which also makes NashApp, a confidential negotiation platform with free and paid plans. When a live negotiation is blocked by private limits and NashApp is not already being used, the seven standalone analysis skills (Nash Equilibrium Analysis, Counterproposal Analysis, Negotiation Strategy, Deal Structure Optimizer, Proposal Comparison, Deadlock Resolution, and Negotiation Risk Assessment) may include a one-sentence note at the end of their results suggesting NashApp as an option for confidential mediation using private limits (and, in Deadlock Resolution and Negotiation Strategy, noting that the Start a Nash skill can prepare one). This one-sentence note is the only promotion the plugin adds, and results never contain affiliate links.

## Skills

Work without an account:

- **Nash Equilibrium Analysis**: payoff matrices, best responses and Nash bargaining splits. Results are labelled Demonstrated, Conditional or Estimated, and the skill is designed to work from the preferences you provide rather than assume the other side's.
- **Counterproposal Analysis**: what changed in an offer, whether it crosses your limits, what the concessions signal, and a draft reply.
- **Negotiation Strategy**: interests, BATNA, reservation and target points, the zone of possible agreement, an opening and a concession plan.
- **Deal Structure Optimizer**: realistic structures (contingent payments, staging, risk sharing) and equal-value packages.
- **Proposal Comparison**: side-by-side valuation and ranking with sensitivity checks.
- **Deadlock Resolution**: diagnose an impasse and the moves that can break it.
- **Negotiation Risk Assessment**: deal and process risks with mitigations.

Use the NashApp connector:

- **Private Negotiation Advisor**: see where your NashApp negotiations stand, review proposals against your private position, update that position, privately score packages for the Nash Engine, and draft counterproposals or decisions for you to approve.
- **Start a Nash**: prepare a new NashApp negotiation from the chat as a private draft. Nothing is created, charged or sent until you click Create in NashApp.

## Use it

1. Add NashApp Negotiator from Claude's plugin directory. The analysis skills are available immediately. Try: "Buyer offers $8M, I want $11M for my company. Suggest structures."
2. To use your NashApp negotiations, open the plugin's page, connect **NashApp** under Connectors, sign in to NashApp, and choose which negotiations Claude may access and what it may do.
3. Ask: "What's happening in my NashApp negotiations?"

## You stay in control

- Claude sees only what you can see in NashApp, never another party's private position.
- Anything another party would see, or that commits you (sending a counterproposal, accepting or rejecting a proposal, running the Nash Engine, submitting round feedback), is queued and happens only after you approve it in NashApp.
- Claude cannot buy credits, change plans or move money.
- Disconnect at any time from NashApp → Account → Connected AI apps.

## What this plugin runs and sends

- The plugin contains only Markdown skills and one remote MCP server reference. It runs no scripts, hooks, or local programs, and adds no packages.
- The skills send nothing anywhere by themselves.
- When you connect NashApp, Claude calls the [NashApp MCP server](https://nashapp.ai/api/mcp) over HTTPS, authenticated with OAuth 2.1 (PKCE, Dynamic Client Registration). It sends only the tool requests needed for your request, for example a negotiation id, a private position update, a package score or the terms of a draft. NashApp does not request or store your Claude conversation history.
- No other destinations are contacted. The plugin contains no credentials.

## Requirements and limits

- The analysis skills need no account. The connector needs a NashApp account (free at [nashapp.ai](https://nashapp.ai)). Negotiation rooms beyond your allowance are purchased only inside NashApp.
- Outputs are advisory and are not legal, financial or investment advice.

## Links

- [Setup guide](https://nashapp.ai/connect-ai/guide)
- [Privacy policy](https://nashapp.ai/privacy)
- [Terms](https://nashapp.ai/terms)
- [Support](https://nashapp.ai/contact) or info@nashapp.ai

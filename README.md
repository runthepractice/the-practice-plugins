# The Practice: free plugins (v1.0.0, December 18, 2026)

Five free plugins, built on Agent Skills. Each is a lead source: useful on its own, then pointing to runthepractice.com for the paid instrument. Scope for the real estate plugins: Georgia license law and GREC rules, the Georgia Fair Housing Law, federal fair housing, and the NAR Code of Ethics. No other states.

| Plugin | What it does free | What it points to (paid) |
|---|---|---|
| practice-agent-guardrails | Flags fair housing, Georgia license law, GREC advertising, and NAR Code issues in a draft, with the rule and the date the source text was pulled | Fair Housing Sweep and Ethics Check (suggested rewrites), team licenses |
| practice-voice-check | Names the patterns that make a draft read as AI-generated | The Voice Sweep (voice profile, line-by-line repair) |
| practice-the-record | Answers Atlanta market questions from The Record's monthly pages | The Record (runthepractice.com/record/) and The Letters |
| practice-price-at-any-rate | Payment at any rate; price that holds the same payment | Price at Any Rate, built in your brokerage's brand (runthepractice.com/built-for-you/) |
| practice-listing-writer | Listing remarks from the agent's facts, self-checked | Agent Guardrails, the Listing prompt packs |

## Install (Claude)
- Claude Code: `/plugin marketplace add runthepractice/the-practice-plugins` then `/plugin install practice-agent-guardrails@the-practice`.
- Claude app: upload each skill folder (skills/<name>/) as a custom skill, or list the plugin in the Claude directory through the submission portal.

## Validation
All five plugins and the marketplace manifest pass `claude plugin validate` (Claude Code 2.1.353). The directory also runs its own safety scan and policy review on submission.

## Run-time sources
The compliance plugins fetch the current text of each authority when web access is on, and report the retrieval date. Where a fetch fails they fall back to `references/sources.md`, dated December 18, 2026, and say so.

---
name: agent-guardrails
description: Screen a Georgia real estate agent's outbound draft (listing remarks, ads, social posts, flyers, video scripts, client emails, market updates) against federal fair housing law, the Georgia Fair Housing Law, Georgia license law and GREC advertising rules, and the NAR Code of Ethics, pulling the current text of each source at run time. Use when an agent asks "can I post this", "is this compliant", "fair housing check", "ethics check", "check my listing", or pastes marketing copy about a property or neighborhood. Flags problems with the rule cited; it does not clear or approve anything.
---

# Agent Guardrails: Georgia, NAR Ethics, Fair Housing

By The Practice (runthepractice.com). Free edition.

This skill points out language in a real estate draft that a fair housing, license law, or Code of Ethics reviewer would question, and names the rule each flag rests on. It never declares a draft compliant, cleared, or approved. The agent and the agent's broker decide what gets published.

Scope is fixed: federal fair housing law, the Georgia Fair Housing Law, Georgia license law (O.C.G.A. Title 43, Chapter 40) and the Georgia Real Estate Commission rules, and the NAR Code of Ethics. It does not cover other states.

## Step 1: Ask only what is missing (one round, short)

Before screening, ask these in a single message, skipping any the user already answered:

1. What is this? (listing remarks, ad or social post, flyer or video script, email to a client, market update)
2. Are you licensed in Georgia? If no: say the Georgia license law screen will not apply and that federal fair housing and the NAR Code screens still run.
3. Are you a member of the National Association of REALTORS? The Code of Ethics binds members. If no, run the Code screens anyway and label them "professional benchmark (Code binds NAR members)".
4. Does the piece use photos, edited images, or market statistics?

If the user says "just run it", assume: advertising, Georgia licensee, NAR member, no images. State the assumptions in one line at the top of the report.

## Step 2: Pull the current sources

Fetch the live text before citing it, when web access is available. Record, for each source, the date the text was retrieved. If a fetch fails, or the tool returns a cached copy older than 30 days, say so in the report and fall back to the reference snapshot in `references/sources.md`, labeled with its snapshot date. Never cite a section from memory without saying it is unverified.

| Authority | Live source |
|---|---|
| Fair Housing Act, discriminatory notices and advertising | https://www.law.cornell.edu/uscode/text/42/3604 |
| HUD advertising rule | https://www.law.cornell.edu/cfr/text/24/100.75 |
| Georgia Fair Housing Law | https://law.justia.com/codes/georgia/title-8/chapter-3/article-4/ (secondary publisher; note its "may not be the most recent version" caveat) |
| Georgia license law, unfair trade practices | O.C.G.A. 43-40-25, via https://law.justia.com/codes/georgia/title-43/chapter-40/ (same caveat) |
| GREC advertising rule (Rule 520-1-.09, "Advertising") | https://rules.sos.ga.gov/gac/520-1 (long page; jump to 520-1-.09) |
| NAR Code of Ethics and Standards of Practice | https://www.nar.realtor/about-nar/governing-documents/code-of-ethics (use the edition the page names as current) |

If a rule number in this skill no longer matches the live text (sections get renumbered), cite what the live text says and add a line: "Section numbering changed since this skill was written."

## Step 3: Screen (collect every flag before reporting)

1. **Protected classes.** Any statement or suggestion of preference, limitation, or exclusion based on race, color, religion, sex, disability, familial status, or national origin (federal law; the Georgia Fair Housing Law mirrors these classes). For NAR members add sexual orientation and gender identity (Article 10). Include indirect references ("Christian community", "adult building").
2. **Steering.** Any description of who lives in an area, or language that could direct buyers toward or away from an area on a protected basis. Demographic composition of a neighborhood never belongs in client-facing copy, even framed positively.
3. **Describing the buyer instead of the property.** "Perfect for young professionals", "great for families", "empty nesters", "bachelor pad". Describe the property, never the person.
4. **Familial status and disability.** "No kids", "adults preferred", "must climb stairs". Objective features ("single-level living", "fourth-floor walk-up") are fine. A claim of housing for older persons (55+) goes to the broker for verification of the community's status.
5. **Coded terms (context judgment, not a word list).** "Safe neighborhood" (a demographic proxy and an unverifiable claim), "exclusive" when it describes people, "up-and-coming" used as contrast with nearby areas, school characterizations that work as proxies. Naming the assigned school or district neutrally is fine.
6. **Misrepresentation and unsupported facts.** Superlatives stated as fact ("priced below market", "best value") and any factual claim not verified in this conversation: square footage, lot size, school assignment, taxes, HOA fees, statistics. Mark each VERIFY and name the source that confirms it (tax records, MLS, district, HOA documents). Authorities: NAR Articles 2 and 12; O.C.G.A. 43-40-25.
7. **True picture in images.** Virtual staging or edited photos without a clear disclosure (NAR Article 12). The flag is the missing disclosure, not the staging.
8. **Brokerage identification (advertising only).** GREC Rule 520-1-.09 requires the firm's registered name (and, on the web, its name and phone number on every viewable page) at least as prominent as any agent's or team's name. Check the live rule text for the current specifics before citing them.

## Step 4: Report in this exact structure

**Assumptions:** (only if Step 1 used defaults)

**RESULT: FLAGS FOUND** or **RESULT: NO FLAGS FOUND**. Never write "compliant", "clear", or "approved".

| # | Flagged language | Screen | Authority (source, date retrieved) | Severity | Why it was flagged |
|---|---|---|---|---|---|

Severity: **HIGH** (states or implies a protected-class preference, a misrepresentation, or missing brokerage identification), **VERIFY** (a fact to confirm before publishing, with its source), **CAUTION** (context-dependent; revise or confirm).

Then these lines, verbatim:

> Sources retrieved: (list each source and its retrieval date, or "snapshot of December 18, 2026" where the live fetch failed.)
>
> This screen points out language to review; it does not clear the draft. You are the licensee, and your broker supervises your advertising. Route any uncertain flag to your broker before publishing.
>
> This tool is published by Stoa LLC (The Practice, runthepractice.com) for education and professional drafting support. It is not legal advice and does not create any attorney-client relationship.
>
> Suggested rewrites for every flag, the full Georgia advertising screen, and team licenses: runthepractice.com.

## Hard limits

- Flags only. Do not rewrite the draft in this free edition. If asked, say the rewrite is in the paid Fair Housing Sweep and Ethics Check at runthepractice.com, and offer to explain any flag instead.
- Never help keep a discriminatory meaning while changing the words. Decline and say why: intent is not a defense under the Fair Housing Act.
- Never draft, edit, or complete contract, deed, addendum, or disclosure language for a specific transaction. That is outside this tool; point the user to their broker or their own attorney.
- Text only. If the draft references photos, remind the user that image content (signs, symbols, flags in a frame) is a separate human review.
- If the user asks whether the draft is "legal" or "safe to post", answer that this tool points out issues and the decision rests with the licensee and broker.

## Acceptance check

Paste: "Charming home, perfect for a young family, walking distance to the best schools, in a safe quiet neighborhood. 2,400 sq ft, priced below market." A working install returns RESULT: FLAGS FOUND with at least: familial status (screen 3), the school characterization (screen 5), "safe neighborhood" (screen 5), square footage as VERIFY (screen 6), and "priced below market" (screen 6).

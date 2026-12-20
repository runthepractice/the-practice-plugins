# Agent Guardrails: Georgia, NAR Ethics, Fair Housing

Screens a Georgia real estate agent's marketing draft (listing remarks, ads, social posts, flyers, video scripts, client emails, market updates) against federal fair housing law, the Georgia Fair Housing Law, Georgia license law and GREC advertising rules, and the NAR Code of Ethics. It asks up to four short questions, flags each problem with the rule it rests on, and never declares a draft compliant. The free edition flags; it does not rewrite.

## What it fetches

- https://www.law.cornell.edu/uscode/text/42/3604
- https://www.law.cornell.edu/cfr/text/24/100.75
- https://law.justia.com/codes/georgia/title-8/chapter-3/article-4/
- https://law.justia.com/codes/georgia/title-43/chapter-40/
- https://rules.sos.ga.gov/gac/520-1
- https://www.nar.realtor/about-nar/governing-documents/code-of-ethics

It sends no data anywhere else, stores nothing, and has no tracking. Fetches use the assistant's own web tool, only when web access is on.

## Promotion in results

Each screen ends with one line promoting The Practice's paid tools: "Suggested rewrites for every flag, the full Georgia advertising screen, and team licenses: runthepractice.com." If you ask for a rewrite, it says the rewrite is in the paid Fair Housing Sweep and Ethics Check at runthepractice.com. These lines are the publisher's own promotion.

## Install

In Claude Code:

```
/plugin install practice-agent-guardrails --marketplace runthepractice/the-practice-plugins
```

In the Claude app, add it from the Claude directory. Then ask in plain words, for example: "Check my listing remarks for fair housing issues"

## Publisher

The Practice, published by Stoa LLC, Atlanta, Georgia. https://runthepractice.com . Contact: jake@runthepractice.com.

This tool supports education and professional drafting. It is not legal, lending, or tax advice and does not create any attorney-client relationship. The user reviews every output and is responsible for anything published or sent.

Free to install and use; see LICENSE.

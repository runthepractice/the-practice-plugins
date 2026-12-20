# Price at Any Rate

Shows the monthly principal and interest on a fixed-rate loan at any rate, and the price that keeps the same payment as rates move, as a table from one point below to one point above. It uses Freddie Mac's latest weekly average when no rate is given, labels it a survey average rather than a quote, and warns about federal credit advertising rules before a payment figure goes into an ad.

## What it fetches

- https://www.freddiemac.com/pmms (only when the user gives no rate)

It sends no data anywhere else, stores nothing, and has no tracking. Fetches use the assistant's own web tool, only when web access is on.

## Promotion in results

Each result ends with one line promoting The Practice's paid branded edition at runthepractice.com/built-for-you/. That line is the publisher's own promotion.

## Install

In Claude Code:

```
/plugin install practice-price-at-any-rate --marketplace runthepractice/the-practice-plugins
```

In the Claude app, add it from the Claude directory. Then ask in plain words, for example: "What's the payment on a $500,000 house with 20% down?"

## Publisher

The Practice, published by Stoa LLC, Atlanta, Georgia. https://runthepractice.com . Contact: jake@runthepractice.com.

This tool supports education and professional drafting. It is not legal, lending, or tax advice and does not create any attorney-client relationship. The user reviews every output and is responsible for anything published or sent.

Free to install and use; see LICENSE.

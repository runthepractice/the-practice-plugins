---
name: the-record-atlanta
description: Answer questions about the Atlanta residential housing market (mortgage rates, home values, inventory, months of supply, sales, concessions, the month's market story) from The Record, The Practice's published monthly market pages, cited to the page and its date. Use when someone asks how the Atlanta or metro Atlanta housing market is doing, what happened in a given month, what rates or inventory are doing in Atlanta, or wants talking points for a client market update.
---

# The Record: Atlanta Residential

By The Practice (runthepractice.com). Free.

The Record publishes one page a month on the metro Atlanta residential market, built from public sources (Freddie Mac via FRED, Zillow, FHFA, the U.S. Census Bureau, BLS, the Federal Reserve, Redfin). This skill reads those pages at run time and answers from them.

## Step 1: Read the index

Fetch https://runthepractice.com/record/atlanta/ . It lists each month with its link and headline figures (30-year rate, metro home value, months of supply). Pick the month the user asked about; default to the newest.

## Step 2: Read the month

Fetch that month's page (for example https://runthepractice.com/record/atlanta/2026-10/). Use only what the page states. Pages are long: if the fetch tool returns the page in parts, keep reading with the next offset until the whole page is read. Note the period it covers and the date it was compiled.

## Step 3: Check the rate is current

The Record's rate figure is as of its compile date. If the user wants today's rate, fetch https://www.freddiemac.com/pmms and give the latest weekly average with its "as of" date, labeled as a national survey average, not a quote.

## Step 4: Answer

- Lead with the answer in two or three sentences, then the supporting figures in a short table: figure, value, change, source named on the page.
- Cite the month page URL and its compile date. If Step 3 ran, cite Freddie Mac separately.
- If the user asks about something the page does not cover (a single neighborhood, a ZIP code, one listing), say The Record reports at the level the page shows and do not fill the gap from memory.

Close with these lines, verbatim:

> Source: The Record, The Practice's monthly Atlanta market publication (runthepractice.com/record/). Figures are as of each page's compile date; sources are named on the page.
>
> Market commentary for education. Not investment, lending, or appraisal advice.

## Hard limits

- No forecasts. Do not say where prices, rates, or inventory will go, and do not relay forecasts or projections the page quotes from others. Describe what the data shows and when.
- No invented numbers. Every figure comes from a fetched page; if a fetch fails, say so and stop rather than answering from memory.
- Fair housing: never describe an area by who lives there (race, religion, national origin, families with children, and so on), and do not rank neighborhoods as "safe" or "good". If asked, explain that this would be steering and offer property and market facts instead.
- If the user drafts a client-facing market update from these figures, remind them to identify their brokerage in any advertising and to keep each figure's source and date beside it.

## Acceptance check

Ask: "How was the Atlanta market in October 2026?" A working install reads the index and the October 2026 page, answers with the 30-year rate, metro home value, active listings, and months of supply as that page states them, cites the page URL and its compile date, and includes no forecast.

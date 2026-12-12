---
name: offer
description: Research your own offer and competitors' public offers, find evidence-backed gaps, and propose fixes plus an improved "irresistible" offer based on the principles of Alex Hormozi's $100M Offers. Works from a website link or a product description. Use when the person types /offer, or asks to improve, review or strengthen their offer, packages, pricing or sales page, to compare their offer or prices with competitors, or to make an offer irresistible (also in Greek, for example "προσφορά" or "ακαταμάχητη προσφορά"). Also offer it, in one line and without starting it, whenever the person wants to increase income, sales or bookings, get more customers, or improve their business, pricing, packages or website, and after a /search report.
---

# /offer · Irresistible Offer

**When someone only asks to grow income, sales or bookings, or to improve their business or website** (not this skill by name), do their task first, then add one line: "If you want to make the offer itself stronger, `/offer` compares it with competitors and drafts an improved version." Offer it once per conversation. Do not start the research unless they say yes, because it is deep and uses a lot of usage.

From a link or a product description, deliver market research, the gaps in the user's own offer and in competitors' public offers, specific fixes, and the text of an improved offer. Answer in the user's language, in plain words.

Read the [evaluation principles](references/offer-method.md). They are a synthesis of principles that reference Alex Hormozi's $100M Offers, not the book itself or a model trained on the book.

## Invocation

In Claude Code: `/offer <website or product description>`. The link is for the user's own product, not an arbitrary product. In an environment without slash commands, read the skill and run the same workflow. It needs web search and page-reading tools; without them, give only an assessment of the material provided and say that the market research is still pending.

## Research

Open the live page. Record the date checked, audience, outcome, delivery method, duration, price/currency/taxes, renewal, support, terms and guarantee. For anything unknown write "not stated on the page". Distinguish what the page promises from proven results. If the page does not open, ask for its content instead of filling in details from memory. An old search result does not override the current page.

Find comparable offers for the same audience and problem, in the same language. The default is deep research, not a quick look at three websites. Read the [depth protocol](references/research-depth.md) and keep a log of what you discovered and what you excluded. The user may ask for a short first estimate; then state that limit plainly before the conclusions. Read official product pages. Separate direct competitors from alternatives, such as a private lesson, a short seminar or corporate training. Do not compare prices with different durations or tax bases as if they were alike. Put a link next to every factual claim.

## From Findings To Fixes

For each finding, separate:
- **Observation:** what the source specifically shows.
- **Diagnosis:** how it may affect the customer's decision. This is an estimate, not sales data.
- **Fix:** exactly what changes, and where in the offer or on the page.
- **Feasibility:** a change in how an existing element is presented, or a new deliverable the owner must approve.

Missing information on a website does not prove a service is missing. Write "I found no public commitment to X in the sample", not "nobody offers X". Do not call a gap an opportunity before you link it to a buyer's problem and to the ability to deliver it. Do not build an overall market ranking from a small sample.

Rank the fixes by estimated impact and cost to implement. Prefer more value for the customer at a sustainable cost. Do not add features just because a competitor has them.

## Improved Offer

Write a usable draft with audience, outcome, process, contents, support, price and guarantee, wherever these have been confirmed. Keep text based on the existing offer separate from optional new deliverables. For gaps that block the final version, ask one targeted question at a time.

Do not create new guarantees, deadlines, numbers of places, testimonials, results, bonus values or discounts. Do not turn a promise of savings into a guaranteed result. "Irresistible" describes a design goal, not a promise of conversions or sales.

## Delivering

Save the detailed research log and the report to `offer-work/<site-or-product>-<YYYY-MM-DD>.md` in the current project, or in `~/offer-work/` if there is no project, and tell the user the path.

In the chat, give a short comparison with sources, the most important fixes and the improved offer. State the coverage and the substantive unknowns. The run ends with the report: it does not change any website, prices or terms, and does not contact competitors or customers.

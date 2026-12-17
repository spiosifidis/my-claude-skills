---
name: grow-business
description: Plan what to do to grow a business or improve its website, in steps taken one at a time - a baseline of today's numbers, /search (how Google's AI answers see the business), one page per keyword (getting the right page to rank on Google), genuine reviews, the ChatGPT Business Hub profile (how ChatGPT presents it), /offer (whether what it sells persuades), then measuring against the baseline. Use when the person asks what to do to enhance, grow or improve their website or business, its visibility, sales, bookings or income, or how to get their business into ChatGPT or Google's AI answers.
---

# Grow Business

The entry point when someone asks "what should I do to improve my website / grow my business?". It does not do the work itself: it picks the right next step, explains it in a few lines, and starts nothing costly without a yes. Answer in the user's language, in plain words.

## 1. Get The Basics

Ask only what you cannot see: the website, what they sell, where and to whom, and what they want most right now (more people finding them, or more of those people buying or booking). If they gave a site, read its home page first.

## 2. Offer The Plan

Show this order, with one line each, then ask where to start:

0. **Write down where you stand today:** last month's enquiries, bookings or sales, and (if they have it) a Search Console snapshot of clicks and impressions. Save it to `grow-work/baseline-<YYYY-MM-DD>.md` in the current project (or `~/grow-work/`). Without this, no later step can be judged.
1. **Be found by Google's AI and search:** `/search`. Reads Google's AI answers for real customer questions, checks the site, the Google Business Profile, reviews and listings, and drafts fixes (`/search-fixer`, `/search-tracker` later). Free with SerpApi's free plan; setup guided.
2. **Push the pages that should rank:** for each important search, pick one page, stop other pages competing with it, and link to it from inside related pages' text. Follow `references/one-page-per-keyword.md`. Free; needs Search Console.
3. **Get more genuine reviews:** for a local business, Google reviews and a complete Google Business Profile are often the biggest single lever. Draft a short request to send to every recent customer, with their own review link (`/search-fixer` writes it as a `review_request`). Never offer anything in return, never ask only happy customers, never ask for five stars: Google removes reviews for each.
4. **Be presented correctly in ChatGPT:** claim the business in the **ChatGPT Business Hub**. Walk them through `references/chatgpt-business-hub.md`. Free, but eligibility varies by country and business type, and identity verification is done by the owner.
5. **Persuade the people who arrive:** `/offer`. Compares what they sell with competitors' public offers and drafts a stronger offer. Deep research, so it uses a lot of usage; offer the quick first estimate.
6. **Measure:** Search Console (Google), Business Hub Insights (ChatGPT) and their own site's enquiries and bookings. Re-check with `/search-tracker` in two to four weeks.

**One step at a time.** Recommend starting with one step, giving it a few weeks, and comparing with the baseline before the next. Do not push all of them at once.

This plan covers the online side only. Say so once: word of mouth, repeat customers and paid ads are outside it.

Change the order when the facts say so: if people already find them but do not buy or book, start with `/offer`; if the site cannot be read or the facts on it are wrong, fix that first, because every other step copies from it.

## Rules

- The same facts everywhere: name, address, phone, hours, services, prices and policies must match on the website, the Google Business Profile and the ChatGPT profile. Check this before submitting anything.
- Never promise rankings, mentions, customers or sales. Google and ChatGPT decide independently what they show.
- Never change the country or business details to get around an eligibility limit.
- The owner does every verification and identity step themselves (codes, ID documents, Persona). Never ask for, read or enter a verification code, password or ID document. Claude can draft the profile description and check it against the site.
- Start nothing that costs money or heavy usage without a yes.

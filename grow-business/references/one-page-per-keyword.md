# One Page Per Keyword

A short technique (from a Greek SEO reel by Webmate, checked December 2026) for a page that sits on Google's second page: pick one page per important search, make the site point to it, and stop other pages competing with it. It is ordinary, sound SEO. It is not a trick that "saves months", and it guarantees no ranking.

For Claude: do the steps with the owner. Read their site yourself where you can; Search Console data comes from them.

## 1. See Which Pages Google Ties To The Search

For each important search (from Search Console's queries, or the `/search` questions), search Google for `site:theirsite.com the keyword`. It lists the owner's pages Google connects with it. It is a rough sample, not a full or ranked list.

## 2. Pick The One Page

In Search Console: **Performance**, **Search results**, add a **Query** filter for the keyword, then the **Pages** tab. It shows which pages appear for it and how often. Look at clicks and average position as well as impressions.

Choose one page to rank for that search. Prefer the page that sells or books (a service page) over a blog post, unless the search is clearly a question that an article answers better.

## 3. Strengthen That Page

1. **Stop other pages competing for the same search (cannibalization).** When two pages chase the same keyword, Google may rank neither well; it is a common reason a page stays on page two, though not the only one. Give the other pages their own, related topics. Where two pages truly say the same thing, the usual fixes are merging them with a redirect, or a canonical tag: suggest these to the owner, never apply them without a yes.
2. **Link to it from the other pages, inside the text.** A link in a sentence of a related page, with words that describe the page, counts for more than one in the footer or menu. Add a few natural links, not dozens with the same exact wording.

## No Page Yet?

Create one only for something they really offer. Put the search phrase in the **title**, near the **start of the text**, and in the **description** (which helps clicks, not ranking). Write it for people first.

## 4. Measure

Re-check the same query in Search Console after a few weeks: position, clicks and impressions for the chosen page. Google is slow and changes on its own, so a change is not proof the fix caused it.

## Where Claude Helps

- If `/search` already crawled the site, `crawl.json` lists each page's internal links and how many pages link in (`inbound_links`): use it to find which pages to link from and which pages compete.
- Draft the in-text links and any new page; apply them with `/search-fixer`, which asks for a yes to each change.

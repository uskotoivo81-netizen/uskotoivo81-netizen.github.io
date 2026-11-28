---
layout: default
title: "How to check a website's backlinks: find them, then verify them"
description: "How to check a website's backlinks in two passes: find links in Search Console or a crawler, then verify each donor page live, indexable and indexed."
permalink: /how-to-check-a-websites-backlinks/
image: https://postmypost-upload.storage.yandexcloud.net/272457/wp-media/wave-2026-11-28/how-to-check-a-websites-backlinks-cover.jpg
---

# How to check a website's backlinks: find them, then verify them

![How to check a website's backlinks: links from donor pages pointing to one site](https://postmypost-upload.storage.yandexcloud.net/272457/wp-media/wave-2026-11-28/how-to-check-a-websites-backlinks-cover.jpg)
*Checking a website's backlinks has two halves: finding them and verifying them.*

When people ask how to check a website's backlinks, they usually mean one of two things. The first is discovery: which sites link here at all? The second is verification: do the links I know about still work? Most guides stop after the first half. This note covers both, because a list of links you never verify tends to look much better than reality.

## Step 1: find the links

For your own site, start with Google Search Console. The Links report shows top linked pages, top linking sites and top linking text, and the export of latest links goes up to 100,000 rows, sorted by discovery date. Keep its limits in mind: the export is a sample drawn from the links Google knows about, and links from pages that are not indexed are often missing.

For a site you don't own, such as a competitor, you need a third-party crawler with its own link database. Its numbers will differ from Search Console because every crawler sees a different part of the web at a different time.

Also collect the links you placed yourself: guest posts, directory listings, sponsored articles and any seller reports. These are the links you paid for, and the ones you most need to verify.

## Step 2: verify every donor page

![Two halves of checking a website's backlinks: find links in Search Console and crawler databases, then verify each donor page live](https://postmypost-upload.storage.yandexcloud.net/272457/wp-media/wave-2026-11-28/how-to-check-a-websites-backlinks-infographic.png)
*Find the links first, then verify each donor page.*

A database row says a link existed when a bot last visited. Verification asks what is on the page now. For every donor URL, check:

1. **Status code.** The page should answer 200. A 404, 410 or a redirect to the homepage means the page you got the link from is gone. Running [status codes for a whole list of donor pages](https://en.speedyindex.com/404-errors-checker/) in one go is faster than opening them one by one.
2. **Link presence.** Open the page and look for a link to your domain, with JavaScript executed for pages that load content by script.
3. **Rel attribute and anchor.** Record dofollow, nofollow, ugc or sponsored, and the anchor text.
4. **Indexability.** Look for a noindex meta tag, an X-Robots-Tag header, a robots.txt block and a canonical that points to a different URL.
5. **Index status.** An open page is not the same as an indexed page. Check whether the donor page is actually in Google's index.

## Why the verification half matters

In [our study of how bought links get indexed](https://en.speedyindex.com/backlink-indexation-study/), SpeedyIndex re-checked 15,389 backlinks bought on Fiverr and Kwork a year after purchase. Only 562 links (3.7%) were in Google's index, 33.7% of the links were dead and 14.8% carried a signal that blocks indexing. On the domain level, 4,738 of 5,088 linking domains had no indexed link at all. A discovery-only check would have listed most of those links as if nothing had changed.

## A routine that works

- Export links from Search Console once a month and add the links you placed yourself.
- Deduplicate the list and keep exact donor URLs, not domains.
- Verify status, presence, rel, indexability and index status for every URL.
- Split the results: working links, links to replace, links to remove from reports.
- Repeat the verification at 3, 6 and 12 months and compare the exports by date.

## FAQ

**Is the Search Console Links report complete?** No. It shows a sample of the links Google knows about, so a missing link in the report does not prove the link is gone.

**Do I need to check nofollow links?** Yes, at least once: if you paid for a followed link and the page now carries nofollow or sponsored, that is a placement problem.

**How often should I check a website's backlinks?** Monthly discovery and a verification pass a few weeks after each new placement, then at 3, 6 and 12 months.

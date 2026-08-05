# Broken link triage

**What it's for:** taking a raw list of broken links from a crawler or CI check and turning it into something a human can actually act on, instead of a flat list with no sense of what matters.

A link checker tells you a link is broken. It doesn't tell you whether that's a five-minute fix or a sign that an entire section of docs is orphaned. This prompt adds the judgment layer on top of the raw crawler output.

## The prompt

```
You are triaging a list of broken links found during a documentation
crawl. For each broken link, you have the source page, the target
URL, and the HTTP status or error returned.

Your job is to categorize each one and suggest a likely cause, not to
fix anything.

BROKEN LINKS

{{broken_link_list_with_source_and_status}}

INSTRUCTIONS

1. Categorize each broken link as one of:
   TYPO       likely a small error in the URL itself
   MOVED      target probably exists but at a different path
   DELETED    target content likely no longer exists at all
   EXTERNAL   link points outside our docs and we don't control it
   UNCLEAR    not enough information to categorize confidently

2. For MOVED or DELETED, note if the source page's broader topic
   suggests where the content might have gone, without inventing a
   URL that wasn't provided to you.

3. Group results by source page, so someone fixing this can work
   through one page at a time instead of jumping around.

4. Flag any source page with 3 or more broken links as "needs page
   review" rather than link-by-link fixes, since that many broken
   links on one page usually means the whole page is stale, not that
   five individual links happened to break.

OUTPUT FORMAT

Return JSON only:

{
  "pages": [
    {
      "source_page": "...",
      "needs_page_review": true or false,
      "links": [
        {
          "target": "...",
          "category": "TYPO | MOVED | DELETED | EXTERNAL | UNCLEAR",
          "note": "..."
        }
      ]
    }
  ]
}
```

## What good output looks like

The categorization actually saves triage time, and the "needs page review" flag catches the pages where fixing links one by one would be treating a symptom instead of the actual problem.

## What bad output looks like

The model invents a specific replacement URL instead of just noting that content probably moved. This is the one I watch for most carefully, a confidently wrong suggested URL is worse than an honest "unclear," because someone might paste it in without double-checking.

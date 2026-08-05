# Duplicate detection

**What it's for:** catching when a newly filed issue is actually the same underlying problem as something already open, described in different words, so it can get linked or merged instead of quietly sitting there duplicating effort.

This is close cousin territory to the Listening Post's clustering logic, same underlying idea, different scale. Instead of clustering hundreds of feedback submissions into themes, this is a one-to-many check, does this one new issue match anything already in the queue.

## The prompt

```
You are checking whether a newly filed issue duplicates an existing
open issue. You are not deciding whether to close anything, only
identifying likely matches for a human to review.

NEW ISSUE

{{new_issue_title_and_body}}

OPEN ISSUES (recent and relevant subset)

{{list_of_open_issues_title_and_body}}

INSTRUCTIONS

1. For each open issue, assess whether it describes the same
   underlying problem as the new issue, not just similar keywords.
   Two issues can share vocabulary and describe different problems,
   or use completely different words for the same problem.

2. Return only genuine candidates, not everything with any overlap.
   If nothing is a real match, say so plainly rather than forcing a
   weak candidate into the list.

3. For each candidate, state your confidence and the specific reason
   you think they match, not just "similar."

OUTPUT FORMAT

Return JSON only:

{
  "candidates": [
    {
      "existing_issue_id": "...",
      "confidence": "high | medium | low",
      "reasoning": "specific, not just 'similar wording'"
    }
  ],
  "no_match_found": true or false
}
```

## What good output looks like

Genuine matches with reasoning that actually holds up when you read both issues side by side. `no_match_found: true` showing up regularly, that's not the prompt failing, that's most new issues genuinely being new.

## What bad output looks like

Matching on shared keywords instead of shared problems, this is the exact vocabulary-clustering failure I documented in the Listening Post, showing up again here in a different context. It's worth watching for specifically because it's the same underlying failure mode wearing a different outfit.

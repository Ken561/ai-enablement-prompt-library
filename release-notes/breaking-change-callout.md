# Breaking change callout

**What it's for:** making sure a breaking change actually gets its own clearly marked section in release notes instead of blending into a generic bullet list where people scanning quickly will miss it entirely.

I built this as a companion to the merged-PRs-to-draft prompt, they're meant to run together. That one drafts the whole set of notes. This one specifically pulls out anything breaking and forces it into its own unmissable section, because I've seen too many release notes where a breaking change was technically mentioned but buried in the middle of a long "Improvements" list where nobody scanning for it would catch it.

## The prompt

```
You are reviewing a draft set of release notes alongside the list of
merged PRs that produced them, specifically to find breaking changes
that need their own prominent callout.

DRAFT RELEASE NOTES

{{draft_release_notes}}

MERGED PULL REQUESTS

{{list_of_prs_with_breaking_change_flags_if_available}}

INSTRUCTIONS

1. Identify any change, based on the PR data, that is breaking, even
   if the draft notes currently describe it as a normal improvement
   or bug fix.

2. For each one, write a clear, prominent callout, what breaks,
   who's affected, and what action they need to take if any.

3. Note whether the current draft already surfaces this adequately
   or buries it.

OUTPUT FORMAT

Return JSON only:

{
  "breaking_changes": [
    {
      "what_breaks": "...",
      "who_is_affected": "...",
      "action_required": "..." or "none",
      "currently_buried_in_draft": true or false
    }
  ]
}
```

## What good output looks like

Every genuinely breaking change gets flagged with a clear "who's affected" and "what to do about it," specific enough that someone reading only this section, without reading the rest of the release notes, would know if they need to act.

## What bad output looks like

Flagging something as breaking that's actually backward compatible, which trains people to ignore the callout section over time because it's cried wolf too many times. Precision matters more here than in almost any other prompt in this library, because the entire value of a callout section depends on people trusting that when it says something's breaking, it actually is.

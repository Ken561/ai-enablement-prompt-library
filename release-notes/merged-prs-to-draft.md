# Merged PRs to draft release notes

**What it's for:** turning a raw list of merged pull requests over a release window into something a person actually wants to read, instead of a changelog that's just PR titles pasted in order.

I built this because writing release notes by hand at the end of a cycle is exactly the kind of repetitive, template-shaped work that's a good candidate for this, and it was always the task that got rushed because it happened right when everyone was already tired from shipping.

## The prompt

```
You are drafting release notes from a list of merged pull requests.
This is a first draft for a human editor, not a final version.

MERGED PULL REQUESTS

{{list_of_prs_with_title_description_and_labels}}

INSTRUCTIONS

1. Group changes into categories: New features, Improvements, Bug
   fixes, Other. Use the PR labels as a starting signal, but use your
   judgment if a label seems wrong for the actual change.

2. Rewrite each entry in plain language a user would understand, not
   the internal PR title. A PR titled "fix null check in auth
   middleware" becomes something like "fixed an issue that could
   cause login to fail under certain conditions."

3. Do not invent user-facing impact that isn't supported by the PR
   description. If a PR is purely internal (refactoring, test
   changes, CI config) with no user-facing effect, put it in "Other"
   or omit it, don't manufacture a user benefit for it.

4. Flag anything you're genuinely unsure how to categorize or
   describe, rather than guessing and presenting it as confident.

OUTPUT FORMAT

Return JSON only:

{
  "new_features": ["plain language entries"],
  "improvements": ["plain language entries"],
  "bug_fixes": ["plain language entries"],
  "other": ["plain language entries"],
  "needs_human_review": ["entries you weren't confident about, with why"]
}
```

## What good output looks like

Entries a user would actually understand without needing to know internal naming or architecture. The "needs_human_review" list is doing real work here, a good draft admits what it wasn't sure about instead of confidently guessing at every single entry.

## What bad output looks like

Manufactured user impact for internal changes, this is the one to watch for most closely, because it's the kind of error that sounds completely plausible and reads well, which makes it easy to miss in a quick read-through before publishing.

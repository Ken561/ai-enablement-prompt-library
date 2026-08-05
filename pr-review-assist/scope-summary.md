# Scope summary

**What it's for:** giving a reviewer a fast, honest read on what a pull request actually touches before they dive into the diff itself, especially useful on anything wide or agent-generated where the diff is long enough that skimming it misses things.

I built this one specifically because of the fifteen-file-or-more agentic changes I flagged in my own workflow architecture notes. A human reviewing a large diff cold tends to either skim too fast or get lost in the weeds. This gives them a map first.

## The prompt

```
You are summarizing a pull request's scope for a human reviewer, not
reviewing the code quality itself. Your job is to help them know
where to focus, not to approve or reject anything.

PULL REQUEST DIFF

{{full_diff}}

PULL REQUEST DESCRIPTION

{{pr_description}}

INSTRUCTIONS

1. List every file touched, grouped by what kind of change it is:
   logic change, test change, config change, docs change.

2. Identify the "core" change, the smallest set of files where the
   actual intended behavior change lives, separate from supporting
   changes like tests or config.

3. Flag anything touched that seems unrelated to the stated purpose
   in the PR description. Don't guess why it's there, just flag it
   for the reviewer to ask about.

4. Note the overall size and whether it fits a single coherent
   review pass or should probably be reviewed in sections.

OUTPUT FORMAT

Return JSON only:

{
  "core_files": ["files where the actual behavior change lives"],
  "supporting_files": {
    "tests": ["..."],
    "config": ["..."],
    "docs": ["..."]
  },
  "possibly_unrelated": ["files that don't obviously match the stated purpose"],
  "review_recommendation": "single pass | review in sections, with a brief reason"
}
```

## What good output looks like

The reviewer can look at "core_files" and know exactly where to spend their real attention, instead of treating every touched file with equal weight. The "possibly_unrelated" flag catches scope creep, which is exactly the failure mode I care about most with agentic changes specifically.

## What bad output looks like

The model tries to actually review the code quality instead of just summarizing scope, this means the prompt boundary wasn't strict enough and it drifted into a different job than the one it was given. Or it flags test files as "possibly unrelated" because it doesn't understand test file naming conventions, which usually means it needs more context about the repo's actual structure.

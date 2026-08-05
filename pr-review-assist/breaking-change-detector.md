# Breaking change detector

**What it's for:** catching a breaking API or interface change before it ships silently inside a PR that was described as a minor fix or a refactor.

This came out of watching a genuinely small-sounding change description hide a real breaking change underneath it, not maliciously, just because the person writing the description was thinking about their own use case and didn't realize the change affected something else.

## The prompt

```
You are checking a pull request for breaking changes that may not be
reflected in its description.

PULL REQUEST DIFF

{{full_diff}}

PULL REQUEST DESCRIPTION

{{pr_description}}

PUBLIC INTERFACE FILES

{{list_of_files_considered_public_api_or_interface}}

INSTRUCTIONS

1. Check whether any changes touch the public interface files listed
   above.

2. For each one that does, determine whether the change is additive
   (safe) or modifies/removes existing behavior (potentially
   breaking).

3. Compare your finding against the PR description. If the
   description doesn't mention a breaking change but you found one,
   flag this explicitly as a mismatch, this is the most important
   output of this whole check.

4. Do not assume a breaking change is necessarily wrong. Some are
   intentional. Your job is only to make sure it's not silent.

OUTPUT FORMAT

Return JSON only:

{
  "breaking_changes_found": [
    {
      "file": "...",
      "what_changed": "...",
      "mentioned_in_description": true or false
    }
  ],
  "description_mismatch": true or false,
  "summary": "one or two sentences"
}
```

## What good output looks like

A clean, boring "no breaking changes found, description matches" on most PRs, and a very clear, specific flag on the ones where the description and the actual change don't line up. The mismatch flag is the entire point of this prompt, everything else is supporting detail.

## What bad output looks like

False positives on genuinely additive changes, calling something breaking when it's actually backward compatible. This usually means the public interface file list you gave it was too broad, or the prompt doesn't have a clear enough definition of what counts as additive versus breaking for your specific codebase's conventions.

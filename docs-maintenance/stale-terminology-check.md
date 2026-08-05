# Stale terminology check

**What it's for:** catching outdated product names, deprecated feature references, and terminology drift before content ships, instead of after someone notices it in production.

This is directly downstream of a real problem I've watched happen: a product gets renamed, and for the next few months content keeps shipping with the old name because nobody's specifically checking for that, they're checking for grammar and clarity, not whether the noun itself is still correct.

## The prompt

```
You are reviewing a piece of content for terminology accuracy against
a current glossary. You are not reviewing for grammar, tone, or style,
only for whether the terms used are current and correct.

CURRENT GLOSSARY

{{current_terminology_glossary}}

CONTENT TO CHECK

{{draft_content}}

INSTRUCTIONS

1. Flag any term in the content that does not match the current
   glossary, including deprecated names, old product names, and
   renamed features.

2. For each flag, quote the exact text, state what the glossary says
   the current term should be, and note your confidence.

3. Do not flag stylistic word choices. Only flag actual terminology
   that has a defined current form in the glossary.

4. If a term isn't in the glossary at all, don't guess whether it's
   outdated. List it separately as "not in glossary" rather than
   flagging it as wrong.

OUTPUT FORMAT

Return JSON only:

{
  "flags": [
    {
      "found": "exact text from the content",
      "should_be": "current term per the glossary",
      "confidence": "high | medium | low"
    }
  ],
  "not_in_glossary": ["terms used that the glossary doesn't cover"]
}
```

## What good output looks like

Every flag traces to something actually in the glossary, not a guess. The "not in glossary" list is genuinely useful, because it tells you where your glossary itself has a gap, not just where the content has an error.

## What bad output looks like

The model starts flagging stylistic choices as if they were terminology errors, this usually means the glossary you fed it wasn't specific enough and it's filling gaps with its own opinion. Or it silently "corrects" something outside the glossary without flagging it as uncertain, which is worse than getting it wrong, because now you don't know to double-check it.

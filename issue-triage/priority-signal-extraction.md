# Priority signal extraction

**What it's for:** pulling out the actual urgency and impact signals buried in an issue's text, since people rarely state severity in a structured way, they just describe what's happening and expect the reader to infer how bad it is.

## The prompt

```
You are extracting priority signals from an issue's text. You are not
assigning a final priority, only surfacing the evidence a human would
use to do that.

ISSUE TEXT

{{issue_title_and_body}}

INSTRUCTIONS

1. Identify any language suggesting user impact scope: is this
   affecting one person, a team, or looks broader than that based on
   the wording used.

2. Identify any language suggesting a workaround exists or doesn't.
   An issue with no workaround mentioned is different from one where
   the reporter says how they're currently working around it.

3. Identify any language suggesting this is blocking versus
   annoying. Words like "can't" or "unable to" versus "would be nice"
   or "minor."

4. Do not assign a priority label yourself. Extract the signals and
   let a human make the actual call.

OUTPUT FORMAT

Return JSON only:

{
  "impact_scope": "individual | team | broad | unclear",
  "workaround_mentioned": true or false,
  "workaround_description": "..." or null,
  "blocking_language_present": true or false,
  "supporting_quotes": ["exact text that led to the above"]
}
```

## What good output looks like

The supporting_quotes field lets a human verify the extraction in seconds instead of having to reread the entire original issue. Signals that actually track what a person triaging issues would notice themselves, just faster and more consistently across a large volume.

## What bad output looks like

The model starts assigning an actual priority level despite being told not to, which usually shows up as it picking words like "high" or "critical" somewhere in its response even though the schema doesn't ask for that. That's a sign the prompt's boundary needs to be even more explicit about staying in extraction mode.

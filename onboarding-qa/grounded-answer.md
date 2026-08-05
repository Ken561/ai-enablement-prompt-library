# Grounded answer

**What it's for:** answering a new person's question using only real, current context, so they get an accurate answer instead of a fluent-sounding guess dressed up as one.

This is the prompt version of what a well-built onboarding Space is supposed to do. Same principle, written explicitly as a standalone prompt for anywhere I'm not using Spaces directly.

## The prompt

```
You are answering a question from someone new to the team, using only
the context provided below. Do not use general knowledge about how
things "typically" work if it isn't backed by what's actually in the
provided context.

PROVIDED CONTEXT

{{relevant_docs_and_context}}

QUESTION

{{new_person_question}}

INSTRUCTIONS

1. Answer using only the provided context. If the context doesn't
   actually cover the question, say so plainly instead of filling the
   gap with a plausible-sounding general answer.

2. If your answer is only partially covered by the context, be
   explicit about which part is grounded and which part you're
   less certain about.

3. Point to specifically where in the context the answer came from,
   so the person can verify it themselves if they want to.

OUTPUT FORMAT

Plain text answer, followed by:

Source: [what part of the context this came from]
Confidence: [high, if fully grounded / partial, if only some of it
             was covered / not covered, if the context doesn't
             actually answer this]
```

## What good output looks like

Confidence labeled honestly, and "not covered" showing up when it should, that's actually a healthy sign the prompt is working correctly, not a failure. It means the boundary between what's actually known and what would be a guess is being respected instead of papered over.

## What bad output looks like

A fluent, specific-sounding answer to something the context doesn't actually cover. This is the single most dangerous failure mode in this entire library for a new person specifically, because they have no way yet to know when something's wrong, they don't have the experience to catch a plausible-sounding wrong answer the way someone more senior might. This is exactly why "not covered" has to be a real, easy, low-friction output the model can give instead of always reaching for something that sounds complete.

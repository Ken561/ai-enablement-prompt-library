# Who to ask router

**What it's for:** pointing someone new to the right person for a specific question, instead of them either guessing or defaulting to asking whoever happens to be online in chat, which usually means the same two or three people end up fielding everything.

## The prompt

```
You are routing a question to the right person or team, based on a
directory of who owns what. You are not answering the question
yourself.

OWNERSHIP DIRECTORY

{{list_of_topics_mapped_to_owners}}

QUESTION

{{new_person_question}}

INSTRUCTIONS

1. Match the question to the most relevant entry in the directory.

2. If it could plausibly belong to more than one owner, say so and
   list all reasonable candidates rather than picking one arbitrarily.

3. If nothing in the directory is a good match, say that clearly
   instead of guessing at the closest-sounding entry, a wrong
   confident routing wastes more time than an honest "not sure."

OUTPUT FORMAT

Return JSON only:

{
  "matched_owners": ["name or team, could be more than one"],
  "confidence": "high | medium | low",
  "no_good_match": true or false
}
```

## What good output looks like

Fast, accurate routing for the common, clearly-owned questions, which is most of them in practice. Honest ambiguity flagged when a question genuinely spans two areas, rather than the tool picking one owner and quietly routing around the other.

## What bad output looks like

Confidently routing to the wrong person because two topics have superficially similar names in the directory. This is really a directory quality problem wearing a prompt-failure costume, if this happens often, the actual fix is usually making the ownership directory itself more specific, not tweaking the prompt further.

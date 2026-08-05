# ai-enablement-prompt-library

A working library of prompts I've built for recurring enablement and engineering-adjacent work, written up with the same discipline I used on the Listening Post prompts, what it's for, the actual prompt, what good output looks like, what bad output looks like.

## Why this repo exists

The Listening Post is three prompts. That's a real system, but three prompts also isn't much to point at if someone asks "is this the only thing you've actually built, or do you do this regularly." This is me answering that question honestly, by just showing the rest of what I've actually built prompts for, across different kinds of recurring work, not only the one artifact I picked for the interview.

Every prompt in here follows the same four-part discipline, because I think a prompt without that discipline is just a piece of text, not something you can actually trust or hand to someone else:

**What it's for.** The actual recurring task, and why it's worth having a prompt for instead of doing it fresh every time.

**The prompt.** The real thing, not a cleaned-up version.

**What good output looks like.** Specific enough that you'd actually recognize it.

**What bad output looks like, and what usually causes it.** Because knowing the failure mode is most of what makes a prompt trustworthy to hand off to someone else.

## What's in here

| Category | What it covers |
| --- | --- |
| [docs-maintenance/](docs-maintenance/) | Keeping documentation accurate as things change underneath it |
| [pr-review-assist/](pr-review-assist/) | Helping a reviewer focus on what actually matters in a change |
| [release-notes/](release-notes/) | Turning merged work into something a human actually wants to read |
| [issue-triage/](issue-triage/) | Sorting and routing incoming issues without losing the nuance |
| [onboarding-qa/](onboarding-qa/) | Answering the questions new people ask, grounded in real context |

## A pattern you'll notice across all of these

Almost every prompt in here separates proposing from deciding. The model drafts, flags, or suggests. A person reviews before anything ships, merges, or gets treated as final. I built the Listening Post that way on purpose, and once I noticed how well that separation worked there, I started applying it everywhere else too. It shows up constantly in this library because it's genuinely the thing I think matters most about using AI for recurring work, not that the AI does the task, but where exactly the human stays in the loop and why.

# AI interaction

**Produces:** `user-ai-interaction-preferences.md` and a ready-to-use `system-prompt.md`.
**Status:** idea.

Most people can't write a good system prompt for how they want an AI to behave. They write "be concise", then find the replies too short. They can, however, look at two replies to the same message and say which one helped more.

## Card

A realistic message from the user, then two or more replies as `options`. Label them A and B only. Never say which model or instruction produced them.

## What to test

Change **one** thing per card, so the choice means something:

- Length: the answer alone, or with reasoning
- Opening: straight to the answer, or acknowledgement first
- Structure: prose, bullets, headings, tables
- Tone: neutral, warm, dry, informal
- Uncertainty: states confidence, hedges, or just answers
- Ambiguity: asks a question first, or states an assumption and proceeds
- Disagreement: challenges the plan, mentions a concern, or simply does it
- Initiative: does only what was asked, suggests a next step, or takes it
- Options: one recommendation, or several with trade-offs
- Progress: reports during long work, or only at the end
- Mistakes: brief correction, or explanation and apology

## Cover several situations

Preferences change with the situation, so test each important dimension in at least three: a quick factual question, coding or technical work, writing and editing, a decision, and a personal or emotional message. Use messages the user would really send.

## Making the replies

Generate them for real: send the same message under two system prompts that differ in one instruction. Replies written to order tend to be caricatures. Put the better-liked style under A and B equally often, and keep length similar unless length is the thing being tested.

## Follow-ups

Skip familiarity. Reasons should name behaviour: "got to the point", "asked when it should have acted", "sounded like a script", "told me something I hadn't considered".

## Turning answers into a system prompt

1. Write the preference document first, with evidence and exceptions.
2. Turn only the strong findings into instructions.
3. Say when each applies ("For technical questions, ...") and give the reason.
4. Describe the wanted behaviour instead of listing bans.
5. Include one or two of the preferred replies as examples.

## Checking that it works

Take messages that were not in the deck. Generate one reply with the new system prompt and one without, shuffle them, and ask for a blind choice. If the new prompt doesn't clearly win, revise it.

## Watch for

- People choose the more flattering or longer reply in the moment and resent it by the tenth. Ask which was **more helpful**, not which was nicer.
- Accuracy comes first. If one reply is wrong, the card tests correctness and not style.
- Results can depend on the model. Record which one wrote the replies.

---
name: write-preferences
description: Write or update a user preference document (taste profile) from saved taste-elicitation form responses, with evidence.
---

# Write a preference document

Turn saved form responses into a document that another agent can act on.

## Inputs

- `deck.json` and `responses.json` from `elicit-taste`, or a responses file the user downloaded from the standalone form.

## Data storage

Writes the document named in the deck's `output` beside the responses, in the folder described in the `elicit-taste` skill. Also copy it elsewhere if the user names a place.

## Steps

1. Run `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/taste.py" summary <deck.json> <responses.json>`. If there are several rounds, run it for each.
2. Read every response, comments included. Weigh them in this order: comments, chosen reasons, reactions to things already experienced, reactions to unfamiliar things.
3. Write the document. `${CLAUDE_PLUGIN_ROOT}/examples/documentaries/user-documentary-preferences.md` is the model:
   - purpose, evidence and date
   - a two or three sentence summary
   - what works, what doesn't, and what depends on context
   - rules for the agent that will use it
   - what is still unknown
4. Make claims about patterns and not single items. Cite the examples behind each one and mark it strong, tentative or mixed. Check every count against the summary.
5. Look for explanations that cut across categories. Disliking three films on one subject may be about how they were made.
6. Show the user the summary and the least certain claims, and ask what is wrong. Put their corrections in the document; they outrank the form.

## Notes

- Never fill a gap with a guess. Put it under "Still unknown".
- For the domain "AI interaction", also write `system-prompt.md` as described in `${CLAUDE_PLUGIN_ROOT}/recipes/ai-interaction.md`.

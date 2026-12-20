---
name: elicit-taste
description: "Learn a user's taste or preferences: show about 50 examples one at a time in an HTML form, then write a preference document."
---

# Elicit taste

Work out what the user likes in one domain from their reactions to real examples. The examples are a means to an end; the preference document is the deliverable.

## Inputs

- **Domain**, such as documentaries, non-fiction books or UI design.
- **Purpose**: what will use the document. Infer it if it is obvious, otherwise ask.

## Data storage

Resolve the data folder once:

```bash
CLAUDE_PLUGIN_DATA="${CLAUDE_PLUGIN_DATA}" PLUGIN_DATA_OVERRIDE="${user_config.data_dir}" bash "${CLAUDE_PLUGIN_ROOT}/scripts/overlay-paths.sh" dir
```

Each run lives in `<data folder>/<domain>/`: `deck.json`, `responses.json` and the preference document. Never write inside the plugin folder. If the domain already has files, read them first: offer to extend with new items in `deck-2.json` and `responses-2.json`, and never overwrite earlier responses.

## Steps

1. Look in `${CLAUDE_PLUGIN_ROOT}/recipes/` for a matching recipe and follow it. With no match, use the closest one as a model. The deck format is in `recipes/README.md`.
2. Write `deck.json`, 50 items unless the user wants another number:
   - List 8 to 15 dimensions that could matter for the purpose, and use them as `probes`. Touch each important one at least 3 times, in different combinations.
   - Use real items and check facts you are unsure of. Never invent a title.
   - Spread the items. Include some likely misses, because dislikes are evidence too.
   - Write neutral descriptions. Give each item 2 or 3 positive and 2 or 3 negative reasons specific to it.
   - Vary the order so that similar items are not next to each other.
   - If items need paid generation, such as images, agree the number and cost first.
3. Check it: `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/taste.py" check <deck.json>`.
4. Run the form in the background. It opens a browser, saves after every answer and exits when the user presses Finish:
   `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/taste.py" serve <deck.json> --out <responses.json>`
   If the user is on another device, use `build <deck.json> -o form.html` and have them return the downloaded file.
5. Tell the user in one line that the form is open and how many cards it has. Wait for the command to exit.
6. Follow the skill `write-preferences` (`${CLAUDE_PLUGIN_ROOT}/skills/write-preferences/SKILL.md`).

## Notes

- For how an AI should respond, use the `ai-interaction-preferences` plugin instead.
- The form server listens on 127.0.0.1 only.
- Stopping early is fine: 20 honest answers are enough for a draft. Running step 4 again resumes where the user left off.

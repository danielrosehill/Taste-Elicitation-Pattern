# Recipes

A recipe says how to run the pattern in one domain: what a card shows, what the deck should test, and what the final document has to contain.

| Recipe | Card | Status |
|---|---|---|
| [Documentaries](documentaries.md) | Text | [Worked example](../examples/documentaries/) |
| [Non-fiction books](non-fiction-books.md) | Text | Idea |
| [Courses](courses.md) | Text | Idea |
| [UI design](ui-design.md) | Image, or two images side by side | Idea |
| [AI interaction](ai-interaction.md) | Two replies to the same message | [Own repo and plugin](https://github.com/danielrosehill/AI-Interaction-Preference-Elicitation) |
| [Office design](office-design.md) | Generated image | Idea |

To add one, copy the closest recipe. The headings stay the same.

## Deck format

```json
{
  "id": "documentaries",
  "domain": "documentaries",
  "title": "Documentaries for tonight",
  "purpose": "Recommending documentary films to watch at home",
  "output": "user-documentary-preferences.md",
  "familiarity": {
    "prompt": "Have you seen it?",
    "options": [{"id": "not_seen", "label": "Not seen"}]
  },
  "reasons": {"positive": ["I'd learn something"], "negative": ["Too long"]},
  "items": [
    {
      "id": "free-solo",
      "title": "Free Solo",
      "subtitle": "2018 · 96 min",
      "body": "One or two neutral sentences.",
      "reasons": {"positive": ["The obsession"], "negative": ["Too tense"]},
      "probes": ["single person", "high stakes"]
    }
  ]
}
```

- **Required:** `id`, `domain`, `title`, `purpose`, `output`, `items`; and `id` and `title` on each item.
- **`familiarity`:** leave it out and the form skips that step.
- **`reasons`:** item reasons are shown first, then the deck's. A positive reaction shows the positive list, a negative one the negative list, and "Maybe" shows both.
- **`probes`:** what the card tests. The form never shows them, but `taste.py summary` tallies them. Use the same wording across cards, or the tallies mean nothing.
- **`image`:** on an item, a path relative to the deck or a URL. Local files are embedded in the page. Add `alt`.
- **`options`:** turns a card into a comparison. Give two or more entries with `text`, `image` or both. The buttons become "Prefer A", "Prefer B", "No preference" and "Neither", and the answer is stored as `option:1`, `option:2` and so on, or as `option:<id>` if the option has an `id`. The form doesn't show the `id`.
- **`question`:** replaces "What do you think?" and "Which do you prefer?", as in "Which is more helpful?"
- **`format`:** set to `markdown` to render Markdown in the options' `text`.
- **`reactions`:** replaces the default three buttons. Each entry has an `id`, `label` and `tone` (`positive`, `mixed` or `negative`).

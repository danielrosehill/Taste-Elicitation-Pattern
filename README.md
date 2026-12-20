# Taste Elicitation Pattern

[![Idea: Documentation](https://img.shields.io/badge/Idea-Documentation-123f5c)](https://github.com/danielrosehill/Taste-Elicitation-Pattern)
[![Domain: Agentic AI](https://img.shields.io/badge/Domain-Agentic%20AI-2f7a86)](https://github.com/danielrosehill/Taste-Elicitation-Pattern)
[![Topic: Personal Context](https://img.shields.io/badge/Topic-Personal%20Context-2f7a86)](https://github.com/danielrosehill/Taste-Elicitation-Pattern)

Teach an AI agent your taste by reacting to examples one at a time, then have it write the preference document.

![The form asking why a documentary appeals, with tappable reasons and a comment box](docs/form.png)

**Try it:** download [`form.html`](examples/documentaries/form.html) and open it in a browser, or see the full [worked example](examples/documentaries/), from 50 documentaries to the finished [preference document](examples/documentaries/user-documentary-preferences.md).

## The idea

Agents work better when they know what you like, and the usual way to tell them is to write it down. That is hard to do well. Most people can't describe their taste in movies, fonts or furniture in useful detail, but they can react to an example in seconds.

So reverse the job. The agent generates around 50 real examples and shows them one at a time. You react to each one. The agent then reads the whole set of reactions and writes the context document for you.

The recommendations are only a means to an end. What you keep is the document, for example `user-movie-preferences.md`, which any agent can load later.

## How it works

1. **Pick a domain and a purpose.** "My taste in movies, for a movie recommendation system." The purpose decides what the final document has to cover.
2. **Generate the pool.** The agent picks about 50 real items, chosen to learn from and not just to please. They should spread across the domain and include some likely misses.
3. **Show one at a time.** Each card has just enough detail to react to.
4. **Collect a stepwise response.** One tap first, then follow-ups that depend on the answer, then an optional free-text comment.
5. **Synthesise.** The agent reads every response and writes the preference document in as much detail as the evidence supports.
6. **Review.** You correct the draft. The raw responses are kept, so the document can be rebuilt or extended later.

## The response form

Using "movie recommendations for tonight" as the example:

| Step | Prompt | Input |
|---|---|---|
| 1. Reaction | What do you think? | `Sounds great` / `Maybe` / `Not for me` |
| 2. Familiarity | Have you seen it? | `Seen it, liked it` / `Seen it, didn't like it` / `Not seen` |
| 3. Reason | Why does it appeal, or not? | Tappable reasons written for this item, such as `True story`, `Slow pace`, `The setting`, `Too violent` |
| 4. Comment | Anything else? | Optional free text |

Only step 1 is required, so a full run stays quick. Step 3 carries the most information: a "no" because of the subject and a "no" because of the length say very different things.

Each response can be stored as one record:

```json
{
  "domain": "movies",
  "item": {"title": "Free Solo", "year": 2018, "type": "documentary"},
  "reaction": "sounds_great",
  "familiarity": "not_seen",
  "reasons": ["true story", "high stakes"],
  "comment": "I like documentaries that follow one person closely."
}
```

## The synthesis prompt

A starting point for step 5:

```text
Below are my reactions to a set of {domain} examples. Write a context document
called user-{domain}-preferences.md describing my preferences in as much detail
as the evidence supports. It will be used by: {purpose}.

- Describe patterns, not a list of the items I reacted to.
- Cover what I like, what I avoid, and what depends on context.
- Give my stated reasons and comments more weight than button presses.
- Cite the examples that support each claim.
- Mark each claim as strong, tentative or contradictory.
- End with what you still don't know and would ask next.
```

An illustrative extract of the result:

```markdown
## Documentaries
- Prefers films that follow one person closely over broad surveys of a topic.
  (strong: 6 of 7 liked, stated twice in comments)
- Runtime over two hours seems to count against a film on weeknights.
  (tentative: 2 responses)
```

## Use the plugin

The repo is also a plugin, `taste-elicitation`:

```bash
claude plugin marketplace add danielrosehill/Claude-Code-Plugins
claude plugin install taste-elicitation@danielrosehill
```

Then ask for it: "learn my taste in non-fiction books".

- `elicit-taste` builds the deck, opens the form and waits for you to finish.
- `write-preferences` turns the answers into the document.

The form runs on your own machine and needs only Python 3. Without the plugin, any agent can write a deck in the [documented format](recipes/README.md#deck-format) and run `scripts/taste.py`.

## Recipes

How to run the pattern in a given domain, recorded in [`recipes/`](recipes/):

- [Documentaries](recipes/documentaries.md) (worked example)
- [Non-fiction books](recipes/non-fiction-books.md)
- [Courses](recipes/courses.md)
- [UI design](recipes/ui-design.md)
- [AI interaction](recipes/ai-interaction.md): choose between replies and get a matching system prompt. It has [its own repo and plugin](https://github.com/danielrosehill/AI-Interaction-Preference-Elicitation)
- [Office design](recipes/office-design.md), using generated images

## Other domains

The loop stays the same. The card and the reasons change.

| Domain | What a card shows | Example reasons | Output |
|---|---|---|---|
| Movies and documentaries | Title, year, short synopsis | Subject, pace, tone, length | `user-movie-preferences.md` |
| Fonts | The same text set in each typeface | Weight, width, formality, legibility | `user-font-preferences.md` |
| Interior design | A photo or render of a room | Colour, materials, clutter, light | `user-interior-design-preferences.md` |
| Visual language | A page, poster or interface | Layout, contrast, density, era | `user-visual-preferences.md` |

Visual domains may benefit most, because the words for describing them are often specialist ones. You react to the picture and the agent supplies the vocabulary: "humanist sans-serif, generous spacing, low contrast".

## Another interface: voice surveys

Idea, not built. You get a phone call with movie recommendations for tonight. The voice agent proposes two films, and you can interrupt at any point: "No, that's not what I like, I've had enough of true crime." It takes the reason, or asks for one, and uses it to choose the next two.

It feels like asking a friend what to watch, while the survey happens underneath. The call is recorded, and the transcript is turned into the same `responses.json` the form produces, so the document step stays the same.

This may work better than the form. People give more reasons when they talk than when they tap, and reasons matter most here. It suits films, books and courses. Images need a screen, and so do AI replies that are judged on layout.

The design is in the [Feedback roadmap](https://github.com/danielrosehill/Feedback/blob/main/ROADMAP.md#10-voice-surveys-idea-2026-12-20-nothing-built), as a way to run any of its list forms by voice.

## Why it might work

- **Reacting is easier than describing.** You don't have to know in advance which parts of your taste matter.
- **Dislikes get recorded.** People tend to leave them out when describing themselves.
- **The output is portable.** It is plain text that you can read, edit and give to any agent, unlike a profile locked inside one service.
- **Claims can be checked.** Each one traces back to specific reactions.

## Prior art

- **Preference elicitation** is an established topic in recommender systems, including asking new users to rate a few items to get past the cold-start problem. There, the result is usually a model's internal state. Here it is a readable document.
- **[Eliciting Human Preferences with Language Models](https://arxiv.org/abs/2310.11589)** (Li et al., 2023) has a language model draw out preferences through questions and examples.
- **[Book-Recs](https://github.com/danielrosehill/Book-Recs)** is a related plugin that builds a taste profile from reading history and verdicts on books.

## Open questions

- Is 50 the right number? The agent could stop once new responses no longer change the document.
- Should the pool be fixed up front, or should each batch of 10 target what is still unclear?
- How should "seen it and liked it" be weighed against "sounds great"? One is experience and the other is a guess.
- How do you separate lasting taste from tonight's mood?
- Does the document work? One test is to hold back some responses and see whether an agent given only the document can predict them.
- When should it be refreshed as taste changes?

## Status

As of 2026-12-20 the form, the plugin and the documentary example exist. The example's answers are simulated, so whether the resulting document improves recommendations for a real person is untested. The other recipes are ideas.

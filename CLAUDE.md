# Taste Elicitation Pattern

Write-up of the pattern (`README.md`) and the `taste-elicitation` plugin that runs it.

- `scripts/taste.py`: form engine (check, build, serve, summary). Standard library only.
- `templates/form.html`: the page. `/*STATE*/null` is replaced with the deck; keep it on one line. `AI-Interaction-Preference-Elicitation` carries copies of this file and `taste.py` (as `scripts/form.py`), so copy changes there.
- `recipes/`: one file per domain; `recipes/README.md` holds the deck format.
- `examples/documentaries/`: worked example. The responses are simulated and must stay labelled as such.
- `scripts/overlay-paths.sh`: copied from danielrosehill/Public-Plugin-Private-Overlay. Change it there first.

After changing `form.html` or the example deck, rebuild `examples/documentaries/form.html` (command in its README).

Real users' responses never go in this repo. Release tier: small (`v1.0`).

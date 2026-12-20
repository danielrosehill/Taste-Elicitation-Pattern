# Worked example: documentaries

The whole loop, from deck to document.

| File | What it is |
|---|---|
| [`deck.json`](deck.json) | 50 real documentaries, each with reasons written for that film and hidden `probes` saying what the card tests |
| [`form.html`](form.html) | The same deck as one self-contained page. Download it and open it in a browser |
| [`responses.json`](responses.json) | **Simulated** answers from an invented viewer, in the format the form exports |
| [`user-documentary-preferences.md`](user-documentary-preferences.md) | The preference document written from those answers |

Years, directors and running times were checked against Wikipedia and Wikidata on 2026-12-20, except two running times: *Shoah* is approximate because versions differ, and *Won't You Be My Neighbor?* has none listed on Wikidata.

Run it with your own answers, from the repo root:

```bash
python3 scripts/taste.py serve examples/documentaries/deck.json --out my-responses.json
python3 scripts/taste.py summary examples/documentaries/deck.json my-responses.json
```

Rebuild the page after editing the deck:

```bash
python3 scripts/taste.py build examples/documentaries/deck.json -o examples/documentaries/form.html
```

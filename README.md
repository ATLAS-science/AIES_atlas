# AIES Authors Atlas

**Open the atlas: https://atlas-science.github.io/AIES_atlas/**

A map of the people of **AIES, the AAAI/ACM Conference on AI, Ethics, and Society**: what artificial intelligence does to people and how to keep it
fair, for example: may a program decide who gets a loan?

- Every circle is a person who took part in AIES.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's AIES papers and co-authors.
Type a name or a word of a title in the search box.

## What is inside

All 8 conferences, from the first one in 2018 to 2025: the papers and the student abstracts (shown as posters). The first three met
together with [AAAI](https://github.com/ATLAS-science/AAAI_atlas).

The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

## Where the data come from

- [dblp](https://dblp.org/db/conf/aies/), the computer science bibliography (dump of 2026-12-28, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles.
- [AAAI Press](https://ojs.aaai.org/index.php/AIES/issue/archive) (since 2024) and the [ACM Digital Library](https://dl.acm.org/conference/aies): the
  books that dblp lists.

## What is missing

- The keynotes, panels and session chairs: the proceedings list the papers only.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/AIES_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page and its data |
| `data/programs/aies<year>.txt` | the papers of one conference, one line each, with the sections of the proceedings |
| `data/workshops.yaml` | the list of conferences: number, dates, place |
| `data/sources/parts.tsv` | which works belong to AIES, their kind and section |
| `tools/import_dblp.py` | writes the programme files |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.

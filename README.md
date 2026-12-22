# SCCM Authors Atlas

**Open the atlas: https://atlas-science.github.io/SCCM_atlas/**

A map of the people of **SCCM, the Workshop on Security for Custom Computing Machines**: a workshop on the security of FPGAs and other custom chips: how secrets can leak from them, and how to protect them.

- Every circle is a person who took part in SCCM.
- The programme has talks only, no written papers, so a line joins people who organized the workshop or gave a talk together.

Click a circle to see what the person did at SCCM.
Type a name or a word of a title in the search box.

## A workshop with several hosts

SCCM has its own organizers. It met with FCCM in 2019 and 2022 (online), with ISFPGA in 2023 and with FPL in 2025.

| Host | Conference | Years |
|---|---|---|
| FCCM | The IEEE International Symposium on Field-Programmable Custom Computing Machines | 2019, 2022 |
| ISFPGA | The ACM/SIGDA International Symposium on Field-Programmable Gate Arrays | 2023 |
| FPL | The International Conference on Field-Programmable Logic and Applications | 2025 |

## Where the data come from

- The programme: the site of the workshop (https://sccm-workshop.github.io/). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- Every known edition is here.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.

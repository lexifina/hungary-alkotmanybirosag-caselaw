# Hungarian case law: the Constitutional Court of Hungary (Alkotmánybíróság)

The decisions of the Constitutional Court of Hungary (Alkotmánybíróság) as a git history: one file and one commit per decision, dated the day it was given (noon
Europe/Budapest). 12,960 decisions from 1990-01-24 to 2026-11-26. Source: Alkotmánybíróság, https://alkotmanybirosag.hu/ugykereso/ (api.alkotmanybirosag.hu); retrieved 2026-11-26.


Layout: `hatarozatok/<év>/<sorszám>-<év>-ab-hatarozat.md`, `vegzesek/<év>/<sorszám>-<év>-ab-vegzes.md`. 482 protected decisions (family, child, juvenile, capacity, health, sexual-offence and restraining-order matters) are left out entirely; 0 image-only PDFs (no text layer) are left out, not OCR'd; 0 decisions whose text carries no readable date line are dated 31 December of the year the court lists (`In-force-basis: year only`).

| Question | Command |
|---|---|
| A decision by docket | `grep -i 'Kfv.45054/2023' decision-index.tsv` |
| Decisions given in a window | `git log --since=2024-03-01 --until=2024-03-31 --format='%ad %an' --date=short` |

Commits: author = the court and the docket number (at an address that cannot exist); committer Lexifina. Every commit
is `Kind: court` with `In-force:` and `Decided:` (the decision day), `Court:`, `Docket:`, `Source:`.

Court decisions are not protected by copyright in Hungary (Szjt. 1. § (4)). Lexifina's work (layout, commits, tools):
CC0 1.0. Magyarul: [README.md](README.md).

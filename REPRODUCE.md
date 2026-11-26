# Reproducing this repository

```
python tools/ab.py all      # list + fetch into $HU_CASELAW_WORK
python tools/build.py alkotmanybirosag <empty folder> --today 2026-11-26 --retrieved 2026-11-26
```
Talalat?OpenAgent=&hatarozat_evszam=<year> lists each year; TalalatById?id=<id> gives the full text; 3 in flight.
Protected cases are dropped by tools/protect.py (cited provisions, then the head of the text).

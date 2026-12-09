# journalcheck.github.io

**JournalCheck: check a journal before you send it your paper.** Live at **<https://journalcheck.github.io/>**.

A free, open-source checker for predatory and hijacked journals. It tests a journal against 21 indicators from OpenAlex, Crossref, DOAJ, domain records, the journal's own website and public lists; a rule engine and a machine-learning model score the same evidence, and every verdict shows the evidence behind it.

[![JournalCheck home page](img/readme-hero.webp)](https://journalcheck.github.io/)

This repository holds the published copy of the site, served by GitHub Pages with no build step and no server: the live check, the dataset browser and *Where to submit* all run in the visitor's browser. Code, dataset and results are in [journalcheck/journalcheck](https://github.com/journalcheck/journalcheck); the site's source is its `docs/` folder, rebuilt with `python scripts/build_site.py`.

## Where to submit (beta)

`submit.html` suggests journals and computer-science conferences for a paper. Give it a PDF, or a title and abstract. Everything runs in the browser: the PDF is read on your device, and only the title, abstract and keywords go to [OpenAlex](https://openalex.org).

- **Fit:** the 50 published papers closest in meaning to yours, the share of each venue's recent output that matches your keywords, and how far its topics overlap your paper's subject.
- **Safety:** every journal goes through JournalCheck's registry rules. High-risk journals are removed; sudden output jumps and a thin track record are flagged.
- **Conferences:** deadlines, ranks and acceptance rates come from [ccfddl](https://github.com/ccfddl/ccf-deadlines) (MIT), rebuilt every Monday by `.github/workflows/refresh-conferences.yml` with `tools/build_conferences.py`, plus a hand-checked list of conferences in India (`data/conferences_extra.json`).
- **Evaluation:** 50 papers from 2025, each run with itself hidden from the search. The real conference was in the top 10 for 9 of 10 conference papers, and the real journal for 16 of 40 journal papers. Method, tooling and results are in [`eval/`](eval/).

It needs no server and no account. On a shared network, such as a campus, add a free OpenAlex API key under *Options*, because everyone on the network shares one small daily allowance.

# Motorsport Strategy Lab

**Race strategy across four championships** — by Mohammed Reda Medjadj

<p align="center">
  <img src="assets/banner.png" alt="Motorsport Strategy Lab -- race strategy simulator and decision audit across F1, WEC, IMSA and ELMS" width="100%">
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.22726130"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.22726130.svg" alt="DOI: 10.5281/zenodo.22726130"></a>
  <a href="https://github.com/mohammedmedjadj/Motorsport-Strategy-Lab/actions/workflows/tests.yml"><img src="https://github.com/mohammedmedjadj/Motorsport-Strategy-Lab/actions/workflows/tests.yml/badge.svg" alt="Test suite status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-E10600" alt="License: CC BY-NC-SA 4.0"></a>
  <img src="https://img.shields.io/badge/python-3.11%2B-00D9FF" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/tests-586%20passing-2ea44f" alt="586 tests passing">
  <img src="https://img.shields.io/badge/series-F1%20%C2%B7%20WEC%20%C2%B7%20IMSA%20%C2%B7%20ELMS-FFB800" alt="Series: F1, WEC, IMSA, ELMS">
</p>

<p align="center">
  <a href="https://mohammedmedjadj.github.io/Motorsport-Strategy-Lab/">Website</a> ·
  <a href="https://motorsport-strategy-lab.streamlit.app/">Live demo</a> ·
  <a href="paper/paper.pdf">Paper (PDF)</a> ·
  <a href="docs/full-readme.md">Full documentation</a> ·
  <a href="reports/">128 reports</a> ·
  <a href="briefs/">Briefs</a> ·
  <a href="https://doi.org/10.5281/zenodo.22726130">DOI</a>
</p>

Fitted tyre degradation, Bayesian neutralisation risk, measured pit loss and
track position, an exact multi-stop dynamic program and a Monte Carlo engine —
applied to Formula 1, WEC, IMSA and ELMS under one protocol, across seven car
classes. Then 1,280 real pit-stop decisions replayed against all of it, three
rule-of-thumb baselines scored on the same decisions, and confidence intervals
on every headline.

## The paper

[**What Formula 1 pit stops reveal about tyre compounds that public lap times do not**](paper/paper.pdf)
(7 pages; [LaTeX source](paper/main.tex))

Tyre-degradation slopes fitted to public lap times barely separate the dry
compounds: inside a stint the fuel burned nearly cancels the tyre's wear. The
pit stops teams made do better. Read as a replacement decision, the lap a team
chose implies a ratio of the new tyre's wear rate to the old one's, and that
ratio follows compound hardness in both directions (0.73 to a harder compound,
1.74 to a softer one), on the expected side for 79% of decisions against 48%
for the fitted slopes and 64% once each compound has its own baseline pace.
The analysis is exploratory, and the split by direction has been added to a
[prospective test](paper/prospective_protocol.md) on the 2027 season.

The rest of this page describes the whole project the paper comes from.

---

## What else is in the project

- **Fitted tyre slopes rarely carry over to a new season.** Only 5 of 51
  endurance circuit-classes and 3 of 22 F1 circuits clear a within-stint R² of
  0.2 (best: GT3 at Lime Rock, +0.573). Inside a stint, fuel burn nearly cancels
  tyre wear, so there is little signal to transfer.
  [Report](reports/cross_series/formal_tests.md)
- **A planner that knows the team's next stop lands close to the team.** Over
  352 F1 decisions it stops a median of +2 laps [+1, +4] from the pit wall. A
  rule that only balances tyre age does as well in 7 of 7 classes, so the
  agreement comes from the horizon and not from the tyre model.
  [Report](reports/f1/committed_strategy.md)
- **In endurance racing, the cost of a stop sorts the strategy.** None of the
  150 race-seasons with a pit loss above 22.5 s is tyre-limited.
  [Report](reports/cross_series/when_tyres_beat_fuel.md)

<p align="center">
  <img src="reports/figures/r3_audit_bias.png" alt="Model lap minus team lap, per class" width="70%">
</p>

**Run to the flag, a rule of thumb sits closer to real practice in 5 of the 7 classes; given the team's next stop, a rule with no fitted quantity ties the optimiser everywhere.**

| class | optimiser | B1 interval | B2 threshold | B3 fuel | optimiser, next stop fixed | ratio one, next stop fixed |
|---|---|---|---|---|---|---|
| Formula 1 | 10 | 11 | **7** | — | 4 | 4 |
| IMSA GTP | 9 | 9 | 54 | 14 | 2 | 2 |
| IMSA GTD | 12 | **7** | 18 | 14 | 2 | 2 |
| IMSA GTD PRO | 12 | **9** | 33 | 15 | 2 | 2 |
| WEC Hypercar | 2 | 2 | 39 | **1** | 1 | 1 |
| ELMS LMP2 | **2** | 3 | 45 | 4 | 2 | 2 |
| ELMS LMP2 Pro/Am | 3 | **2** | 45 | 4 | 2 | 2 |

Median absolute lap error against the real stop. The first four columns are run
to the flag, on 1,263 of the audit's 1,280 decisions; bold marks the best of
them. B1 uses no fitted quantity at all, only the race length and the number of
stops the tank forces. The last two columns are given the team's own next stop.

Closer to what teams did is not the same as better. Everything here scores
agreement with practice, never which plan was faster.

## Quick start

Everything except two Kaggle-fed layers runs offline from the clone. No API key,
no account, no download.

```bash
git clone https://github.com/mohammedmedjadj/Motorsport-Strategy-Lab.git
cd Motorsport-Strategy-Lab && pip install -r requirements.txt
python scripts/run_baseline_comparison.py
```

That replays 1,263 real decisions and prints the table above. About a minute.

```bash
python scripts/run_formal_tests.py       # intervals on every headline result
python scripts/make_headline_figures.py  # the headline figures
streamlit run demo/app.py                # after pip install -r demo/requirements.txt
```

Or open the deployed one: **<https://motorsport-strategy-lab.streamlit.app/>**. Seven panels, one per modelled class,
running the same simulator and the same fitted models the reports use.
Deployment notes: [`deploy/streamlit/`](deploy/streamlit/README.md).

## What underwrites it

No fabricated data anywhere. Every quantity is measured from published timing or
absent, and where a source lacks something that is a stated limitation rather
than a patched gap. Standard errors are cluster-robust throughout, on the
driver-race, referred to t(G−1).

Two estimators were built for this work, validated on synthetic races, and then
withdrawn when they failed on real fields. Both withdrawals are written up.

Every artifact derived from committed data is regenerated in CI, which fails on
any difference between the working tree and the repository — including files a
generator wrote that were never committed, a blind spot that once allowed three
weeks of silent drift. The paper contains no numbers of its own: every quantity
is a macro generated from the artifacts, so the manuscript cannot drift from the
data.

590 tests, including one file whose only job is to recompute each published
headline and assert the result appears in the document publishing it.

## Where the evidence is thin

The Limitations section, and it is generated rather than written: a script
walks the artifact behind each headline claim and counts what sits under it.
Published numbers do not all rest on the same weight of evidence and a results
table cannot show which is which, so this is what lets a reader weigh them one
at a time. Full report in
[`reports/cross_series/thin_evidence.md`](reports/cross_series/thin_evidence.md).

The 22.5 s cheap-stop threshold is a maximum set by a single race; drop that race
and it moves to 13.2 s. Lime Rock GTD PRO's +0.497 transfer score is the mean of
two folds that run from +0.357 to +0.638. The 14-fold track-position range has
three races behind its high end, at a circuit first run in 2023. And the
audit's original run-to-flag gap was not a fair comparison: the model was offered
every remaining lap while a pit wall chooses inside a plan it has already
committed to. The committed replay is the fix, and once it is applied a rule with
no fitted quantity agrees with teams as well as the model does.

## Where it sits in the literature

There is a real body of work here, from Bekker and Lotz in 2009 through
Heilmeier's group at TUM, dynamic-programming treatments by Carrasco Heine and
Thraves, a Stackelberg formulation by Aguad and Thraves, and a recent wave of
learning-based approaches. Seventeen papers, verified against their publication
records, are catalogued in
[`reports/cross_series/related_work.md`](reports/cross_series/related_work.md).
One of them is an unreviewed preprint and the table says so in its row.

The modelling here is simpler than most of them. What that literature does not
do is validate: almost nobody tests whether the fitted parameters predict a
season they were not fitted to, and nobody confronts the optimiser with what
teams actually did at scale. The contribution is the validation, not the
machinery.

## Repository

```
src/          degradation, safety_car, simulator, audit, stats, weather, reporting
scripts/      one per pipeline stage; run_*.py write artifacts, make_*.py write figures
data/derived/ every committed artifact, one directory per series
reports/      128 documents, one branch per class, plus figures/ and cross_series/
paper/        paper.pdf, main.tex (no digits) + numbers.tex (generated)
docs/         the website, and the long README
briefs/       one-page briefs and a FastF1 issue report
demo/         Streamlit app over the real simulators, driven headlessly by tests
```

Detail on any of it: [`docs/full-readme.md`](docs/full-readme.md).

## Data and licence

Formula 1 timing from [FastF1](https://github.com/theOehrly/Fast-F1). Endurance
timing from [`tobil/imsa`](https://huggingface.co/datasets/tobil/imsa), MIT,
curated by the IMSA Data Scraper Project from IMSA WeatherTech official
results. Weather from Open-Meteo. Two further layers read a
Kaggle export this repository does not redistribute and whose licence is not
yet recorded, described in
[`data/external/README.md`](data/external/README.md).

Released under CC BY-NC-SA 4.0, which covers this project's own code, models
and derived output. It does not reach the upstream sources, and the
non-commercial term in particular cannot be imposed on MIT-licensed material —
see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

Archived on Zenodo, and through it in Software Heritage and OpenAIRE. Two DOIs,
and they are not interchangeable. Cite
[`10.5281/zenodo.22726130`](https://doi.org/10.5281/zenodo.22726130) to point at the project — it resolves
to whatever the newest version is. Cite
[`10.5281/zenodo.24246810`](https://doi.org/10.5281/zenodo.24246810) when you need the exact state a result
came from: that one is frozen at v1.3.0 and will not move under you.

GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff) and
produces the v1.3.0 citation.

# trawl: your own daily literature feed

Every day trawl collects new bioRxiv and medRxiv preprints and new journal
articles (Crossref and PubMed), has Claude grade each abstract against a
description of your research, and lists the few worth reading in this
repository's README: title, journal, date, a one-line finding and a one-line
reason it matters to you. Everything it selects is also kept in a
month-by-month archive.

Two rows from a test feed set up for coral reef microbiomes:

| Grade | Paper | Source | Published | Key finding | Why it matters |
|---|---|---|---|---|---|
| High | [Double threat: Benzo[a]pyrene and warming trigger more-than-additive coral bleaching ...](https://doi.org/10.1016/j.marpolbul.2026.120681) — Pei Y et al. | Mar Pollut Bull | 2026-12-11 | In *Pocillopora damicornis*, sub-lethal warming disrupts BCAA metabolism, ER protein processing and symbiotic bacteria before visible bleaching. | Shows pre-bleaching bacterial shifts; useful for early-warning indicators, though it is a pollutant experiment, not a field heatwave study. |
| High | [Marine heat waves in vulnerable coral reef regions are skillfully predictable on multi-year timescales](https://doi.org/10.1038/s41467-026-78279-1) — Karwat A et al. | Nat Commun | 2026-10-27 | Heatwave frequency and intensity are predictable months to years ahead across 12 reef regions. | Informs when to sample before, during and after a heatwave; no microbial data, so not core. |

Grades are **Core** (directly on one of your research lines) and **High** (not a
direct hit, but the method transfers or the finding is worth knowing); everything
else is left out.

It runs on GitHub Actions. Nothing runs on your computer, and you write no code.
The code lives in [trawl-engine](https://github.com/marveloushaotian/trawl-engine);
this repository only holds your description, your settings and your results.

## Setting it up (about ten minutes)

You need a GitHub account and an Anthropic API key (`sk-ant-...`). If someone
gave you a key, it belongs only in the repository secret of step 2: never paste
it into a file, an issue or a commit, because the repository may be public.

1. **Make your own copy.** At the top of the template's page, click
   **Use this template > Create a new repository**. Give it a name, choose public
   or private, and create it. Public is simplest: Actions minutes are free and
   unlimited. A private repository has 2,000 free minutes a month, which the
   daily runs fit into easily, but a long backfill does not.

2. **Add the key.** In your new repository: **Settings > Secrets and variables >
   Actions > New repository secret**. Name: `ANTHROPIC_API_KEY`. Secret: the key.
   Only workflows in your repository can read it; nobody sees it, you included.
   Optionally add `NCBI_API_KEY` too (a free key from your NCBI account), which
   makes PubMed queries more reliable.

3. **Describe your research.** Go to **Actions > Set up > Run workflow** and fill in:
   - *description*: one paragraph, in any language (see below);
   - *examples* (optional, and the best thing you can add): DOIs of 3-10 papers you
     would always want to read, e.g. `10.1038/s41586-024-07000-1 10.1101/2025.01.02.123456`.
     Set up reads their abstracts and shapes the profile so that papers like them
     are graded Core;
   - *journals* (optional): journals whose every article you want, by full name,
     separated by semicolons, e.g. `Nucleic Acids Research; mBio`. Set up adds
     them to whatever it proposes;
   - *language*: the language of the one-line finding and reason (`en`, or a language name such as `Finnish`);
   - *timezone*: where you are, e.g. `Europe/Helsinki`; the feed's day starts at your midnight.

   Set up runs for about five to ten minutes. Claude writes your research profile
   (`config/profile.md`) and the list of places to look (`config/sources.yaml`),
   every journal is checked against Crossref, and a first screen of the last
   seven days fills this README. The run's summary page reports what was written
   and roughly how many papers a day the feed will see.

4. **Read what it wrote.** Open `config/profile.md` and `config/sources.yaml`
   and fix anything that is off: click the file, then the pencil icon, edit,
   and commit. The next run uses your edits.

From then on it runs by itself once a day. If Actions shows a run did nothing,
that is normal: the schedule fires every hour and only the first trigger of the
day does the work.

### Writing the description

The profile is drafted from it, so the more concrete, the better. Say:

- your field and the systems you study (organisms, environments, cohorts);
- the data you work with and the methods you use or build;
- your current projects, most important first;
- what is near your field but **not** interesting to you.

> I am a postdoc in computational microbial ecology. I study plasmids and phages
> in the infant gut using short-read metagenomes from a longitudinal cohort of
> several hundred children. I care most about how plasmids persist and turn over
> within a child, how to detect and quantify plasmids in metagenomes when
> reference sequences overlap, and tools that link plasmids to their bacterial
> hosts. Methods I can reuse from other fields are welcome. I do not work on
> eukaryotic or human viruses, clinical isolate outbreaks, or wet-lab protocols.

## Changing what it selects

- **How much you see**: `show` in `config/sources.yaml`.
  - `show: [core]`: only papers squarely on your research lines;
  - `show: [core, high]`: also transferable methods and findings (the default);
  - `show: [core, high, medium]`: also papers just below High, worth a glance.

  Core and High are always graded and kept, so you can switch between the first
  two at any time and earlier days are listed again. Medium is graded only while
  it is in the list, from the next run on.

- **The easiest way: tell it what it got wrong.** Run **Actions > Tune** with the
  links (or DOIs) of papers it listed that you did not want, papers you wanted that
  it missed, and a sentence on why. Claude proposes a change to your profile, then
  grades about 200 recent papers with the old and the new profile side by side. The
  change is saved only if your papers now go where you want and the daily list would
  not balloon; the run's summary page shows what changed and every number. A run
  takes about ten minutes and costs well under a dollar. Tick *undo* to put back the
  profile from before the most recent Tune.
- **What counts as worth reading** lives only in `config/profile.md`. Edit it in
  plain words: add a research line, give an example of a paper you want, name a
  kind of paper you keep getting and do not want. The next run uses it.
- **Where it looks** lives in `config/sources.yaml`: `journals_all` (every article
  graded), `journals_filtered` (broad journals, only articles matching
  `topic_terms`), `biorxiv_categories`, and `keyword_sets` searched across all of
  PubMed and medRxiv. To add a journal, run **Add journals** (below) with its
  name; to remove one, delete its line.
- **Too many papers, or too far from your work?** Say so in the profile, in one
  sentence (or with Tune): "Papers on other hosts are High only when the method applies directly
  to corals." A first draft is usually too generous with High.
- A change applies to papers graded from then on. A paper is graded once and
  never again, so the papers already listed keep their grades.
- **Start over**: run Set up again with *overwrite* ticked. The same rule holds:
  the new profile grades new papers.

## Other things you can run (Actions tab)

- **daily > Run workflow**: run now instead of waiting. *dry_run* runs everything
  and commits nothing, which is a safe way to test a change.
- **Add journals**: give full journal names separated by semicolons. Each is
  looked up and its ISSNs written to `config/sources.yaml`; a name that matches no
  journal is reported on the run's summary page, not guessed. Tick *filtered* for
  a broad journal, to grade only its articles on your topic.
- **backfill**: screen past months into the archive, e.g. `2025-01..2025-12`.
  About $1 a month of papers. A paper is never graded twice, so re-running a
  month costs nothing.

## Reading it in a feed reader

Each run also writes `feed.xml`, an RSS feed of the same papers. The README's
last lines give its address; paste it into any feed reader (Feedly, Inoreader,
NetNewsWire, Thunderbird, ...). This works for a public repository only: a feed
reader cannot open a private one.

## Cost

About $0.0002 per paper graded. A daily run grades a few hundred papers, so a
few cents a day, under $2 a month. A run grades at most 900 papers
(`max_candidates` in `sources.yaml`). Set up itself costs well under a dollar; its
summary page shows the exact amount.

## When something looks wrong

- **No list today**: GitHub sometimes delays scheduled runs by hours. Look at
  Actions; a run that says "already ran" or "last run was ... ago" is fine.
- **A red run**: open it and read the failed step. "Add an ANTHROPIC_API_KEY
  secret" means step 2 is missing or the name is misspelled.
- **"This feed is not set up yet"**: run Set up.
- **Scheduled runs stopped**: GitHub pauses schedules in repositories with no
  activity for 60 days. The daily commits normally prevent that; if it happens,
  open Actions and re-enable the daily workflow.

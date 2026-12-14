# trawl: your own daily literature feed

Every day trawl collects new bioRxiv and medRxiv preprints and new journal
articles (Crossref and PubMed), has Claude grade each abstract against a
description of your research, and lists the few worth reading in this
repository's README: title, journal, date, a one-line finding and a one-line
reason it matters to you. Everything it selects is also kept in a
month-by-month archive.

It runs on GitHub Actions. Nothing runs on your computer, and you write no code.
The code lives in [trawl-engine](https://github.com/marveloushaotian/trawl-engine);
this repository only holds your description, your settings and your results.

## Setting it up (about ten minutes)

You need a GitHub account and an Anthropic API key (`sk-ant-...`).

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
   - *language*: the language of the one-line finding and reason (`en`, `zh`, `fi`, ...);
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

- **What counts as worth reading** lives only in `config/profile.md`. Edit it in
  plain words: add a research line, give an example of a paper you want, name a
  kind of paper you keep getting and do not want. The next run uses it.
- **Where it looks** lives in `config/sources.yaml`: `journals_all` (every article
  graded), `journals_filtered` (broad journals, only articles matching
  `topic_terms`), `biorxiv_categories`, and `keyword_sets` searched across all of
  PubMed and medRxiv. A journal entry needs its ISSNs:
  `- {ta: "mBio", issn: [2150-7511]}`.
- **Start over**: run Set up again with *overwrite* ticked.

## Other things you can run (Actions tab)

- **daily > Run workflow**: run now instead of waiting. *dry_run* runs everything
  and commits nothing, which is a safe way to test a change.
- **backfill**: screen past months into the archive, e.g. `2025-01..2025-12`.
  About $1 a month of papers. A paper is never graded twice, so re-running a
  month costs nothing.

## Cost

About $0.0002 per paper graded. A daily run grades a few hundred papers, so a
few cents a day, under $2 a month. A run grades at most 900 papers
(`max_candidates` in `sources.yaml`). Set up itself costs a few cents.

## When something looks wrong

- **No list today**: GitHub sometimes delays scheduled runs by hours. Look at
  Actions; a run that says "already ran" or "last run was ... ago" is fine.
- **A red run**: open it and read the failed step. "Add an ANTHROPIC_API_KEY
  secret" means step 2 is missing or the name is misspelled.
- **"This feed is not set up yet"**: run Set up.
- **Scheduled runs stopped**: GitHub pauses schedules in repositories with no
  activity for 60 days. The daily commits normally prevent that; if it happens,
  open Actions and re-enable the daily workflow.

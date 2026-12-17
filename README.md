# trawl: your own daily literature feed

Every day trawl collects new papers from PubMed, bioRxiv, medRxiv and the journals
you choose. Claude reads each abstract and grades it against a description of your
research, and only the papers worth your time make the list, each with a one-line
key finding and a note on why it matters to you.

**[Create your own copy →](https://github.com/new?template_name=trawl-feed-template&template_owner=marveloushaotian)**
About 15 minutes in the browser: no code, nothing to install. It costs about
$0.15 to set up and $1–2 a month to run, paid with your own Anthropic API key.

What you get:

- **A web page** with the last two weeks and the whole archive: search, a filter by
  grade, read marks, and keys to move through it. Also an RSS feed, and the list on
  your repository's front page.
- **👎 / 👍 on every paper.** Once a week the feed turns your clicks into a change to
  what it selects, and checks that the change will not flood or empty your list.
- **Forms for everything else**: add or remove journals, change settings, undo a
  change, screen past months. Names, links and titles can be typed loosely; every
  answer says how it read them.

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

## Setting it up (about 15 minutes)

You need a GitHub account and an Anthropic API key (`sk-ant-...`). If someone
gave you a key, it belongs only in the repository secret of step 2: never paste
it into a file, an issue or a commit, because the repository may be public.

1. **Make your own copy.** Click
   [Create your own copy](https://github.com/new?template_name=trawl-feed-template&template_owner=marveloushaotian)
   (or **Use this template > Create a new repository** at the top of this page).
   Give it a name, choose **Public**, and create it. On a free GitHub account the
   web page and the RSS feed need a public repository, and Actions minutes are
   unlimited there. A private repository works too, without them.

2. **Add the key.** Use the key you were given, or get one at
   [console.anthropic.com](https://console.anthropic.com). In your new repository: **Settings > Secrets and variables >
   Actions > New repository secret**. Name: `ANTHROPIC_API_KEY`. Secret: the key.
   Only workflows in your repository can read it; nobody sees it, you included.
   Optionally add `NCBI_API_KEY` too (a free key from your NCBI account), which
   makes PubMed queries more reliable.

3. **Describe your research.** In your repository, open **Issues > New issue >
   Set up** and fill in the form:
   - *Your research*: one paragraph, in any language (see below);
   - *Papers you would always want to read* (optional, and the best thing you can
     add): 3-10 papers, one per line, as links (journal, PubMed, bioRxiv), DOIs,
     PMIDs or just their titles. Your profile is shaped so that papers like them are
     graded Core;
   - *Journals whose every article you want* (optional): one per line; full names,
     abbreviations (`NAR`) and small typos are all fine;
   - *Language* of the one-line finding and reason (`en`, or a name such as `Finnish`),
     and your *Timezone*: your city or country, e.g. `Helsinki`.

   Press **Create**. In about ten minutes the issue gets an answer: what was written,
   which journals and example papers were found and what each name was read as, and
   roughly how many papers a day the feed will see.
   Claude writes your research profile (`config/profile.md`) and where to look
   (`config/sources.yaml`), and a first screen of the last seven days fills the
   repository's front page.

4. **Turn on the web page.** **Settings > Pages**, *Deploy from a branch*, branch
   `main`, folder `/docs`, Save. The answer in step 3 links there and gives the
   page's address.

From then on it runs by itself once a day. You change it with the same kind of
forms, below; you never need to edit a file, though you can.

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

Everything below is a form under **Issues > New issue**. Fill it in, press
**Create**, and the answer appears in the same issue a few minutes later (GitHub
also emails it to you).

- **👎 / 👍 next to every paper.** Click 👎 on a paper you did not want or 👍 on one
  you want more of: a form opens with the paper already filled in; add a sentence
  on why if you like, and press **Create**. For a paper the feed missed, open
  **More like this** and paste its link. Feedback is collected and applied once a
  week (Mondays), or at once with **Apply my feedback now**.

  Applying works like this: Claude proposes the smallest change to your profile that
  puts these papers where you want them, then grades about 200 recent papers with
  the old and the new profile side by side. The change is saved only if the daily
  list would neither balloon nor drop many papers it listed recently; otherwise your
  feedback stays open for the next try. The answer shows what changed and every number. About ten
  minutes, well under a dollar. **Undo the last tune** puts the old profile back.
- **Settings**: how much is listed (Core only; Core and High, the default; or also
  Medium, papers just below High), the language, the timezone and the title. Core
  and High are always graded and kept, so switching between the first two relists
  earlier days at once. Medium is graded from the next run on.
- **Add journals** and **Remove journals**: one name per line; full names,
  abbreviations and small typos are all fine. The answer says what each name was
  read as; a name close to several journals is not guessed, and the answer lists
  them so you can pick. Tick *broad journals* to grade only their articles on your
  topic.
- **Backfill past months**: screen past months into the archive, e.g.
  `2025-01..2025-12`, at about $1 a month. A paper is never graded twice.
- **Set up** again with *Replace* ticked starts over with a new description.

A change applies to papers graded from then on; papers already listed keep their
grades. You can also edit `config/profile.md` (what counts as worth reading, in
plain words) and `config/sources.yaml` (where it looks) directly: click the file,
then the pencil icon.

Only you (and collaborators you add) can use these forms: issues opened by anyone
else are ignored, so a public repository cannot spend your key.

**Run now** instead of waiting: **Actions > daily > Run workflow**; tick *dry_run*
to run everything and commit nothing.

## Reading it

- **As a web page** (the easiest to read): turn on GitHub Pages once. In your
  repository, **Settings > Pages**, under *Build and deployment* choose *Deploy from
  a branch*, branch `main`, folder `/docs`, and Save. A minute later the page is at
  `https://<your-user>.github.io/<repository>/`; the README's last lines give the
  exact address. It shows the recent days and the whole archive, with search, a
  filter by grade, 👎 / 👍 on every paper, and read marks kept in your browser
  (keys: `j` / `k` to move, `o` to open, `x` to mark read). Anyone with the address
  can open it. On a free GitHub account, Pages works for public repositories only.
- **In a feed reader**: each run also writes `feed.xml`, an RSS feed of the same
  papers. The README's last lines give its address; paste it into any feed reader
  (Feedly, Inoreader, NetNewsWire, Thunderbird, ...). This works for a public
  repository only: a feed reader cannot open a private one.
- **On GitHub**: the repository's front page lists the last two weeks, and
  `archive/` has every month.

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
- **"This feed is not set up yet"**: open the Set up form (Issues > New issue).
- **A form got no answer**: look at Actions > forms. Forms work only in your own
  copy, not on the template.
- **Scheduled runs stopped**: GitHub pauses schedules in repositories with no
  activity for 60 days. The daily commits normally prevent that; if it happens,
  open Actions and re-enable the daily workflow.

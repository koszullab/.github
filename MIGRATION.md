# Migration plan

What each repository has to change to follow `CONVENTIONS.md`, in which order, and what users may
notice. It was written from these commits, on 26 November 2026:

| Repository | Commit |
|---|---|
| chromosight | `2e6bf59` |
| hicstuff | `3cf59f9` |
| instaGRAAL | `e4906fc`, with #53 and #54 taken as merged (`42d23ac`); they merged as `07b36f0` and `6031add` |
| metaTOR | `af54142` |
| metacooler | `8c650e7` |
| chromosomix | `60d32e6` |
| tinymapper | `cf09301` |

For instaGRAAL, two open pull requests were taken as merged. Both have merged since (26 November), squashed
into `master`, whose head is `6031add`:
- **#54** moves the documentation to Zensical on GitHub Pages;
- **#53**, which #54 is stacked on, adds `instagraal-refine` and makes pycuda a `gpu` extra.

The checkouts don't show repository settings, secrets or bioconda recipes. Where an item depends on one,
it says to check.

Each item has an **effort** and a **break** level:
- **Effort:** S is up to half a day, M up to two days, L longer.
- **Break,** what users may notice:
  - **no:** nothing a user could notice;
  - **soft:** a warning, or a change no working setup depends on;
  - **yes:** an incompatible change;
  - **conda** or **docker:** affects only that channel.

**Each repository gets one pull request**, holding all of its items. That covers its section of phases 2
to 4, its log and report items (R-1 to R-8), and its cross-repository jobs (X-1, X-2). chromokit gets one
too, before them, holding the report kit (R-0) and the template (2.T). The phases list what goes in each
pull request; "Order" says how the pull requests land.

## Status, 8 December 2026

Checked on 8 December against the repositories' heads and tags, PyPI, npm, ghcr.io, bioconda's repodata and
bioconda-recipes (its recipes, and the branches of its bot), and, for chromokit, metacooler, hicstuff and
metaTOR, the GitHub API (open pull requests and the checks on the heads). The GitHub pages of instaGRAAL,
chromosight, tinymapper and chromosomix (releases, Actions, open pull requests) were read on 7 December.
**The maintainer's word, 7 December:** the Codecov token is an organisation secret; every package has a
trusted publisher on PyPI; every site builds from GitHub Actions; no ruleset is wanted. What was left to the
maintainer comes from the final reports of the sessions. **Not checked:** CI on the heads of instaGRAAL,
chromosight, tinymapper and chromosomix since 7 December, R-universe (not reachable), the settings of every
repository but metacooler, hicstuff, metaTOR, chromokit and `.github`, and Zenodo.

| Step | State |
|---|---|
| `.github` repositories (0.1) | Done |
| chromokit: the report kit (R-0) and the template (2.T) | v0.2.0 and v0.2.1 (26 November), v0.2.2 (5 December) and **v0.3.0** (6 December, #6: release candidates, `X.Y.ZrcN`). The fixes that sessions 5 to 7 found in the template are not in v0.3.0; **v0.3.1 makes them all, on a branch** (10 December, below; 2.T, X-8). Nothing on `main` since v0.3.0; Dependabot's #3 and #4 (lucide-static, simple-icons) are open |
| metacooler (MC-1 to MC-6, R-1, R-4, X-1, X-7) | Done and released: 0.5.0, 0.5.1 and **0.6.0** (6 December, #45: dendrograms), on PyPI and GitHub. X-7 merged (#44). Since 0.6.0, README tweaks only. **Bioconda has 0.5.1:** BiocondaBot's update to 0.6.0 (bioconda-recipes#72901) builds as it is, and B.6's recipe also aligns two floors. Its `pyyaml>=6.0.4` cannot be followed: conda-forge has 6.0.3 (X-8, fix 13). Open: MC-5's Zenodo step |
| hicstuff (HS-1 to HS-6, R-1, R-3, X-2, X-7) | Done. 4.1.0 is on PyPI, ghcr.io and bioconda. **#148 merged on 8 December**, outside this plan: `pipeline` and `cutsite` infer the enzymes without `-e` (breaking), `hicstuff enzyme`, `cutsite -m single`, `cutsite` 60 times faster, and a new dependency, `isal>=1.5.1`; a map stores its enzymes in its metadata, which metaTOR's #116 reads. **Unreleased:** its changelog has *Breaking changes*, so the next release is 5.0.0, and its bioconda recipe must add `python-isal >=1.5.1`, which the bot's update will not. Dependabot's #144 and #146 are open; the head's checks are green |
| metaTOR (MT-1 to MT-5, R-1, R-2, X-2, X-7) | #106, #108, #110 and X-7 (#111) merged; #112 on 6 December (the dendrograms are stored, `metator scaffold` runs instaGRAAL's refine); on 7 December **#113** (breaking: Python ≥ 3.11, NumPy ≥ 2, pandas ≥ 2.2.2, SciPy ≥ 1.13; `instagraal>=0.3.0` is a dependency, no longer the `scaffold` extra, and `pipeline` scaffolds by default; the lock takes filelock 4.3.3, which fixes the Dependabot alert), **#114** (an end-to-end CI job; the docs make the map with `hicstuff -m cutsite -a bwa`, from PyPI alone), **#115** (the report shows the dendrograms and the scaffolds) and 17179b2 (the documentation's URL is `/metaTOR/`: `/metator/`, the `docs_url` of `.copier-answers.yml`, is a 404; 2.T, fix 2). **#116 is open:** a run takes the enzymes from the map's metadata, which hicstuff writes since #148. The head's checks are green. **2.0.0 is not cut, at the maintainer's wish** (the latest tag, and PyPI, are at 1.4.0; `## Unreleased` holds 2.0's changelog). **Decided: the single commands keep their log files** (R-1). Open: MT-7, which waits for 2.0.0 and for an instaGRAAL recipe |
| instaGRAAL (IG-1 to IG-5, R-1, R-5) | **#56 and #58 merged. 0.3.0 released** on 6 December: `0.3.0rc1` (18:56 UTC, the first use of v0.3.0's candidates) then `0.3.0` (19:30), on PyPI, as a GitHub release (Latest; the candidate has none, as designed), tagged `v0.3.0`, and on ghcr.io (`0.3.0`, `latest`, which is the same image, and the CUDA variants 11.8.0, 12.4.1, 12.8.1 and 13.2.1). A docs fix on `master` since (5e8e41a). Open: #55, an outside contributor's fix of `instagraal-post` (since 27 November), and Dependabot's #57. Bioconda has no recipe, and metaTOR 2.0's will need one |
| chromosight (CS-1 to CS-7, R-1, R-6) | **#71 merged** and **1.7.0 released** on 6 December, on PyPI and as a GitHub release. **Bioconda has 1.6.3:** BiocondaBot's update to 1.7.0 (bioconda-recipes#72903) changes only the version and the checksum, so it keeps docopt, lacks hatchling, rich-click, click, jinja2, pyyaml and pandas, and says Python ≥ 3.6 and the Artistic license (chromosight has been MIT since 2020): its recipe is to be replaced by B.6's. Open: Dependabot's #72; three of Dependabot's security updates failed on 6 December (filelock, wcmatch, Pillow; not looked into) |
| tinymapper (TM-1 to TM-6, R-1, R-8, X-2) | **#5 and #10 merged**, **0.15.0 and 0.15.1 released** on 6 December, on PyPI and as GitHub releases. The conda lock still pins 0.14.25 (TM-3), and the bioconda recipe is a draft in #5's description (TM-7). Open: Dependabot's #6 and #9 |
| chromosomix (CX-1 to CX-6, R-1, R-7) | **#190 (5 December), #197 and #198 merged. 0.22.0 released** (6 December) on npm, PyPI (the widget's first release), ghcr.io and GitHub (the tag's release page; the list of releases still showed 0.21.0 as Latest on 7 December). **#199 merged on 8 December** (the R widget reads a map under a Windows short name), unreleased. The R package is numbered 0.99.0 and is not on Bioconductor; R-universe was not reachable. Open: Dependabot's #192 to #196, majors among them (electron 43 → 45, vite 6 → 8, @vitest/coverage-v8 3 → 5, @types/node 24 → 26) |
| 1.1 bioconda | Done for metacooler (0.5.1) and hicstuff (4.1.0). **BiocondaBot opened the updates of metacooler (0.6.0, bioconda-recipes#72901) and chromosight (1.7.0, bioconda-recipes#72903)**; chromosight's cannot build as it is (B.6). metaTOR has 1.3.10. instaGRAAL, tinymapper and chromosomix have no recipe; metaTOR 2.0's needs instaGRAAL's first (MT-7) |
| X-7 the migrated repositories to chromokit v0.2.2 | Done: metacooler#44, hicstuff#147 and metaTOR#111 merged on 5 December |

**Since 8 December,** checked on 10 December (heads, tags and PyPI; the GitHub API for metacooler,
hicstuff, metaTOR and chromokit):
- **metacooler 0.7.0** (PyPI, 10 December): #46 (links, scaffolds, marker genes and lineages in groups of
  their own), #47 (`--genomes`, `--contigs`, `--filter`) and #51 (the contigs' sequences in the map). Its
  floors of pyfaidx, pyyaml and hatchling are still the raised ones (2.T, fix 13). Dependabot's #49 (the
  lock alone) merged itself on 9 December, nine seconds after its last required check passed.
- hicstuff #149 (HinfI beside DpnII in Arima libraries); metaTOR #116 (the enzymes from the map), #117
  and #118; chromosomix #200 to #205. Nothing new in instaGRAAL, chromosight, tinymapper or chromokit's
  `main`.
- **X-8's three decisions are taken** (2.T, 12 to 14), **and v0.3.1 holds every template fix of 2.T.**
  chromokit's branch `js/chromokit-v0.3.1` makes the decisions (f1a5f13, ed806e4), then fixes 1 to 11 and
  the report kit's (9021a59), which were to be v0.3.2: there is no v0.3.2. No pull request is open for it.
  The maintainer turned the dependency graph on in tinyMapper, chromosomix and metacooler, and disabled
  the *Dependabot auto-merge* workflow (Actions) in tinyMapper, chromosight and instaGRAAL.
- **Merged on 10 December:** hicstuff #150 (the contigs' sequences stored in metacool maps) and metaTOR
  #119 (the contigs' bases read from the map, and stored in it).

**Lessons of sessions 5 to 7,** all in 2.T and X-8 unless said here:
- **Dependabot's auto-merge merges at once in a repository without a ruleset.** `gh pr merge --auto` has no
  required check to wait for: tinyMapper's #7 merged 18 seconds after #5, before any CI ran, raised the
  floors of pydantic, pyyaml and rich-click and brought ruff 0.17, which turned Lint red, and 0.15.0 was cut
  on top of it. 0.15.1 (#10) restored the floors. metacooler, hicstuff and metaTOR each have one ruleset and
  allow auto-merge; the others have none, and **the maintainer does not want one (7 December)**.
  **Decided on 10 December: no auto-merge without a ruleset** (2.T, fix 14). See 0.2.
- **Squash merges break `.git-blame-ignore-revs`** when a pull request holds a reformatting commit that the
  file names: chromosight's #71 was squash-merged, and the commit it names no longer exists on master.
- **BiocondaBot's updates change only the version and the checksum.** Bioconda's documentation says so: the
  auto-updater "does not yet know how to monitor changed dependencies". A release that changes its build or
  its dependencies needs its recipe edited before the bot's pull request merges: chromosight 1.7.0, and
  hicstuff's next (`python-isal`).
- **Dependabot raises runtime floors** (X-8, fix 13): metacooler's #38 and #40 (30 November) raised pyfaidx,
  pyyaml and hatchling, with no reason, before 0.5.1. pyyaml 6.0.4 is not on conda-forge, so metacooler's
  recipe cannot follow its metadata. **The cause, found on 10 December:** with no `versioning-strategy`,
  Dependabot raises the floors of a project whose description differs from its summary on PyPI. **Decided:
  Dependabot keeps the floors** (2.T, fix 13).

**Next,** in this order:
1. **Bioconda, in bioconda-recipes:** chromosight 1.7.0, whose recipe in the bot's #72903 is to be replaced by
   B.6's (or a pull request of yours supersedes it); metacooler 0.6.0, whose #72901 builds as it is (B.6
   aligns two floors). Then tinymapper 0.15.1 (relock its environment first, TM-3; TM-7) and instaGRAAL 0.3.0
   (1.1). metaTOR 2.0's recipe (MT-7) comes after instaGRAAL's.
2. **Pull requests that wait for a person:** instaGRAAL's #55, an outside contributor's since 27 November,
   and metaTOR's #116. Then Dependabot's: chromokit #3 and #4, hicstuff #144 and #146, instaGRAAL #57,
   chromosight #72, tinyMapper #6 and #9, and chromosomix #192 to #196, majors among them.
3. **X-8:** chromokit v0.3.1 is ready on `js/chromokit-v0.3.1`, with every template fix of 2.T: open its
   pull request, merge it and tag `v0.3.1`. The dependency graphs are on and the three auto-merge
   workflows disabled (10 December). Then update the six repositories with X-8's commands, sync their
   kits, and re-enable the *Dependabot auto-merge* workflow of tinymapper, chromosight and instaGRAAL.
4. **The maintainer's settings that are not reported done:** CodeQL default setup and private vulnerability
   reporting (0.2); deleting the Read the Docs projects (1.4); Zenodo (MC-5); deleting the `PYPI_TOKEN`
   secrets that trusted publishing replaces; chromosight's `no-changelog` label and About homepage;
   chromosomix's Bioconductor items. Done on 7 December: 0.3, the Pages sources, the trusted publishers.
5. **Releases, when you decide:** metaTOR 2.0.0 (`master` holds it); hicstuff 5.0.0 (#148; its recipe then
   needs `python-isal`); chromosomix 0.22.1 (#199).
6. **Left to wait:** MT-7; X-4 to X-6, which are optional.

## Ground rules

1. **Rename nothing that users or other projects call.** That covers commands, options, modules, output
   files, documentation URLs, test-data paths, branches and published container tags. Add an alias
   instead.
2. **Change no behaviour.** No item here changes what a command computes or writes. Ruff fixes are applied
   only when ruff calls them safe.
3. **Verify every packaging change by diffing,** with the snapshot script (appendix A), run at the base
   commit and at the pull request's head. The sdist and wheel file lists, the metadata, `__version__` and
   every command's `--help` must match, apart from the intended change.
4. **User-visible changes ship in a minor (or major) release, never a patch,** with a changelog entry.

## Order

The shared work, which lives outside the seven repositories, comes first. That way no repository needs a
second pull request.

```text
1      Outside the seven repositories, in this order:
       the .github repositories (0.1); one chromokit pull request with the report kit (R-0)
       and the copier template (2.T), and its release; metacooler on bioconda (1.1)
2      One pull request per repository:
       metacooler first; then hicstuff and metaTOR; then instaGRAAL, chromosight, tinymapper and chromosomix
3      Around each pull request: the settings it needs (0.2, 0.3, instaGRAAL's Pages source, the
       trusted publishers, deleting Read the Docs: 1.4), then its release (bump-my-version),
       then its bioconda recipe
Later  the end-to-end dataset (X-4), versioned documentation (X-5), benchmarks (X-6): work of their own
```

| Repository | Its pull request holds | Lands after | Release |
|---|---|---|---|
| metacooler | MC-1 to MC-6, R-1, R-4, X-1 | the kit and the template | 0.4.0 → **0.5.0**, released; then 0.5.1 |
| hicstuff | HS-1 to HS-6, R-1, R-3, X-2 | metacooler's pull request | 4.0.0 → **4.1.0**, released |
| metaTOR | MT-1 to MT-5, R-1, R-2, X-2 | metacooler's pull request | 1.4.0 → **2.0.0**, with its own 2.0 changes |
| instaGRAAL | IG-1 to IG-5, R-1, R-5 | #53 and #54 | 0.2.0 → **0.3.0**, released, with #49's and #53's changes |
| chromosight | CS-1 to CS-7, R-1, R-6 | the kit and the template | 1.6.3 → **1.7.0**, released |
| chromosomix | CX-1 (1.3) to CX-5, R-1, R-7 | the kit | 0.21.0 → **0.22.0**, released |
| tinymapper | TM-1 to TM-6, R-1, R-8, X-2 | the kit and the template | 0.14.25 → **0.15.0**, released, then 0.15.1 |

Dependencies:
- **The template (2.T) is built first, in chromokit,** from the reference files the conventions name.
  metacooler's pull request, the first, validates it, and the later ones apply it. Building it after the
  repositories would cost each of them a second pull request.
- **The report kit (R-0) is built first too, in the same chromokit pull request,** tested with metaTOR's
  current report as its sample. Its page layout is settled before any repository uses it. A chromokit
  release then carries both, and every repository's pull request starts from that tag.
- **metacooler's pull request goes first:** it is upstream of hicstuff and metaTOR, and validates the
  template.
- **instaGRAAL's pull request lands after #53 and #54.**
- **hicstuff's and metaTOR's bioconda recipes wait for item 1.1.**
- **Phase 1's item 1.3 joins chromosomix's pull request.** Land it on its own only if it cannot wait.
- **Each pull request is large,** the report commands especially. It is reviewed as a whole, and
  squash-merged (metaTOR's rule).

## Making each pull request

Each pull request is made in a session of its own, in the same steps. chromosomix's skips steps 3 and
4, and the Python checks (conventions § 23).

1. **Read first:** `CONVENTIONS.md`; this plan's ground rules, "Order" and the repository's section;
   its rows in "Releases" and "What users may notice"; the appendices. Then the repository's own
   instructions for agents (`CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md`): they hold until
   the pull request replaces them.
2. **Check the plan against the head of the default branch.** The plan was written from the commits at
   its top. An item already done is skipped, an item whose ground has moved is checked again, and
   anything that contradicts the plan is reported rather than forced.
3. **Snapshot the base** (appendix A) before changing anything.
4. **Apply the template** from chromokit's latest tag (2.T): `uvx copier copy --vcs-ref <tag>
   --data-file <answers> --overwrite gh:js2264/chromokit .`, then review `git diff` file by file.
   - The repository's own version stays where the conventions name it as the reference, or where the
     difference is a deviation, written down where it is.
   - A difference that the template should absorb goes to chromokit's next patch release. metacooler's
     session, the first, fixes chromokit itself, in one pull request there; the later ones list theirs in
     their pull request's description, so that no two sessions edit chromokit at once.
5. **Then the items,** in the plan's order, one or a few Conventional Commits each.
6. **Verify at the head,** and say in the pull request how:
   - the test suite;
   - coverage: 80 % of the changed lines (`diff-cover` against the default branch), and the overall
     figure, with how far it is from 80 % where it is below;
   - the snapshot (appendix A): only the intended differences, each one listed;
   - `uv lock --check`, ruff, ty, pre-commit, actionlint and zizmor;
   - the documentation: `uv run --locked --only-group docs zensical build --clean --strict`, then
     `npx github:js2264/chromokit check`;
   - the report: written from the test data and read back by `read_txt`; two samples' files through
     `uvx multiqc`, with their General Statistics rows merged; screenshots of the page;
   - the log: a pipeline run, its log's name and header checked; a single command, that it writes none.
7. **Open one pull request** into the default branch, as a draft, with a plain title: it is not one
   self-contained change. Its description lists:
   - the items done, and any left out, with the reason;
   - the snapshot's differences, and what users may notice;
   - what only the maintainer can do: the settings (0.2), the secrets (0.3), the Pages source, the
     trusted publisher, Read the Docs (1.4), the bioconda recipe (drafted in the description), and the
     release (`bump-my-version`, then the tag).
8. **Never** push to the default branch, tag, publish, or change a repository's settings. Ask before
   anything that costs money (instaGRAAL's GPU runs), and before deleting anything the plan does not
   name.

## Phase 0: shared scaffolding

- [x] **0.1 Fill `koszullab/.github` and `js2264/.github`.** S, no.
  - Both exist and are public; koszullab's holds `CONVENTIONS.md` and this plan, which stays there until
    the last pull request merges.
  - Both get the same community files: `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, a generic
    `CONTRIBUTING.md`, `.github/ISSUE_TEMPLATE/` (bug, feature, `config.yml`) and
    `.github/pull_request_template.md` (the checklist of conventions § 16). Each owner's files name its
    own issues and contact.
  - Start from chromosomix's files, made generic. Its bug form asks app-specific questions; the generic
    one asks for the version, the install channel (pip, conda, Docker), the command and the log.
  - **Pushed by hand.** A cloud session cannot attach a repository whose name starts with a dot: the
    files are prepared in a session and pushed by the maintainer. Sessions read them through an
    anonymous clone (`git clone https://github.com/koszullab/.github`).
  - These defaults apply to every repository of the owner, public or private, without a file of its
    own. Today chromosomix alone has its own code of conduct, security policy, issue forms and
    pull-request template, and keeps them (CX-6). Every repository keeps, or gets, its own
    `CONTRIBUTING.md` (conventions § 17), so the default one serves only the others.
  - **Done 26 November:** both repositories have the files on their default branch. Each also holds its
    hand-push bundle at its root (`koszullab-dotgithub.zip`, `js2264-dotgithub.zip`), committed by
    mistake: delete them.
- [ ] **0.2 Audit each repository's settings** against conventions § 19, which the checkouts don't show.
  S per repository. Check:
  - merge methods, auto-merge, deleting head branches;
  - the ruleset on the default branch, and its required checks. Checked on 6 December: metacooler,
    hicstuff and metaTOR have one ruleset each, with auto-merge allowed and head branches deleted;
    chromokit and `.github` have none; the others were not checked. **Decided on 7 December: the
    repositories without a ruleset stay without.** Dependabot's auto-merge then merges at once, untested
    (tinyMapper #7). **Decided on 10 December:** no auto-merge without a ruleset (2.T, fix 14). Read on
    10 December: hicstuff's ruleset requires `Lint` alone, where metacooler's and metaTOR's also require
    the test legs (and metaTOR's `Build`), so hicstuff's Dependabot pull requests merge once Lint passes;
  - private vulnerability reporting, Dependabot alerts and security updates. Read on 10 December: the
    **dependency graph**, which the alerts and the dependency review read, is on in hicstuff, metaTOR,
    chromosight and instaGRAAL, and **off in metacooler, tinymapper and chromosomix**. hicstuff's
    Dependabot security updates are off; metaTOR's are on;
  - CodeQL default setup;
  - the Pages source. **Done 7 December:** every site builds from GitHub Actions;
  - the `pypi` environment, and the trusted publishers registered on PyPI. **Done 7 December:** a
    trusted publisher for every package;
  - koszullab's macOS runners: on 1 December none came for hours for hicstuff's `macos-latest` jobs
    (HS-4). Check why (the organization's plan, a concurrency cap) and whether a job that waits is
    cancelled by a limit of its own.
- [x] **0.3 Make `CODECOV_TOKEN` an organisation secret on koszullab**, shared with its four
  repositories, and delete the repository copies. S, no. **Done (the maintainer, 7 December):** the token
  is an organisation secret. metacooler, tinyMapper, chromosomix and chromokit are under js2264, not
  koszullab: whether the token reaches them was not said.

## Phase 1: fixes that do not wait for the conventions

- [x] **1.1 Get metacooler onto bioconda.** M, conda. **Done:** bioconda's repodata has `metacooler` 0.4.0
  (built on 26 November) and 0.5.1 (2 December).
  - Recipe: `noarch: python`. The run dependencies are those of `pyproject.toml`: cooler, h5py, numpy,
    pandas, rich-click, rich, pyfaidx, matplotlib, scipy, click, pyyaml, pyarrow. Tests: `metacooler --help`
    and the import.
  - **hicstuff's recipe:** done by the maintainer, bioconda has 4.1.0 (6 December). Its next release (#148)
    adds `isal>=1.5.1`, which conda-forge names `python-isal`: the bot's update will not add it. metaTOR's for
    2.0 is MT-7; tinymapper's is TM-7.
  - **chromosight's and metacooler's updates (7 December):** BiocondaBot opened bioconda-recipes#72903
    (chromosight 1.7.0) and #72901 (metacooler 0.6.0), with the version and the checksum only. chromosight's
    can neither build nor run as it is; metacooler's can. B.6 has both recipes, checked against the sdists'
    metadata: every floor is the package's own, but metacooler's pyyaml, and exists on conda-forge or
    bioconda. Their tests ran under uv on Python 3.10 and 3.13; neither was built with conda-build. B.6
    supersedes the draft in chromosight's #71.
  - **instaGRAAL's recipe (new on 7 December):** metaTOR 2.0 depends on `instagraal>=0.3.0` (#113), so
    MT-7 needs a recipe for instaGRAAL first, and bioconda has none. `noarch: python`, the run dependencies of
    its `pyproject.toml`; pycuda is the `gpu` extra, so the recipe leaves it out, as `pip install instagraal`
    does, and the GPU stays with the images, unless the maintainer wants a variant on conda-forge's pycuda.
  - **Out of date, and for the next `copier update` in metacooler:** its `docs/contributing.md` says "metacooler
    is not on bioconda yet", and its `.copier-answers.yml` has `bioconda: false`. Both were written before
    bioconda had it.
- [x] **1.2 instaGRAAL's image tags: done in #54.**
  - A release now pushes `X.Y.Z-cuda<cuda>` and `latest-cuda<cuda>`, and `latest` from the CUDA 11.8.0
    build.
  - The tags 0.2.0 left behind, `v0.2.0` and `latest`, hold whichever CUDA build finished last. They stay
    until 0.3.0; the docs point to `master-cuda<cuda>` in the meantime.
- [x] **1.3 Turn on Dependabot in chromosomix.** S, no. Done in #190.
  - `npm` for `/`, `/documentation` and `/notebooks/viewers` (three lockfiles), with minor and patch
    updates grouped;
  - `github-actions`;
  - `pip` for `/widgets/python`.

  Merge by hand at first: its test job rebuilds fixtures from PyPI packages and runs long.
- [ ] **1.4 Delete Read the Docs.** S, yes (links).
  - **instaGRAAL:** delete the `instagraal` project on Read the Docs once #54 is merged and its site is on
    GitHub Pages. #54 merged on 26 November: check that the Pages site is live, then delete.
  - **chromosight:** its site serves its last build, and cannot rebuild: there is no `.readthedocs.yaml`,
    and its configuration relies on recommonmark, which is deprecated. Delete the project once CS-4 has
    put the site on GitHub Pages.
  - Links to `*.readthedocs.io` then stop working ("What users may notice").

## Phase 2: metacooler, hicstuff and metaTOR

### metacooler, released as 0.5.0 and 0.5.1

Pull request #35 merged into `devel` on 26 November (`79f75e4`), followed by two commits taking chromokit
0.2.1 (`9408641`, `f50bd8b`). Checked against `devel`: every item below is in it, except what MC-5 says.
The repository is `js2264/metacooler`. **Released:** 0.5.0 on 30 November, and 0.5.1 on 1 December (a map
updated in place stops growing, #42), on PyPI and GitHub. CI on 0.5.1's tag passed, macOS and the two
downstream legs (X-1) included. `devel` has had no open pull request since.

- [x] **MC-1 CI.** M, no.
  - **`lint`** job, as metaTOR's:
    - `uv lock --check`;
    - the locked ruff (`check`, `format --check`);
    - `ty check src tests`, required from the start if it passes (pre-commit already runs it);
    - the ruff-pin check (B.1: replaced by a pre-commit hook that runs the locked ruff, in chromokit
      0.2.2, X-7);
    - zizmor.
  - **`test`:**
    - drop the `setup-python` step (setup-uv installs Python);
    - `uv sync --locked` rather than `--all-extras`;
    - a 3.15 leg allowed to fail, with `libhdf5-dev pkg-config` so that h5py builds (hicstuff's entry);
    - keep the macOS leg and the CLI smoke tests.
  - **`dependency-bounds`** becomes `bounds`. Add a weekly `schedule` to ci.yml's triggers.
  - **`install`** job: the wheel in a clean environment, with an empty `PATH`, since metacooler is pure
    Python.
  - **`permissions: contents: read`** and `timeout-minutes` everywhere.
  - **`retry-jobs-without-runner.yml`**, from hicstuff, for the macOS leg.
  - **Push triggers:** `devel` only. ci.yml and docs.yml also name a `main` branch, which does not exist.
  - **`changelog.yml`** (B.3).
- [x] **MC-2 Dependabot**, from hicstuff (`dependabot.yml` and `dependabot-automerge.yml`). S, no. Its
  first pull request brings the actions up to date: checkout 4 and 5, setup-uv 5, codecov 6, Pages 4,
  action-gh-release 2.
- [x] **MC-3 Packaging and tooling.** S, soft.
  - The `docs` extra becomes a dependency group.
    - docs.yml builds from the group alone:
      `uv run --locked --only-group docs zensical build --clean`, as instaGRAAL's does.
    - `docs/installation.md` loses `pip install "metacooler[docs]"`; pip ≥ 25.1 has `--group`.
    - `pip install metacooler[docs]` then warns, and installs metacooler.
  - pytest: `xfail_strict`, `--strict-markers`, `--strict-config`, `-ra`.
  - `[tool.uv] cache-keys` with `_version.py`.
  - ruff: add `W` and `RUF` to `select`.
  - pre-commit: ruff v0.15.14 → v0.17.4, the version in the lock.
  - Add:
    - `.editorconfig`;
    - `.gitattributes`, with `tests/data/*.metacool`, `*.mmetacool` and `*.gz` marked binary;
    - `.python-version`.
  - Codecov: `project` at 80 %, where it is informational today, and `patch` at 80 % (conventions § 13).
  - Run the snapshot (A) before and after.
- [x] **MC-4 Documentation.** M, no.
  - **chromokit:**
    - run `npx github:js2264/chromokit sync`;
    - in `docs/index.md`, rename the 14 `mc-` classes to `cx-`: the kit's stylesheet has every one;
    - move whatever is metacooler's own from `metacooler.css` to `docs/stylesheets/site.css`;
    - delete `metacooler.css`, `metacooler.js` and `overrides/partials/mc-page-footer.html`;
    - set `extra_css`, `extra_javascript` and `kicker` in `zensical.toml` as metaTOR does;
    - compare screenshots of the pages before and after.
  - **docs.yml:** a `build` job on every pull request (`--strict`, `chromokit check`), and the `deploy`
    job on the default branch, keeping its benchmark-page step. Fix whatever `--strict` reports.
  - **`tests/test_docs.py`**, from metaTOR, adapted to `docs/cli.md`'s headings. metacooler's CLAUDE.md
    calls that page the single source of truth; this test is what keeps it true.
  - **New pages:**
    - `contributing.md`, from the README's *Releasing* section and the commands in CLAUDE.md;
    - `citation.md`, citing the software until there is a paper.
- [ ] **MC-5 Changelog, citation and release.** S, no. Merged in #35 and released (0.5.0, 0.5.1), except
  Zenodo's integration (a setting, not checked).
  - **Changelog headings:**
    - each `## X.Y.Z - date` → `## [X.Y.Z] - date`; `## Unreleased` stays;
    - `## 0.1.0` → `## [0.1.0]`, deleting the `---` line above it;
    - bump-my-version's `replace` writes `## [{new_version}] - …` (conventions § 14).
  - **release.yml:**
    - run CI on the tag (`uses: ./.github/workflows/ci.yml`), which chromokit 0.2.2 and § 14 no longer
      do (X-7);
    - extract the notes with the shared extractor (B.2);
    - smoke-test the wheel;
    - check the sdist contract: `tar -tzf dist/*.tar.gz | grep -q '/tests/data/'`.
  - **`CITATION.cff`**, with its bump-my-version entry. Turn on Zenodo's GitHub integration.
- [x] **MC-6 Agent instructions.** S, no.
  - **One `AGENTS.md`** takes the content of CLAUDE.md (122 lines) and of the Copilot files (979 lines),
    which largely repeat it:
    - `.github/copilot-instructions.md`, which still says "Alpha (v0.1.0)";
    - `.github/instructions/` (CLI commands, HDF5 I/O, tests), which become sections;
    - `.github/agents/` (reviewer, HDF5 reviewer, tester, documenter), which become a section on reviewing
      and one on testing;
    - `.github/prompts/` and `.github/skills/`: their procedures become sections, or pages of the docs
      that `AGENTS.md` links to (adding a command, on the contributing page; the format, in
      `docs/format.md`).
  - **Then delete** CLAUDE.md and every file above, and add `CLAUDE.md` to `.gitignore`.
  - **Deduplicate as you merge:** Claude Code's docs advise keeping an instruction file under about 200
    lines.

### hicstuff, released as 4.1.0

Pull request #141 merged into `master` on 1 December (`995dd24`). It holds HS-1 to HS-6, and also R-3
(`hicstuff report`) and X-2's weekly leg. 4.1.0 was released the same day, to PyPI and ghcr.io (`4.1.0`
and `latest`). Its first attempt stalled for hours: `release.yml` ran CI on the tag, and none of
koszullab's macOS runners came for the two `macos-latest` jobs, which were cancelled three times. #143
(`d13a0f2`) took that run out of `release.yml`, and `v4.1.0` points at it, not at the version commit
`e4ae0dd`. Conventions § 14 and chromokit 0.2.2 now say the same (X-7).


- [x] **HS-1 CI.** S, no. Done in #141.
  - **`lint`:**
    - `uv run --locked ruff` instead of `uvx ruff`, which takes the newest ruff;
    - `uv lock --check`;
    - ty, advisory;
    - the ruff-pin check (replaced by chromokit 0.2.2's hook, X-7);
    - zizmor.
  - **`test`:** `uv sync --locked`. CI does not check the lock today.
  - **`bounds`:** metacooler's job, with a weekly schedule. It shows which of the unbounded
    dependencies (numpy, scipy, biopython, cooler, python-dateutil) need a floor.
  - **`concurrency`, `permissions`, `timeout-minutes`**, and `changelog.yml`.
- [x] **HS-2 Packaging.** M, soft. Done in #141.
  - **Build backend:** setuptools → hatchling ≥ 1.27. The version stays in `pyproject.toml`, as the
    conventions say.
  - **bump-my-version:** the Dockerfile entry goes with HS-5; the other entries stay.
  - **Groups:** the `dev` and `docs` extras become dependency groups, and the contributing page says
    `uv sync` and `uv run --only-group docs zensical serve`. `pip install hicstuff[dev]` then warns.
  - **Floors** from the `bounds` job, each with its comment.
  - **pytest:** the strict configuration. `fail_under = 85` may stay.
  - **sdist:** ship `test_data/` (19 MB, so packagers can run the tests), or leave it out with a
    comment.
  - **Snapshot (A):** the wheel should not change. Only `.py` files sit under `src/hicstuff`.
- [x] **HS-3 Tooling.** S, no. Done in #141.
  - pre-commit-hooks v5 → v6, with `check-json` and `check-added-large-files`;
  - ruff v0.11.8 → v0.17.5, the version in the lock;
  - `SIM` and `RUF` added to ruff's `select`;
  - `.editorconfig`, and `.gitattributes` (`test_data/**` marked binary);
  - `.python-version`, taken out of `.gitignore`;
  - optionally, `.codecov.yml` moved to `.github/codecov.yml`;
  - Codecov's `project` at 80 %, rather than `auto` with a 1 % threshold.
- [x] **HS-4 Release workflow.** M, no. Done in #141 and #143, which removed the CI run on the tag.
  - `publish.yml` becomes `release.yml`, as metaTOR's.
  - It gains `twine check`, a wheel smoke test, and a GitHub release from the changelog (and gained a CI
    run on the tag in #141, which #143 removed). v3.3.0 and v4.0.0 were released by hand.
  - Publish with `pypa/gh-action-pypi-publish`, which uploads attestations. If `uv publish` now uploads
    them too, keep it.
  - PyPI's trusted publisher names the workflow file: register `release.yml` before deleting
    `publish.yml`.
- [x] **HS-5 Image.** S, docker. Done in #141.
  - Build it from the released wheel.
  - Pin `mambaorg/micromamba` to a version.
  - Tags and labels from metadata-action: `X.Y.Z` and `latest`, the scheme hicstuff already publishes.
    Remove the hand-written `LABEL` and its bump-my-version entry.
  - Cache with `type=gha`, and delete the public `:buildcache` tag.
  - Smoke-test before pushing.
  - Build linux/arm64 too, if bioconda has the aligners for linux-aarch64 (check).
- [x] **HS-6 Documentation and metadata.** S, no. Done in #141. The Zenodo concept DOI in `CITATION.cff`
  is the maintainer's, no longer tracked here.
  - Changelog headings: `## 4.0.0 - 2026-11-23` becomes `## [4.0.0] - 2026-11-23`, with bump-my-version's
    `replace` to match; `## Unreleased` stays. *New* becomes *Added*.
  - `CITATION.cff`. First check which DOI is the concept DOI: the README badge says
    `10.5281/zenodo.2620608`, the citation page `10.5281/zenodo.4066363`, its BibTeX
    `10.5281/zenodo.4066351`.
  - A `CONTRIBUTING.md` pointer, and a contributing page that asks for Conventional Commits: hicstuff's
    history uses plain sentences.
  - `AGENTS.md`, and `CLAUDE.md` in `.gitignore`.
  - docs.yml: `chromokit check`, and a build from the docs group alone
    (`uv run --locked --only-group docs zensical build --clean --strict`, as instaGRAAL's).

### metaTOR, next release 2.0.0

Pull request #106 merged into `master` on 1 December (`200439c`). It holds MT-1 to MT-5, R-2 and X-2's
weekly leg. #108 followed (`metacooler>=0.5.1`, which stops a map updated in place from growing), then
Dependabot's bumps. **2.0.0 is not cut, and the maintainer does not want it cut for now:**
`current_version` is 1.4.0, and `## Unreleased` holds 2.0's changelog. #106's `release.yml` ran CI on
the tag, which can stall a release as it did hicstuff's 4.1.0 (koszullab's macOS runners): #110 took that
run out (5 December), so the tag can be pushed whenever 2.0.0 is decided.

Since then, #112 (6 December) stored the dendrograms and added `metator scaffold`; **#113 (7 December)** made
metaTOR require Python 3.11 (3.10 reached its end of life in October; pip and uv on 3.10 keep installing
1.4.0), NumPy 2.0 (pyarrow 26 refuses NumPy 1.x without saying so in its metadata), pandas 2.2.2 and SciPy
1.13, and `instagraal>=0.3.0` as a dependency (the `scaffold` extra and the `[tool.uv.sources]` git entry are
gone), with `pipeline` scaffolding by default; and **#114** added an end-to-end CI job and the docs' `hicstuff
-m cutsite -a bwa`. All in `## Unreleased`. The Dependabot alert on `filelock` needed Python 3.11, which #113
allowed (the lock takes 4.3.3).


- [x] **MT-1 Packaging.** S, soft. Done in #106.
  - `license = "GPL-3.0-or-later"`, without the classifier.
  - `hatchling>=1.27`.
  - The `docs` extra becomes a dependency group, from which docs.yml builds alone (`--only-group docs`).
  - `[tool.uv] cache-keys` with `src/metator/version.py` (the module keeps its name).
  - `maintainers`.
  - The snapshot (A).
- [x] **MT-2 CI.** M, no. Done in #106.
  - `latest-dependencies` becomes `bounds`, with a `lowest-direct` leg on the oldest Python.
  - An `install` job with an empty `PATH`: the docs say metaTOR needs "nothing outside PyPI".
  - A `wheels` job, for pyhmmer, pyrodigal, igraph and pysam.
  - `timeout-minutes`, `changelog.yml`, the ruff-pin check (replaced by chromokit 0.2.2's hook, X-7),
    zizmor.
  - Codecov's `project` at 80 %, rather than `auto` with a 1 % threshold.
- [x] **MT-3 Make ty required.** M, no. Done in #106: `ty check src` has no `continue-on-error`.
- [x] **MT-4 Release and image.** S, docker. Done in #106 and #110.
  - Run CI on the tag (a stall risk, as hicstuff's 4.1.0 showed: removed in #110); extract the notes with B.2.
  - Image tags: add `X.Y.Z` beside the published `vX.Y.Z` and `latest`, and keep publishing `vX.Y.Z`.
  - linux/arm64, and `type=gha` caching.
  - Leave the old tags (`refs-tags-v1.3.7`, `py-3.11`) alone: deleting them breaks whoever pinned them.
- [x] **MT-5 Documentation and metadata.** S, no. Done in #106. The changelog's headings already follow
  the conventions.
  - `CITATION.cff`, whose `preferred-citation` is the Frontiers in Genetics 2019 paper.
  - `AGENTS.md`, taking CLAUDE.md's rules on pull requests, which become every repository's (conventions
    § 21). Then CLAUDE.md goes, and `.gitignore` lists it.
  - `chromokit check` in docs.yml.
- [ ] **MT-7 The bioconda recipe for 2.0**, after 1.1, as metaTOR's `pyproject.toml` comment describes.
  S, conda. Waits for 2.0.0, which is not for now, and for instaGRAAL's recipe (1.1).
  - Require `metacooler>=0.4.0`, pysam, pyrodigal and pyhmmer.
  - **New with #113:** `python >=3.11`, `numpy >=2.0`, `pandas >=2.2.2`, `scipy >=1.13` and
    `instagraal >=0.3.0`, as `pyproject.toml`'s comments say.
  - Drop hicstuff, pypairix, pyfastx, prodigal and hmmer.

### 2.T Build the template, in chromokit (L, no)

**Done 26 November:** chromokit v0.2.0 (`63ecc3d`) carries the template and the report kit (R-0); v0.2.1
(`3d3721c`) adds the template fixes that metacooler's pull request found (#2). The pull requests of the
later repositories start from chromokit's latest tag.

**v0.2.2 (5 December, #5; tagged and released the same day):** three fixes. The first two come from the first migrations. The
template's `release.yml` no longer runs CI on the tag, and `ci.yml` loses `workflow_call`: macOS
runners can fail to come for hours, and the release stopped with them (hicstuff 4.1.0). Its pre-commit
runs the ruff of `uv.lock` through `uv run --locked`, so the pin check of B.1 and the second edit of
every Dependabot bump of ruff are gone. The third is the Hugo starter: its icon partial read `site.Data`,
which Hugo 0.156.0 deprecated and a later release removed, so `Example (hugo)` failed on the latest Hugo;
it reads `hugo.Data` from 0.156.0 and `site.Data` before, and builds with the four versions tried (0.147.8, 0.155.3, 0.156.0 and 0.171.0). X-7 brings the
three migrated repositories to it.

**v0.3.0 (6 December, #6; tagged and released):** the template cuts release candidates. `[tool.bumpversion]`
reads `X.Y.ZrcN` (PEP 440): `bump --new-version X.Y.Zrc1` makes a candidate, `bump pre_n` the next one and
`bump pre_l` the release. `release.yml` tells a pre-release by its version: it goes to PyPI, makes no GitHub
release (Zenodo archives every published release, and its records cannot be deleted), and its image is never
`latest`. `docs/contributing.md` belongs to the repository, so a repository copies the paragraph by hand.
instaGRAAL used it first, for 0.3.0 (`0.3.0rc1` on PyPI and as images at 18:56 UTC, `0.3.0` at 19:30, 6 December). No other repository is on it. Conventions § 14 covers candidates since 10 December.

**Template fixes, found by sessions 5 to 7** (they were told to list them, not to edit chromokit; X-8
makes them). All are made in chromokit's `js/chromokit-v0.3.1`, as v0.3.1 (10 December): 12 to 14 in
f1a5f13 and ed806e4, the others in 9021a59 ("How v0.3.1 makes them", below).
They come from chromosight #71, tinyMapper #5 and #10, instaGRAAL's #56 and #58, and from X-7 in
metaTOR. A few were checked in chromokit's `main` (the `-V` in `_LEFT_OUT`, `_FIRST_CELL`, no dependency
review, the whitespace hooks); the rest are as the sessions describe them.
- **Written wrongly, or again after a repository removed it**
  1. `docs/api/<package>.md` is written by every `copier copy` and `update` in a repository whose API pages
     are per module (it is in `_skip_if_exists`, which skips only a file that exists): metaTOR in X-7 and
     instaGRAAL in #56 and #58 each deleted it by hand.
  2. `docs_url`'s default lowercases the repository's name: instaGRAAL's `/instagraal/` is a 404, and so was
     metaTOR's `/metator/`, in twelve files, which 17179b2 fixed by hand (7 December).
  3. `maintainers: []` makes the authors the maintainers, and `site_author` and `copyright` come from the first
     author (chromosight's holder is the laboratory).
  4. The formats page says every command writes a log, which § 11 leaves to the pipeline; for `cli: scripts`
     it names `instagraal report` for `instagraal-report`.
  5. Comments are not re-wrapped after substitution (a 115 to 120 character header in `ci.yml` and `docs.yml`;
     `python_cap_reason` on one line), `AGENTS.md`'s description runs into the next sentence and its layout
     block does not line up.
  6. The Dockerfile's Ubuntu branch installs the distribution's `python3`, with no compiler or headers for an
     sdist dependency such as pycuda, and its "Dependabot updates the base" is untrue with `image_variants`
     (checked in dependabot-core's docker file parser on 10 December: it reads only a `FROM` that names an
     image, with its tag).
- **The generated checks**
  7. `tests/test_docs.py`'s `_LEFT_OUT` drops `-V` from every command as if it were `--version` (chromosight's
     is `--tsvd`); `_FIRST_CELL` ends a cell at an escaped `\|` and reads `{auto,raw}` as two options; and it
     is formatted for line lengths 88 to 130, not 79.
  8. The whitespace hooks (`trailing-whitespace`, `end-of-file-fixer`) rewrite committed fixtures, whose
     lines end with a tab or a space (chromosight's notebooks and kernels, tinymapper's `tests/report/run/`,
     hicstuff's and metaTOR's test data): skip the test data by default.
  9. `release.yml`'s smoke test runs only the main command's `--version` and `--help`: it could run the
     `--help` of every console script of the wheel.
  10. `ci.yml` has no MultiQC step (§ 12) and no option for a conda integration-test job, which tinymapper
      keeps by hand (micromamba from conda-forge, checked by its sha256).
  11. chromokit's test answers for chromosight, tinymapper and instaGRAAL (`test/fixtures/template/answers/`)
      differ from the repositories' own: `entry_point`, `line_length`, `license`, `cli`, `authors`, `status`,
      `paper`, `maintainers`.
- **The report kit:** `write_mqc` declares only the columns the sample has values in, so a run's file hides
  the columns of the runs beside it (tinymapper declares every column after writing), and it turns every
  value into a number, so a text column such as the mode cannot be in General Statistics.
- **How v0.3.1 makes them** (9021a59; the questions named are new):
  1. `api_pages`: `package`, the default, writes `docs/api/<package>.md`; `modules` writes none.
  2. `docs_url`'s default keeps the repository's name as it is written.
  3. `maintainers: []` writes no `maintainers`; `copyright_holder` (the first author by default) and
     `copyright_years` give `site_author` and `copyright`.
  4. The formats page gives the log file to a pipeline alone, and names `<command>-report` beside console
     scripts. The page is the repository's once written: only new repositories get it.
  5. The comments are wrapped at 79 once the answers are in; `AGENTS.md`'s description is a paragraph of
     its own and its layout block lines up (new repositories only).
  6. The Ubuntu branch installs `python3-dev`, `gcc` and `g++` for a GPU or compiled dependencies. Without
     variants, `FROM` names the base, which Dependabot updates; with variants, the Dockerfile says the
     bases are bumped by hand, and `dependabot.yml` has no docker entry.
  7. `_LEFT_OUT` is `--help` and `--version`, with the short forms the command line gives them;
     `_FIRST_CELL` reads `\|`, and choices and metavariables are not options. Formatted at every length
     from 79 to 130.
  8. `whitespace_exclude`, the test data's folder by default.
  9. The smoke test runs the `--help` of every console script.
  10. `multiqc_run` and `multiqc_samples` add a step to `test`; `conda_env` and `conda_run` an
      `integration` job. Empty, the default, adds neither.
  11. The test answers are the repositories' own `.copier-answers.yml`, with their answers to the new
      questions.
  - The report kit declares every column, and keeps text as text.
- **Decisions, which the sessions raised and the maintainer took on 10 December.** chromokit's
  `js/chromokit-v0.3.1` makes all three, as v0.3.1. With 1 to 11, its checks pass: `npm run
  test:template` (99 passed; 2 skipped by the test itself, for the click sample's reference), `npm test`
  (113), `npm run test:report` (46) and `npm run check`.
  12. **§ 19's dependency review: kept, in a commit of its own** (`ed806e4`), which the maintainer can
      still drop. `dependency-review.yml` runs `actions/dependency-review-action@v5` on each pull request,
      read-only: it fails when a version that the pull request adds, in `pyproject.toml` or `uv.lock`, has
      a known vulnerability. It reads the dependency graph, which GitHub gives a public repository for
      free. chromosomix's 403 on #190 came from its dependency graph, which is off: its dependency page
      says "The owner of this repository has not enabled the dependency graph". The graph is off in
      metacooler and tinymapper too (metacooler's compare API answers 403), and on in hicstuff, metaTOR,
      chromosight and instaGRAAL: hicstuff's compare API returns #146's change to `uv.lock`, although
      GitHub's list of supported ecosystems names pip and Poetry, not uv. Turn it on (Settings, Advanced
      Security; the account's own settings can turn it on for all of js2264's repositories) before those
      three take v0.3.1. chromosomix can then take the workflow back.
  13. **Dependabot keeps the floors: `versioning-strategy: increase-if-necessary`** on uv (`f1a5f13`), as
      tinymapper's #10 already has. The lock moves, and a requirement changes only when a release falls
      outside it. Checked on 10 December:
      - **uv honours it.** dependabot-core's uv update checker inherits Python's, and Python's
        requirements updater leaves a requirement that allows the new release under
        `bump_versions_if_necessary`. GitHub's documentation lists uv among the ecosystems that take
        `versioning-strategy`. dependabot-core#12162 asked for it and was closed on 13 February 2026, its
        maintainers saying uv supports every strategy.
      - **Why floors rose.** With no strategy, the updater takes a project for a library, and widens (which
        leaves a floor alone), only when the `description` of `pyproject.toml` equals the summary of the
        latest release on PyPI. Otherwise it takes it for an application, and raises the floor of every
        dependency it updates. metacooler's #38 and #40 came on 30 November, when PyPI's latest was 0.4.0,
        whose summary begins "metacooler: ", and tinymapper's #7 on 6 December, when 0.14.25's summary
        read "HiC" and its description "Hi-C". The six descriptions match PyPI today, so the default would
        keep the floors only until a description changes ahead of its release.
      - **Still to do:** metacooler's floors of pyfaidx (whose comment still gives 0.7.2.2's reason), pyyaml
        and hatchling are the raised ones in 0.7.0 too, and `pyyaml>=6.0.4` is not on conda-forge, so its
        bioconda recipe cannot follow it (1.1). Restore them in its next release.
  14. **No auto-merge without a ruleset** (`f1a5f13`). gh merges at once a pull request that nothing blocks,
      `--auto` or not: it asks GitHub for auto-merge only when the merge state is not `CLEAN`, `HAS_HOOKS` or
      `UNSTABLE` (cli/cli, `pkg/cmd/pr/merge/merge.go`). So turning off "Allow auto-merge" in a
      repository's settings does not stop it, and the workflow's comment said the opposite. The step now
      asks the rules API (`repos/{repo}/rules/branches/{base}`) for a `required_status_checks` rule, and
      turns auto-merge on only then; otherwise the pull request waits for a review, and a failed call
      merges nothing. On 10 December the API's answer gives a merge in metacooler, hicstuff and metaTOR,
      and none where no ruleset is (chromokit's answer is empty; instaGRAAL, chromosight and tinymapper
      have none). The template's tests run the step against the API's answers.

The deprecation warnings of Hugo 0.158.0 (`languageCode`) stay until the theme's `min_version` moves.

Built before the repositories' pull requests (see "Order"), in the same chromokit pull request as the
report kit (R-0), from the reference files the conventions name:
- metaTOR's workflows and `pyproject.toml` blocks;
- hicstuff's install checks;
- metacooler's `bounds` job;
- instaGRAAL's `docs.yml`.

`tests/test_docs.py` exists in three copies, and chromokit 0.1.0 in three repositories.
- **Where:** chromokit's `template/` folder, named by a `copier.yml` at chromokit's root
  (`_subdirectory: template`). Its versions are chromokit's tags, so one chromokit release carries the
  docs' look, the report kit and the template together. A repository applies it with
  `copier copy gh:js2264/chromokit .`, and later `copier update`.
- **What it holds:**
  - the `pyproject.toml` blocks and tool configuration;
  - pre-commit, `.editorconfig`, `.gitattributes`;
  - the workflows, `dependabot.yml`, `codecov.yml`, with the steps they share written once (the
    changelog section, B.2; the wheel's smoke test);
  - the docs skeleton, `tests/test_docs.py`, `CITATION.cff`, `AGENTS.md`.
- **Its questions:**
  - distribution name, import package and command;
  - owner and default branch;
  - docstring style and line length;
  - whether to build an image, and from which base;
  - compiled dependencies (adds the `wheels` job);
  - nothing needed outside PyPI (an empty `PATH` in `install`);
  - GPU.
- **Tests, in chromokit:** render the template with each Python repository's answers (all but
  chromosomix), then check what it renders: actionlint and zizmor on the workflows, and `uv lock` and
  `uv run pytest` in a sample package rendered from it.
- **Apply it in each repository's pull request** (`.copier-answers.yml`), starting with metacooler's,
  which validates it. Each difference becomes a template option, or a deviation written down where it is.
  A difference found after chromokit's release goes into a chromokit patch release, which the
  repositories take with `copier update` in their own pull request.

## Phase 3: instaGRAAL, chromosight and tinymapper

Apply the template to each, then do the items below.

### instaGRAAL, released as 0.3.0

#53 and #54, merged on 26 November (`07b36f0`, `6031add`), already do much of what the conventions ask:
- **Documentation:** zensical and chromokit on GitHub Pages. `docs.yml` builds every pull request
  (`--strict`) from the `docs` dependency group alone, and deploys from `master`. `tests/test_docs.py`
  keeps the CLI reference honest, and `doc/` is deleted.
- **Project pages:** `docs/changelog.md` back to 0.1, `docs/citation.md`, `docs/upgrading.md`, and a
  `CONTRIBUTING.md` pointer.
- **Releases:** bump-my-version, replacing python-semantic-release, which nothing configured.
- **pycuda as the `gpu` extra:** the pycuda stub is gone, and the GPU pods run only the GPU tests.
- **The image tags** (1.2).
- **`example/example.gif`** (24 MB) removed, from the repository and from the sdist.

0.3.0 already breaks the interface through these pull requests:
- `instagraal-endtoend`'s default pipeline (#53);
- pycuda, which a plain `pip install instagraal` no longer installs (#53);
- the default of `instagraal-polish --junction` (#49).

The user-visible changes of this plan go in the same release.

- [x] **IG-1 Packaging.** M, soft. Done in #56. The Python cap is lifted: the GPU run passed on 3.10 to 3.14.
  pyfaidx is dropped.
  - **Groups:** the `test` and `dev` extras become dependency groups, as `docs` already is.
    `pip install instagraal[dev]` then warns. The Dockerfile installs `[gpu,dev]`; IG-3 replaces that.
  - **Unused tools to drop:**
    - pylint and twine;
    - black (ruff formats);
    - isort (ruff's `I` rules do it);
    - python-dotenv and pytest-order (no test uses them);
    - mypy, if ty replaces it (the contributing page says CI does not run it).
  - **License:** drop the classifier; `license = "GPL-3.0-only"` stays.
  - **`requires-python = ">=3.10,<3.13"`:** the cap came in with #14, without a reason. Add 3.13 and
    3.14 to the GPU combinations; lift the cap if they pass, or comment it.
  - **Floors** from the `bounds` job. Only biopython has one.
  - **`hatchling>=1.27`.**
  - **`uv.lock`:** take it out of `.gitignore`, commit it, and add hicstuff's `uv.lock` entry to
    bump-my-version.
    - Check first that `uv lock` resolves without CUDA. It resolves every extra, `gpu` included, and
      pycuda publishes only an sdist.
    - If uv has to build pycuda to read its metadata, declare that metadata in
      `[[tool.uv.dependency-metadata]]`.
    - CPU CI then installs without the `gpu` extra; no stub is needed any more.
  - **`scripts/instagraal-setup`** installs from a `requirements.txt` that does not exist, and compiles
    pycuda by hand. Delete it (the sdist ships it), or rewrite it around the `gpu` extra.
  - **The snapshot (A).**
- [x] **IG-2 CI.** M, no. Done in #56. ty stays advisory. The 80 % project coverage is met only by leaving the ten
  GPU-only scaffolder modules out of Codecov (#58): 40 % on the CPU tests, about 76 % with the GPU tests.
  - **test-cpu:**
    - install through uv (`uv sync --locked`), without the `gpu` extra;
    - it runs on every push and every pull request alike: filter pushes to `master`;
    - add `concurrency` and `timeout-minutes`.
  - **Lint** with ruff only, dropping black and its configuration.
  - **One type checker:** ty (advisory), or the mypy configuration, run.
  - **Codecov** uploads with `cpu` and `gpu` flags: the GPU job uploads too, and the project's 80 % counts
    both.
  - **`changelog.yml`, and Dependabot with auto-merge.** Its first pull request brings test-cpu's and
    docker.yml's actions up to date: checkout 4, setup-python 5, login 3, build-push 5.
- [x] **IG-3 Release.** M, docker. Done in #56, and **released as 0.3.0** (6 December: `0.3.0rc1` at 18:56 UTC,
  then `0.3.0` at 19:30, on PyPI, with the tag and the images; the GitHub release is not checked). The
  image keeps instaGRAAL's own Dockerfile (Python 3.12 from deadsnakes, with headers). The trusted publisher
  is registered (7 December).
  - **`cd.yml` becomes `release.yml`,** with:
    - a tag check (`cd.yml` has none), and no CI run on the tag (§ 14);
    - `twine check`, and a wheel smoke test (without a GPU, every command's `--help` works since #53);
    - trusted publishing: register `release.yml` on PyPI, then delete `PYPI_TOKEN`;
    - a GitHub release from the changelog.
  - **The image** is built from the released wheel, with `[gpu]` only. Today's images install
    `[gpu,dev]`, and so carry the test and lint tools, which they would no longer have.
    - Keep #54's tags and its `master-cuda*` builds.
    - Drop the Dockerfile's hand-written `LABEL` and its bump-my-version entry: metadata-action writes
      the labels.
- [x] **IG-4 Documentation, after #54.** S, no. Done in #56: the site is at `https://koszullab.github.io/instaGRAAL/`,
  with its case kept. The Read the Docs project is still to delete (1.4).
  - Set **Settings → Pages → Source** to GitHub Actions, or the deploy job fails (#54's to-do list).
  - Delete the Read the Docs project (1.4).
  - Run `npx github:js2264/chromokit check` in docs.yml; #54 ran it by hand.
- [x] **IG-5 Metadata.** S, no. Done in #56.
  - `CITATION.cff`, from `docs/citation.md` (Genome Biology 2020, `10.1186/s13059-020-02041-z`).
  - `AGENTS.md`.
  - pre-commit as in conventions § 5. It replaces hooks v2.3.0, black 22.3.0 and ruff v0.6.9 (from the
    old `charliermarsh` URL).
  - `.editorconfig`, `.gitattributes`, and a Codecov badge once IG-2 uploads.

**Left to the maintainer** (from the session's report; the Pages source, the trusted publisher, the Codecov token
and the decision against a ruleset are done, 7 December): delete `PYPI_TOKEN` if trusted publishing replaces it;
CodeQL default setup; delete the Read the Docs project (1.4). #58 is merged, and 0.3.0 is released (candidate
first, `bump --new-version 0.3.0rc1`, then `bump pre_l`). **What users may notice in 0.3.0:** the log moves to
`<name>.instagraal_<date>.log` and only `instagraal-endtoend` writes it; `instagraal-report`; the `[dev]` and
`[test]` extras warn; dependency floors; Python 3.10 or later with no upper cap; the images; the documentation
URL.

### chromosight, released as 1.7.0

- [x] **CS-1 Packaging.** M, soft. Done in #71, with differences: **rich-click, not docopt-ng** (the maintainer's
  decision; the `cmd_*` functions still receive docopt's dictionary), ruff formatting at the repository's 79
  characters, and two pandas 3 fixes beyond the plan (ground rule 2's one exception: under pandas 3 the output
  now matches pandas 2's). **Released as 1.7.0, as planned.** The session had recommended 2.0.0, as rich-click
  changes usage errors to exit status 2 and refuses shortened options (conventions § 18); the changelog lists
  both under *Breaking changes*.
  - **`pyproject.toml` (hatchling)** replaces `setup.py`, `setup.cfg`, `MANIFEST.in` and
    `requirements.txt`.
  - **Version:** written in `pyproject.toml`, as the conventions say. `chromosight/version.py`, which
    `setup.py` rewrote at every build, stays importable, and reads the version with
    `importlib.metadata`.
  - **Layout:** optionally `src/`; imports do not change. `kernels/*` and `cli/logo.txt` sit inside the
    package and ship with it. Compare the snapshot (A) with the 1.6.3 wheel on PyPI.
  - **Python:** `>=3.6` is declared, the classifiers say 3.8–3.10, and CI tests 3.10–3.13. Make it
    `>=3.10`, with matching classifiers. Python 3.6–3.9 users keep getting 1.6.3.
  - **Floors** from the `bounds` job. Only `scipy>=1.3` has one today.
  - **docopt** is unmaintained, and emits `SyntaxWarning`s on Python 3.13 (invalid escape sequences).
    Swap it for docopt-ng, a maintained fork with the same module name and API, and check that the
    snapshot's `--help` and the tests do not change.
  - **Tests:** nose2 → pytest, which collects both the unittest classes and the plain test functions.
  - **The `dev` group.**
- [x] **CS-2 CI.** M, no. Done in #71. `codeql.yml` is deleted for default setup (a setting, 0.2). No dependency
  review (the template has none: 2.T, fix 12).
  - The template's ci.yml replaces `build.yml`, which:
    - runs on every push and every pull request alike;
    - uses actions v2;
    - uploads with the retired `codecov` uploader;
    - runs nose2.
  - Delete `codeql.yml`, which runs CodeQL v2, in favour of default setup (0.2).
  - Dependabot with auto-merge, and `changelog.yml`.
- [x] **CS-3 Release.** S, no. Done in #71, and 1.7.0 was released from it (6 December).
  - The template's `release.yml` replaces `python-publish.yml`, which:
    - runs on `release: created`;
    - has a `branches:` filter, which release events ignore;
    - publishes with a token, built with `setup.py sdist bdist_wheel`.
  - Register the trusted publisher, then delete `PYPI_TOKEN`.
- [x] **CS-4 Documentation.** L, no. Done in #71; `TUTORIAL.md` stays as a pointer page. The Read the Docs project is
  still to delete (1.4).
  - Sphinx → zensical and chromokit; `TUTORIAL.md` becomes guides.
  - The two notebooks: link to them (GitHub renders them), or convert them to pages.
  - The API reference from mkdocstrings.
  - Then delete the Read the Docs project (1.4).
- [x] **CS-5 Metadata.** S, no. Done in #71.
  - `docs/changelog.md`, rebuilt from the GitHub releases.
  - `CITATION.cff`, citing the Nature Communications 2020 paper.
  - `CONTRIBUTING.md`, `AGENTS.md`, pre-commit, `.editorconfig`, `.gitattributes`.
  - Delete the Makefile: its targets call `setup.py`, twine and nose2.
- [x] **CS-6 Delete the Dockerfile.** S, docker. Done in #71. Its base is miniconda 4.8.2, and no workflow ever built
  it. The README already points to the BioContainers image.
- [x] **CS-7 Large files.** The two 12 MB GIFs stay in history, and the pre-commit hook stops new ones. Done in #71.

**Left to the maintainer** (from the session's report; the Pages source, the trusted publisher, `CODECOV_TOKEN`
and the decision against a ruleset are done, 7 December): CodeQL default setup (the workflow is deleted); the
`no-changelog` label; the About homepage; delete the Read the Docs project (1.4); the bioconda recipe (B.6, in
place of the bot's in bioconda-recipes#72903). **Known bugs, not fixed, as ground rule 2 asks:** q-values are NaN when one pair of a run lacks a
p-value, and pairs that cannot be placed are written with float bins. The squash merge broke
`.git-blame-ignore-revs` (see Status).

### tinymapper, released as 0.15.0 and 0.15.1

tinymapper maps and processes ChIP-seq, RNA-seq, ATAC-seq, MNase-seq, Hi-C and shotgun reads. It
orchestrates programs that pip cannot install: bwa-mem2, bowtie2, STAR, samtools, deepTools, MACS3,
hicstuff and cooler. Its Hi-C mode runs `hicstuff pipeline` and `hicstuff distancelaw`. It is on PyPI
(0.14.25), and the README installs it from a conda lock.

What it already does as the conventions say:
- uv with a lock that CI installs (`--frozen`);
- hatchling, and the version in `pyproject.toml`;
- trusted publishing;
- a sdist that leaves out its 200 MB of test data;
- integration tests run with the real programs, in a micromamba environment made from the conda lock.

- [x] **TM-1 Packaging.** S, soft. Done in #5. The `dev` extra is removed outright, and rich-click's floor is 1.8.6,
  which the `bounds` job demanded.
  - **conda-lock** moves from the runtime dependencies to the dev group. No module imports it: only the
    README's development cycle runs it, to lock the conda environment again. Today every install pulls it
    and its dependencies.
  - **License:** `license = { text = "GPL-3.0" }` becomes `license = "GPL-3.0-or-later"`, as metaTOR's.
  - **The `dev` extra** becomes a dependency group. `pip install tinymapper[dev]` then warns.
  - **Metadata it lacks:** authors, keywords, classifiers (Python versions, operating systems), and
    `[project.urls]`.
  - **`hatchling>=1.27`.**
  - **The `tinyMapper.sh` shim** (`data/tinyMapper.sh`, installed by `shared-scripts`) stays: Slurm scripts
    and autotinymapper call it.
  - **The legacy `tinyMapper.sh`** at the root (1,617 lines of bash, "LEGACY_MODE") is not installed. Keep
    it, or move it to an `archive/` folder with a line in the README.
  - **The snapshot (A).**
- [x] **TM-2 CI.** M, no. Done in #5, with the weekly hicstuff leg (X-2). micromamba is downloaded from conda-forge
  and checked by its sha256, as `setup-micromamba` could not be pinned to a commit. ty stays advisory.
  - **Pythons:** 3.13 and 3.14, and 3.15 allowed to fail; today it tests 3.10 to 3.12 only.
  - **Triggers:** pushes filtered to `master` (CI also names a `devel` branch), concurrency,
    `permissions` and `timeout-minutes`.
  - **lint:** `uv lock --check` and ty (advisory). pre-commit pins ruff v0.11.8 while the lock has
    0.15.12: the template's hooks (0.2.2) run the locked ruff, with no pin to check (B.1).
  - **Coverage:** uploaded to Codecov, and held to 80 %, overall and on changed lines. Only
    `--cov-fail-under=60` checks it today, so its tests have to catch up before the project check
    passes.
  - **Also:** a `bounds` job, `changelog.yml`, Dependabot with auto-merge.
  - **`test_commands`** (the micromamba integration tests) stays: it is how a tool that needs conda
    programs runs its `install` job.
  - **A weekly leg against hicstuff's default branch** (X-2), allowed to fail. The conda lock pins
    hicstuff 3.2.5, so the Hi-C mode has not met hicstuff 4.0.0 yet.
- [ ] **TM-3 Release.** M, no. Done in #5, and released as **0.15.0 and 0.15.1** (6 December), except the conda lock:
  it still pins tinymapper 0.14.25. 0.15.0 was cut on top of Dependabot's #7, which had raised the floors and
  turned Lint red; #10 restored the floors, and 0.15.1 carries them. Lock the environment for 0.15.1
  (`chore(env): lock the environment for v0.15.1`), skipping 0.15.0, whose lock overlays second copies of
  pydantic, PyYAML and rich-click from pip.
  - **One `release.yml`** replaces two workflows that a tag starts side by side:
    - `publish.yml` publishes to PyPI without checking the tag;
    - CI's `release` job makes the GitHub release, with no notes.

    The new workflow checks the tag, then `twine check`, the wheel's smoke test,
    trusted publishing (the pypa action), and a GitHub release with the changelog's section.
  - **bump-my-version:** `pyproject.toml`, `uv.lock`, `zensical.toml`, the changelog, `CITATION.cff`.
  - **The conda lock, locked again at every release.**
    - Today it pins tinymapper 0.14.24, installed by pip, while 0.14.25 is out.
    - `env/tinymapper.yaml` installs tinymapper from the head of the default branch, not from a release.
    - Since the README installs `env/conda-lock.yml` from `master`, that path stays, and it pins the
      release it was locked for.
- [x] **TM-4 Documentation.** L, no. Done in #5. The Pages source was Jekyll until the maintainer set it to GitHub Actions (7 December).
  - zensical and chromokit replace `_config.yml`, the Jekyll theme that GitHub Pages renders the README
    with. The site stays where it is.
  - The README's sections become pages:
    - installation;
    - one guide per mode;
    - the output layout, and its `<sample>^<operation>^<hash>.<ext>` names, on `formats.md`;
    - Slurm;
    - the development cycle, on the contributing page.
  - `cli.md`, `tests/test_docs.py`, docs.yml.
  - `docs/changelog.md`, started from the GitHub releases; a citation page.
- [x] **TM-5 Test data.** M, no. Done in #5: `tests/build_indexes.sh` builds the indexes, which are out of git (history
  is not rewritten). `tests/` is still 75 MB, with five tracked files over 5 MB.
  - `tests/` holds two genomes with their bowtie2 and bwa-mem2 indexes, about 200 MB. The largest index
    files are 36 MB, and even a shallow clone fetches 151 MB.
  - Build the indexes in CI from the FASTA files, or fetch them from a release asset, and add the
    large-file hook. History keeps the files: it is not rewritten.
- [x] **TM-6 Metadata.** S, no. Done in #5.
  - `CITATION.cff`, a `CONTRIBUTING.md` pointer and `AGENTS.md`.
  - pre-commit as in conventions § 5.
  - `.editorconfig` and `.gitattributes`.
  - README badges.
  - `.gitignore`: its generator left an error line in it ("jupyternotebook is undefined").
- [ ] **TM-7 Conda and image.** M, conda and docker. A draft in #5's description only (`noarch: python`, every program
  a run dependency, `hicstuff>=4.1.0`, which bioconda now has). It waits for 0.15.1's sdist sha256 and for the
  locked environment, and for the maintainer to send it.
  - A bioconda recipe with every program as a run dependency, so that `conda install tinymapper`
    replaces the lock for users. BioContainers then builds the image.
  - It needs hicstuff 4 on conda first (1.1), if it requires hicstuff 4.

**Left to the maintainer** (from the session's report; on 7 December the Pages source and the trusted publisher are
set, and no ruleset is wanted. The Codecov token is an organisation secret, which the session thought would not
reach a repository under js2264: say if it does not): squash-only merges, auto-merge and deleting head
branches, the settings that Dependabot's auto-merge needs; relocking the conda environment (TM-3) and the bioconda
recipe (TM-7); deleting the branch `js/gifted-dijkstra-t38wx9`.

## Phase 4: chromosomix

- [x] **CX-1 Dependabot:** item 1.3. Done in #190.
- [x] **CX-2 Widgets.** M, no. Done in #190: `npm version` writes the application's version into the Python widget
  and `CITATION.cff`, and `release.yml` publishes the widget to PyPI by trusted publishing (`chromosomix` 0.22.0,
  the first release). **#198 took `widgets/r/DESCRIPTION` out of that sync:** it is 0.99.0, as Bioconductor numbers
  a new package (then 1.0.0 at the next Bioconductor release, 1.1.z in devel), and R-universe builds it
  (not checked).
  - Have the `version` hook write the application's version into `widgets/python/pyproject.toml` and
    `widgets/r/DESCRIPTION`. Today they read 0.17.0.dev0 and 0.16.0.9000, against 0.21.0. The hook is
    `scripts/changelog-check.mjs`, or a script beside it.
  - Have `release.yml` publish the Python widget to PyPI, by trusted publishing (check that the name
    `chromosomix` is free there), and the R widget to R-universe.
- [x] **CX-3 Node 22.12.** S, no. Build with it too, since `engines` names it as the minimum. Done in #190.
- [x] **CX-4 Security.** S, no. Done in #190 but for the CodeQL setting, and **the dependency review was added and
  removed at the maintainer's request** (the dependency graph API answered 403). CodeQL default setup for
  JavaScript/TypeScript, Python and Actions;
  dependency review on pull requests.
- [x] **CX-5 Metadata.** S, no. Done in #190. `CITATION.cff`, `.editorconfig` and `AGENTS.md`.
  - **`AGENTS.md`** takes CLAUDE.md's rules (the UI gallery, the dev-feature markers, SPECS, the docs,
    the validation notebook). Then CLAUDE.md goes, and `.gitignore` lists it.
  - **The ui-gallery skill** (`.claude/skills/ui-gallery/SKILL.md`, 558 lines) becomes a contributor
    page that `AGENTS.md` links to, and that people can follow too. It runs
    `node scripts/ui-gallery.mjs gallery` against `npm run dev`, then looks at every picture and sends
    them. `.claude/skills/` goes.
  - **Commits:** CONTRIBUTING's rule becomes Conventional Commits, keeping the SPECS section in the
    summary: `fix(notebooks): ask again when a download's server fails (§18.10)`.
- [x] **CX-6 Community files:** no change. chromosomix keeps its own, since they are specific to the app. They are
  0.1's source.

**Left to the maintainer** (from the session's report; the trusted publisher and the Pages source are done,
7 December): an ORCID in `Authors@R`; subscribing to bioc-devel
and registering on the Bioconductor support site; deciding where the repository lives for Bioconductor; raising
the R package's `0.99.z` for each build; CodeQL default setup, the dependency graph, alerts and private
vulnerability reporting; Zenodo; whether R-universe built the package; publishing the draft GitHub release, if there is one. **Gaps with the
conventions, for § 19 and § 14:** § 19's dependency review (CX-4) and the R package, which cannot follow the
application's version. Its install lines need `BiocManager::repositories()`.

## Phase 5: across repositories

- [x] **X-1 metacooler's `downstream` job** (B.5): hicstuff's and metaTOR's tests, run against each
  metacooler pull request. M, no. Done in #35, allowed to fail (`continue-on-error`).
- [x] **X-2 A weekly leg against an upstream's default branch,** allowed to fail: hicstuff and metaTOR
  against metacooler's, tinymapper against hicstuff's. S, no. Done for hicstuff (#141), metaTOR
  (#106) and tinymapper (#5).
  - metacooler's repository was private when this plan was written (26 November 2026). It was public when
    checked later that day, so the legs against it need no token. If it goes private again, they need a
    GitHub App token that can read it (conventions § 19).
- [x] **X-3 The sdist contract:** in MC-5. Done in #35: `release.yml` checks for `tests/data` in the sdist.
- [x] **X-7 Bring the migrated repositories to chromokit v0.2.2.** S, no. **Done, merged on 5 December:**
  [metacooler#44](https://github.com/js2264/metacooler/pull/44),
  [hicstuff#147](https://github.com/koszullab/hicstuff/pull/147) and
  [metaTOR#111](https://github.com/koszullab/metaTOR/pull/111), each from `uvx copier update --vcs-ref
  v0.2.2`. It swaps the pre-commit's ruff hooks for the locked ruff and removes the pin check from `lint`;
  in metacooler it also removes the CI run from `release.yml` and `workflow_call` from `ci.yml`, which
  hicstuff (#143) and metaTOR (#110) had already dropped. Three things by hand: metacooler's `ty` hook is kept
  beside the ruff ones; metaTOR's `docs/api/metator.md`, written by the update, is deleted (2.T, fix 1);
  `docs/contributing.md` loses a line about the pin in metaTOR and says why CI does not run on the tag in
  metacooler. A Dependabot bump of ruff has not come since, so the first one will show that Lint passes
  without a second edit.
- [ ] **X-8 chromokit v0.3.1: the template fixes of 2.T,** then `uvx copier update` in the repositories
  that use the template (metacooler, hicstuff, metaTOR, instaGRAAL, chromosight, tinymapper). M, no.
  - **v0.3.1 is ready** on chromokit's `js/chromokit-v0.3.1` (10 December; no pull request yet): the
    decisions 12 to 14 (f1a5f13, ed806e4), and fixes 1 to 11 and the report kit's (9021a59), which were to
    be v0.3.2. There is no v0.3.2, and Conventions § 14 has its paragraph on release candidates. The new
    `tests/test_docs.py` passes in the six repositories as they are, and so do their report tests with
    the new kit.
  - **Done by the maintainer, 10 December:** the dependency graph is on in metacooler, tinymapper and
    chromosomix (it was on in the others), and the *Dependabot auto-merge* workflow is disabled in
    tinymapper, chromosight and instaGRAAL. Re-enable it once each is on v0.3.1, whose step merges only
    under a ruleset.
  - **Then, in each repository,** on a branch: the update, with the answers it needs (its release and
    that release's date, which bump-my-version does not write in `.copier-answers.yml`; the questions
    v0.3.1 adds, where the default is not the repository's), then the kits. A repository on v0.2.2 also
    takes v0.3.0's release candidates.

    ```bash
    # metacooler
    uvx copier update --vcs-ref v0.3.1 --defaults --data version=0.7.0 --data released=2026-12-10 \
      --data 'whitespace_exclude=^(README\.md$|tests/data/)'
    # hicstuff
    uvx copier update --vcs-ref v0.3.1 --defaults --data version=4.1.0 --data released=2026-12-01 \
      --data 'copyright_holder=Romain Koszul Laboratory' --data copyright_years=2018-2026
    # metaTOR
    uvx copier update --vcs-ref v0.3.1 --defaults --data api_pages=modules \
      --data 'copyright_holder=Romain Koszul Laboratory' --data copyright_years=2021-2026
    # instaGRAAL
    uvx copier update --vcs-ref v0.3.1 --defaults --data version=0.3.0 --data released=2026-12-06 \
      --data api_pages=modules --data 'copyright_holder=Romain Koszul Laboratory' \
      --data copyright_years=2014-2026
    # chromosight
    uvx copier update --vcs-ref v0.3.1 --defaults --data version=1.7.0 --data released=2026-12-06 \
      --data 'copyright_holder=Romain Koszul Laboratory' \
      --data 'whitespace_exclude=^(data_test|docs/notebooks|src/chromosight/kernels)/'
    # tinymapper
    uvx copier update --vcs-ref v0.3.1 --defaults --data version=0.15.1 --data released=2026-12-06 \
      --data 'whitespace_exclude=^tests/report/run/'
    # then, in each: the report kit's fix
    npx github:js2264/chromokit#v0.3.1 sync
    ```

    Rehearsed on 10 December, on copies of the six heads and against the branch: each update leaves
    these conflicts, and nothing else to do by hand.

    | Repository | Conflicts, and their resolution |
    |---|---|
    | metacooler | `pyproject.toml`: take the template's `parse` and `serialize`. `.pre-commit-config.yaml`: the template's `exclude` (its comment on README.md can stay) |
    | hicstuff | `pyproject.toml`: the template's. `zensical.toml`: keep its own `site_description` |
    | metaTOR | `zensical.toml`: keep its own `site_description` |
    | instaGRAAL | `release.yml`: the smoke step, the template's, which is instaGRAAL's made general. `zensical.toml`: keep its own `site_description` |
    | chromosight | `pyproject.toml`: the template's. `tests/test_docs.py`: the template's, in four places (it is formatted at 79 now) |
    | tinymapper | `pyproject.toml`: the template's. `dependabot.yml`: either comment (#10 set the same strategy) |

  - **What else changes:** metacooler's and tinymapper's `pyproject.toml` lose `maintainers`, which
    repeated the authors (answer `maintainers` to keep one). instaGRAAL's `dependabot.yml` loses its
    docker entry, which updated nothing: its CUDA bases are bumped by hand. The rest is wrapped comments,
    `tests/test_docs.py`, the whitespace exclusions and the smoke test. tinymapper's `report.py` can drop
    its second declaration of the columns (`content["pconfig"] = …`), which the kit now makes.
  - **Optional:** metacooler, metaTOR and chromosight run a MultiQC step of their own of the template's
    shape: answering `multiqc_run` and `multiqc_samples`, and deleting theirs, brings `--strict` and the
    check of each sample's columns. hicstuff's also checks MultiQC's own hicstuff module, and
    instaGRAAL's and tinymapper's check more than the template's: they keep theirs. tinymapper keeps its
    own conda job too (a matrix of hicstuff versions).
- [ ] **X-4 An end-to-end toy dataset.** L, no. Reads, run through hicstuff, then metaTOR, then
  chromosomix's fixtures. Stored as a release asset, and run weekly.
- [ ] **X-5 Versioned documentation for the zensical sites.** L, no. A copy per release, `/dev/` and
  pull-request previews, following chromosomix's `docs.yml` and `preview.yml`, built into chromokit.
- [ ] **X-6 Benchmarks for hicstuff and metaTOR**, on metacooler's pattern. L, no; optional.

## Phase 6: logs and reports

- [x] **R-0 The report kit, in chromokit,** in the same pull request as the template (2.T). L, no. Done:
  chromokit v0.2.0.
  - **Taken from metaTOR's `report.py` and `templates/report.html.j2`,** generalised:
    - the base Jinja2 template of the page, with metaTOR's header, navigation, cards, sortable and
      filterable tables, *Download CSV* buttons, plotly plots and footer, restyled with chromokit's look;
      each tool's template extends it with its own sections;
    - the writers: `report_files`, `write_txt` and `read_txt`, `write_mqc`, `write_html`,
      `write_report`, with the tool's name, its `FORMAT_VERSION` and its General Statistics columns as
      parameters.
  - **Dependencies:** jinja2 and pyyaml, as metaTOR declares them (`jinja2>=3.1`, `pyyaml>=6.0`).
  - **chromokit's manifest:** a `report` kit beside `zensical`; today `chromokit.json` names a single
    `target`. `sync` writes `src/<package>/_report/`, and `check` verifies it.
  - **Tests, in chromokit:** write a sample report; read its `report.txt` back; run MultiQC on two
    samples' files, and check that their General Statistics rows merge.
- [x] **R-1 Logs.** S per repository. **Done in every repository** (chromosomix by decision: see its line). **Only a pipeline writes a log file** (conventions § 11); a single
  command logs to stderr, and a tool with no pipeline writes no log file.
  - **hicstuff:** nothing to add. `hicstuff pipeline` already writes `<prefix>.hicstuff_<date>.log`, with
    the header, and no other command writes one: `digest`, `filter`, `rebin`, `subsample`, `convert`, …
    stay as they are.
  - **metaTOR:** `metator pipeline` is compliant: `<name>.metator_<date>.log`, the header and the closing
    line. Its single commands (`network`, `partition`, `validation`, `mge`, `host`, …) write one too
    today. They keep it, and none is added. **Decided by the maintainer (5 December): they keep their log
    files,** so 2.0.0 does not drop them. #106 left them as they are, and `AGENTS.md` says so.
  - **metacooler:** no log file, which is right: it has no pipeline, so every command logs to stderr
    only. Done in #35 (`cli/logging_utils.py`'s `setup_logging`). Its `AGENTS.md` and
    `docs/contributing.md` call this "an exception to § 11"; § 11 now makes it the rule, so reword them
    in the next pull request there.
  - **instaGRAAL:** `log.py` opens `instagraal-<date>.log` in the working directory when it is imported,
    even for `--help`, so every command writes it. Instead, only `instagraal-endtoend` attaches
    `<sample>.instagraal_<date>.log` in its output directory, with the header; the other commands
    (`instagraal`, `-polish`, `-pre`, `-post`, `-refine`, `-stats`, `-test`) log to stderr only. Soft: the
    log moves and is renamed, and a single command stops writing one. The Makefile's `clean` target,
    which removes `instagraal-*.log`, follows.
  - **chromosight:** nothing to add. It has no pipeline and writes no log file today; `detect`,
    `quantify` and `generate-config` keep logging to stderr.
  - **tinymapper:** a run is a workflow, so it keeps its log. `logs/<YYMMDD>-<sample>_<hash>.log` becomes
    `logs/<sample>.tinymapper_<YYYYMMDDHHMMSS>.log`. The run's hash moves into hicstuff's header,
    replacing tinymapper's own (`yy-mm-dd HH:MM:SS | [INFO] …`). Its `.err` and `_script.txt` follow the
    same name. Soft: scripts that read a log by its old name; a glob on `logs/*.log` still finds it.
  - **chromosomix:** a command line run that chains steps may write `<stem>.chromosomix_<date>.log`
    beside its outputs; a single command writes none. Optional. **Not done (#190):** `replay` is its only
    command that chains steps, a log file would add a file to every `--out` directory, which pipelines glob, and
    § 11's header would contradict SPECS § 23.1 (every file opens with `# chromosomix <version> cli`).
- [x] **R-2 metaTOR adopts the kit.** S, no. Done in #106.
  - Its template now extends the kit's base, and `report.py` calls the kit's writers.
  - `report.txt` (format 1), `report_mqc.yaml` (id `metator`, the same columns) and the page's content
    are unchanged. The page takes chromokit's look.
- [x] **R-3 `hicstuff report`.** L, no. Done in #141.
  - Reads a run's output directory, and runs at the end of `hicstuff pipeline`.
  - **The reads and the pairs,** from the numbers `hicstuff stats` reads off the log:
    - pairs sequenced and pairs mapped;
    - pairs on short contigs;
    - pairs filtered (loops, uncuts, abnormal);
    - PCR duplicates;
    - cis and trans contacts, and the trans ratio.
  - **Then** the distance law, the matrix's bins, and the restriction fragments.
  - **MultiQC's General Statistics:** pairs, mapped share, duplicate share, trans ratio.
  - **Dependencies:** jinja2 and pyyaml are new for hicstuff.
- [x] **R-4 `metacooler report`.** L, no. Done in #35.
  - Reads a map: a `.metacool`, or an entry of a collection.
  - **Content:**
    - genomes, contigs, bins and contacts;
    - where the contacts land: the QC block's four categories, stored by `metacooler qc` or computed;
    - a table of the genomes;
    - P(s).
  - **MultiQC's General Statistics:** genomes, contigs, contacts, the inter-genome share.
  - **Dependencies:** jinja2 is new for metacooler, which has pyyaml already.
- [x] **R-5 `instagraal-report`.** L, no. Done in #56, and it runs at the end of every `instagraal-endtoend`.
  - Reads a run's output directory, and runs at the end of `instagraal-endtoend`.
  - **Content:**
    - the mode, and the steps it ran;
    - the assembly before and after: `instagraal-stats`' N50, L50 and sequence count;
    - refine's joins and circular chromosomes, from `junctions.tsv` and `refine_report.txt`;
    - the contact maps before and after.
  - **MultiQC's General Statistics:** the N50 before and after, and the scaffolds.
  - **Dependencies:** jinja2 and pyyaml are new for instaGRAAL.
- [x] **R-6 `chromosight report`.** L, no. Done in #71, as a rich-click subcommand.
  - A new docopt subcommand. It reads a run's `<prefix>` outputs: `<prefix>.tsv`, and the pileup.
  - **Content:**
    - the pattern, the kernel and its parameters;
    - how many patterns were found;
    - their scores and distances;
    - the pileup.
  - **MultiQC's General Statistics:** the patterns found.
  - **Dependencies:** jinja2 and pyyaml are new for chromosight.
- [x] **R-7 chromosomix.** S, no. Done in #190: `parent_id`, `parent_name` and `parent_description` in its four
  MultiQC files, tested with MultiQC 1.35.
  - Its map report stays its own page, written in TypeScript.
  - Optionally, its MultiQC files add `parent_id: chromosomix`.
- [x] **R-8 `tinymapper-report`.** L, no. Done in #5. The mode is left out of General Statistics (2.T: `write_mqc`
  turns every value into a number).
  - A second console script, beside `tinymapper`, which is a single command. Every run also writes the
    report at its end.
  - **Content, by mode:**
    - reads, mapped, filtered and duplicates (samtools);
    - the spike-in calibration (ChIP);
    - peaks and FRiP (ChIP, ATAC);
    - fragment sizes (MNase, ATAC);
    - strands (RNA).
  - **Hi-C runs:** link to hicstuff's own report. tinymapper passes `<sample>^<hash>` as hicstuff's
    prefix, so for the two tools' MultiQC rows to line up, settle how that report learns the plain sample
    name.
  - **For MultiQC's own modules:** keep the samtools statistics, STAR's `Log.final.out` and MACS3's
    peaks under the sample's name, so that MultiQC reads them too.
  - **MultiQC's General Statistics:** mode, reads, mapped share, kept share, duplicates, peaks, FRiP.
  - **Dependencies:** jinja2 and pyyaml are new for tinymapper. Today they reach it through conda-lock,
    which TM-1 removes.

Each of R-2 to R-6, and R-8, also brings:
- its section on `formats.md`;
- its entry in `cli.md`;
- a test of the report on the test data;
- a CI step that runs MultiQC on that report.

## Releases

| Repository | Next release | What users may notice from this plan |
|---|---|---|
| chromokit | 0.3.0, released; 0.3.1 ready on a branch (X-8: every template fix of 2.T, the report kit's included) | the report kit and the copier template; a repository sees nothing until it syncs or applies them |
| metacooler | 0.5.0, released (then 0.5.1, 0.6.0 and 0.7.0) | the `docs` extra removed; a report |
| hicstuff | 4.1.0, released; `master` holds 5.0.0's breaking changes (#148, outside this plan) | a report; the `dev` and `docs` extras removed; new dependency floors; release notes on GitHub; the image built from the wheel, same tags |
| metaTOR | 2.0.0, not for now (`master` holds it) | 2.0's own changes, plus: the license declared as `GPL-3.0-or-later`; the `docs` extra removed; image tags `X.Y.Z` added; Python ≥ 3.11 and NumPy ≥ 2; instaGRAAL installed with it (#113) |
| instaGRAAL | 0.3.0, released (0.3.0rc1 first) | the breaking changes of #49 and #53 (in its changelog), and #54's documentation move and removed `docs` extra; from this plan: the `test` and `dev` extras removed, dependency floors, the Python cap lifted (3.10 to 3.14), the log moved and written by `instagraal-endtoend` only, a report, images without the dev tools |
| chromosight | 1.7.0, released | Python ≥ 3.10 declared (≥ 3.6 before); dependency floors; rich-click, so usage errors exit with 2 and shortened options are refused; the documentation on GitHub Pages; a report; no Dockerfile |
| chromosomix | 0.22.0, released (#199 since) | the widget on PyPI and npm; the R package numbered 0.99.0, for Bioconductor |
| tinymapper | 0.15.0, released, then 0.15.1 | conda-lock no longer installed with it; the `dev` extra removed; the log renamed; a report; a single release workflow, which checks the tag; documentation |

With one pull request per repository, each repository's logs and report ship in the release above.

The order of releases:
- chromokit releases first, with the kit and the template (done: v0.2.0, v0.2.1, v0.2.2, v0.3.0).
- metacooler releases next (done: 0.5.0, 0.5.1, 0.6.0, 0.7.0).
- hicstuff and metaTOR follow (hicstuff 4.1.0 done; metaTOR 2.0.0 not cut, and not for now).
- instaGRAAL, chromosight, tinymapper and chromosomix do not depend on the others (done: chromosight 1.7.0,
  tinymapper 0.15.0 and 0.15.1, chromosomix 0.22.0, instaGRAAL 0.3.0). metaTOR 2.0.0 depends on instaGRAAL
  0.3.0, which is out, so it waits for the maintainer alone; its bioconda recipe waits for instaGRAAL's.
- Bioconda follows every release whose run dependencies changed.

## What users may notice

| Change | Repositories | Who notices, and how | Avoidable? |
|---|---|---|---|
| Dependency floors made true, and chromosight's Python range corrected | hicstuff, instaGRAAL, chromosight, and any repository whose `bounds` job fails | Environments pinned to old versions: pip upgrades the dependency, or refuses to install. Those environments do not work today either: the metadata promises combinations that fail | **No**, if the metadata is to be true |
| Published extras removed: `hicstuff[dev,docs]`, `instagraal[test,dev]` (its `docs` extra went in #54), `metator[docs]`, `metacooler[docs]`, `tinymapper[dev]` | 5 | Anyone installing with one: pip and uv warn that it does not exist, then install the package without the tools | **Yes:** keep them for one more minor release, as deprecated |
| Read the Docs deleted; the documentation on GitHub Pages | chromosight; instaGRAAL, in #54 | Links to `*.readthedocs.io`, in papers, pages and old READMEs on PyPI, stop working | **Yes,** by keeping the projects; deleting them is your decision |
| Build rewritten: setup.py → hatchling (chromosight), setuptools → hatchling (hicstuff), `src/` layout (chromosight) | 2 | A user, only if a file drops out of the wheel, which the snapshot (A) shows. Building from a checkout with `python setup.py …` stops working; `pip install .` works | **Yes,** except the end of `python setup.py …`, which comes with removing `setup.py` |
| Python 3.10 dropped, NumPy 2 required, instaGRAAL installed with metaTOR | metaTOR (2.0.0, not cut) | Anyone on Python 3.10 or NumPy 1.x: pip and uv keep installing 1.4.0 on 3.10, and NumPy 1.x is upgraded or refused (pyarrow 26 breaks on it without saying so). Everyone: `pip install metator` also installs instaGRAAL, which needs no GPU for `scaffold` | **No** for 3.10 (end of life since October) and for NumPy 2; instaGRAAL as a dependency was decided in #113 |
| docopt → rich-click | chromosight | Scripts that rely on exit status 1 for a usage error (now 2), on shortened options (now refused), or on the text of the help and error messages (coloured when `GITHUB_ACTIONS`, `FORCE_COLOR` or `PY_COLORS` is set; `NO_COLOR=1` turns it off) | **Yes:** the plan said docopt-ng, which changes nothing; released as 1.7.0, with the changes in the changelog |
| `py.typed` added | hicstuff, metaTOR (optional) | Projects that type-check their calls into these packages get new diagnostics | **Yes:** add it only once the public API is annotated |
| instaGRAAL's log: from `instagraal-<date>.log` in the working directory, written by every command, to `<sample>.instagraal_<date>.log` in the output directory, written by `instagraal-endtoend` only | instaGRAAL | Scripts that read the log where it was, and anyone who relied on a log from a single command (`instagraal`, `instagraal-polish`, …), which now logs to stderr. hicstuff's and metaTOR's logs already follow the convention; metacooler and chromosight write none, as they have no pipeline | **No,** if its logs are to follow the convention |
| Reports: new `report` commands and files; metaTOR's page restyled on the kit | all | Readers see new pages. metaTOR's numbers, its `report.txt` and its MultiQC columns are unchanged | Nothing breaks: these are additions |
| New runtime dependencies for the reports: jinja2 and pyyaml | hicstuff, instaGRAAL, chromosight, tinymapper; metacooler (jinja2) | Installs pull two small pure-Python packages, and the bioconda recipes add them | Nothing breaks |
| tinymapper: conda-lock no longer installed with it | tinymapper | Anyone who used the `conda-lock` command a tinymapper install brought | **Yes,** but it is a development tool that tinymapper never imports |
| tinymapper's log: `logs/<YYMMDD>-<sample>_<hash>.log` becomes `logs/<sample>.tinymapper_<date>.log` | tinymapper | Scripts that read a log by its name; a glob on `logs/*.log` still finds it | **No,** if its logs are to follow the convention |
| Renaming commands, options, modules, test-data paths, doc pages or branches | none | — | Not in this plan: aliases only |

Conda and Docker changes are left out of this table, as asked: items 1.1, HS-5, MT-4, MT-7, IG-3, CS-6 and TM-7,
and #54's image tags.

instaGRAAL 0.3.0 also carries breaking changes this plan did not make, decided in #49 and #53:
- `instagraal-endtoend`'s default pipeline;
- pycuda, now the `gpu` extra;
- the default of `instagraal-polish --junction`.

## Appendix A: the packaging snapshot

Tested on metacooler (click, 44 help pages) and chromosight (docopt, `setup.py`); it leaves the
repository clean.

```bash
#!/usr/bin/env bash
# packaging-snapshot.sh OUTDIR DIST PACKAGE
# Writes down what a user installs, so that two snapshots can be diffed:
#   packaging-snapshot.sh /tmp/base hicstuff hicstuff    # at the base commit
#   packaging-snapshot.sh /tmp/head hicstuff hicstuff    # at the pull request's head
#   diff -r -x venv -x dist /tmp/base /tmp/head
# Run from the repository's root.
set -euo pipefail
out=$1 dist=$2 pkg=$3
rm -rf "$out" && mkdir -p "$out"
uv build -q --out-dir "$out/dist"          # the sdist, then the wheel built from it
tar -tzf "$out"/dist/*.tar.gz | cut -d/ -f2- | grep -v '/$' | sort > "$out/sdist.txt"
unzip -Z1 "$out"/dist/*.whl | grep -v '\.dist-info/' | sort > "$out/wheel.txt"
unzip -p "$out"/dist/*.whl '*.dist-info/METADATA' |
  grep -E '^(Requires-Python|Requires-Dist|Provides-Extra|License-Expression|License):' |
  sort > "$out/metadata.txt"
unzip -p "$out"/dist/*.whl '*.dist-info/entry_points.txt' > "$out/entry_points.txt"
uv venv -q "$out/venv"
uv pip install -q --python "$out/venv/bin/python" "$out"/dist/*.whl
COLUMNS=100 "$out/venv/bin/python" - "$out" "$dist" "$pkg" <<'EOF'
"""Every command's --help, and __version__, as the installed wheel gives them."""
import importlib, importlib.metadata as md, pathlib, subprocess, sys

out, dist, pkg = pathlib.Path(sys.argv[1]), sys.argv[2], sys.argv[3]
(out / "version.txt").write_text(f"{importlib.import_module(pkg).__version__}\n")
try:
    import click
    from click.testing import CliRunner
except ImportError:
    click = None

for ep in md.distribution(dist).entry_points:
    if ep.group != "console_scripts":
        continue
    root = ep.load()
    if click is None or not isinstance(root, click.Command):
        # docopt and other parsers: the top-level help only.
        run = subprocess.run([pathlib.Path(sys.executable).parent / ep.name, "--help"],
                             capture_output=True, text=True)
        (out / f"help-{ep.name}.txt").write_text(run.stdout + run.stderr)
        continue

    def walk(command, path):
        result = CliRunner().invoke(root, [*path, "--help"], prog_name=ep.name)
        (out / f"help-{'-'.join([ep.name, *path])}.txt").write_text(result.output)
        if isinstance(command, click.Group):
            for name in sorted(command.commands):
                walk(command.commands[name], [*path, name])

    walk(root, [])
EOF
ls "$out"
```

## Appendix B: snippets

### B.1 Pre-commit runs the locked ruff

**Replaces** a lint step that checked pre-commit's ruff `rev` against the ruff of `uv.lock`. That step
failed every Dependabot bump of ruff, which edits `uv.lock` and not `.pre-commit-config.yaml`. The hooks
are `local`: they run the ruff of the environment, so there is one ruff and nothing to keep equal. They
are `astral-sh/ruff-pre-commit`'s two hooks, on the files those take (ruff-pre-commit v0.17.6):

```yaml
  - repo: local
    hooks:
      - id: ruff-check
        name: ruff check
        entry: uv run --locked ruff check --force-exclude --fix
        language: system
        types_or: [python, pyi, jupyter]
        require_serial: true
      - id: ruff-format
        name: ruff format
        entry: uv run --locked ruff format --force-exclude
        language: system
        types_or: [python, pyi, jupyter, markdown]
        require_serial: true
```

chromokit's template writes them from v0.2.2. Before it, metacooler, hicstuff and metaTOR had the pin and its
check (X-7).

### B.2 This version's changelog section

For `release.yml`, replacing metaTOR's and metacooler's two versions.
- **What it reads:** the `## [X.Y.Z]` heading, then everything up to the next `## ` heading or a `---`
  line. `## Unreleased` and `## [Unreleased]` both work.
- **Tested on** instaGRAAL's 0.2.0 (#54), metaTOR's 1.3.10 and 1.4.0, and chromosomix's 0.21.0.
- **No section:** a missing version, or a heading without brackets (metacooler's today), gives nothing,
  and the check below fails.

```bash
awk -v ver="$VERSION" '
  /^## / { if (found) exit; if (index($0, "## [" ver "]") == 1) found = 1; next }
  found && /^---$/ { exit }
  found
' docs/changelog.md > release-notes.md
grep -q '[^[:space:]]' release-notes.md ||
  { echo "::error::docs/changelog.md has no entry for $VERSION"; exit 1; }
```

### B.3 `changelog.yml`

A workflow of its own, so that adding the label re-runs this check and nothing else.

```yaml
name: Changelog

on:
  pull_request:
    types: [opened, synchronize, reopened, labeled, unlabeled]

permissions:
  contents: read

jobs:
  entry:
    name: Changelog entry
    # Skipped, which counts as passed, when the pull request is labelled no-changelog.
    if: ${{ !contains(github.event.pull_request.labels.*.name, 'no-changelog') }}
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
          persist-credentials: false
      - name: A change to src/ comes with a changelog entry
        env:
          BASE: ${{ github.event.pull_request.base.sha }}
        run: |
          changed=$(git diff --name-only "$BASE"...HEAD)
          if grep -q '^src/' <<<"$changed" && ! grep -qx 'docs/changelog.md' <<<"$changed"; then
            echo "::error::src/ changed but docs/changelog.md did not. Add an entry under Unreleased, or label the pull request no-changelog."
            exit 1
          fi
```

### B.4 instaGRAAL's image tags

Done in #54: its `docker.yml` is the reference for images in several variants (conventions § 15).

### B.5 metacooler's `downstream` job

```yaml
  downstream:
    name: ${{ matrix.repository }} with this metacooler
    runs-on: ubuntu-latest
    timeout-minutes: 45
    continue-on-error: true   # advisory until both suites are known to be stable here
    strategy:
      fail-fast: false
      matrix:
        repository: [koszullab/hicstuff, koszullab/metaTOR]
    steps:
      - uses: actions/checkout@v7
        with:
          path: metacooler
          persist-credentials: false
      - uses: actions/checkout@v7
        with:
          repository: ${{ matrix.repository }}
          path: downstream
          persist-credentials: false
      - uses: astral-sh/setup-uv@v7
      - name: Its locked environment, with this metacooler
        working-directory: downstream
        run: |
          uv sync --locked          # hicstuff needs --extra dev until HS-2
          uv pip install ../metacooler
      - name: Its tests
        working-directory: downstream
        # --no-sync: plain `uv run` would put the locked metacooler back.
        run: uv run --no-sync pytest -q --no-cov
```

### B.6 The bioconda recipes of chromosight 1.7.0 and metacooler 0.6.0

Each replaces `recipes/<name>/meta.yaml` in bioconda-recipes, on the bot's branch (`bump/chromosight`,
`bump/metacooler`) for a member of bioconda, or in a pull request that supersedes the bot's. The checksums
are PyPI's. Once the checks pass, `@BiocondaBot please add label` asks for a review.

chromosight, in place of bioconda-recipes#72903's:

```yaml
{% set name = "chromosight" %}
{% set version = "1.7.0" %}

package:
  name: "{{ name|lower }}"
  version: "{{ version }}"

source:
  url: https://files.pythonhosted.org/packages/source/{{ name[0] }}/{{ name }}/{{ name }}-{{ version }}.tar.gz
  sha256: bf0b58510252fff5a4258505b090c50ce21aed418b3c378f389a25693b067c27

build:
  number: 0
  noarch: python
  script: {{ PYTHON }} -m pip install . --no-deps --no-build-isolation --no-cache-dir -vvv
  entry_points:
    - chromosight = chromosight.cli.chromosight:cli
  run_exports:
    - {{ pin_subpackage(name, max_pin="x") }}

requirements:
  host:
    - python >=3.10
    - hatchling >=1.27
    - pip
  run:
    - python >=3.10
    - click >=8.0
    - cooler >=0.8.2
    - jinja2 >=3.1
    - jsonschema >=3.1
    - matplotlib-base >=3.5
    - numpy >=1.21.2
    - pandas >=1.3.3
    - pyyaml >=6.0
    - rich-click >=1.9
    - scikit-learn >=1.0.2
    - scipy >=1.7.2

test:
  imports:
    - chromosight
    - chromosight.cli
    - chromosight.kernels
    - chromosight.utils
  commands:
    - chromosight --help
    - chromosight report --help

about:
  home: https://github.com/koszullab/chromosight
  summary: Detect loops (and other patterns) in Hi-C contact maps.
  license: MIT
  license_family: MIT
  license_file: LICENSE
  doc_url: https://koszullab.github.io/chromosight/
  dev_url: https://github.com/koszullab/chromosight

extra:
  identifiers:
    - doi:10.1038/s41467-020-19562-7
  recipe-maintainers:
    - cmdoret
    - js2264
```

metacooler, in place of bioconda-recipes#72901's, which builds as it is: this one also brings `hatchling` and
`pyfaidx` to 0.6.0's floors.

```yaml
{% set name = "metacooler" %}
{% set version = "0.6.0" %}

package:
  name: {{ name }}
  version: {{ version }}

source:
  url: https://files.pythonhosted.org/packages/source/{{ name[0] }}/{{ name }}/{{ name }}-{{ version }}.tar.gz
  sha256: 18bc833444a9fdbc2fde7634067baedfcb772e7f7a8e1449dc0910fdc02a3ff0

build:
  number: 0
  noarch: python
  script: {{ PYTHON }} -m pip install . --no-deps --no-build-isolation -vvv
  entry_points:
    - metacooler = metacooler.cli.main:cli
  run_exports:
    - {{ pin_subpackage(name, max_pin="x.x") }}

requirements:
  host:
    - python >=3.10
    - hatchling >=1.33.0
    - pip
  run:
    - python >=3.10
    - cooler >=0.10
    - h5py >=3.8
    - numpy >=1.24
    - pandas >=2.0
    - rich-click >=1.9
    - rich >=13
    - pyfaidx >=0.9.2.4
    - matplotlib-base >=3.7
    - scipy >=1.10
    - click >=8.1
    # metacooler's metadata asks for pyyaml>=6.0.4, which conda-forge does not
    # have yet (its latest is 6.0.3). 6.0 was metacooler's floor until a
    # Dependabot update raised it, and the 0.5.1 package uses it too.
    - pyyaml >=6.0
    - pyarrow >=13
    - jinja2 >=3.1

test:
  imports:
    - metacooler
  commands:
    - metacooler --help

about:
  home: https://github.com/js2264/metacooler
  summary: Hi-C contact maps for metagenomes, an extension of the cooler format.
  license: MIT
  license_family: MIT
  license_file: LICENSE
  doc_url: https://js2264.github.io/metacooler/

extra:
  recipe-maintainers:
    - js2264
```

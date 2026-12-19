# CCE 114 Geomatics on GitHub: status and handoff

*Written 2026-09-02, at the end of the first full build-out day. For Dan Ames, Dr. Halgren, the
TAs, and any future Claude session. The short version: the course site is complete enough to
teach from for Fall 2026; what remains is polish, a few instructor confirmations, and the
per-semester date pass.*

## What this is

The course now lives in one GitHub repository, **BYU-Hydroinformatics/cce114-geomatics**, and is
published as a website at **https://byu-hydroinformatics.github.io/cce114-geomatics/**. Every push
to `main` rebuilds and redeploys the site in about a minute (GitHub Actions, `.github/workflows/pages.yml`).
The site is the student-facing source of truth. The Google Docs and PowerPoints in the Drive
folder (`ames-sync/Work/Teaching/CCE 114 Geomatics`) are now an archive; edits go to the repo only.

Learning Suite still holds what changes every semester: dates, quizzes, submissions, grades,
attendance, and TA contact details. The site deliberately links to Learning Suite for those rather
than repeating them.

## What is done

**Labs (done before this session).** All eleven lab assignments were converted from Google Docs
to Markdown with images, one folder per lab under `docs/assignments/`. Lab 4's screenshots that
contradicted the text were re-shot in QGIS 3.44 today; the other labs' images were upscaled from
the original documents and are readable, though older QGIS versions show in some of them.

**Course structure (today).** The Fall 2026 Learning Suite syllabus was turned into
semester-agnostic pages:

- `docs/index.md`: the course overview — description, instructors, prerequisites, textbook, software, learning outcomes, how the course works, and where everything lives
- `docs/schedule.md`: the 15-week overview table, linking to the weekly pages below
- `docs/weeks/week-NN.md`: 15 weekly lesson-plan pages (restructured 2026-09-09, see below), each with
  the Tuesday concepts session and the Thursday hands-on session together
- `docs/policies/`: grading, attendance and participation, exams, university policies, plus the existing AI policy
- `docs/assignments/deliverables.md` (the Assignments overview: labs, quizzes, in-class activities, experiences, final project) and `docs/assignments/final-project.md`

Everything is expressed in week numbers and weekdays, never calendar dates, so the same site
serves Fall (September to December) and Winter (January to April). The weekly rhythm is
**Tuesday: concepts lecture (Dr. Ames), Thursday: demo and hands-on in QGIS (Dr. Halgren)**;
Week 1 meets only on Thursday.

**Lecture slides (today).** Sixteen Marp web slide decks covering fourteen class days, built
from the PowerPoints, each with speaker notes (press P in the deck), Today's Goals, a Thursday
preview, and Before Next Class slides, and with software wording updated from ArcGIS to QGIS:

| Day | Deck | Day | Deck |
| --- | --- | --- | --- |
| 1 | Course Introduction; Introduction to GIS | 14 | Geodesy, Projections, and Coordinate Systems |
| 2 | GIS Data Models & File Formats | 16 | Spatial Metadata |
| 4 | Maps, Symbology, and Cartography | 18 | Introduction to Geoprocessing |
| 6 | GPS, Part 1 | 21 | Introduction to CCE 414 |
| 7 | GPS, Part 2 | 22 | Project Site Selection (Walmart) |
| 8 | Working with Vector Data | 23 | Workflow Walkthrough; Concepts Review |
| 10 | Raster Analysis and Map Algebra | | |
| 12 | Finding Spatial Data and Web Services | | |

All ArcMap screenshots in those decks were replaced with QGIS 3.44 captures today. The Day 21 deck, which describes CCE 414, kept its ArcGIS 10 screenshots until it
was rebuilt on 2026-11-30 around the Fall 2026 course; it now shows example maps from the CE 414
site and has no ArcMap screenshots left.

**Thursday hands-on run sheets and Tuesday activities (2026-09-02, evening).** Originally built as
`docs/hands-on/`, one run sheet per Thursday for Weeks 2 to 12 (goal, prep checklist, 50-minute plan,
QGIS 3.44 walkthrough, the graded upload, common snags) plus `tuesday-activities.md`, collecting
Dr. Ames's lecture activities with their setup and the full metadata-melodrama script. On
2026-09-09 this content was folded into the Tuesday/Thursday sections of each `docs/weeks/week-NN.md`
page (see "Restructuring" below) — the `docs/hands-on/` tree no longer exists; the same content lives
under the `<!-- tuesday-notes -->` and `<!-- thursday-notes -->` markers on the relevant week pages.
`docs/assignments/web-mapping-with-ai.md` is the spec for the Web Mapping with AI Experience (kicked
off Week 11 Thursday). Structural decisions made with Dan that day: both GPS decks are given on
Tuesday of Week 4 and Thursday is field collection plus the CSV import; Week 11 became "Geoplanning
and Georeferencing" (Thursday: a real scan with GCPs and residuals) because no georeferencing
lecture or lab existed. The Tuesday was first a neighborhood-sketch georeferencing activity, which
belonged to CE 414; on 2026-11-05 it became a geoplanning (site layout and design) lecture, Day 20,
with a Paper Site Plan activity; the CCE 414 intro
moved to Tuesday of Week 14, followed by project work; Thursday of Week 14 is Lab 12 work time and
Tuesday of Week 15 is exam review (presentations were dropped 2026-11-17). Graded in-class activities are one per class meeting, 5 points each;
new ones are First Map: Utah County (Week 2 Thu), DEM Profile (Week 6 Thu), Playing with Projections
(Week 8 Thu), AGRC Metadata (Week 9 Thu), and Paper Site Plan (Week 11 Tue).

**Restructuring to one page per week (2026-09-09).** The site originally spread each week across
three menus: `docs/lectures/day-NN.md` (Tuesday, generated), `docs/hands-on/week-NN.md` (Thursday,
hand-written), and `docs/hands-on/tuesday-activities.md` (a separate Tuesday-activity index) — three
places for the same 15 weeks, and a sidebar of about 90 links. At Dan's request this became one page
per week, `docs/weeks/week-NN.md`, so the nav is simply Week 1 through Week 15 under a **Schedule**
tab, and Learning Suite can point at one URL per week. Thursday sessions
now head with the run sheet's applied title (e.g. "First Map in QGIS") rather than the lecture
generator's academic title, since both sessions share a page. `tools/build_schedule.py` was rewritten
to emit `docs/weeks/week-NN.md` instead of one page per day; see rule 3 in `CLAUDE.md` for the two
marker names.

**Aligned with the CE 414 site (2026-09-10).** The sibling
[ce414-gis-applications](https://github.com/BYU-Hydroinformatics/ce414-gis-applications) site had
converged on a two-section shape and this site now matches it. The nav has exactly two top-level
sections, **Course** and **Schedule**, and `mkdocs.yml` is back on `navigation.sections` (plus
`toc.integrate`, so page headings fold into the left sidebar instead of taking a third column).

The labs left the nav entirely. There is no Assignments section and no standalone lab list: each
lab is reached from the "Due this week" table on the week it is due, and from the Due column of the
schedule table. `docs/assignments/README.md` was deleted and its two inbound links (from
`deliverables.md` and `policies/ai-policy.md`) now point at the schedule. `docs/course.md` was
merged into `docs/index.md`, matching how CE 414 folded its course overview into its home page.
`mkdocs build --strict` passes; the eleven lab pages and the two project pages show up in mkdocs'
"exist in the docs directory, but are not included in the nav" INFO line, which is the intended
arrangement, not a warning.

Week pages now open with a two-column **Due this week** table (What / Details) in place of the old
bullet list, again matching CE 414. The week's reading moved into that table from the per-session
`### Reading` block, so it appears once per page. `docs/javascripts/external-links.js` was copied
over from CE 414: it opens external links and data downloads in a new tab so a student following a
lab keeps their place.

Not carried across: the `glightbox` click-to-zoom plugin (it needs `mkdocs-glightbox` added to the
build in both `CLAUDE.md` and the GitHub Actions workflow) and a site favicon, which CE 414 has and
this site does not.

**Learning Suite links open in a new tab: done 2026-09-10.** Every link on Learning Suite that
leaves Learning Suite now carries `target="_blank" rel="noopener"`, so a student following a lab or
a deck keeps their place in the course.

The external links (Google Sheets, YouTube, xkcd, The True Size, Jason Davies, the Walmart portal)
and the four file downloads were already set that way; the course-site links were the ones that had
been missed. On the Schedule, 59 of 60 course-site links opened in the same tab. All of them were
fixed, across 27 day items. In the assignment descriptions, the eleven lab links were already fine;
six were not, and were fixed: the five In Class Activity pointers (First Map, DEM Profile, Playing
with Projections, AGRC Metadata, Georeference Your Neighborhood) and the Web Mapping with AI
Experience. Verified after a clean reload: Schedule 63 course-site plus 4 downloads plus 12 external,
all new-tab; assignment descriptions 17 of 17.

How to do this again, because the UI fights you. Schedule day items are edited by clicking the text
of the item itself, not the day title and not empty space (empty space opens *New Text Item*, and
the title sometimes just collapses the week). The reliable aim is a point on the same line as the
link but a few pixels left of it, inside the same paragraph. Programmatic `element.click()` and
synthetic `MouseEvent`s do not open the editor at all, and when they appear to, they open a
neighbouring item; only real clicks work. Once the dialog is open the edit itself is easy through
the CKEditor API: `CKEDITOR.instances[<the one key>]`, `getData()`, add the attribute, `setData()`,
`updateElement()`, then click Save. The rendered page does not always re-render after a save, so
counts are only trustworthy after a full reload. Assignment descriptions are edited from the pencil
in each row of the instructor Assignments page; the same CKEditor recipe applies.

One thing to watch: the *Show Categories* filter panel, opened by the small triangle beside the
Date column header, overlays the middle of the page and swallows clicks meant for the schedule. A
stray click there switched *Practice Your Skills* off. It was switched back on and confirmed after
a reload; the eight category checkboxes should read off, off, on, on, off, on, off, off.

**Learning Suite links: re-audited 2026-09-10.** After the CE 414 alignment above, every link on
Learning Suite that points at this site was checked again, in the Fall 2026 course. The restructure
turned out to break nothing: comparing the full published URL set before and after, only
`/course/` and `/assignments/` disappeared, and neither was linked from Learning Suite. Every `##`
session heading on the fifteen week pages is byte-identical to before, so all the Tuesday and
Thursday anchors placed in the 2026-09-09 pass still resolve.

One link was broken, and had been since the September 9 restructure rather than by this one: the
first class day's *Lecture materials* line still pointed at `lectures/day-01/`, a survivor of the
old one-page-per-day structure. It now points at
`weeks/week-01/#day-1-course-introduction-and-introduction-to-gis`. Fixed in place and confirmed
after a reload.

What was checked, all against a local `mkdocs build` of the new structure: the Schedule page's 34
unique site links plus 16 deck links (every deck has a source file under `slides/`), and the
descriptions of all 37 assignments, which hold 17 site links (the eleven labs, five In Class
Activity pointers at week anchors, and the Web Mapping with AI Experience). Zero broken. Assignment
descriptions are only reachable through Student View, where clicking a title expands its
description.

**Learning Suite links: done 2026-09-09.** The restructure broke every direct link on Learning
Suite. All 43 on the Schedule page (26 `lectures/day-NN`, 11 `hands-on/week-NN`, 6
`hands-on/tuesday-activities#...`) and 5 more inside In Class Activity descriptions on the
Assignments page now point at `weeks/week-NN` with the right Tuesday or Thursday anchor. Every
target and anchor was checked against the live site. Slide and lab links were unaffected. If the
week pages are ever retitled, those anchors go stale, because the `##` heading text is the slug.

**Top tabs and the schedule table (2026-09-10).** The schedule table got its Tuesday and Thursday columns back, each cell linking to the
session heading on the week page (`weeks/week-NN.md#tuesday-...` / `#thursday-...`); the generator
computes those slugs with the same rule python-markdown uses, so they stay in step with the
headings. The generator's nav rewrite also now replaces the whole existing `- Schedule:` block and
fails loudly if it cannot find it (the previous pattern matched only the pre-restructure file, so a
rerun left the nav untouched).

**Hands-On Practice pages (2026-09-10).** The eleven Thursday run sheets moved out of the week
pages into `docs/handson/week-NN.md`, one page and one URL per session, listed under a new
**Hands-On** top tab with an index at `docs/handson/README.md`. The week page keeps the
student-facing Thursday section (badge, topics, materials, graded activity) and carries a large
green callout linking out to the guide. Each hands-on page gained a **Practice run before class**
section: the data needed, a twenty- to thirty-minute solo rehearsal in the same order as the class
walkthrough, an explicit "you are ready when" test, and the one failure most likely to bite. The
motivation was that whoever teaches Thursday could not easily find or rehearse the session in
advance.

Session type is now marked with a CSS badge — **Lecture**, **Hands-On Practice**, **Lab** — defined
in `docs/stylesheets/extra.css` and emitted by the generator; lab badges were added by hand to the
eleven lab pages, each naming the due week and linking to the hands-on session that prepares for
it. Emoji were tried first and rejected: the mouse glyph does not render in the theme's font stack.

`KIND_LABEL` no longer names professors ("Demo and hands-on (Dr. Halgren)" became the
Hands-On Practice badge), which brings the generated pages in line with rule 7 in `CLAUDE.md`.
The `<!-- thursday-notes -->` marker is gone; the run sheets now sit below `<!-- runsheet -->` on
the hands-on pages. Session `##` headings on the week pages did not change, so the Learning Suite
links fixed on 2026-09-09 still resolve.

**Four-card week pages, header menus, light mode (2026-09-23).** Brought in line with CE 414 again.
The site has no sidebars: the left navigation and the table of contents are gone, and each
top-level nav section becomes a dropdown in the header (`overrides/partials/header.html`,
`docs/javascripts/menu.js`), so the nav is two sections, **Course Info** and **Schedule**. The
Hands-On top tab is gone; each guide is linked from its week, and the index is linked from the
home page and the schedule overview.
The palette is light only. `tools/cache_bust.py` appends a content hash to the CSS and JS links so
a browser never pairs new markup with a cached stylesheet (it must also be listed in
`mkdocs.preview.yml`, since `INHERIT` replaces the hooks list).

Every week page is now four cards — Presentation Slides, In-Class Practice, Lab Assignment,
Reading Quiz — under an optional "Also this week" callout. Tuesday topics became the description
of the Tuesday deck; Tuesday materials sit under the slides; the Tuesday activity, the Thursday
hands-on callout and the self-check quizzes share the In-Class Practice card. `WEEKS` lost its
free-text `due` list in favor of `quiz=(n, title)`, `lab=n` and `also=[...]`. The seven Tuesday
activity write-ups moved from under `<!-- tuesday-notes -->` on the week pages to their own pages,
`docs/activities/week-NN.md`, below `<!-- notes -->`, linked as "Activity guide" from the card.
The session `##` headings are gone from the week pages, but each page keeps invisible
`<span id>` anchors with the old slugs, so the Learning Suite links fixed on 2026-09-09 still land
on the right page.

**Assignments overview (2026-09-23).** The Course Info menu lost its Hands-On Guides entry, and
"Quizzes, Activities & Experiences" became **Assignments** (same file, `docs/assignments/deliverables.md`,
so existing links hold). It is now an overview of each kind of graded work — lab exercises, reading
quizzes, in-class activities, experiences, final project — without the per-quiz and per-activity
tables or any week numbers, because those details keep changing on Learning Suite. The 6th-edition
page-range note went with the quiz table. The Exams page likewise no longer ties the Concepts Exams
to Weeks 7 and 12. Week-specific timing belongs on the week pages, which the generator keeps current.

**Data.** `UtahCountyData.zip` (38 MB: county boundary, major roads, cellular towers, DEM) is
attached to the **`course-data-2026` GitHub release** rather than committed, so clones stay small;
the Day 2 deck, the week pages and the hands-on pages all link to that asset. Every lab's own data
lives in `docs/assignments/lab-NN/data/` and ships with the site. To add another large file, run
`gh release upload course-data-2026 <file>` and link to the asset URL the release gives you.
Release assets are public and unmetered. Note that removing the zip from the working tree does not
shrink `.git`, which still carries it in history; that would need a history rewrite, which nobody
should do casually on a published repository.

**Day 13 trimmed after its first teaching (2026-10-15).** The Thursday deck ran long and felt
like too much, and the food-delivery analogy (fridge, takeout, delivery; WFS as raw ingredients)
did not land. The deck went from 24 slides to 16, built around one question: does a service send a
*picture* or the *features*? The analogies are now download versus Spotify, and a screenshot of a
spreadsheet versus the spreadsheet itself. WCS, vector tiles, OGC and GetCapabilities survive only
in speaker notes. Lab 6's Background got the same treatment, and its two food images were deleted.
The `services` self-check quiz was left as it was; its GetCapabilities question now goes beyond
the slides, but the speaker note covers it.
Later the same day the SIOY flyer came out, and two **Live demo** slides were added (a USGS
3DEP WMS, then the USGS Mineral Resources WFS), because at the time several UGRC layers did not load
in QGIS 3.44. UGRC fixed that on 2026-11-30 (agrc/dolly-carton#62), so Labs 6 and 11 and the Day 13
deck now connect straight to the ArcGIS REST services, with the Open SGID database kept only as a
backup for a server outage. The demo slides stay, since they show a WMS and a WFS. **Before teaching
Day 13, run `tools/check_demo_services.py`** with QGIS's Python (the command is in its docstring) to
confirm the demo services still answer, and re-run the two UGRC checks in the private repo
(`plans/ugrc-extent-census.py` and `plans/ugrc-qgis-load-test.py`) in case the problem has come back.

**Week 7 Thursday became a lecture (2026-10-09).** For Fall 2026 the instructor who usually
teaches Thursday was away in Week 7, so the week became two lectures, with an easy follow-along at the end of Thursday in place of the full hands-on session.
The old Day 12 deck was split in two: `slides/day-12/finding-spatial-data.md` (Tuesday: who
makes data, national sources, UGRC and the SGID, download versus service) and
`slides/day-13/web-services.md` (Thursday: a light introduction to the OGC services, XYZ and
ArcGIS REST, then a follow-along of Lab 6 Step 3 that students upload as the graded in-class activity, *Getting Data through Web Mapping Services*). Each deck ends with its own self-check quiz:
`find-data` was rewritten around data sources and a new `services` quiz took its web-services
questions. The Scavenger Hunt slide now links the existing "Data Source Scavenger Hunt" tab of
the CCE 114 Geomatics Master Spreadsheet, which closes that TODO. `docs/handson/week-07.md`
(the "Web Services in QGIS" run sheet) was deleted; it is in git history if a later semester
wants the full hands-on session back, along with its `DAYS` entry (`kind="hands-on"`,
`handson="week-07"`). The Learning Suite in-class activity was kept: one student had already
submitted it, and the follow-along is its replacement.

## How things are generated

Two files are the source of truth for structure; edit them rather than their outputs.

- **`tools/build_schedule.py`** holds the DAYS and WEEKS tables. Running
  `python3 tools/build_schedule.py` regenerates `docs/schedule.md`, all 15 `docs/weeks/week-NN.md`
  pages, the hands-on and activity-guide pages, and the Schedule section of `mkdocs.yml`. To add a
  slide deck to a day, add it to that day's `slides=` list and rerun. Week pages are fully
  generated; hand-written text survives only on the hands-on pages below `<!-- runsheet -->` and
  on the activity guides below `<!-- notes -->` (see rule 3 in `CLAUDE.md`).
- **`mkdocs.yml`** holds the Course Info menu; labs are reached from their week, not the nav.

Slide decks are plain Markdown in `slides/day-NN/`, one folder per day with an `images/`
subfolder, built by marp-cli in the workflow. `slides/theme/cce114.css` is the shared theme.

## How to work on it

- **Local preview of the site:** `pip install mkdocs-material mkdocs-github-admonitions-plugin`
  then `mkdocs serve`. Note that `mkdocs serve` mounts the site under `/cce114-geomatics/`.
- **Local preview of a deck:** `npx -y @marp-team/marp-cli@latest --no-stdin --theme slides/theme/cce114.css --html slides/day-NN/deck.md -o /tmp/deck.html`.
  For PNG renders add `--allow-local-files --images png`. Without `--no-stdin` marp hangs.
- **Converting another PowerPoint:** follow `tools/slide-conversion-guide.md`, using
  `tools/pptx_extract.py` to dump text, notes, media, and contact sheets. Today's decks were each
  produced by a Claude sub-agent following that guide in about ten minutes.
- **Screenshots from QGIS:** two in-app drivers show the pattern. `tools/qgis_lab04_dialog_shots.py`
  captures dialogs; `tools/qgis_reshoot_screens.py` also builds Print Layouts, a terrain pair, and
  a Model Designer view. Paste the `exec(...)` line into the QGIS Python console. Captures are
  native 2x and need no screen-recording permission. QGIS cannot read or write under `~/Desktop`,
  `~/Documents`, or `~/Downloads` on macOS, so keep working folders elsewhere.
- **Git:** the repo identity is set locally (Dan Ames, dpames@gmail.com). Small separate git
  commands work best with the Claude permission classifier.

## Each semester

1. Update dates on Learning Suite (the site has none).
2. Read `docs/schedule.md` against the Learning Suite calendar and fix any week where a
   holiday moves a session; Week 13 and Week 15 absorb the usual ones.
3. Check every deck's closing Final Thoughts slide reads correctly for the current lab and quiz.
4. Update TA information on Learning Suite; the site does not list TAs.
5. If QGIS LTR moves past 3.44 on the lab machines, re-shoot dialog screenshots with the
   drivers above.

## What still needs a person

Collected from the conversion notes at the end of each deck (search for `Conversion notes` and
`TODO`) and from `tools/image-improvements-handoff.md`:

- **Lab rubrics itemized (2026-12-10), for the next offering.** Every lab's Grading Rubric is now
  one checkable line per row (0.5 to 3 points) under group rows that keep the old subtotals; totals
  are unchanged (30, and 60 for Lab 12). Several labs gained a deliverable so a line can be graded
  from the PDF: Lab 1 a second, statewide screenshot; Lab 2 the town's population and `LAN_FA_TY`
  value; Lab 3 photo captions; Lab 4 the canal stretch length and two area-table screenshots; Lab 5
  Identify Results screenshots; Lab 10 a homes attribute table and the market and recreation
  measurements; Lab 11 a PotentialCustomers attribute table; Lab 12 at least three captioned
  intermediate pictures and one stated limitation. Still to decide or fix:
    - Learning Suite's Lab 12 rubric still has the six bare categories; the category totals match,
      so it works, but the line items are only on the site.
    - Lab 4 Step 6 lists title, legend, scale bar, north arrow, name and date; the rubric also
      grades neatline, citations, section and lab number. Align the step with the rubric.
    - Lab 4's backup-data note says "skip to step 4" and Lab 3 step 10 says names come "from
      Step 2" (they are in Step 1): stale step numbers, not fixed.
    - Lab 3 step 43 calls 330 to 380 acres sensible; the rubric keeps the older 315 to 385.
    - Labs 5, 6 and 9 say "all required cartographic elements" in their steps; the rubric lines
      use Lab 2's six. Lab 11 follows its own step 31.3 (no neatline; name and date).
    - Lab 11 Deliverables ask for class section and lab number, but step 31.3 and the rubric ask
      only for name and date.
    - Thresholds the rubric sets that the steps do not: Lab 3 "at least two error sources",
      Lab 10 "70 to 79 homes" for partial credit, Lab 12 "at least three criteria".
    - Not checked in QGIS: that a `.qmd` file shows title, abstract, license, contact and history
      near the top (Lab 8), and that the lab machines' image viewer shows the `.tif` extension
      (Lab 5).
- **Final exam day (resolved 2026-09-02):** the university slot for Fall 2026 is Thu Dec 17, 11:00 am to
  2:00 pm, 234 CB. The site now says finals week generically; Dec 8 is final exam review.
  Learning Suite's Dec 8 entry, a new Dec 17 entry, and the Final Exam assignment date were updated the
  same night (see the session notes); re-check each semester.
- **Week 3's data bundle is now on the site; Week 10's is not (2026-09-17).** *United States
  Shapefiles.zip* ships with the site as
  `docs/handson/data/united-states-shapefiles.zip` (2.9 MB, byte-identical to the Learning Suite
  attachment, sha256 `8e6625ad1adc4784d2124f88f20778c3714c04afd9fe6df8d306274731b503de`), linked
  from the Week 3 Materials list and from walkthrough step 0. No GitHub Release was needed, the
  same call made for the Lab 7, 8 and 10 data: under a few megabytes, ship it with the site.

  **Still open: the Week 10 session's *United States.zip*.** It lives only on the Thursday of
  Week 10 Schedule entry ("Geoprocessing - Part 2") and `docs/handson/week-10.md` still carries a
  `<!-- TODO -->` at the spot. It has the same byte size as the Week 3 zip, 2,944,194, so the
  first thing to do is compare its sha256 against the one above: if they match, point Week 10 at
  the file already committed and delete the TODO. Otherwise download it and add it beside the
  other under `docs/handson/data/`.

- **Ten of the eleven hands-on pages still have no figures.** Week 3 was done on 2026-09-17:
  fourteen QGIS 3.44 captures, shot against the real class zip by
  `tools/qgis_week03_dialog_shots.py` (headless dialogs) and `tools/qgis_week03_window_shots.py`
  (main window and Print Layout), with `tools/reshoot_week03.sh` running both passes and
  normalizing to the repo's 2000 px ceiling. Those three files are the template for the other
  ten; the gotchas that cost the most time are in their header comments. Roughly four to six
  captures per session is enough for the shorter walkthroughs.

  Shooting Week 3 also showed why this is worth doing beyond illustration: the run sheet had
  been telling readers to type field names (`POP`, `NAME`) that do not exist in the data, and
  nobody had caught it because nobody had run the session from the page. **Expect the same kind
  of drift in the other ten.**
- **The Week 11 run sheet names a specific TA** (Harrison) as the person who gives a
  pitch; Week 7's run sheet, which named Isabel, was retired on 2026-10-09. Those names go stale every semester and a substitute cannot act on them. Consider
  rewording to the role. Week 3's mention went on 2026-09-17 when that page was rewritten for
  students to read during class.
- **Day 21 (resolved 2026-11-30):** the deck was rebuilt from the Fall 2026 CE 414 site. It tours
  the eleven current labs plus Lab 12 with each lab's own example map, and the 2021 ArcGIS 10
  screenshots are gone. Taught from on 2026-12-01. Recheck the lab list against the CE 414 site
  each semester.
- **Day 7:** the Air Force One activity distances are from the 2021 classroom; re-measure.
- **Day 6:** the worked signal-delay example keeps the source's numbers, which are not GPS-scale;
  a sanity-check callout was added. Decide whether to change the example.
- **Day 12 and Day 23:** class sign-up and scavenger-hunt Google links were dead and are marked
  TODO; create new sheets if you want them back.
- **Day 4:** the two-part "which elements are required" poll has no answer key in the source.
- **Day 20 (Geoplanning):** no source deck existed; `slides/day-20/geoplanning.md` was written new on
  2026-11-05 (site layout and design, built around Lab 10), with the `layout` self-check quiz and
  the Paper Site Plan activity and its printable handout.
- **Surveying:** three archived Surveying decks are not in the current schedule and were not converted.
- **Final project is Lab 12 (2026-11-17).** At Dan's request the final project became
  `docs/assignments/lab-12/README.md`, "Lab 12: Choose Your Own Adventure" (the name CE 414 uses),
  done **individually**, introduced on Tuesday of Week 13 with its own deck
  (`slides/day-24/lab-12-choose-your-own-adventure.md`, the project half of the old Day 23 deck,
  which is now `slides/day-23/workflow-walkthrough.md`). `docs/assignments/final-project.md` is a
  pointer kept for old links, and `LEGACY_ANCHORS` in `tools/build_schedule.py` keeps the renamed
  sessions' old `#tuesday-...` anchors working. Due date (Saturday of Week 14) and the five problem options are unchanged.
  On the same day Dan dropped the presentations: Thursday of Week 14 is a Lab 12 work session and
  Tuesday of Week 15 is final exam review. Learning Suite matches (checked 2026-11-19): the
  assignment is "Lab 12 - Final Project: Choose Your Own Adventure", 60 points, due Sat Dec 5, with a
  description that links the Lab 12 page, says individual and no presentation; no groups exist, the
  old Mapping Term Project document is no longer attached, and the Schedule entries for Weeks 13-14
  already say Lab 12.
- **Lab headings: done for all eleven (2026-09-10).** Every lab now uses "Step by Step Instructions"
  with numbered, active-voice subsection headings and one continuous step sequence, and none names a
  semester. If a heading is ever renamed again, check for inbound anchor links first; there were
  none anywhere in the eleven.
- **Labs 3 and 4: done 2026-09-10.** Renumbered into one continuous step sequence each, semester
  dropped from both headers, Lab 4's deliverables and rubric restructured, four data corrections
  made (the largest: Lab 4 required ten culverts where only nine road crossings exist within a
  kilometer of the temple site), and **23 figures re-shot in QGIS 3.44 at 2x**. Re-running the
  figures later is four commands, and the scripts rebuild their own demo data from sources the labs
  cite:

  ```bash
  export PYTHONHOME=/Applications/QGIS.app/Contents/Frameworks \
         PROJ_LIB=/Applications/QGIS.app/Contents/Resources/qgis/proj \
         GDAL_DATA=/Applications/QGIS.app/Contents/Resources/qgis/gdal
  /Applications/QGIS.app/Contents/MacOS/python3.12 tools/lab0304_make_demo_data.py ~/lab34work
  ./tools/reshoot_lab0304.sh ~/lab34work        # needs the Mac in LIGHT appearance
  python3 -m mkdocs build --strict
  ```

  Two things control how light the figures come out. QGIS's own UI theme is handled by the script,
  which runs the in-app captures under a throwaway `--profile lab34shots` so they use the default
  light theme whatever the maintainer's profile is set to. The macOS session appearance is **not**
  scriptable and must be set to Light by hand; `reshoot_lab0304.sh` refuses to run in dark mode.
  `tools/lab0304-improvement-plan.md` has the capture-to-figure mapping and the short list of
  figures still made by hand (context menus, a tooltip, and Lab 4's two annotated aerial views).
- **Labs 5 and 6: done 2026-09-10.** Semester dropped from both headers, Lab 6's QGIS version
  pinned, both renumbered under active-voice step headings (Lab 5 runs 1 to 56, Lab 6 1 to 23), and
  **eleven Lab 5 figures re-shot in QGIS 3.44**. That clears the oldest item in
  `tools/image-improvements-handoff.md`: the two Lab 5 example layouts carried Dan's red
  strike-through markup ("Slope" struck out on the elevation layout, "DEM" on the slope layout) and
  are now clean exports. Lab 5 step 12 also promised a figure it never had; it has one now.

  Verified against live data rather than assumed: each DEM tile really is a 4,000 x 4,000 grid of
  5 m cells, so the lab's "roughly 96 million elevation values" across six tiles is right; the UGRC
  REST service really does carry 892 datasets, matching Lab 6's "nearly 900"; and the DEM reads
  about 1,330 m over Utah Lake against a published 1,368 m, so Lab 5's warning that the number will
  disagree now names the size of the gap.

  Rebuild and re-shoot with `tools/lab0506_make_demo_data.py` then `tools/qgis_lab0506_shots.py`
  (about 145 MB of downloads); the commands are printed at the end of the data builder. Same two
  appearance rules as Labs 3 and 4: the script's `--profile lab56shots` handles QGIS's own theme,
  and the Mac has to be in Light appearance by hand.

- **Labs 7 and 8: done 2026-09-10.** Semester dropped from both headers, both renumbered under
  active-voice step headings (Lab 7 runs 1 to 31, Lab 8 1 to 19), and **Lab 8 got its first
  figures**: five captures of the QGIS Metadata tabs its steps walk through. The lab used to say in
  its own text "There are also no QGIS screenshots for this lab yet". Script:
  `tools/qgis_lab08_metadata_shots.py`.

  Two corrections worth knowing about:

  - **Lab 7's five spoiler answers were Claude reconstructions**, flagged in
    `tools/image-improvements-handoff.md` for someone to check against Dan's Google Doc. They are
    now checked against Natural Earth country polygons measured in an equal-area projection.
    Four were right. One was not: it claimed India is "nearly four times" Greenland, where the real
    ratio is about 1.4. All five now carry the numbers, and the review markers are gone.
  - **Lab 8's metadata hints had drifted from the files students download.** The Utah County
    Boundaries XML no longer has a `metd` tag the Part 1 hint tells students to search for; it uses
    `pubdate` and `ModDate`. Question 1 told students that UGRC downloads no longer carry `ModDate`
    and to search `metd` instead, which is exactly backwards for Utah Buildings, where `ModDate` is
    2021-08-10 and there is no `metd`. Question 6 asserted the Major Lakes XML "has no contact
    section at all", which it does have. And question 4 expects Major Lakes and Roads to differ in
    CRS; both currently ship as Web Mercator, so the question now says that finding a match is a
    good answer too. Lab 8's Lehi transportation plan link was also a 404 and now points at the
    live PDF, with Lehi's Studies and Master Plans page named as the stable fallback.

- **Labs 9, 10 and 11: done 2026-09-10.** Semester dropped from all three headers and all three
  renumbered under active-voice step headings (Lab 9 runs 1 to 55, Lab 10 1 to 47, Lab 11 1 to 31).
  **That completes the pass over all eleven labs.**

  The figure fix here closes the last content bug listed in `tools/image-improvements-handoff.md`:
  Lab 9's `anchored9.png` carried a red callout reading "10km buffer" twice, where step 41 buffers
  Fish Creek Road by **5 km**. The wrong number was drawn into the image, so the dialog was
  re-shot (`tools/qgis_lab09_selectby_shot.py`) and the note redrawn
  (`tools/lab09_annotate.py`).

  Claims checked against live sources rather than assumed: Utah County's 2020 census blocks really
  do sum to exactly 659,399 people across 10,092 blocks, so Lab 11's "check the count yourself"
  invitation holds; Walmart's public store dataset carries 5,209 points against the lab's "about
  5,200"; and every external link in Labs 9, 10 and 11 resolves. The USGS Hebgen Lake article
  answers 403 to a plain script but 200 to a browser, so it is fine.

- **Learning Suite lab links: audited and extended 2026-09-10.** All eleven lab assignments already
  linked correctly to the site, and the data attachments were on the four labs that need them
  (4, 7, 8 and 10), so nothing was broken. What was missing was on the **Schedule**: lecture and
  Thursday entries linked straight to the site, but lab entries were system-generated assignment
  rows with no link, so a student on the schedule needed an extra click. Each lab's due date now
  carries a short "Lab N instructions" text item linking to its page, sitting directly under the
  generated row. To add more later: click the empty right-hand side of a day's Class Info cell and
  a **New Text Item** dialog opens for that date, even on days that already have entries.

- **Lab 8's wetland shapefile name: fixed 2026-09-10.** The lab asked for "Lehi\_wetlands01" in
  four places, but the Learning Suite attachment is `Lehi_wetland01.zip` and every file inside it
  is singular (`.shp`, `.dbf`, `.prj`, `.cpg`, `.shx`, `.qmd`). The lab now uses the singular name
  and states the attachment filename. **Worth a look:** that zip also ships a `Lehi_wetland01.qmd`
  metadata sidecar, which QGIS loads automatically with the layer. If it carries real content, then
  students may open the Metadata panel in steps 11 to 15 and find it already populated, which would
  undercut the exercise. I could not read the file's contents to check.

- **Course data moved off Learning Suite: done 2026-09-10.** Labs 7, 8 and 10 were the last three
  that made students fetch data from Learning Suite. All of it now ships with the site, in a
  `data/` folder beside each lab the way Lab 4 already did, and the labs link to it directly. No
  lab depends on Learning Suite for data any more; the only remaining mentions are about submitting
  work, which is what Learning Suite is for.

  | Lab | File | Size |
  | --- | --- | --- |
  | 7 | `lab7_projections.gpkg` (StateBoundary, TissotIndicatrix) | 1.8 MB |
  | 7 | `mystery_points.csv` | 45 bytes |
  | 8 | `Lehi_wetland01.zip` | 3.1 KB |
  | 10 | `project_boundary1.zip` | 3.3 KB |
  | 10 | `moz_adm.zip` | 1.9 MB |

  **No GitHub Release was needed.** Lab 7's original attachment was a 26 MB zip of a 2018 file
  geodatabase that unpacked to 67 MB, and nearly all of it was `Lab7_UTCadastre`, 213,431 Utah
  parcel polygons the lab never mentions and never uses. Dropping that layer and writing the two it
  does use as a GeoPackage gives 1.8 MB, and students now drag one file in instead of unzipping a
  geodatabase folder. Converting the whole geodatabase would have gone the other way: 163 MB,
  because a GeoPackage is not compressed.

  Two attachments were deliberately **not** migrated. Lab 8's Learning Suite copies of Utah County
  Boundaries and Utah Roads duplicate downloads the lab already sends students to UGRC for, and the
  roads one is about 115 MB. Leave them or delete them from Learning Suite; nothing links to them.

  Resolved while doing this: the `Lehi_wetland01.qmd` sidecar in Lab 8's zip is **empty** apart from
  the CRS — no title, abstract or dates — so students still start from a blank Metadata panel and
  the exercise in steps 11 to 15 is not undercut. That question is closed.

- **Lab 4 culvert photos** (`anchored10`, `anchored11`, `anchored12`, `anchored14`) are 225 to 369 px
  wide. They are photographs, not QGIS captures, so no script replaces them; they need images Dan is
  happy to license.
- **Lab 2 (done 2026-09-09):** rebuilt end to end. All fifteen figures re-shot in QGIS 3.44 at 2x
  and eight steps that had no figure got one, descriptive alt text throughout, the rubric split into
  four rows, and three short written questions added. A run-through with live UGRC data also turned
  up four instruction bugs, now fixed: 55 of the 138 "airports" are heliports, eight municipalities
  (including Logan) have a population of 0, graduated legend labels default to four decimal places,
  and unchecking road categories does not remove them from a layout legend. The review and the
  method are in `tools/lab02-improvement-plan.md`; the capture scripts are
  `tools/qgis_lab02_dialog_shots.py`, `tools/qgis_lab02_window_shots.py`, and
  `tools/lab02_annotate.py`. **The same run-through is worth doing on Labs 3 to 11** — every one of
  those four bugs was invisible from reading the text.
- **Lab images:** the two content bugs are fixed (Lab 5's marked-up layouts and Lab 9's 10 km
  annotation that should have said 5 km). What remains there is cosmetic and web-page based, not
  QGIS: Lab 5's raster.utah.gov wizard shots and Lab 9's NPS download page shots predate the current
  look of those sites, though both labs' text still matches. See
  `tools/image-improvements-handoff.md`.
- **Repository size:** about 190 MB, nearly all of it images plus the history of the data zip. The
  38 MB `UtahCountyData.zip` moved to the `course-data-2026` GitHub release on 2026-09-10, so it no
  longer ships in the working tree, though git history still holds it. Put any further large
  dataset on that release rather than in `docs/`.

## Where the source material is

- Drive folder: `ames-sync/Work/Teaching/CCE 114 Geomatics/` with `Lectures/Archived/` (the
  PowerPoints), `Lectures/Day 1/` and `Day 2/` (the newest decks), `Learning Suite Syllabus/`
  (the Fall 2026 syllabus PDF), and `Assignments/` (lab Google Docs and data).
- UGRC data used for the QGIS example maps: county boundaries, cities and towns, municipal
  boundaries, and PreK-12 schools, fetched from `https://services1.arcgis.com/99lidPhWCzftIe9K/ArcGIS/rest/services`
  as GeoJSON (commands in `tools/image-improvements-handoff.md`).

## Week 3 hands-on page: written for students, not the instructor (2026-09-17)

`docs/handson/week-03.md` was the first hands-on page turned around to face students, on the
expectation that they have it open and follow along. The instructor-only scaffolding came out —
the "At a glance" table, the "Practice run before class" framing, the "Before class" checklist,
the 50-minute plan, and the BYU Belonging Map pitch (which the TA had already given on the
Tuesday, and which needs a home on Learning Suite or a page of its own). What is left is: what
you need, an overview, the walkthrough with a new step 0 that downloads and loads the data, "Now
You Do It", and the common snags. The prose is second person throughout.

The week pages changed to match: a Thursday session now shows only its badge and the green
callout, because Topics, Materials and the graded activity were a second copy of what the
hands-on page already carries. That is a generator change in `tools/build_schedule.py`, so it
applies to all eleven weeks that have a hands-on session.

**If the other ten pages get the same treatment**, this is the shape to copy. Note the Belonging
Map instructions are currently nowhere: they were deleted from Week 3 and have not been put
anywhere else.

## Week 4 GPS hands-on visual walkthrough (2026-09-21)

`docs/handson/week-04.md` now follows students through field collection, CSV import, UTM export,
field calculation, and comparing same-site readings. Six real QGIS 3.44.14 captures and two
original SVG concept diagrams live under `docs/handson/images/w4-*`. The instructor rehearsal,
50-minute timing, checkpoints, expected answers, and troubleshooting table support a first-time
presenter. The grading requirement remains three real readings and three site names on Learning
Suite. Raw phone CSV imports use EPSG:4326; Lab 3's already-converted CSV uses EPSG:26912.

`docs/handson/data/week-04/` holds a clearly labeled synthetic CSV and a portable completed QGIS
project ZIP. All nine features and their calculated coordinates were checked after extracting to
a different folder; Demo_A A–B measures 10.0002 m in UTM. The checkpoint deliberately needs no
online basemap. These are illustrative demo sites, not surveyed landmarks or collected student
observations. Spread measures agreement, not absolute error without a reference position.

Reproduce with `tools/qgis_week04_shots.py` (command in its header). It launches with a temporary
QGIS profile, sets a light Qt palette, captures genuine widgets, and saves relative data paths in
the project. It never needs to change the user's existing QGIS project. Site generation preserves
the content below `<!-- runsheet -->`; the small topic wording correction is also in
`tools/build_schedule.py`. Strict MkDocs build and browser visual review passed.

## Week 4 campus field trip: shorter student guide (2026-09-21)

At Dan's request, removed the entire instructor rehearsal/timing section and shortened the
remaining Week 4 walkthrough. Kept the screenshots, practice files, essential QGIS settings,
checkpoints, and submission requirements. The page is now titled **Week 4 Hands-On Campus Field
Trip**; the generator, schedule, weekly link, and navigation use the new Campus Field Trip name.
A BYU main-quad photograph by Ricardo630 appears near the top with its Wikimedia Commons source
and CC BY-SA 3.0 attribution. `w4-byu-campus.jpg` is Wikimedia's 1280-pixel rendition, unaltered
apart from resizing. The earlier instructor-section description above is superseded.

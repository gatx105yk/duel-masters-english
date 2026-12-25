# Start here

English coverage of **Duel Masters PLAY'S**, translated from Japanese sources.
Static HTML on GitHub Pages at duelmasters.editioncompass.com. One author.

This file is the door. The detail lives in the files below — read the ones the
task touches **before** starting, not after something goes wrong.

| File | Read it when |
|---|---|
| `EDITORIAL.md` | writing anything. How each kind of article has to be written, and what cannot be claimed |
| `ARTICLE-QUEUE.md` | deciding whether something is worth covering, and in what order |
| `WATCH-TASK.md` | checking for news. Which sources, in which order, and what each one cannot tell you |
| `DATA.md` | touching any number. Points at the two data files |
| `TODO.md` | picking up work. The author's own list; it can lag behind what has actually shipped |
| `check.py` | **before every publish.** `python3 check.py`. Its docstring lists what it cannot catch |

## Publishing

**Commit and push normally.** The Claude GitHub App was installed for this repository on
13 October 2026, so `git push` works. Edit files on disk, commit, push.

Before replacing text in a file, **count how many times the anchor string occurs.** Strings
that look unique often are not, and a silent second match corrupts the file.

**A new article means a `sitemap.xml` entry in the same commit.** The sitemap is the home page's only
recorded referrer, and on 26 October it was five pages short — including the page with the best
average position on the site. Diff published pages against the sitemap both ways; reading the file does
not catch an absence.

### If push ever returns 403 again

The app installation has lapsed. Reinstall it at
https://github.com/apps/claude/installations/select_target, or reconnect GitHub from
claude.ai settings. Until then the fallback is driving the GitHub web editor with
JavaScript against CodeMirror, committing in two steps — and that route has caused real
damage twice: a commit made while the renderer was frozen wrote an **empty file**, and a
frozen tab silently dropped two commits. On that route, never assume a commit landed;
confirm the byte count with `git fetch` every time.

## Before anything is published

**Run `python3 check.py` first.** It takes a quarter of a second and does the mechanical
half: every dated table cell against `data-nd-daily.json`, the four description slots, the
canonical/`og:url`/JSON-LD trio, tag balance, entities, the middle dot, local links, the
sitemap both ways, every `<q cite>` quotation against the page it names, and a dated correction
left sitting in an opening paragraph. Exit 0 means that half is clean and nothing more.
`python3 check.py --list` says what it does **and what it cannot do**; read that list before
trusting a clean run.

`python3 check.py --selftest` breaks the repository **40 ways** and requires each break to
produce its own message — run it after editing `check.py`. **That number is not yours to keep
right.** `check.py` reads it back out of this file, out of `EDITORIAL.md` and out of its own
docstring, and fails the run if any of the three has drifted. It was yours until 29 October and
it was wrong three times running: it said sixteen for two rewrites; the line added on 27 October
telling you to keep it right was itself stale by the 29th; and the check written that day to end
the problem left the script's own docstring out of its scan, so it sat one screen above a stale
number of its own. Add a check and the three numbers move themselves, or the run fails.

`python3 check.py --prose` prints what changed **as a reader sees it** — tags gone, one sentence
per line — in every `.html` and `.md` file this session edited, and names the edited files that
have no prose to diff. The file list comes from `git`, not from memory. Run it before the prose
pass, so the pass reaches the files you were **not** thinking about.

Then do the half it cannot.

Recompute every claim **from the table on the page**, not from the sentence you wrote.
Superlatives are where the errors are: "first", "longest", "lowest" have to be checked
against the whole series, not the window the article covers.

**A sentence about a group of rows is checked by classifying the rows, not by reading them.**
Write the throwaway script, print the tally, read it. If you cannot write down the test that sorts
the rows, you cannot write the sentence either.

**21 November.** The twinpact page said a quarter of the pack was "cards paper already has, getting
a second face paper never gave them". That group is eight rows and **three** of them were posted
with a slash; the other five were posted with no slash at all, and two paragraphs below, the same
page says what that means is not stated anywhere and it will not guess. **The summary asserted
exactly what the caveat refused.** Every number on the page was right. One script that
classified the table's own cells found it in about a minute; **three fact-check passes of reading,
the same morning, had not** — they found a wrong interval, a miscounted set of database titles, an
ambiguous count of the page's own corrections, and walked past this.

So this is a pass, not a check, and deliberately so. Three candidate checks were prototyped against
the whole site the same morning and all three were rejected on measurements:

- **Tally every table column.** 72 tables, 244 columns, **190 of them all-unique** — and the 21
  that look like classes are mostly deck-copy counts. On the page that mattered the tally came back
  as fourteen distinct strings, because the cells carry printing counts, so it **does not** group
  into the stated ten/eight/twelve/one. It would not have caught this.
- **Match "six of them" against a following list of 《...》 names.** 14 paragraphs on the site match
  the shape; **8 mismatch and all 8 are false positives** — "four searches", "six entries",
  "five printings". A check that cries wolf 8 times in 14 gets ignored, and `check_selftest_count`
  exists because of exactly that.
- **Reconcile prose counts against the table generally.** `check.py --list` already names this as
  the first of the expensive ones it cannot do: *prose derived from a table is not comparable to a
  stored figure.* The two probes above are why that is still true.

**What is mechanisable is the declared version**: if a table's rows each carry their group in the
markup, a count check needs no interpretation at all. That is the `<q cite>` pattern pointed inward,
and it is worth building the first time a group count goes wrong — **it would not have caught the
21 November error**, which was a claim about a property, not a count. Do not build it for this.

**When a group grows, its evidence paragraph is part of the group.** The sentence that says
*what was done for those N* is a claim about the same set as the sentence that says *there are N*,
and the classifier run that re-counts the rows does not touch it.

**24 November.** The reveal page's summary and all four description slots said fifteen cards are
absent "on either half". The paragraph backing it said "for those **twelve**, both halves were
searched" — written when the group was twelve, and the three names added three days later were never
put through it. Five searches were outstanding; all five returned 0 against a control of 454, so the
claim was true, and **it had been published five searches ahead of its evidence**. The same page
already carried a dated note, from 21 November, recording that exact fault in that exact
sentence — "the claim was true but ahead of its evidence, which is the same fault as getting it
wrong" — and the fault recurred because the note described the mistake instead of pinning the
evidence to the rows.

**So put the evidence in the row and delete the sentence that counts rows.** Done on the reveal
page on 24 November: every row marked absent now carries the strings searched and what each
returned, and the paragraph is gone.

**The note describing that change was itself wrong, and only the post-publish pass caught it.** It
said "every absent row was measured again" — five of the cells carry figures from the 21 November
session that were never re-run. **A method note is a claim and costs a check like any other**; the
habit of treating the prose *about* the work as exempt is how the 24 November fault got written in
the first place. A row added without its searches shows an empty cell, which is
visible; a paragraph that says "for those twelve" is not.

This was chosen over two candidate checks, on measurements taken the same afternoon:

- **Scope.** 65 pages, 44 with a table, 83 tables, 569 rows. **Row count ever changed after first
  publish: 2 pages** — this one (15 commits, 6 distinct counts) and the returning-livers page (one
  row, once). 8 pages have been revised five times or more and only those 2 grew, so repeated
  revision is not the risk; a growing table is.
- **The population of per-row evidence claims is ~15, and 14 of them are about a closed dataset** —
  "all eleven charts were read", "each of the four printings opened", "every figure read off the
  chart by hand". Those cannot fall behind, because nothing is added to them. **Exactly one sat on
  a table that grew.**
- **A declared-count check would not have caught either error.** On 24 November every count was
  right; the evidence sentence was wrong. On 21 November it was a property claim. Measured twice
  now, zero hits.
- **An evidence-completeness check in `check.py` would have caught the 24th**, but it is opt-in:
  a table with no annotations is silently unchecked, so the failure mode becomes forgetting to
  annotate, in the same pass that forgot to search. Enforcing it in the row generator is stronger —
  the row cannot be emitted without the field — but that means promoting a 59-line throwaway script
  into the repository for one page.
- **The calendar had already solved it.** 49 entries across 28 revisions, each carrying its own
  "Read 24 November 11:23" inline, and **no group claim anywhere** — so there is nothing to fall
  behind. No check, no code, no annotations. That is the pattern, and it is now the house form for
  any table whose rows carry their own evidence.

Filling those cells cost 28 card-name searches in one session and five in another, and found one
thing worth keeping: **the search
engine splits a keyword on a space and matches either token**, so `超煉獄魔弾 DOOM` returns 10 — the
same ten as `DOOM` alone — while `超煉獄魔弾` returns 0. `WATCH-TASK.md` has it.

**A claim that a series is complete is checked against the publisher's index, never against this
site.** On 29 November a note published here said November was *the only* month missing a sanctioned-
tournament row, reasoned from the rows already on the calendar: October's was present, December's was
being added, so the month between them was the gap. The publisher posts one of those notices **every
month**, and August and September were missing too — three months, not one. Listing the index took a
single pass and answered it, and the same mistake is available for every recurring thing here.

**It then happened again the same night, in the fix for it.** The calendar's new deck-build-cup row
said "the third run of the same campaign", because the index was paged until three of those notices
had been found and then stopped. **Walked to the end — 171 pages, 1,850 items, 404 on page 172 — the
index holds 32 of them**, so it was the 32nd run. **The stopping condition when enumerating a series
is not the first plausible answer.**

**22 December: it is not the 404 either, and that sentence sent the next walk eleven pages too
far.** Walked again that morning: **content ends on page 162**, which holds a single item, for
**1,605 items in all**. **Pages 163 to 173 return HTTP 200 with an empty listing**, and the first
404 is **page 174** — so a walker that stops at the 404 reports 173 pages and eleven pages of
nothing, and one that trusts a page-count rather than an item-count is simply wrong about where the
index ends. **Stop at the first empty listing, and report items rather than pages.** The 404
boundary also moves: 172 on 29 November, 174 on 22 December. Do not carry either number forward —
re-walk, and the item counts from two walks are only comparable if the same filter produced them. The same walk made two other claims countable instead
of assumed: the monthly tournament notices number **54 and are unbroken** (take the month out of each
title, walk the list, every step goes back exactly one month, no gap and no repeat, `12月度` back to
`7月度` at `news/3625`), and the build cup's `結果発表` notices stop at `news/10604` with **13 runs
opened since**, so a results notice is a practice that ended rather than one still pending. A partial
walk gives none of that, and reads exactly like a complete one.
**`TODO.md` had already written the gap down** — in as many words, that the monthly series before
November was never covered and that September's was not on the calendar — so the claim was written
from the rows of one page without opening the file that holds the standing gaps. That is the file
this document's own table says to read when picking up work.
**Enumerate the source, then diff it against the site.** `check.py` does this for the sitemap, in both
directions, for exactly this reason.

**15 December.** The worst version of this is a proxy check that *feels* like a measurement. The
calendar published "twelve days, no new notice" on 10 December, and backed it with **37 requests for
the article numbers above the newest notice, all 404** — written up on the page as the thing that
turns "I did not see anything new" into a claim that holds. **The numbers are not in posting order.**
`news/16634` was posted on 3 December and `news/16694` on 28 November; `news/32111`, thirty thousand
higher, was posted on 26 November. Two notices had gone up inside those twelve days and **both were
on page one of the index** while the 37 requests were going out. Every 404 was real and none of them
meant anything, because a sweep upward from the highest number cannot see a notice that takes a lower
one.

So: **a check of the neighbourhood is not a check of the thing.** The index listing was always the
test, it is one fetch, and `WATCH-TASK.md` told the next person to do the sweep instead — that file
now carries the withdrawal and the listing snippet. The published claim survived five days and every
fact-check pass in them because the sweep looked like diligence; **an unusually thorough check of the wrong
object is harder to catch than no check at all**, and the tell is that nothing in it ever reads the
thing being claimed about.

**18 December. A source you cannot read is not a source that says nothing.** Takara Tomy's web
server was in maintenance all that morning, so every `dmps.takaratomy.co.jp` address — the index,
each notice, and the `7周年特設サイト` the account had linked an hour earlier — redirected to a
maintenance page with no window on it. **The temptation is to carry yesterday's listing forward**,
because the previous day's measurement was thorough, recent, and said nothing was there. It does not
carry: the index was last listed at 17:49 on the 17th, and the two `【重要なお知らせ】` posts of that
night came after it. So for the 18th this site reports what the account said, says plainly that the
index could not be read, and **writes the absence down as unmeasured rather than measured**. The
re-read is owed and is in `TODO.md`.

The failure mode is the same one as the id sweep above, one step further out: a check that was real
yesterday is not a check today, and reporting it as though it were costs nothing until the day
something did go up. When a source is unreachable, say which source, at what times, and what the
page you got instead actually said.

This is also the second time an id has lied here. `WATCH-TASK.md` already records that the ids
"climb in twos" and that **`news/16308` was always two clicks away** while this file was probing for
it. An id is an identifier. It is not a date, an order or a count, and nothing should ever be
inferred from its size.

**Sibling notices are worth diffing line against line, and it is cheap.** Fetch each, split on
newlines, trim, drop blanks, and print the lines each has that the other does not. Done to the five
monthly tournament notices: all 45 lines, and September through December differ from October on
**seven** lines that are nothing but month names, stamps, windows and fulfilment dates — while
**August differs on ten**, because two of its prize cards and its playmat line are different. Reading
them would have produced "the prizes are the same every month", which was wrong one month back, and
the three most recent deck-build-cup notices came back 35 lines each with five differing lines on the
same run.
When a notice turns out to be a template, say so and write the detail once; when one breaks the
template, the diff is what hands you the break.

**Name the thing you measured, not a looser word for it.** On 30 November the twinpact page said
"nothing went out under **the tag** on the 28th". What had been measured was the bracketed heading
`【#デュエプレツインパクト カード情報】`, which indeed did not appear that day. **The hashtag inside
it went out three times on the 28th** — two skin posts and a campaign announcement — so the sentence
was false in the only reading a reader has. A heading that contains a tag is not the tag; a search
string is not a card; a window is not a series. The classifier run is worthless if the sentence
above it widens what was classified, and **this is the same shape as the 21 November error**: the
summary claimed more than the thing underneath it supported. When the measurement was of A, the
sentence says A, and if A needs explaining, explain it rather than reaching for the shorter word.

Measuring the looser thing too is usually cheap and usually better: the hashtag turned out to be
the whole release's tag while the heading stayed a card-post heading, which is a more interesting
finding than the sentence it replaced.

**And a boundary set by where the reading stopped is not a boundary of the thing read.** The note
written to fix the above said "45 posts, 27 carrying the hashtag" over a window beginning at
25 November 18:00. The window began mid-day, so that day's figure was most of a day reported as a
day — 2 where the whole day is 4 — and the next day was 14 where it is 15, because the scroll had
not loaded every post. **45 was a count of what had been loaded**, printed as a count of what the
account posted. The fix is to read to a boundary of the thing itself (whole days, the end of an
index, the close of a window) and to check continuity inside the span before trusting it: the gaps
between consecutive posts were printed and all of them are overnight, which is what makes 94 posts
over eight days a figure rather than a sample. Three errors in one night — the heading called a tag,
the series paged until it looked complete, the window ending where the scrolling did — are the same
error about where a measurement's edges are.

**The two items already in front of you are the most dangerous sample.** On 10 December two rules
already in this file were broken in a single pass, and both breaks had the same trigger. The release
page described eight twinpact fixes as "lets its spell side be executed", generalised from the
**two** cards read on 2 December, which were both spell-half; classifying the eight gives
**six creature-half and two spell-half**, and seven of them are really "the half that fails the
condition is the half that gets used". The calendar called the anniversary teaser "the most-seen post
on the account", from the teaser and the pinned post beside it — **the only two figures on the
screen**. Reading all 41 put a comic strip ahead of it by sixty thousand views.

Neither needed a new rule: *classify the rows, do not read them* and *superlatives are checked
against the whole series* are the first two things above. What they needed was noticing that **a
sample of two that arrived by being visible is not a sample**. It feels like evidence, because the
figures are real and were read carefully, and that is exactly why it passes a reading pass. The
tell is that the sentence is about N things and the hand holds two of them: when that is true, the
script is not optional, and it is usually four lines.

**And ask which side of a boundary each figure is on.** A season change or a card change splits a
window, and a figure from the wrong side of it reads as evidence. "Earlier" and "previous" are free;
**"before the change" is a dated claim and costs a check.** `EDITORIAL.md` has the case, which happened
in a dated note added to an older page rather than in an article.

Then reconcile the page against `data-nd-daily.json`. Anything that differs on purpose
belongs in that file's `known_convention_differences`, so the next person does not
"fix" it.

**Quote another page; do not characterise it.** Write it as
`<q cite="FILE.html">the exact words</q>` and `check.py` verifies those words against that file
on every run. This is not a style preference: it is the only form of a cross-page claim that
carries its own evidence, and a sentence you cannot write this way is a sentence you have not
checked. The quote marks come from `style.css`, so the markup holds nothing but the quoted words.

On 29 October three errors survived every pass run on a new page and none of them were about the
new page: two were claims about what older pages say, and one was a note that had landed inside an
older page's opening paragraph the day before. The rules written that day asked a person to
remember to open other files; **`--prose` and `<q cite>` replaced both of them the same day**,
after the quotation check found that the two quotations already on the new page were **both**
misquotations — words dropped from the middle of one and the end of the other, quote marks and
full stop intact, every numeric check passing. `EDITORIAL.md` has the case.

**Check all four description slots agree**: `meta name=description`, `og:description`,
`twitter:description`, and the JSON-LD `description`. Checking fewer has shipped stale
text more than once.

**Re-check the sources in the last minutes, not just the article.** Checking the page against what
you gathered cannot catch a notice that went up while you were writing. The publisher posts at
**17:00 JST**. Never assert that something has not appeared at a time later than you actually
looked. `EDITORIAL.md` has the case that made this a rule.

**Read times come from a clock, never from an estimate.** This has now gone wrong three times in
two days. On 17 December twelve per-row stamps said 17:36 through 17:55 when the last read was
17:49. On 18 December, in the pass written to fix that, the stamps said 10:21 when the clock said
10:10 — the fix repeated the fault. Each time the number was plausible, close, and invented: the
work had taken a while, so a later time felt right.

The rule above — never assert that something has not appeared at a time later than you actually
looked — is the reason this matters, and it is not self-enforcing, because an estimate that is
fifteen minutes out looks exactly like a measurement. So **call the clock before writing any stamp,
and write that number**. If a stamp covers a span, both ends come from clock calls. A stamp is a
claim about when evidence was gathered, and it costs a check like any other claim.

**It happened a fourth time on 25 December** — a stamp of 13:44 written while the clock said
13:40, inside the pass that was fixing the third — so it is mechanised. `check_read_stamps` takes
every `Read HH:MM on <date>` and `Checked HH:MM` on a file the session has changed and compares it
with the clock; a stamp in the future fails the run. It has no interpretation in it, which is the
whole reason it was worth building.

It catches the direction this mistake has always gone and no other: **a stamp that is wrong in the
past still passes**, because nothing on disk knows when the reading happened. So the rule above —
call the clock, write that number — is still the thing that keeps a stamp true. The check only
catches you having drifted forward, which is what happened all four times.

Fact-check again **after** publishing. On this site that pass keeps finding things.

### Verify a deploy from a fresh fetch, never from the rendered page

The browser is not a witness. It has bitten twice:

- **It auto-translates.** The page renders in Japanese, so the words on screen are Google's, not
  the file's. A card name once looked corrupted on screen and was correct in the source.
- **It renders from cache.** On 21 October a corrected caption showed its pre-correction wording
  in the tab while the live file already had the fix — one more step and that would have been
  reported as a regression that never happened.

So confirm a deploy with `fetch(url, {cache:'reload'})` and a cache-busting parameter, and read
the **source string**. Use the rendered page only for what the source cannot show: layout, whether
a block renders at all, whether an image loads.

### Compare a size against the same kind of size, or do not compare it

**27 October.** A deploy was reported here as not landing. It had landed. The check was
`wc -c` on disk against the length of the fetched text, and those are **different
measurements**: `wc -c` counts bytes, a fetched string's `.length` counts characters. Every
page on this site is mostly Japanese, which is **three bytes per character in UTF-8**, so the
two never agree — the calendar is 45,805 bytes and 43,539 characters. The poll condition was
`len > 44000`, which that page can never satisfy, so it would have reported failure forever.

Two rules out of it:

- **Verify by source string, not by size.** The string test was already right and already in
  this file; it is what correctly said "not yet" at 23:00 and would have said "yes" at 23:05.
  A size is a weaker test even when the units match, because it cannot say *which* change
  landed. If a size is used anyway, compare characters with characters: in Python,
  `len(open(p, encoding='utf-8').read())`, never `wc -c`.
- **And keep the test string inside one tag.** A fragment that straddles markup — `the 24th` where
  the file has `the <strong>24th</strong>` — is absent from the raw HTML and present on the page. On
  2 December that reported one of six strings missing from a complete deploy. Either pick a run of
  words with no emphasis in it, or strip tags and decode the entities you used before testing.
- **Normalise whitespace in the string you test for.** The source is hard-wrapped, so a sentence
  that reads as one line has a newline and six spaces in the middle of it. On 29 November a poll
  reported one of five strings missing from a deploy that was complete, because the test string was
  copied from the prose and the file had `three months were\n      missing`. Collapse runs of
  whitespace on both sides — `t.replace(/\s+/g,' ')` — or test a fragment short enough to sit on one
  line. A false negative here reads exactly like a failed deploy.
- **A Pages build can take longer than a few minutes.** This one finished about five minutes
  after the push, which was after the polling gave up. Before reporting a deploy as failed,
  read the `last-modified` header — it dates the build — and say what time the check was made.
  "Not deployed as of 23:03" is a claim that stays true; "not deployed" is not.

## Corrections are dated and say what was wrong

The publisher edits its own notices in place with no archive, and this site has made a
point of not doing that. When something here is wrong, add a dated note that says what
it said before. Do not quietly edit.

## Lines that do not move

- Community reaction is reported as **what was said**. It never becomes fact.
- **Never write from inference.** "Not stated" is not "does not exist". Two things announced
  in one broadcast are not one thing.
- Never reproduce another site's assembled work — tier tables, rankings, decklists,
  aggregates. A few facts with attribution is fine. This applies to the data files too:
  they are working notes, not something to publish as a table.
- Card and deck names come from the community translation patch. Effects are translated here.
- The survey publishes as images. Every figure was read off a chart by hand, so a day whose
  slices do not sum to 100.0 was **probably** misread — but check the sample size first.
  Where each slice is a whole number of games, rounding can leave the total short: 22 October
  sums to 99.6 at 46 games and is right. Reconstruct the counts before changing anything, and
  read `known_convention_differences` in `data-nd-daily.json`. Neither check catches two labels
  swapped.
- **Do not touch `googleaf526fe342db2356.html`.** It is the Search Console ownership file.
- canonical, `og:url` and the JSON-LD url all stay on `https://duelmasters.editioncompass.com/`.

## Not done on the author's behalf

Entering credentials, 2FA codes, payment or tax details; creating accounts; accepting terms;
posting to communities as the author. Ask instead.

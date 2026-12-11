# VxPollBook Manual Style Guide

How to write and edit the VxPollBook manual. It applies to new text and to
any passage being edited; bring a passage up to this guide when you change
it, and leave untouched passages alone.

The manual tells election officials and poll workers how to use VxPollBook:
system administrators and election managers configuring poll books before an
election, poll workers checking in voters on election day, and election
managers handling registrations, corrections and statistics.

This guide follows the VxSuite user manual's style guide, without its rules
for VxSuite's devices, error message pages and technical data package. Where
a rule is the same, the wording is the same, so a writer moving between the
manuals keeps one set of habits.

**How this guide works.** Every rule has an ID (`PB-301`) so a review can
cite it. IDs are permanent: a new rule takes the next free number in its
section, and a removed rule's ID is never reused. Each rule states one
thing; an exception is part of the rule. The Guidance section at the end
explains the reasons behind rules and covers judgment calls; it is advice,
not something to flag.

**Where this guide lives.** Its source is
[`STYLE.md`](https://github.com/votingworks/docs-vxpollbook/blob/main/STYLE.md)
in the `docs-vxpollbook` repository, which Claude reviews against. The
GitBook site's style guide, which GitBook's Agent reviews against, is an
import of that file. Change the guide in the repository, then re-import it
into GitBook.

## Voice and Tone

- **PB-101** Address the reader as "you", and write steps as imperatives:
  "Insert your poll worker card." "Select `Confirm Check-In`."
- **PB-102** Contractions are fine ("you'll", "doesn't").
- **PB-103** Don't write "simply", "just" or "easy".
- **PB-104** No exclamation marks.
- **PB-105** No all-caps emphasis.
- **PB-106** "Please" only when asking the reader to contact someone.
- **PB-107** "We" only in the reader's own voice, as in an FAQ question.
  Never "we" for VotingWorks: write "VotingWorks recommends…".
- **PB-108** When a task belongs to a role, name it in lowercase: system
  administrator, election manager, poll worker.
- **PB-109** "Election official" for jurisdiction staff in general.
- **PB-110** Never "the user" or "end users".

## Modal Verbs and Tense

- **PB-201** "Should" for a result the reader checks, followed where
  possible by what to do if it doesn't happen: "Every poll book in the
  precinct should show as "Synced". If one doesn't, …"
- **PB-202** Present tense for what VxPollBook does in response to an
  action: "A check-in receipt prints."
- **PB-203** "Must" for requirements.
- **PB-204** "VotingWorks recommends" for recommendations.

## Page Shape

- **PB-301** One H1 per page, identical to the page's title in `SUMMARY.md`.
- **PB-302** Page titles name a stage of the election, a role's guide or a
  reference ("Pre-Election Setup", "Poll Worker Election Day Guide",
  "Supply List").
- **PB-303** Headings for a task are imperatives ("Check In a Voter",
  "Undo a Check-In").
- **PB-304** Headings for reference material are nouns ("Statistics Page").
- **PB-305** Titles and headings in Title Case, with short words lowercase
  ("the", "a", "and", "to", "on").
- **PB-306** No skipped heading levels.
- **PB-307** No bold in headings, and no bold paragraphs standing in for
  headings.
- **PB-308** No role hints. A guide page names its role in its title or its
  opening sentence.
- **PB-309** A page, and a task section, opens with one or two sentences on
  what the task does and when to do it, then the steps.
- **PB-310** Each troubleshooting entry is an H2 naming the symptom as the
  reader sees it ("VxPollBook Prints Blank Receipts"), without a number.

## Procedures

- **PB-401** A procedure (steps done in order to finish a task) is a
  checkbox list with one action per item:

  ```
  * [ ] Insert your poll worker card
  * [ ] Remove the card
  ```

- **PB-402** No closing period on a checkbox item.
- **PB-403** Options and alternatives (ways to do something, when to use
  absentee mode) are prose or a bulleted list, not checkboxes.
- **PB-404** A result is not a checkbox item: state it in a sentence after
  the steps, tied to the action that causes it. "After the USB drive is
  inserted, VxPollBook automatically loads the poll book package." Not a
  bare "A receipt prints."
- **PB-405** A procedure with phases is a numbered list of bold phase labels
  with the checkboxes nested under each: `1. **At each printer:**`.
- **PB-406** A conditional step starts with the condition, without italics:
  "If your election has more than one precinct, select a precinct".
- **PB-407** A procedure closes with the outcome: "VxPollBook is now
  unlocked and ready to check in voters."
- **PB-408** Screenshots and photos follow the steps they illustrate.
  Exception: a result screen that also holds the next step's control
  follows that next step.
- **PB-409** Checklists have one H2 per phase, with checkbox items as in
  procedures.
- **PB-410** Keep a procedure's steps together, and show its screens after
  the steps and their result, not one after each step. Break the steps for
  figures only where the screens would otherwise fill more than two rows.
- **PB-411** Screens the reader sees one after another (a form and its
  confirmation, a page and the dialog it opens) share a row, in the order
  the reader sees them. A screen that ends one flow (the screen a login
  leaves the reader on) belongs with that flow's row.
- **PB-412** A step only some readers take (selecting a precinct in an
  election with more than one) starts its own short procedure, so the
  result before it is shown to every reader.

## User Interface

- **PB-501** "Select" is the only verb for choosing an on-screen control.
  Don't write click, tap or press for a control on screen.
- **PB-502** Physical buttons are pushed or pressed.
- **PB-503** Inline code for anything clickable (buttons, side menu items,
  toggles, checkboxes, dropdown options): "select `Undo Check-In`".
- **PB-504** Inline code for things typed or stored (file names, paths):
  "`part_1_backup_voter_checklist.pdf`".
- **PB-505** Straight double quotes for other on-screen text (page and
  dialog titles, statuses, messages, column headings, field labels): the
  "Voter Details" page, a poll book shown as "Synced".
- **PB-506** Modes and receipt types in plain lowercase prose: "absentee
  mode", "the check-in receipt".
- **PB-507** Navigation in this form: "Select `Voters` from the side menu."
- **PB-508** Status bar icons in plain text, named for what they show: the
  network icon, the printer icon, the barcode scanner icon, the USB icon,
  the battery icon.
- **PB-509** Hardware parts in plain text: "the smart card reader on the
  left side of the laptop".
- **PB-510** Product names are never bold.

## Callouts

- **PB-601** `info` hints for notes and tips.
- **PB-602** A `warning` hint only where getting it wrong loses data,
  damages equipment, or lets a voter be checked in wrongly.
- **PB-603** No `danger` or `success` hints.
- **PB-604** No "Note:" paragraphs; use an `info` hint.
- **PB-605** A passage repeated on more than one page is an include in
  `.gitbook/includes/`, not a copy.

## Screenshots and Photos

- **PB-701** A procedure shows the screen where the reader acts the first
  time it reaches that screen.
- **PB-702** Every confirmation dialog for a destructive or irreversible
  action (unconfigure, undo a check-in, delete a registration, mark a voter
  inactive) gets a screenshot. Exception: an action a reference page only
  mentions (formatting a USB drive on the supply list).
- **PB-703** Wherever the text says what "should" appear, a screenshot
  shows it.
- **PB-704** Anything the reader has to read or compare (the "Network
  Details" table, receipts, statistics) gets a screenshot.
- **PB-705** A physical step whose location or part words can't make
  obvious (ports, the card reader, loading paper) gets a photo; one photo
  can cover a group of steps.
- **PB-706** No screenshot for a step on a screen already shown when the
  control is obvious.
- **PB-707** No screenshot of a loading or transient screen.
- **PB-708** No screenshot of a message the text already quotes.
- **PB-709** No screenshots on checklists; link to the full page instead.
- **PB-710** No screenshots on reference pages. Exception: on the
  troubleshooting page, the screens and status bar icons a problem is
  diagnosed from.
- **PB-711** Don't repeat an image within a procedure. A later procedure on
  the same page can show it again.
- **PB-712** A screenshot shows the state the text next to it describes.
- **PB-713** Don't show variants of a screen that differ only in a label,
  status or selected toggle: show the normal state and name the others in
  prose.
- **PB-714** When a change adds to a screen the page already shows, replace
  that capture rather than add a second.
- **PB-715** A screenshot shows a working setup: no warning signs, error
  statuses or disconnected devices. Exceptions: where the text is about the
  problem (the troubleshooting page, the status bar with a part
  disconnected), and a warning the procedure has yet to clear (the USB
  drive icon before the step that inserts the USB drive).
- **PB-716** The number of connected poll books next to the network icon
  fits the step: 1 while the first poll book is being configured, and one
  larger number (3) everywhere after.

## Highlights

- **PB-801** Highlight the control the step tells the reader to select.
- **PB-802** At most one highlight per screenshot.
- **PB-803** No highlight when the control is the screen's only control.
- **PB-804** Highlight the control even when it is the primary
  (highest-weight) button of its page, form, dialog or prompt, such as
  `Add Voter` on the registration form or `Confirm Check-In` over `Cancel`.
- **PB-806** No highlight on result screens or screens shown for reading.
  Exception: mark the one area of a result screen the text asks the reader
  to check (the network icon in the status bar).
- **PB-807** A highlight outlines only the control or area it marks: the
  status bar's icons, not the full width of the bar.

## Figure Markup

- **PB-901** Figures use GitBook figure markup, with alt text that says what
  the figure shows.
- **PB-902** Width 375 for screenshots and 4:3 landscape photos.
- **PB-903** Width 188 for 3:4 portrait photos and short receipts (the
  check-in receipt).
- **PB-904** Width 563 for wide images: diagrams and the backup voter
  checklist.
- **PB-905** Width 283 for long receipts the reader reads line by line (the
  statistics summary receipt).
- **PB-906** Crops of part of the screen (a status bar strip, one icon) keep
  the width they were given, so their icons appear at screen size, and sit
  in a row of their own.
- **PB-907** One width per side-by-side row (a `<div>` of figures).
- **PB-908** A row holds at most two landscape images or three portrait
  images; split a longer sequence into rows as even as possible.
- **PB-909** Screenshots and receipts have no caption.
- **PB-910** Photos have a short sentence-case action caption ("Insert the
  poll worker card"), with no code.
- **PB-911** A screenshot's file name is its gallery ID.
- **PB-912** Photo file names start `photo-` and diagram file names start
  `diagram-`, in kebab-case.

## Terminology

- **PB-1001** Product names exactly as written, never abbreviated:
  VxPollBook, VxAdmin, VxSuite. Not "VxPollbook" or "Pollbook".
- **PB-1002** "Poll book" (two words, lowercase) for one VxPollBook station
  or several: "each poll book", "all of your poll books". "VxPollBook" for
  the product and what it does: "VxPollBook prints a receipt." Never
  "VxPollBooks".
- **PB-1003** "Check in" as a verb, "check-in" as a noun or adjective:
  "check in the voter", "the check-in receipt".
- **PB-1004** Expand an abbreviation on its first use on each page, as
  "Term (ABBR)": CSV. PIN, USB, ID and PDF need no expansion. Product names
  are never expanded.
- **PB-1005** Use these terms, not the alternatives:

| ID | Use | Not |
| --- | --- | --- |
| PB-1010 | precinct mode, absentee mode | precinct check-in mode |
| PB-1011 | poll book package | election package, election definition |
| PB-1012 | status bar | top bar |
| PB-1013 | network icon | antenna icon, antennae |
| PB-1014 | warning sign | warning symbol, warning icon |
| PB-1015 | barcode scanner | barcode reader |
| PB-1016 | receipt printer (first mention), printer | thermal printer, thermal receipt printer |
| PB-1017 | laptop | computer |
| PB-1018 | restart | reboot |
| PB-1019 | log in (verb), login (noun) | login (verb), log into |
| PB-1020 | USB drive | USB (as a noun), flash drive |
| PB-1021 | VotingWorks support | customer support, the support team |
| PB-1022 | undeclared voter | unaffiliated voter |
| PB-1023 | Ethernet, Wi-Fi | ethernet, wi-fi |
| PB-1024 | tamper-evident | tamper evident |

## Numbers and Punctuation

- **PB-1101** Thousands separators from 1,000: "10,000 voters".
- **PB-1102** A space between a number and its unit: "3⅛ in", "230 ft",
  "64 GB".
- **PB-1103** An en dash for ranges: "2–3 poll books".
- **PB-1104** An em dash without spaces in prose:
  "in each poll book—a warning sign". Not a hyphen or an en dash with
  spaces around it: "in each poll book - a warning sign".
- **PB-1105** "e.g.," and "i.e.," with a comma. Not "ex." or "aka".
- **PB-1106** The Oxford comma: "name, address, and voter ID".

## Links

- **PB-1201** Link a whole page by GitBook mention, with the page title as
  link text.
- **PB-1202** Link a section by a relative link with an anchor, with the
  heading as link text.
- **PB-1203** A link to a VotingWorks source file on GitHub is pinned to the
  VxPollBook release tag the manual describes (`vxpollbook-v…`), never
  `main`. A link to a repository itself needs no tag. Exception: this
  guide's link to its own source, `STYLE.md`, which stays on `main`.
- **PB-1204** Vendor links go to the product page, without tracking or
  cart parameters.

## Photos

- **PB-1401** Photos are JPEG files.
- **PB-1402** A photo is 4:3 landscape at 1600×1200 or 3:4 portrait at
  1200×1600.
- **PB-1403** A photo never shares a row with a screenshot: give it its own
  row.
- **PB-1404** Photos in one row have the same shape, all 4:3 or all 3:4.
- **PB-1405** A photo's file name is `photo-vxpollbook-<subject>.jpg`, in
  lowercase kebab-case: `photo-vxpollbook-printer-ports.jpg`.
- **PB-1406** A photo carries no metadata: no location, camera or date.

## Level of Detail

- **PB-1501** A task page walks the reader through the happy path: the
  fewest steps that finish the task. Leave out what the reader can finish
  the task without, even when it's true.
- **PB-1502** Say how to use VxPollBook, not what the interface shows.
  Don't describe a screen's layout, counters or status messages. Where the
  reader needs to check something on screen, make the check a step:
  "Confirm the number of poll books matches the number you set up".
  Exception: the statistics page, which is reference.
- **PB-1503** Leave out what happens off the happy path unless the reader is
  likely to run into it while doing the task. The troubleshooting page
  covers the rest.
- **PB-1504** After a procedure, give each note its own paragraph or hint.
  Don't join notes that are only indirectly related.
- **PB-1505** When VxPollBook changes, change a passage only where it has
  become wrong. A passage that's still true stays as it is, wording
  included, and so does a procedure whose steps still work.

## Guidance

Advice and reasons, not rules to flag.

- **Minimal on purpose** (PB-1501 to PB-1505). The reader is following
  steps to get a job done, often with a line of voters waiting. Every extra
  fact is one more thing to read past and keep current.
- **Friendly and plain.** The reader is often a poll worker on election
  morning. "Simply" and "easy" are out because the reader may not find it
  so.
- **Poll book and VxPollBook** (PB-1002). Officials set up and carry poll
  books; VxPollBook is what runs on them. "Configure the rest of the poll
  books" reads better than "configure the rest of the VxPollBooks".
- **Matching the user manual.** Many jurisdictions use VxPollBook with
  VxSuite. Rules that match the user manual's (the UI conventions, the
  callouts, figure markup, photos) keep the two manuals reading as one
  set; change them in both.
- **Pinned links** (PB-1203). VxPollBook's source lives in the `vxsuite`
  repository, released under `vxpollbook-v…` tags, separately from
  VxSuite's `v4.x` tags. This guide's link to `STYLE.md` stays on `main`
  because `main` is where the guide is changed.
- **Screenshots come from the gallery.** The screenshots workflow keeps
  files named by gallery ID current (PB-911). Highlighted captures carry a
  `highlight` field in the screenshot catalog, and new ones end in
  `-highlighted`. To get one that doesn't exist yet, request it in
  vxsuite-screenshots ("highlight `Start Check-In`"). Reusing an existing
  capture doesn't waive a highlight PB-801 calls for: request the
  `-highlighted` variant.
- **Don't delete images in a docs pull request,** even ones a change stops
  using. Deleting any image makes GitBook rebuild the whole space, so its
  diff marks every page as edited. An unused image is harmless; remove
  unused images in a separate cleanup pull request.
- **Taking photos.** Shoot in the phone's 4:3 mode, the default on iPhone
  and Pixel, and fill the frame with the subject on a plain background.
  Shoot landscape for setups and portrait for tall subjects. Set the camera
  to save JPEG ("Most Compatible" on iPhone) and turn off location tagging.
  Crop to 4:3 or 3:4 and resize to 1600 px on the long side before adding a
  photo.
- **The photos check** on pull requests fails on location metadata, since
  this repository is public, and warns on the other photo rules (PB-1401 to
  PB-1405). Strip metadata with `exiftool -all= -tagsfromfile @
  -icc_profile <file>`, which keeps the colors and changes no pixels.
- **Why photos and screenshots don't share rows:** VxPollBook screenshots
  are 16:10, and a 4:3 or 3:4 photo beside one renders at a different
  height.
- **Steps first, then screens** (PB-410 to PB-412). A figure after every
  step makes a procedure hard to follow at a glance and a page long. The
  reader does the steps, then checks the row of screens against what they
  see.
- **Highlights on primary buttons** (PB-804). The user manual's guide
  skipped the highlight on a dialog's one primary button, as obvious. The
  highlight still helps: it ties the screenshot to the step that names the
  button.
- **Happy-path screenshots** (PB-715, PB-716). A warning sign in a
  screenshot makes a reader with a working poll book wonder what's wrong,
  and one with a real problem think it's normal.
- **Receipts** (PB-903, PB-905). Receipts print on 3⅛ in paper, so a
  receipt image is tall and narrow; the widths keep its text readable
  without filling the page.

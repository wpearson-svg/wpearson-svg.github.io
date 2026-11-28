# Adding a project to the portfolio

**For the Claude session working in a project's own repo.** Your job is to build a *handoff package*: everything the website session needs to add this project below the tiles on Willis's portfolio. You do not edit the website.

## What the portfolio is for

It shows potential employers and collaborators **the work Willis has done and the way he did it**. A description of what an app does is not enough. The section should show the problem, his choices, his reasons and his part in the work.

**Test every statement:** what does it tell a reader about what Willis did, or how and why he did it? If the answer is nothing, shorten it or cut it.

## Your boundaries

- Create files only inside `docs/portfolio/` in the project repo. If that folder already exists, ask Willis before replacing anything in it.
- Do not edit the website repo or the project's code.
- Do not run git commit, push, pull, stash or reset. Willis handles git.

## Step 1: Ask Willis

Ask for anything the repo cannot answer. Do not guess.

1. What is the project called, and what does the name mean? Can it have more than one meaning?
2. Why did he build it? What was wrong with the way things were done before?
3. What did he do, and what did AI or teammates do?
4. For each notable feature or design choice: why is it that way? Include tools, the look, and anything he chose not to do.
5. What was one hard decision, and why did he make it?
6. What was one problem found in testing or use, and what changed? Did the fix work, and is it in the current version? "None yet" is a fine answer.
7. Where does it stand now? What has been tested, and on what?
8. For a team, client or competition project: what did the client require, what did each round judge and what was the result?
9. Is the source public or private? Which links, if any, may appear?
10. Which part of the Story tile does it belong under: Love, Life or Legacy?
11. Where should it go among the other project sections?
12. Is there anything that must stay off the site, such as client names, character names, people or data?

Short, rough answers are fine. Ask follow-up questions where a reason is still missing. You may read the repo first so your questions are specific.

**Reasons must be his.** If you suggest or infer a reason, label it clearly and use it only after he confirms it. If he gives no reason, do not write one. Existing documents and old page text are not proof of what he thinks.

If the name needs explaining, offer five versions of the explanation and let him pick. Definition style works well for a name made of two parts.

## Step 2: Check what is true

Before writing, find out what actually works. Write `feature_status.md` with every feature you might mention, marked as one of:

| Status | Meaning |
|---|---|
| Seen working | Someone watched it work. Say how and on what date. |
| Tested only | Automated tests cover it, but it was not watched working. |
| Built, unchecked | The code exists, with no evidence either way. |
| Planned | Not built. |

Include test results, with failures and their reasons. Record who did each check. This file is private and never goes on the website.

## Step 3: Take the screenshots

- **Use made-up data.** No real names, accounts, messages, logs, file paths, keys or client branding. Look at every image closely, including small text, title bars and corners.
- **Make every image earn its place.** Do not include several that show mostly the same thing. For each one, you should be able to say what it shows that the others do not. Fewer is better.
- **Only picture what exists.** No mock-ups of planned features.
- **Use images Willis has the right to publish.** No other company's screens or art.
- **Format:** WebP, 1280 px wide, under 250 KB each. Use 16:9 where possible. Images under the same heading must share one shape, because they are shown in the same frame. For phone or tall screenshots, keep the natural shape and record the size.
- **Folders:** web copies go in `screenshots/web/`; full-size originals go in `screenshots/`.
- **Names:** lowercase, with a number and a short description, such as `01_main_view.webp`. The page order comes from the section file, not the numbers.

## Step 4: Write the section

Write `<project>_section.md` in first person, as Willis. Use this structure and leave out any part that does not apply.

```markdown
# Project Name

One paragraph: what it is, what it does and why I built it.

**Term:** What the first part of the name means.
**Term:** What the second part means.

One or two sentences: where the screenshot data came from.

## Why I built it

Use this heading when the reason needs more than a sentence in the opening. Do not say it in both places.

## What it does

### Feature name

![Alt text that describes the picture.](screenshots/web/01_main_view.webp)

The text for this picture.

## Design decisions

- **Short title.** What I chose and why.

## How I built it

- **My part:** What I did.
- **AI's part:** What it did.
- **A hard call:** What I decided and why.

## Problems I solved

- **Short title:** What went wrong, what changed and whether it worked.

## Current status

What works, how and when that was checked, what failed and what is planned. Use short points if there is a lot.

## Image alt text

| Image | Alt text |
|---|---|
| 01_main_view | Alt text that describes the picture. |
```

For a team or client project, also include `## What I did` (with my role in the heading if I had one) and, if there was a result, `## Outcome`. A hard call or a solved problem can go under `## What I did`.

A summary box goes after the opening. It should include my role. Put the main tools there if they need no explanation, and put the reason for choosing them under Design decisions.

### How headings and images appear on the site

- A `###` heading with **one image** shows the image with its text below.
- A `###` heading with **two or more images** becomes an image selector: one picture at a time, an arrow strip on each side, and text that changes with the picture.
- So under such a heading, put **exactly one paragraph directly after each image**. It must make sense on its own, because the reader may not have seen the others. Keep these paragraphs about the same length.
- Put no text under that heading before its first image or between a paragraph and the next image.
- A `###` heading can also have text and no image.
- The two name definitions appear in a small box after the opening paragraph.
- The alt text table is for reference and is not shown on the page.

### Writing rules

- Use plain, confident language. No marketing or hype words.
- Claim only what `feature_status.md` supports. "Tested only" is not "working", and planned items must be described as planned.
- Keep any limit that matters, such as a prototype, sample data or something safety features cannot enforce.
- Credit team members' work accurately. "I" means only what Willis did.
- Name things for what they actually do. Do not carry an old planning name into a heading if it no longer describes the feature.
- Do not write it like a user manual or a test report. Keep feature descriptions and picture text short unless they show a choice or a reason. A screen every app has, such as settings, needs a reason to be shown.
- Say each thing once. Check the opening, summary box, feature text, design decisions and result for repeats.
- Keep each point under the right heading. What the product does is not something Willis did.
- Present his criticism of other products or companies as his opinion. Do not name a company unless he wants it named.
- Leave out internal detail a reader would not care about, such as which numbers might change later.
- Make every phrase understandable on its own. Reread comparisons and sentences that begin with a phrase such as "Taking a cue from" to be sure they say who did what.
- A caption describes its own picture. Do not weaken it because other cases differ.
- Use American spelling. Keep official names as they are.

## Step 5: Draft the Story tile entry

Each project also has a short entry in the Story tile at the top of the page. Write `story_entry.md`:

- Project name
- One line of facts separated by middle dots, such as: Personal project · My role · How it was built
- Three or four short bullets
- Wording that matches the section's claims about safety, testing, results and who did what
- The section it belongs under: Love, Life or Legacy

It must not claim more than the full section does. The website session adds the link to the full section.

## Step 6: Suggest a color theme

Each project section has its own colors. In the handoff, suggest where they come from (the app's own design or the project's subject) and give a hex value for each:

| Name | Used for |
|---|---|
| `--p-bg` | Section background |
| `--p-card` | Cards and image backgrounds |
| `--p-line` | Borders |
| `--p-text` | Main text |
| `--p-muted` | Secondary text |
| `--p-accent` | Headings |
| `--p-link` | Links |
| `--p-btn` | Button and top border |
| `--p-btn-text` | Text on the button |

Text must be easy to read: aim for a contrast ratio of at least 4.5:1 against its background. Do not reuse another project's theme unless Willis asks.

## Step 7: Write the handoff file

Write `WEBSITE_HANDOFF.md`, addressed to the website session. Include:

1. **Source folder:** its full path, with a note to read from it only.
2. **File table:** each file or folder, what it is and whether it goes on the website.
3. **Images in page order:** file name, what it shows, pixel size and heading.
4. **Facts:** short project name, links allowed, Story placement, preferred position among the sections and the color theme.
5. **Summary box (optional):** up to three label and value pairs, such as Platforms, License and Built, or Team, My role and Result.
6. **Content rules:** privacy limits, claims that need care, required sample-data notes and the date the status was checked.
7. **Steps for the website session:**
   - Read the website repo first. Check whether the local copy is behind GitHub; if it is, ask Willis to pull before any editing.
   - Propose where the section, images and Story entry will go, and wait for a yes.
   - Keep the wording, heading order and image order.
   - Copy web images to `images/<project>/` without renaming them.
   - Follow the existing section layout, image selector and click-to-enlarge patterns. Add no libraries.
   - Check that other entries about this project do not claim more than the new section.
   - Preview at phone and desktop widths. Check that images load and keep their shape, the selectors work and nothing scrolls sideways.
   - Report what changed, including anything not checked, and leave all git to Willis.

## The finished package

```text
docs/portfolio/
  WEBSITE_HANDOFF.md
  <project>_section.md
  story_entry.md
  feature_status.md      (private)
  screenshots/           (originals, not published)
  screenshots/web/       (images for the site)
```

If the project uses Godot, add an empty `.gdignore` file to `docs/portfolio/` so it does not import the pictures.

If the project repo is public, tell Willis before saving anything private there, including `feature_status.md` and the original screenshots, and ask where it should go.

## Before you finish

- [ ] Every claim matches `feature_status.md`.
- [ ] Every statement shows what Willis did, or how or why he did it, or gives a reader something they need (what the project is, a limit or a credit).
- [ ] Every reason came from Willis or was confirmed by him.
- [ ] Nothing is repeated without a purpose.
- [ ] Every image has been checked for private information.
- [ ] No two images show mostly the same thing.
- [ ] Every image has alt text, and every selector image has its own paragraph.
- [ ] Image paths in the section file match real files.
- [ ] The Story entry claims no more than the section.
- [ ] Nothing outside `docs/portfolio/` was changed.

Then ask Willis to read the first-person text. When he approves it, give him the full path to `WEBSITE_HANDOFF.md`. In the website session, he can say: "Read (that path) and follow it to add this project to the site."

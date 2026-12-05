---
name: research-docs-toolkit
description: Use whenever the user asks for research or a research report. Adds the docs-toolkit (github.com/AshwinManohar1/docs-toolkit) to the current repo or a named output repo, writes the report as a docs-kit page with cited sources, tables and diagrams, renders and readability-checks it, and commits it. Pushes only when asked or when the user names a repo.
---

# Research docs with docs-kit

When the user asks for research or a research report, do not stop at a chat reply. Write a docs-kit page (findings, tables, cited sources, diagrams) into a repo, render and check it with the toolkit's scripts, and commit it. Push only when the user asks or names a destination.

This works for any agent that can run shell commands and git (Cursor, Claude Code, Grok Bot).

## 1. Get the toolkit

The toolkit lives at GitHub `AshwinManohar1/docs-toolkit` (https://github.com/AshwinManohar1/docs-toolkit). Its README is the source of truth for dependencies and commands. If this skill and the README disagree, follow the README.

1. If a local clone exists at `~/docs-toolkit`, run `git -C ~/docs-toolkit pull --ff-only`.
2. Otherwise run `git clone https://github.com/AshwinManohar1/docs-toolkit.git ~/docs-toolkit`. In a sandbox with no home folder you may clone anywhere, for example `./.docs-toolkit-src`, and keep it out of the project's commits.
3. If the clone is empty or has no `docs/harness`, stop. Tell the user the toolkit is not published yet. Do not invent commands or a substitute.

Never commit research to the `docs-toolkit` repo. Never edit it to suit one project.

## 2. Choose where the research goes

- Use the current repo when the user is working in one and has not named another.
- Use the output repo the user names when they name one. Clone it first.
- If neither applies, ask which repo to use. Do not create a repo or push to one without the user's say-so.

## 3. Add the toolkit to that repo

Skip this step if the repo already has `docs-kit.toml` and `docs/harness/`. In that case compare `[toolkit] version` with the toolkit clone. Tell the user if the clone is newer, and do not overwrite the project's files unless they ask.

From the project root, with `$TK` set to the toolkit clone:

```
cp $TK/docs-kit.toml .
mkdir -p docs
cp -r $TK/docs/harness $TK/docs/conventions docs/
```

Add these lines to the project's `.gitignore` (create it if needed). Do not duplicate lines that are already there:

```
docs/harness/diagrams/build/
__pycache__/
```

If the project already has a `docs-kit.toml`, keep it. Otherwise the standard config is:

```toml
[docs]
root = "docs"                 # where doc pages live
commit_docs = true            # docs are the content of this repo
commit_diagram_pngs = false   # true commits build/*.png so they show in GitHub previews

[toolkit]
version = "0.1.0"             # the toolkit version copied into this project
```

Edit this file in the project, never in the toolkit clone. Never copy `._*` files, `.DS_Store`, `.git`, or `docs/harness/diagrams/build/`.

If the project already uses `docs/` for other content, put research pages in `docs/research/` (or the folder the user prefers) and keep the harness paths as they are.

## 4. Check dependencies

Needed on PATH:

- Python 3.10 or newer.
- ImageMagick 7 (`magick`).
- The draw.io desktop CLI (`drawio`). On macOS, if export fails, open draw.io.app once by hand so Gatekeeper clears, then run the renderer again.
- `uv`.

Check with `command -v magick drawio uv python3`. Install what is missing with the system package manager (`brew install imagemagick uv` and `brew install --cask drawio` on macOS). Ask before you install anything on a machine that is not a sandbox.

Two known failures (full fixes are in the toolkit README):

- Readability checker crashes with `Resource 'cmudict' not found`. `textstat` could not download the NLTK corpus. Download `corpora/cmudict.zip` from the nltk_data repo and unzip it into `~/.cache/nltk_data/corpora`.
- Diagram icons come out blank on Debian or Ubuntu even though the render exits 0. ImageMagick calls `inkscape` to read SVGs. Install Inkscape, or install `librsvg2-bin` and put an `inkscape` shim that wraps `rsvg-convert` on PATH. Then delete `docs/harness/diagrams/build/.icon-cache` and render again. macOS usually does not need this.

## 5. Write the page

Read these two files in the project before you write. They hold the full rules:

- `docs/conventions/writing/style.md`
- `docs/conventions/diagrams/house-style.md`

### Research page shape

Every page: one or two sentences on what the page is for, then the content, then a short "Next" list. A research report has these parts, in order:

1. Title, in sentence case.
2. A short opening: the topic, the research date, what the reader will learn, and a note that every figure links to [Sources](#sources).
3. Summary, as bullets with citations.
4. Body sections. Put comparisons and numbers in tables. Cite in the text as `[S1]`. If you worked a figure out yourself, say so.
5. Limits of this research, when sources are thin or one tracker dominates.
6. Next, a short list of further checks.
7. Sources, a numbered list of linked entries (`- S1: [Publisher, title](https://...)`), wrapped in `<!-- prose-ignore-start -->` and `<!-- prose-ignore-end -->`.

Use real, opened sources. Do not invent citations. Put the date next to any time-sensitive figure. State uncertainty.

### Writing targets and rules

Every page must meet all three:

- Flesch-Kincaid grade 8 or lower.
- 15% passive sentences or fewer.
- No sentence over 25 words.

In brief (the style guide has the full word lists):

1. Talk to the reader as "you". Write steps as commands.
2. Use active voice. Say who does what.
3. One idea per sentence. Split any sentence over 25 words. Turn "or" chains and inline lists into lists.
4. Most important thing first. Conditions before instructions.
5. Plain words. Delete simply, just, easy, quickly, please, note that. Write "use" for utilize or leverage, "to" for in order to, "lets you" for allows you to or enables, "for example" for e.g., "that is" for i.e., a real list for etc., "can" for is able to.
6. No AI-writing markers: additionally, crucial, pivotal, key as an adjective, robust, seamless, ensure, enhance, highlight, underscore, delve, landscape, testament, valuable. No "serves as", "acts as" or "represents" in place of "is". No "not X, but Y" or "Y rather than X". No reflex lists of three, bullets that start with a bold label, bold for emphasis, or em dashes.
7. Headings in sentence case. Numbered lists for steps, bullets for everything else.
8. Code font only for things the reader types or sees in output.

The list-of-three check is a warning, not a failure. Passive detection is a heuristic.

### Diagrams

Add a diagram when a flow, map or comparison is clearer as a picture. Create `docs/harness/diagrams/specs/NN-name.py`. It must declare `SOURCES` (never empty), `HEADING`, `SUBHEADING` and `draw(d)`. Set `QUESTION` and `PAGE` to fill the diagram index. The spec places things only with these builders and never sets a size, colour or font:

| Builder | What it does |
|---|---|
| `d.card(key, label, icon=None)` | Makes a box |
| `d.grid(cards, cols, zone, row)` | Cards in a grid, optional titled zone |
| `d.flow(cards, kinds, labels, zone, row)` | Cards in a row joined by arrows |
| `d.layers([(title, cards), ...], row)` | Stacked titled layers |
| `d.sequence(actors, messages, row)` | Lifelines and messages `(from, to, text, kind)` |
| `d.edge(a, b, kind, label)` | Arrow between two cards |
| `d.note(text, row)` | A note |
| `d.legend()` | Legend for the line kinds you used |

Line kinds: `control` (blue, solid), `data` (green, solid), `read` (purple, solid), `failure` (red, dashed), `async` (orange, dotted), `fallback` (grey, thin dashed). Each has one meaning, so never reuse one. Generic icons: `generic:browser`, `chip`, `cloud`, `database`, `document`, `image`, `mic`, `queue`, `service`, `user`. For a real product, use its official logo file in `docs/harness/diagrams/icons/` or a simple-icons (CC0) file. Never let one product's logo stand in for another.

The render stops with a named reason when a label line is over 22 characters or over 2 lines, a zone title is too wide, cards overlap, an edge label or sequence message is wider than its gap, the output is taller than wide, `SOURCES` is empty, or the spec sets a size, colour or font.

Embed the result in the page with a path relative to `docs/`:

```
![Diagram heading](harness/diagrams/build/01-name.png)
```

## 6. Render and check

Run from the project root.

Render every spec (writes `build/<name>.drawio` and `.png`, and refreshes the diagram index):

```
python3 docs/harness/diagrams/render.py
```

Render one spec, or skip PNG export while you iterate:

```
python3 docs/harness/diagrams/render.py --no-export docs/harness/diagrams/specs/01-name.py
```

Check the page:

```
uv run --with textstat python3 docs/harness/readability/prose.py --detail docs/research/your-page.md
```

The checker exits 1 on a failed target or fault, and 2 if it finds no Markdown. Fix every fault and re-run until it exits 0. Warnings are acceptable. Run it on any page that holds a diagram.

## 7. Verify

- The render exits 0 and `build/<stem>.png` exists for every spec.
- Open each PNG. It is landscape, labels are readable, and icons are visible, not empty cards.
- After a full render, `docs/harness/diagrams/README.md` lists each spec with its question and page.
- The page's image links point at PNGs that exist.
- The readability check exits 0.
- Every number has a source or is marked as derived. Every source link is a real URL you opened.

Do not commit a failed render or a failed check.

## 8. Commit and push

1. Commit in the project repo (the current repo, or the output repo the user named). Never in `docs-toolkit`.
2. With `commit_docs = true`, stage the page, the specs, the diagram index, `docs-kit.toml`, `.gitignore`, and (on first adoption) `docs/harness/` and `docs/conventions/`.
3. With `commit_diagram_pngs = false`, do not stage `docs/harness/diagrams/build/`. If the user set it to `true`, stage the PNGs as well and make sure the build folder is not ignored.
4. Use a clear message, for example `Add research: <short title>`. Do not use `--no-verify`.
5. Push only when the user asks, or when they named a destination repo for this work. Push to that repo and branch only. If you have no push access, stop and report the exact error.
6. If the user gave no repo and there is no current repo, leave the files in a local folder and report its path.

## Checklist

- [ ] Toolkit cloned or updated from `AshwinManohar1/docs-toolkit`, and it was not empty.
- [ ] Target repo is the current repo or the one the user named.
- [ ] `docs-kit.toml` is present and `.gitignore` excludes the build folder and `__pycache__/`.
- [ ] Page follows the shape and style rules; diagrams follow the house style.
- [ ] Render exits 0 and the PNGs show icons; readability check exits 0.
- [ ] Commit respects `commit_docs` and `commit_diagram_pngs`.
- [ ] Nothing pushed unless the user asked or named a destination.

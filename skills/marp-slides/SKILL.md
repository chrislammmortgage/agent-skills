---
name: marp-slides
description: Create, preview, and export Markdown-based slide decks with Marp (Markdown Presentation Ecosystem). Use when building presentations from Markdown, exporting slides to HTML/PDF/PPTX/PNG, configuring themes and directives, or converting existing docs into slide format.
---

# Marp Slides

Author slide decks as Markdown and export them to HTML, PDF, PPTX, or PNG using the Marp ecosystem. Marp turns a single `.md` file into a full presentation — slides are separated by `---`, and rendering is controlled through YAML frontmatter or inline HTML comment directives.

## When to Use This Skill

- Building a new presentation from scratch in Markdown
- Converting existing docs/notes/READMEs into slides
- Exporting decks to PDF/PPTX/HTML/PNG for sharing
- Customizing themes, backgrounds, pagination, or slide size
- Adding code snippets, diagrams (Mermaid), math (KaTeX), or images to slides
- Automating slide generation in CI

## Prerequisites

Marp CLI is the canonical rendering tool. Install it with a package manager — **do not pipe remote scripts to a shell**.

```bash
# Preferred: npm (Node.js 18+)
npm install -g @marp-team/marp-cli

# Or: run once without installing
npx @marp-team/marp-cli@latest deck.md

# Or (Mac): brew install marp-cli
```

Verify the install:

```bash
marp --version
```

For local preview in an editor, the **Marp for VS Code** extension (`marp-team.marp-vscode`) renders decks live from the sidebar.

## Quick Start

Create `deck.md` with a minimal frontmatter block and two slides:

```markdown
---
marp: true
theme: default
paginate: true
---

# My Deck

First slide content.

---

## Second slide

- Bullet one
- Bullet two
```

Render it:

```bash
# HTML (default)
marp deck.md -o deck.html

# PDF
marp deck.md --pdf -o deck.pdf

# PowerPoint
marp deck.md --pptx -o deck.pptx

# PNG per slide
marp deck.md --images png -o slide.png

# Live preview server (rebuilds on save)
marp -s .
```

> The `marp: true` frontmatter flag is required for files rendered outside a `marp-*` directory — it tells Marp the file is a deck, not plain Markdown.

## Slide Syntax

- **Slide separator**: a horizontal rule (`---`) on its own line ends a slide
- **First slide**: begins after the closing frontmatter `---`
- **Speaker notes**: HTML comments are treated as notes, not rendered on slides
  ```markdown
  # Slide
  <!-- This is a speaker note, hidden in the rendered deck -->
  ```
- **Headings**: `#`, `##`, `###` map to title/subtitle/section per theme
- **Images**: standard `![alt](path.png)` — see [Image Features](#image-features) for sizing/background syntax

## Directives

Directives control appearance and can be set **globally** (apply to all slides) or **locally** (apply to the current slide and after).

### Global directives (frontmatter)

```yaml
---
marp: true
theme: default          # default | gaia | uncover | <custom>
size: 16:9              # 16:9 | 4:3 | custom (e.g., 1280x720)
paginate: true          # show page numbers
header: 'My Talk'       # repeated on every slide
footer: '© 2026'        # repeated on every slide
backgroundColor: '#fff'
color: '#222'
class: lead             # theme-specific class applied to all slides
style: |                # inline CSS override
  section { font-family: 'Inter', sans-serif; }
---
```

### Local directives (HTML comment)

Prefix with `_` to apply only to the **current** slide; omit the underscore to apply from this slide onward.

```markdown
<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _backgroundColor: navy -->
<!-- _color: white -->

# Title slide
```

### Common recipes

| Goal | Directive |
|---|---|
| Hide page number on title slide | `<!-- _paginate: false -->` |
| Center-aligned intro slide (gaia/default) | `<!-- _class: lead -->` |
| Invert colors on one slide | `<!-- _class: invert -->` |
| Two-column layout (gaia) | `<!-- _class: "split" -->` (+ custom CSS) |
| Per-slide background image | `![bg](cover.jpg)` as the first line |
| Split background | `![bg left](a.jpg)` / `![bg right](b.jpg)` |

## Built-in Themes

Three themes ship with Marp Core:

| Theme | Style | Good for |
|---|---|---|
| `default` | Clean, minimal, white background | General decks, technical talks |
| `gaia` | Warm, serif, decorative | Keynotes, storytelling |
| `uncover` | Bold, large typography, centered | Pitches, landing slides |

Switch themes in frontmatter: `theme: gaia`.

### Custom themes

Author a CSS file that extends a built-in theme:

```css
/* my-theme.css */
/* @theme my-theme */
@import 'default';

section {
  background: #0f172a;
  color: #e2e8f0;
  font-family: 'JetBrains Mono', monospace;
}

h1 { color: #38bdf8; }
```

Register and use it:

```bash
marp --theme my-theme.css deck.md -o deck.html
```

Or reference it repeatedly via a `.marprc.yml` config file (see [Project Config](#project-config)).

## Image Features

Marp extends standard Markdown image syntax with keywords in the alt text.

```markdown
<!-- Sizing -->
![w:300](logo.png)             # width 300px
![h:200](logo.png)             # height 200px
![w:300 h:200](logo.png)       # both

<!-- Filters (CSS-backed) -->
![blur](photo.jpg)
![brightness:0.8](photo.jpg)
![grayscale sepia:0.5](photo.jpg)

<!-- Backgrounds -->
![bg](hero.jpg)                # full-slide background
![bg fit](hero.jpg)            # contain
![bg cover](hero.jpg)          # cover (default)
![bg opacity:0.4](hero.jpg)

<!-- Split backgrounds (place text beside an image) -->
![bg left:40%](diagram.png)    # image takes left 40%, text fills rest
![bg right](map.png)           # image on right half

<!-- Multiple backgrounds (grid) -->
![bg](a.jpg)
![bg](b.jpg)
![bg vertical](c.jpg)
```

## Code, Math, and Diagrams

**Fenced code blocks** with language tags use Prism highlighting out of the box:

~~~markdown
```ts
const sum = (a: number, b: number) => a + b;
```
~~~

**Math** uses KaTeX (enabled by default):

```markdown
Inline: $E = mc^2$

$$
\int_0^\infty e^{-x^2}\,dx = \frac{\sqrt{\pi}}{2}
$$
```

**Mermaid diagrams** require enabling the HTML passthrough or a plugin. The simplest path is to render the diagram to an image (e.g., with `@mermaid-js/mermaid-cli`) and embed it. If you control the deployment, use the `marp-team/marp-cli` `--html` flag plus a Mermaid script tag:

```bash
marp --html deck.md -o deck.html
```

```html
<!-- In deck.md -->
<div class="mermaid">
graph TD; A-->B; A-->C;
</div>
<script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>
<script>mermaid.initialize({ startOnLoad: true });</script>
```

> `--html` is disabled by default for safety. Only enable it for trusted input.

## Project Config

For repeatable builds, add `.marprc.yml` (or `.marprc.json`) at the project root:

```yaml
# .marprc.yml
theme: ./themes/brand.css
allowLocalFiles: true
options:
  html: true
pdf: true
output: dist/[name].pdf
```

Then just run `marp deck.md` and CLI flags are picked up automatically.

> `allowLocalFiles: true` is required when exporting PDFs that embed local images.

## Recommended Workflow

Copy this checklist when building a new deck:

```
Deck Progress:
- [ ] Step 1: Decide output format(s) and audience
- [ ] Step 2: Scaffold deck.md with frontmatter (theme, size, paginate)
- [ ] Step 3: Draft slide outline — one heading per slide
- [ ] Step 4: Add content — keep one idea per slide, bullets <= 5
- [ ] Step 5: Add visuals (images, code, diagrams) where they help
- [ ] Step 6: Preview locally (`marp -s .`)
- [ ] Step 7: Export to target formats
- [ ] Step 8: Review rendered output (especially PDF for page overflow)
```

### Step 1: Decide outputs

- **HTML**: best for hosted/live presentations, preserves links + code highlighting
- **PDF**: best for hand-offs, printing, email attachments
- **PPTX**: best when collaborators need to edit in PowerPoint/Keynote
- **PNG**: best for embedding single slides in docs or social posts

### Step 2–4: Authoring tips

- **One idea per slide**. If a slide has two headings, split it.
- **Keep bullets short** (≤ 5 items, ≤ 8 words each). Prefer fragments over sentences.
- **Use headings for structure**, not bold. `#` for the section title, `##` per slide.
- **Speaker notes go in HTML comments** — they're hidden in the rendered deck but shown in presenter mode.
- **Pagination**: enable `paginate: true` globally, then disable on the title and section dividers with `<!-- _paginate: false -->`.

### Step 5: Visuals

- Prefer `![bg]` backgrounds over inline images for hero/section slides
- For dense diagrams, use `![bg right:60%]` so the image gets breathing room
- Avoid screenshots of text — re-type it in a code block so it stays legible at export resolution

### Step 6: Preview

```bash
marp -s .                  # watch mode, refreshes on save
marp --preview deck.md     # open in Chromium-based preview window
```

### Step 7: Export

```bash
marp deck.md -o dist/deck.html
marp deck.md --pdf --allow-local-files -o dist/deck.pdf
marp deck.md --pptx -o dist/deck.pptx
marp deck.md --images png --image-scale 2 -o dist/slide.png
```

Pass `--image-scale 2` (or higher) when exporting PNGs for retina/print.

## CI / Automation

Marp CLI is a single Node binary — drop it into CI for automated exports:

```yaml
# .github/workflows/slides.yml
name: Build slides
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm install -g @marp-team/marp-cli
      - run: marp deck.md --pdf --allow-local-files -o deck.pdf
      - uses: actions/upload-artifact@v4
        with: { name: deck, path: deck.pdf }
```

For PDF/PPTX/PNG export in headless CI, Marp uses a bundled Chromium — no extra setup needed beyond the Node install.

## Common Pitfalls

| Symptom | Fix |
|---|---|
| Rendered file is plain Markdown, not slides | Add `marp: true` to frontmatter |
| PDF export shows broken images | Pass `--allow-local-files` |
| Content overflows the slide | Split into two slides, or reduce font size via `<!-- _class: -->` / inline `style` |
| Emoji/icons missing in PDF | Install a font with broad Unicode coverage in CI, or use `--browser chrome --browser-path` to point at a specific Chromium |
| Custom theme ignored | Ensure the CSS file starts with `/* @theme <name> */` and is passed via `--theme` or `.marprc.yml` |
| Math not rendering | KaTeX requires the default math engine; do not set `math: false` in frontmatter |
| Page numbers on title slide | Add `<!-- _paginate: false -->` at the top of slide 1 |

## Reference

- Marp CLI: https://github.com/marp-team/marp-cli
- Marp Core (rendering + themes): https://github.com/marp-team/marp-core
- Marpit directives spec: https://marpit.marp.app/directives
- VS Code extension: https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode

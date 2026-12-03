<!--
This file provides context/instruction for your repository! They are written in Markdown (.md), for simple formatting:
https://www.markdownguide.org/cheat-sheet/
-->

# Project 3: *Binding*

Demo/template for our [third projects](https://typography-interaction-2627.github.io/project/3/).

> **Students will now create a “book,” assembling a collection of texts from their previous work into a cohesive whole—responding via their curation/selections, in writing, and with their design itself.**
>
> The goal of this project is to apply the skills you have now developed across *multiple* web pages—creating your first *website*. This “book” will include a homepage (its cover), navigation (table of contents), individual pages for each text (chapters), and your introduction (a colophon). It will house your texts and allow a reader to move between them all. The final website will be responsive for screen ~~and print~~ layouts across all its pages.


# Sorts

A reader of three texts about typography, between the **gesture** and the **grid**.
Project 3, *Binding* — Typography & Interaction, Parsons School of Design, Fall 2026.

Live site: https://jasmine-chang77.github.io/binding/

---

## The readings

**Type — Ellen Lupton, *Thinking with Type* (2010)**
Lupton traces letters from the movement of the hand to rules written in code, and explains how designers choose and use typefaces. Throughout, she returns to one tension: the human body and the abstract system.

**Shape — Bruno Munari, “The Shape of Words” and “Poems and Telegrams,” *Design as Art* (1971)**
Munari shows that every word has a shape we recognize before we read it, and that spacing and letterforms change how fast we read. A poem needs time; a road sign needs none.

**Grid — Anthony Froshaug, “Typography is a grid” (1967)**
Written when grid-based design was in fashion, Froshaug argues that the grid was never a trend: it was built into typography from the start, in the fixed body of every piece of metal type.

Together, the three texts sit on either side of one tension: typography as a **gesture** (the hand, the body, the shape of a word) and typography as a **system** (rules, measures, the grid).

---

## Concept: sorts

A *sort* is a single piece of metal type. In letterpress, every letter was a rectangular block, locked into a frame together with blank pieces of **spacing material** that held everything in place.

*Sorts* is built the same way:

- **Every element is a sort.** Text, titles, quotes and specimens each sit in their own paper cell.
- **Every empty cell is spacing material.** Blank cells and rows hold the composition together, the way furniture and quads did in a forme.
- **Black is the frame.** The page background shows only between the cells and at their corners, like the chase around a locked-up forme.
### Motif: the corner

Each reading is set with its own kind of sort, shown by the shape of its corners:

- **Type** (Lupton): rounded on every corner, the soft edge of the system.
- **Shape** (Munari): rounded on opposite corners, letters taking on shapes of their own.
- **Grid** (Froshaug): rounded on the other two corners, the mirror image of Shape.
The black piece left outside a rounded corner is the motif of the whole reader. It appears:

- between every cell, on every page;
- in the **nav**, marking the current page with that reading’s corners (the SVG, below);
- on the **landing page**, where the title *SORTS* is set as five separate letter cells using all three kinds of corners.
### Color: rubric red

Early printers used a second ink, red, for headings and initials (*rubrication*). *Sorts* uses one red, `#C8341A`, with one rule: **red marks where you are, or where something begins.**

- the current page in the nav;
- the § number of each section;
- the opening words of each text;
- keyboard focus, and selected text.
Everything else is black on paper.

---

## Design system

The CSS goes from general to specific:

- **`styles/reset.css`** — browser defaults.
- **`styles/common.css`** — shared by all four pages: color, type scale, spacing and radius tokens, fonts, the red marks, selection, focus, smooth scrolling, and the nav corner motif.
- **`styles/style.css`** — the landing page: the title set in letter sorts, the reading cards, introduction and colophon.
- **`<reading>/style.css`** — each reading’s layout, plus what is only its own: its corners (`--corners`), the arrangement of its title cells, and its specimens.
### Shared parts

- **Title cells** — each title is split into cells on a 4-column grid, with blank cells between the words.
- **Header column** (desktop) — byline, title and source stay sticky on the left while the text scrolls on the right; a filler cell always runs to the bottom.
- **Fixed nav** — *Sorts* on the left, the three readings on the right; the current page is marked in red with its corner motif.
- **Sections** — each starts with a sticky § heading cell; paragraphs sit in a paper column set to a comfortable line length (`--line-length: 36rem`).
- **Blank rows** — two empty cells (7fr / 3fr), flipped after a quote or specimen, so the spacing material never repeats the same way twice.
- **Pull quotes** — the key line of a section, set large in its own cell.
### What is distinct on each page

- **Type** — type classification specimens (Humanist to Geometric Sans) and a punctuation specimen, each set in a real revival of that style.
- **Shape** — Munari’s word shapes set only with text and CSS: *HULL* stretched across its cell with flexbox, *jazz* squeezed with negative letter-spacing, overlapping letters with negative margins.
- **Grid** — the essay’s own section breaks, kept from the original layout, and section headings added for this reader.
- **Landing** — the title *SORTS* set as letter sorts, the three readings as opening cards (`<details>`), the introduction and the colophon.
---

## Type

- **Newsreader** (Production Type, via Google Fonts) — the only typeface for reading, titles and interface. Its optical sizes let one family work from small bylines to very large titles.
- **Specimens** (Thinking with Type only), all from Google Fonts: EB Garamond (Humanist), Baskervville (Transitional), Bodoni Moda (Modern), Besley (Slab Serif), Cabin (Humanist Sans), Inter (Transitional Sans), Jost (Geometric Sans).
---

## Image and SVG

### `<img>` — the printer’s mark (`images/sorts-icon-shift.gif`)

On the landing page, an animated mark sits in the empty cell beside the colophon. Printed books often ended with a colophon and the **printer’s mark**, a small emblem that signed the work. This GIF plays that role: four corner pieces turning, the same corner motif used across the reader. It is decorative, so it has an empty `alt=""`.

### `<svg>` — the corner piece (`images/Motif.svg`, inlined in the nav)

One small SVG path: the black piece left outside a rounded corner. It is inlined in the nav on each reading page, inside the link to the current page, and positioned with CSS at that page’s rounded corners. The same shape is used for every corner and turned with `rotate` (90°, 180°, 270°):

- **Type** — all four corners
- **Shape** — top-right and bottom-left
- **Grid** — top-left and bottom-right
So the nav shows which reading you are in using the same shape as its cells.

---

## Colophon & credits

Texts: Ellen Lupton, *Thinking with Type* (2nd ed., Princeton Architectural Press, 2010); Bruno Munari, *Design as Art* (Penguin, 1971); Anthony Froshaug, “Typography is a grid” (*The Designer*, 1967).

Designed and developed © Jasmine Chang, in HTML and CSS.

AI assistance is documented in the `ai-chats/` folder, one file per question, following the course’s LLM instructions.

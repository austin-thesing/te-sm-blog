---
title: "The Grid Is a Contract"
description: "Swiss design is not minimalism — it is a binding agreement between type, measure, and the reader's attention."
pubDate: 2026-06-08
heroLabel: "GRID"
tags: ["swiss", "typography", "grid"]
featured: false
---

International Typographic Style gets flattened into "lots of white space and Helvetica." That is the poster, not the practice.

The practice is a **contract**:

- Columns that do not drift
- Rules that mean "section ends here"
- Scale steps that jump, not crawl

## Ruling lines as structure

A 1px black rule is cheaper than a drop shadow and more honest. It says: this cell belongs to that cell. In EDGE UNIT, rules form the entire architecture — header, hero, cards, footer — so the page reads like a printed specification sheet.

## Scale contrast

Swiss posters put a single word at architectural size and metadata at nearly microscopic size. That bimodal density is the opposite of "everything medium."

```
DISPLAY  →  clamp(3rem, 12vw, 8rem)
BODY     →  ~17px / 1.55
META     →  11px mono, +0.12em tracking
```

If the middle size exists, it should be rare.

## Asymmetry without chaos

Left-weighted headlines, right-weighted HUDs, full-bleed tickers — asymmetry only works when the grid underneath is ruthless. Break the symmetry; never break the measure.

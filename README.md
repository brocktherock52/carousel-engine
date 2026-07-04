<p align="center"><img src="assets/banner.svg" alt="Carousel Engine" width="100%"></p>

# Carousel Engine

HTML and CSS in, publication-ready carousels out.

> **Status:** Running, powers the @brockp52 content engine. **Code:** private. **This repo:** the public overview.

## What it does

- Treats social design as a design system in code: carousel slides are HTML/CSS templates, so every render is pixel-identical and revisable by diff.
- A copy pass fills templates from drafts, then a headless browser renders final slide images.
- A QC review gate checks every render before it can be staged: layout, typography, and a hard rule set on claims (no fabricated numbers, no earnings claims).
- Nothing publishes without an explicit human approval row. Scheduling is the last step, not the default.

## How it works

<p align="center"><img src="assets/flow.svg" alt="Pipeline" width="620"></p>

## Why templates beat design tools here

Volume with consistency. A carousel brand lives or dies on the tenth post looking as sharp as the first, and code is the only design tool that never drifts.

## Stack

HTML/CSS template system, headless render, QC rule engine.

## Why the code is private

The templates are the brand. The approach above is free to steal; the exact system is not.

---

Part of [BDP Industries](https://github.com/brocktherock52/ventures) &#183; Full story at [brockpivec.com](https://brockpivec.com)

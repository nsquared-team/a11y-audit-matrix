# Accessibility Audit Coverage Matrix

A single-file, zero-dependency web tool for scoping a manual accessibility audit. Pick the components present on a page and it builds a **coverage matrix**: every component crossed with every testing pass, so you can see exactly what to test and track that nothing in scope is left blank.

Open [`index.html`](index.html) in any browser, or host the folder on GitHub Pages. No build step, no backend, works fully offline.

## The idea: Scope, Slice, Track

A flat WCAG checklist makes you read past every criterion that does not apply. This tool turns scoping into a coverage problem:

- **Scope** the page to the components it actually contains.
- **Slice** the work two ways at once: by **component** (what applies) and by **testing pass** (one mode at a time). These are the two axes of the grid.
- **Track** coverage in a matrix: rows are components, columns are testing passes, and each cell is either a set of checks to perform or `n/a`. No blank cells in scope means you covered it.

The **Page** row is always included. It carries the page-level and global checks, plus the contrast, focus, and reflow checks for any text or layout that is not inside a listed component.

## Using it

- Tick the components on the page, then **Build matrix**.
- The matrix shows each component against the seven testing passes: Automated scan, Keyboard, Screen reader, Visual, Zoom & reflow, Cognitive & content, Form-specific.
- A cell is `n/a` when that pass does not apply to that component (derived from the component's checks), or shows the number of checks to perform.
- Select any cell to open its checklist with the specific, actionable checks for that component and pass.
- **Download CSV** for a grid you can drop into your own tracker, or **Print / Save as PDF** for the matrix plus the full per-cell checklists.
- Your page setup is remembered locally between visits.

## Scope & caveats

- Covers **WCAG 2.2 Level A and AA** only (no AAA).
- This is a **starting point for scoping, not a conformance guarantee.** The component-to-criteria mapping is an opinionated default to make scoping fast, not a substitute for auditor judgment on the specific page.
- New-in-2.2 criteria are flagged with a "new in 2.2" badge.

## Editing the data

[`CHECK-MAPPING.md`](CHECK-MAPPING.md) is the human-readable source for every check: each component, the checks under it, and which testing pass each one belongs to.

In [`index.html`](index.html), the data lives in the `PAGE` and `COMPONENTS` arrays near the top of the `<script>` block. Each check is written `K.<criterion>("the action to perform")`, where the `K` factory fixes the success-criterion number, name, level, and testing pass. Extending coverage is just adding entries to those arrays.

## License

See [LICENSE](LICENSE).

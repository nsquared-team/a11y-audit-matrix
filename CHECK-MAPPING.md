# Check Mapping (v2 data spec)

The source-of-truth list of manual checks the matrix is built from. Scope is **WCAG 2.2 Level A and AA only**. This is a draft for redlining; once approved it becomes the `PAGE` / `COMPONENTS` data in `index.html`.

## Conventions

- **One pass per check.** Every check lives in exactly one of the seven passes (columns). A component row x pass cell is **NA** when that component has no checks in that pass.
- **Page-level vs per-component.** Truly global checks live only on the Page row: the automated scan, text spacing, orientation, bypass blocks, multiple ways, consistent navigation/identification/help, and page-level flashing. The perceptual checks that vary by component -- **contrast, non-text contrast, focus visible, target size, reflow, and resize text** -- appear **on each component** (scoped to that component, only where it has the relevant surface), with a page-level copy on the Page row covering body text, headings, footer, and the page frame. **Focus Not Obscured (2.4.11)** is page-level but is also called out on Modals, Cookie banner, and Navigation menu.
- Each check is written `SC Name -- the action. *(how to verify, where it helps)*`. `(new 2.2)` marks criteria added in WCAG 2.2.
- The seven passes / columns: **Automated scan · Keyboard · Screen reader · Visual · Zoom & reflow · Cognitive & content · Form-specific**.

---

## Page (always on)

Carries the global checks plus the page-content/chrome copy of the perceptual checks (text and layout that is not inside a listed component).

**Automated scan**

- Run an automated checker (axe, WAVE, Lighthouse, or similar) across the page.

**Keyboard**

- 2.4.1 Bypass Blocks -- a skip link (or landmarks) lets you jump past repeated navigation.
- 2.1.1 Keyboard -- every interactive element on the page works with the keyboard alone.
- 2.4.3 Focus Order -- tab order across the page follows the reading order.
- 2.1.2 No Keyboard Trap -- focus can always move away from any element.
- 2.1.4 Character Key Shortcuts -- any single-character shortcuts can be turned off or remapped.

**Screen reader**

- 1.3.1 Info and Relationships -- headings, lists, and landmark regions use real semantics, not styled divs. *(includes the page heading hierarchy and landmark structure)*
- 1.3.2 Meaningful Sequence -- DOM/reading order matches the visual order.
- 3.1.1 Language of Page -- `<html lang>` is set and correct.
- 3.1.2 Language of Parts -- passages in another language are marked with `lang`.

**Visual**

- 1.4.3 Contrast (Minimum) -- body text, headings, footer, and any text not inside a listed component meet 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- page-chrome controls and boundaries (header, footer, page frame) meet 3:1.
- 2.4.7 Focus Visible -- tabbing through page-level elements (skip link, header/footer links) shows a visible focus indicator.
- 2.4.11 Focus Not Obscured (Minimum) (new 2.2) -- the focused element is never hidden behind sticky headers, banners, or chat widgets.
- 2.5.8 Target Size (Minimum) (new 2.2) -- page-level interactive targets are at least 24x24 CSS px, or have enough spacing.
- 2.3.1 Three Flashes or Below Threshold -- nothing flashes more than three times per second.

**Zoom & reflow**

- 1.4.10 Reflow -- the overall page layout has no horizontal scroll at 320 CSS px wide / 400% zoom.
- 1.4.4 Resize Text -- page body text scales to 200% with no loss of content or function.
- 1.4.12 Text Spacing -- increasing text spacing causes no clipping or overlap anywhere on the page.
- 1.3.4 Orientation -- works in both portrait and landscape.

**Cognitive & content**

- 2.4.2 Page Titled -- the page has a unique title that describes it.
- 2.4.6 Headings and Labels -- headings and labels describe their topic or purpose.
- 2.4.5 Multiple Ways -- the page can be reached more than one way (nav, search, sitemap).
- 3.2.3 Consistent Navigation -- navigation is in the same relative order on every page.
- 3.2.4 Consistent Identification -- components with the same function are labeled consistently.
- 3.2.6 Consistent Help (new 2.2) -- help mechanisms appear in a consistent location.

**Form-specific** -- NA *(form checks live on the form-control rows)*

---

## Navigation menu

**Keyboard**

- 2.1.1 Keyboard -- the menu opens, navigates, and closes with the keyboard (arrow keys within a menubar where used).
- 1.4.13 Content on Hover or Focus -- flyout submenus are dismissable (Esc), stay open while hovered, and remain visible.

**Screen reader**

- 4.1.2 Name, Role, Value -- menu buttons expose expanded/collapsed state; the current page is marked (`aria-current`).
- 1.3.1 Info and Relationships -- the menu sits in a `<nav>` landmark and is marked up as a list.

**Visual**

- 1.4.3 Contrast (Minimum) -- menu text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- menu button boundaries, hover/focus states, and any icons meet 3:1.
- 2.4.7 Focus Visible -- each menu item and control shows a visible focus indicator.
- 2.4.11 Focus Not Obscured (Minimum) (new 2.2) -- a sticky nav does not cover the element focused beneath it.
- 2.5.8 Target Size (Minimum) (new 2.2) -- menu items and controls are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- the current/active item is not indicated by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the menu collapses or wraps without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- menu text scales to 200% without clipping or loss.

**Cognitive & content**

- 2.4.4 Link Purpose (In Context) -- each item's text conveys where it goes.

**Automated scan · Form-specific** -- NA

---

## Breadcrumb

**Keyboard**

- 2.1.1 Keyboard -- breadcrumb links are reachable and activate with the keyboard.

**Screen reader**

- 1.3.1 Info and Relationships -- a `nav` landmark named "Breadcrumb", marked up as an ordered list; separators are not announced as link text.
- 1.3.2 Meaningful Sequence -- the order reflects the page hierarchy.
- 4.1.2 Name, Role, Value -- the current page is marked (`aria-current`) and is not a link.

**Visual**

- 1.4.3 Contrast (Minimum) -- breadcrumb link and separator text meets 4.5:1 (3:1 for large text).
- 2.4.7 Focus Visible -- each breadcrumb link shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- breadcrumb links are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- the current page is not shown by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the trail wraps without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- breadcrumb text scales to 200% without clipping or loss.

**Cognitive & content**

- 2.4.4 Link Purpose (In Context) -- link text reflects each level of the hierarchy.

**Automated scan · Form-specific** -- NA

---

## Pagination

**Keyboard**

- 2.1.1 Keyboard -- all pagination controls are reachable and operable; focus is not trapped.

**Screen reader**

- 1.3.1 Info and Relationships -- contained in a navigation region that identifies it as pagination, with an accessible name.
- 4.1.2 Name, Role, Value -- the current page is marked (`aria-current`); controls use the right button/link role.

**Visual**

- 1.4.3 Contrast (Minimum) -- pagination text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- control boundaries and next/previous arrow icons meet 3:1.
- 2.4.7 Focus Visible -- each pagination control shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- pagination controls are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- the current page is not shown by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- pagination wraps without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- pagination text scales to 200% without clipping or loss.

**Cognitive & content**

- 2.4.4 Link Purpose (In Context) -- control text identifies its purpose (e.g. "Page 2", "Next").

**Automated scan · Form-specific** -- NA

---

## Search

**Keyboard**

- 2.1.1 Keyboard -- the input and submit control are reachable and operable.

**Screen reader**

- 1.3.1 Info and Relationships -- the label is programmatically associated with the input.
- 4.1.2 Name, Role, Value -- input and submit control have accessible names.
- 2.5.3 Label in Name -- the accessible name contains the visible label text.

**Visual**

- 1.4.3 Contrast (Minimum) -- input text, label, and button text meet 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- the input border and the search/submit icon meet 3:1.
- 2.4.7 Focus Visible -- the input and submit control show a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- the submit/icon control is at least 24x24 CSS px, or spaced.

**Zoom & reflow**

- 1.4.10 Reflow -- the search field and button reflow without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- input and label text scale to 200% without clipping or loss.

**Cognitive & content**

- 2.4.6 Headings and Labels -- the label/button text describes the action.

**Form-specific**

- 3.3.2 Labels or Instructions -- the field has a visible label or recognizable icon; placeholder is not the only label; any required format is stated.

**Automated scan** -- NA

---

## Search filters / faceted search

**Keyboard**

- 2.1.1 Keyboard -- all filter controls, and any remove-filter controls, are operable; focus is not trapped.

**Screen reader**

- 1.3.1 Info and Relationships -- related filters are grouped (fieldset/legend or ARIA group).
- 4.1.2 Name, Role, Value -- control state (checked/selected/expanded) is conveyed; remove-filter controls have clear names.
- 2.5.3 Label in Name -- accessible names contain the visible label text.
- 4.1.3 Status Messages -- result count / updates are announced when filters are applied, without moving focus.

**Visual**

- 1.4.3 Contrast (Minimum) -- filter labels and values meet 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- control boundaries, checked/selected states, and icons meet 3:1.
- 2.4.7 Focus Visible -- each filter control shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- filter controls are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- selected/active filters are not shown by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the filter panel reflows without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- filter text scales to 200% without clipping or loss.

**Cognitive & content**

- 2.4.6 Headings and Labels -- filter labels describe their purpose.

**Form-specific**

- 3.3.2 Labels or Instructions -- each filter control has a visible label.

**Automated scan** -- NA

---

## Links

**Keyboard**

- 2.1.1 Keyboard -- links are reachable and activate with Enter.

**Screen reader**

- 4.1.2 Name, Role, Value -- native `<a href>` (or correct role); icon-only links have an accessible name.

**Visual**

- 1.4.3 Contrast (Minimum) -- link text meets 4.5:1 (3:1 for large text).
- 2.4.7 Focus Visible -- links show a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- standalone links/CTAs are at least 24x24 CSS px (inline links within a sentence are exempt).
- 1.4.1 Use of Color -- links are distinguishable from body text by more than color; visited/unvisited states are not color alone.

**Zoom & reflow**

- 1.4.4 Resize Text -- link text scales to 200% without clipping or loss.

**Cognitive & content**

- 2.4.4 Link Purpose (In Context) -- link text conveys its purpose; no bare "click here" / "read more". Links that open a new window/tab warn the user.

**Automated scan · Form-specific** -- NA

---

## Buttons

**Keyboard**

- 2.1.1 Keyboard -- buttons are reachable and activate with both Enter and Space.

**Screen reader**

- 4.1.2 Name, Role, Value -- native `<button>` or `role="button"`; has an accessible name; icon-only buttons have a text alternative; disabled and toggle (`aria-pressed`) states are conveyed.

**Visual**

- 1.4.3 Contrast (Minimum) -- button text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- the button boundary/fill and any icon meet 3:1.
- 2.4.7 Focus Visible -- buttons show a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- buttons are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- button state or purpose is not shown by color alone.

**Zoom & reflow**

- 1.4.4 Resize Text -- button text scales to 200% without clipping or loss.

**Cognitive & content**

- 2.4.6 Headings and Labels -- button text describes the action it performs.

**Automated scan · Form-specific** -- NA

---

## Toggle buttons

**Keyboard**

- 2.1.1 Keyboard -- the toggle activates with Enter or Space.

**Screen reader**

- 4.1.2 Name, Role, Value -- the on/off state is exposed (`aria-pressed` / `aria-checked`) and updates when toggled.
- 2.5.3 Label in Name -- the visible label is contained in the accessible name.

**Visual**

- 1.4.3 Contrast (Minimum) -- toggle text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- the toggle track/thumb and any state icon meet 3:1.
- 2.4.7 Focus Visible -- the toggle shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- the toggle is at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- the on/off state is not shown by color alone.

**Zoom & reflow**

- 1.4.4 Resize Text -- toggle text scales to 200% without clipping or loss.

**Cognitive & content**

- 3.2.4 Consistent Identification -- the accessible name stays consistent when the state changes.

**Automated scan · Form-specific** -- NA

---

## Text input fields

**Keyboard**

- 2.1.1 Keyboard -- the field is reachable and editable by keyboard, in a logical focus order.

**Screen reader**

- 1.3.1 Info and Relationships -- the label is programmatically tied to the input (`for`/`id` or aria); custom inputs expose role, state, and value.
- 3.3.1 Error Identification -- the error message is programmatically linked (e.g. `aria-describedby`) so it is announced.

**Visual**

- 1.4.3 Contrast (Minimum) -- label, input text, and error text meet 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- the input border / boundary meets 3:1 against its surroundings.
- 2.4.7 Focus Visible -- the field shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- the field and any associated controls are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- required and error states are not shown by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the field and its label reflow without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- label and input text scale to 200% without clipping or loss.

**Cognitive & content**

- 2.4.6 Headings and Labels -- the label text clearly describes the field's purpose.

**Form-specific**

- 3.3.2 Labels or Instructions -- a visible label says what to enter; placeholder is not the only label.
- 3.3.2 Labels or Instructions -- required fields and any format rules are stated up front, not just on error.
- 3.3.1 Error Identification -- errors are identified in text (not color alone) and point to the field that needs fixing.
- 3.3.3 Error Suggestion -- when the fix is knowable, the message suggests it.
- 3.3.4 Error Prevention (Legal, Financial, Data) -- important submissions are reversible, checked, or confirmed.
- 1.3.5 Identify Input Purpose -- common fields (name, email, address) use the right `autocomplete`.
- 3.3.7 Redundant Entry (new 2.2) -- information entered earlier is auto-populated or selectable, not re-typed.
- 3.3.8 Accessible Authentication (Minimum) (new 2.2) -- login does not require a cognitive test; allow paste and password managers.

**Automated scan** -- NA

---

## Checkboxes

**Keyboard**

- 2.1.1 Keyboard -- reachable by Tab; toggles with Space.

**Screen reader**

- 4.1.2 Name, Role, Value -- native `<input type="checkbox">` or `role="checkbox"`; checked / unchecked / mixed state is announced; disabled state is conveyed.
- 1.3.1 Info and Relationships -- the label is associated; groups are wrapped in `fieldset`/`legend` (or an accessible group label).

**Visual**

- 1.4.3 Contrast (Minimum) -- label text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- the checkbox box and its checked indicator meet 3:1.
- 2.4.7 Focus Visible -- the checkbox shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- the checkbox (and its hit area) is at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- the checked state is not shown by color alone.

**Zoom & reflow**

- 1.4.4 Resize Text -- label text scales to 200% without clipping or loss.

**Cognitive & content**

- 2.4.6 Headings and Labels -- the label describes the option.

**Form-specific**

- 3.3.2 Labels or Instructions -- the checkbox has a visible, associated label; related instructions are available.
- 3.3.1 Error Identification -- error states are programmatically associated with the control or group.

**Automated scan** -- NA

---

## Radio buttons

**Keyboard**

- 2.1.1 Keyboard -- reachable by Tab; arrow keys move and select within the group; Space selects.

**Screen reader**

- 4.1.2 Name, Role, Value -- native `<input type="radio">` or `role="radio"`; selected state is announced; only one selectable at a time; disabled state conveyed.
- 1.3.1 Info and Relationships -- the group is wrapped in `fieldset`/`legend` (or an accessible group label).

**Visual**

- 1.4.3 Contrast (Minimum) -- label text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- the radio control and its selected indicator meet 3:1.
- 2.4.7 Focus Visible -- the radio shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- the radio (and its hit area) is at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- the selection is not shown by color alone.

**Zoom & reflow**

- 1.4.4 Resize Text -- label text scales to 200% without clipping or loss.

**Cognitive & content**

- 2.4.6 Headings and Labels -- each label describes its option; the legend describes the group.

**Form-specific**

- 3.3.2 Labels or Instructions -- each radio has a visible, associated label.
- 3.3.1 Error Identification -- error states are associated with the group.

**Automated scan** -- NA

---

## Select / dropdown

**Keyboard**

- 2.1.1 Keyboard -- reachable by Tab; arrow keys navigate options; Enter/Space selects.

**Screen reader**

- 4.1.2 Name, Role, Value -- native `<select>` or proper ARIA; the selected option is announced; custom selects expose role, name, value, and state; disabled options are conveyed.
- 1.3.1 Info and Relationships -- the label is associated with the control.

**Visual**

- 1.4.3 Contrast (Minimum) -- label, control, and option text meet 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- the control boundary and dropdown arrow meet 3:1.
- 2.4.7 Focus Visible -- the control shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- the control and options are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- the selection/state is not shown by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the control and its open list reflow without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- label and option text scale to 200% without clipping or loss.

**Cognitive & content**

- 2.4.6 Headings and Labels -- the label describes the control's purpose.

**Form-specific**

- 3.3.2 Labels or Instructions -- has a visible label; required state and any instructions are provided.
- 3.3.1 Error Identification -- error states are associated with the control.
- 3.3.3 Error Suggestion -- when the fix is knowable, the message suggests it.

**Automated scan** -- NA

---

## Custom widgets (date pickers, comboboxes, sliders)

**Keyboard**

- 2.1.1 Keyboard -- fully keyboard operable; behavior matches the equivalent ARIA APG pattern.
- 2.5.7 Dragging Movements (new 2.2) -- anything done by dragging (e.g. a slider thumb) has a single-pointer alternative.

**Screen reader**

- 4.1.2 Name, Role, Value -- role, state, and value are exposed and update as the user interacts; a combobox's active option is indicated.
- 1.3.1 Info and Relationships -- the widget's label is associated with it.
- 4.1.3 Status Messages -- when the widget updates results (e.g. combobox suggestions), the update is announced.

**Visual**

- 1.4.3 Contrast (Minimum) -- the widget's text and values meet 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- handles, tracks, boundaries, and state indicators meet 3:1.
- 2.4.7 Focus Visible -- each focusable part of the widget shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- handles and controls are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- state is not shown by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the widget (e.g. a date picker popup) reflows without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- the widget's text scales to 200% without clipping or loss.

**Form-specific**

- 3.3.2 Labels or Instructions -- when the widget is an input, it has a label and any needed instructions.

**Automated scan · Cognitive & content** -- NA

---

## Drag and drop

**Keyboard**

- 2.1.1 Keyboard -- items can be grabbed, moved, and dropped using the keyboard.
- 2.5.7 Dragging Movements (new 2.2) -- the drag action has a single-pointer (click/tap) alternative.
- 2.5.1 Pointer Gestures -- operation does not require a precise or path-based pointer gesture.

**Screen reader**

- 4.1.2 Name, Role, Value -- draggable items expose an accessible name and role/semantics.
- 4.1.3 Status Messages -- the user gets feedback when an item is grabbed, moved, or dropped.

**Visual**

- 1.4.3 Contrast (Minimum) -- text on draggable items meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- drag handles and drop-target indicators meet 3:1.
- 2.4.7 Focus Visible -- draggable items show a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- draggable items and handles are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- grabbed state / drop target is not shown by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- drag-and-drop stays usable without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- item text scales to 200% without clipping or loss.

**Cognitive & content**

- 1.3.3 Sensory Characteristics -- instructions do not rely on shape/position alone ("drag the square icon").
- 3.3.2 Labels or Instructions -- drag instructions are clear and available.

**Automated scan · Form-specific** -- NA

---

## Accordions

**Keyboard**

- 2.1.1 Keyboard -- the header is reachable and toggles with Enter or Space.

**Screen reader**

- 4.1.2 Name, Role, Value -- the header is a button with `aria-expanded` that updates, and `aria-controls` pointing to the panel; collapsed content is not exposed.
- 1.3.1 Info and Relationships -- the accordion header is marked up as a heading at the correct level.

**Visual**

- 1.4.3 Contrast (Minimum) -- header and panel text meet 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- the header boundary and the expand/collapse icon meet 3:1.
- 2.4.7 Focus Visible -- the header shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- the header control is at least 24x24 CSS px, or spaced.

**Zoom & reflow**

- 1.4.10 Reflow -- header and expanded panel reflow without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- header and panel text scale to 200% without clipping or loss.

**Cognitive & content**

- 2.4.6 Headings and Labels -- the header text describes the section it reveals.

**Automated scan · Form-specific** -- NA

---

## Tabs

**Keyboard**

- 2.1.1 Keyboard -- arrow keys move between tabs (tab pattern); Enter/Space activates; only the active tab is in the tab order.

**Screen reader**

- 4.1.2 Name, Role, Value -- `tablist`/`tab`/`tabpanel` roles; `aria-selected` on the active tab updates; `aria-controls` / `aria-labelledby` link tab and panel.
- 1.3.1 Info and Relationships -- only the active panel is exposed; inactive panel content is not reachable.

**Visual**

- 1.4.3 Contrast (Minimum) -- tab and panel text meet 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- tab boundaries and the selected-tab indicator meet 3:1.
- 2.4.7 Focus Visible -- each tab shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- tabs are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- the selected tab is not shown by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the tab list and panel reflow without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- tab and panel text scale to 200% without clipping or loss.

**Cognitive & content**

- 2.4.6 Headings and Labels -- each tab's name reflects its panel's content.

**Automated scan · Form-specific** -- NA

---

## Modals & dialogs

**Keyboard**

- 2.1.1 Keyboard -- the modal opens and all its controls operate by keyboard; Esc closes it (where appropriate) and a keyboard-reachable Close control exists.
- 2.4.3 Focus Order -- focus moves into the dialog on open and returns to the trigger on close.
- 2.1.2 No Keyboard Trap -- focus stays inside while open but can always leave by closing.

**Screen reader**

- 4.1.2 Name, Role, Value -- uses `dialog`/`alertdialog` (or `<dialog>`) with an accessible name, announced on open.
- 1.3.1 Info and Relationships -- background content is inert/hidden from assistive tech while open.

**Visual**

- 1.4.3 Contrast (Minimum) -- dialog text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- dialog controls, boundaries, and the Close control meet 3:1.
- 2.4.7 Focus Visible -- each control inside the dialog shows a visible focus indicator.
- 2.4.11 Focus Not Obscured (Minimum) (new 2.2) -- the dialog itself does not hide the focused control behind its own chrome or overlay.
- 2.5.8 Target Size (Minimum) (new 2.2) -- dialog controls are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- information inside the dialog is not conveyed by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the dialog reflows without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- dialog text scales to 200% without clipping or loss.

**Automated scan · Cognitive & content · Form-specific** -- NA

---

## Tooltips

**Keyboard**

- 2.1.1 Keyboard -- the tooltip is triggered by keyboard focus, not hover only, and does not trap focus.
- 1.4.13 Content on Hover or Focus -- the tooltip is dismissable (Esc) without moving the pointer, stays visible while hovered, and persists long enough to read.

**Screen reader**

- 1.3.1 Info and Relationships -- the tooltip is associated with its trigger (`aria-describedby`) and its content is available to screen readers when shown.
- 4.1.2 Name, Role, Value -- the tooltip is not announced repeatedly or excessively.

**Visual**

- 1.4.3 Contrast (Minimum) -- tooltip text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- the trigger (often an icon) and the tooltip boundary meet 3:1.
- 2.4.7 Focus Visible -- the trigger shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- the trigger is at least 24x24 CSS px, or spaced.

**Zoom & reflow**

- 1.4.10 Reflow -- the tooltip reflows without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- tooltip text scales to 200% without clipping or loss.

**Automated scan · Cognitive & content · Form-specific** -- NA

---

## Cookie / consent banner

**Keyboard**

- 2.1.1 Keyboard -- accept/reject/preferences controls are all keyboard operable; if it is a modal, focus is managed (moves in on open, returns on close) and contained while open.

**Screen reader**

- 4.1.2 Name, Role, Value -- identified as a region or dialog with an accessible name; each control has an accessible name describing its action.
- 2.5.3 Label in Name -- the visible control text is contained in the accessible name.

**Visual**

- 1.4.3 Contrast (Minimum) -- banner text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- the banner's button boundaries and any icons meet 3:1.
- 2.4.7 Focus Visible -- each banner control shows a visible focus indicator.
- 2.4.11 Focus Not Obscured (Minimum) (new 2.2) -- the banner does not cover the element focused beneath it.
- 2.5.8 Target Size (Minimum) (new 2.2) -- banner controls are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- selected/active choices are not shown by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the banner reflows without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- banner text scales to 200% without clipping or loss.

**Cognitive & content**

- 2.4.6 Headings and Labels -- button text describes the action (e.g. "Accept all", "Reject").

**Automated scan · Form-specific** -- NA

---

## Images & icons

**Screen reader**

- 1.1.1 Non-text Content -- informative images have appropriate `alt`; decorative images use `alt=""` or CSS backgrounds; SVG/icon graphics expose a name and role where needed.

**Visual**

- 1.4.11 Non-text Contrast -- meaningful icons and graphics meet 3:1 against their background.
- 1.4.5 Images of Text -- real text is used instead of images of text (logos excepted).
- 1.4.1 Use of Color -- images do not rely on color alone to convey meaning.

**Zoom & reflow**

- 1.4.10 Reflow -- images scale/reflow at 320 CSS px / 400% zoom without forcing horizontal scroll.

**Cognitive & content**

- 1.1.1 Non-text Content -- the `alt` conveys the same information or purpose as the image, is concise, and avoids "image of" / "picture of".

**Automated scan · Keyboard · Form-specific** -- NA *(image links/buttons are tested on the Links / Buttons rows)*

---

## Graphics & charts

**Screen reader**

- 1.1.1 Non-text Content -- the chart has a text alternative describing its purpose; complex charts have a detailed description or an associated data table.
- 1.3.1 Info and Relationships -- the underlying data is available in a machine-readable form (table or list).

**Keyboard**

- 2.1.1 Keyboard -- interactive charts are keyboard operable, including any hover/tooltip data.

**Visual**

- 1.4.3 Contrast (Minimum) -- chart labels, legends, and axis text meet 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- chart elements (lines, bars, slices, markers) meet 3:1.
- 2.4.7 Focus Visible -- interactive chart controls show a visible focus indicator.
- 1.4.1 Use of Color -- data series/points are distinguishable without relying on color alone (understandable in grayscale).

**Zoom & reflow**

- 1.4.10 Reflow -- the chart stays understandable at 320 CSS px / 400% zoom without forcing horizontal scroll.
- 1.4.4 Resize Text -- chart text scales to 200% without clipping or loss.

**Cognitive & content**

- 1.1.1 Non-text Content -- the text alternative conveys the key insights or conclusions, not just the visual appearance.

**Automated scan · Form-specific** -- NA

---

## Audio-only content

**Keyboard**

- 2.1.1 Keyboard -- player controls (play, pause, stop) are keyboard operable.
- 1.4.2 Audio Control -- audio that plays automatically for more than 3 seconds can be paused or muted.

**Screen reader**

- 4.1.2 Name, Role, Value -- custom player controls expose role, name, and state.

**Visual**

- 1.4.11 Non-text Contrast -- player control icons and boundaries meet 3:1.
- 2.4.7 Focus Visible -- player controls show a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- player controls are at least 24x24 CSS px, or spaced.

**Cognitive & content**

- 1.2.1 Audio-only and Video-only (Prerecorded) -- a transcript conveys all spoken content and relevant non-speech audio, available on the page or via a clearly labeled link.

**Automated scan · Zoom & reflow · Form-specific** -- NA

---

## Video-only content

**Keyboard**

- 2.1.1 Keyboard -- player controls are keyboard operable.
- 2.2.2 Pause, Stop, Hide -- if it auto-plays for more than 5 seconds, it can be paused or stopped.

**Screen reader**

- 4.1.2 Name, Role, Value -- custom player controls expose role, name, and state.

**Visual**

- 1.4.11 Non-text Contrast -- player control icons and boundaries meet 3:1.
- 2.4.7 Focus Visible -- player controls show a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- player controls are at least 24x24 CSS px, or spaced.

**Zoom & reflow**

- 1.4.10 Reflow -- the video and its controls stay usable at 320 CSS px / 400% zoom without forcing horizontal scroll.

**Cognitive & content**

- 1.2.1 Audio-only and Video-only (Prerecorded) -- a text alternative or description conveys the meaningful visual information (actions, scene changes, on-screen text), on the page or via a labeled link.

**Automated scan · Form-specific** -- NA

---

## Multimedia (video with sound)

**Keyboard**

- 2.1.1 Keyboard -- player controls are keyboard operable.
- 1.4.2 Audio Control -- auto-playing audio over 3 seconds can be paused or muted.

**Screen reader**

- 4.1.2 Name, Role, Value -- controls, including a captions toggle, expose role, name, and state.

**Visual**

- 1.4.3 Contrast (Minimum) -- caption text and on-screen player text meet 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- player control icons and boundaries meet 3:1.
- 2.4.7 Focus Visible -- player controls show a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- player controls are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- caption/visual information is not conveyed by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the player and captions stay usable at 320 CSS px / 400% zoom without forcing horizontal scroll.
- 1.4.4 Resize Text -- caption text scales to 200% without clipping or loss.

**Cognitive & content**

- 1.2.2 Captions (Prerecorded) -- synchronized, accurate captions cover all dialogue and relevant non-speech audio.
- 1.2.3 Audio Description or Media Alternative (Prerecorded) -- important visuals are described, or a full text alternative exists.
- 1.2.5 Audio Description (Prerecorded) -- prerecorded video has audio description (that can be turned on where provided as a separate track).

**Automated scan · Form-specific** -- NA

---

## Carousels & sliders

**Keyboard**

- 2.2.2 Pause, Stop, Hide -- auto-rotating content can be paused, stopped, or hidden.
- 2.1.1 Keyboard -- previous/next, pause, and slide-picker controls work with the keyboard.
- 1.4.13 Content on Hover or Focus -- any hover/focus content is dismissable and persistent.

**Screen reader**

- 4.1.2 Name, Role, Value -- controls and current-slide state are exposed; only the active slide is exposed to assistive tech.
- 1.3.1 Info and Relationships -- slides are grouped in a region with an accessible name.

**Visual**

- 1.4.3 Contrast (Minimum) -- slide text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- controls, slide-picker dots, and the active indicator meet 3:1.
- 2.4.7 Focus Visible -- carousel controls show a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- controls and slide-picker dots are at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- the active slide / selected indicator is not shown by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the carousel reflows without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- slide text scales to 200% without clipping or loss.

**Cognitive & content**

- 2.4.6 Headings and Labels -- slide-picker controls describe their position (e.g. "Go to slide 2 of 5").

**Automated scan · Form-specific** -- NA

---

## Alerts, status messages & toasts

**Keyboard**

- 2.1.1 Keyboard -- any dismiss control is keyboard accessible.
- 2.1.2 No Keyboard Trap -- alerts do not trap focus unless implemented as a modal.

**Screen reader**

- 4.1.3 Status Messages -- the message is exposed via an appropriate live region (`role="alert"` or `aria-live`) and announced without moving focus; multiple alerts do not interrupt excessively.
- 4.1.2 Name, Role, Value -- any dismiss control has an accessible name (e.g. "Close alert").

**Visual**

- 1.4.3 Contrast (Minimum) -- alert text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- status icons and the dismiss control meet 3:1.
- 2.4.7 Focus Visible -- the dismiss control shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- the dismiss control is at least 24x24 CSS px, or spaced.
- 1.4.1 Use of Color -- meaning (success/warning/error) is not conveyed by color or icon color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the alert reflows without horizontal scroll at 320 CSS px / 400% zoom.
- 1.4.4 Resize Text -- alert text scales to 200% without clipping or loss.

**Cognitive & content**

- 2.2.1 Timing Adjustable -- the message stays visible long enough to read, or can be manually dismissed.

**Automated scan · Form-specific** -- NA

---

## Progress indicators

**Screen reader**

- 4.1.2 Name, Role, Value -- has an accessible name describing the process and a `progressbar` role; current/min/max values are conveyed; an indeterminate spinner still tells the user processing is happening; the current step in a multi-step process is identified.
- 4.1.3 Status Messages -- changes to the progress value are communicated to assistive tech.

**Visual**

- 1.4.3 Contrast (Minimum) -- any label or percentage text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- the progress bar/track and fill meet 3:1.
- 1.4.1 Use of Color -- progress, completion, or current step is not shown by color alone.

**Zoom & reflow**

- 1.4.10 Reflow -- the indicator stays usable at 320 CSS px / 400% zoom without forcing horizontal scroll.
- 1.4.4 Resize Text -- any indicator text scales to 200% without clipping or loss.

**Automated scan · Keyboard · Cognitive & content · Form-specific** -- NA

---

## Load more / infinite scroll

**Keyboard**

- 2.1.1 Keyboard -- the control is operable by keyboard.
- 2.4.3 Focus Order -- focus is managed so the keyboard user reaches the newly inserted content in a logical order.

**Screen reader**

- 4.1.3 Status Messages -- newly loaded content is announced (e.g. the number of new results) without moving focus unexpectedly.

**Visual**

- 1.4.3 Contrast (Minimum) -- the control's text meets 4.5:1 (3:1 for large text).
- 1.4.11 Non-text Contrast -- the control boundary and any icon meet 3:1.
- 2.4.7 Focus Visible -- the control shows a visible focus indicator.
- 2.5.8 Target Size (Minimum) (new 2.2) -- the control is at least 24x24 CSS px, or spaced.

**Zoom & reflow**

- 1.4.4 Resize Text -- the control's text scales to 200% without clipping or loss.

**Cognitive & content**

- 3.2.2 On Input -- loading more content does not cause an unexpected context change unless the user initiated it.

**Automated scan · Form-specific** -- NA

---

## Animation & motion

**Keyboard**

- 2.4.3 Focus Order -- animation does not move keyboard focus unexpectedly, and focus stays visible during/after it.

**Visual**

- 2.2.2 Pause, Stop, Hide -- moving, blinking, or auto-playing animation lasting more than 5 seconds can be paused, stopped, or hidden, and does not obscure content while active.
- 2.3.1 Three Flashes or Below Threshold -- nothing flashes more than three times per second.
- 1.4.3 Contrast (Minimum) -- text within animated content stays at 4.5:1 (3:1 for large text) while in motion.

**Cognitive & content**

- 1.3.3 Sensory Characteristics -- essential information is not conveyed by motion alone; it is available in another form.

**Automated scan · Screen reader · Zoom & reflow · Form-specific** -- NA

---

## Time limits & sessions

**Screen reader**

- 4.1.3 Status Messages -- a timeout warning is announced to assistive tech in time to act.

**Cognitive & content**

- 2.2.1 Timing Adjustable -- time limits can be turned off, adjusted, or extended, and the user is warned before a session times out.

**Automated scan · Keyboard · Visual · Zoom & reflow · Form-specific** -- NA

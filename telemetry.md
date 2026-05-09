# telemetry.md — exam-deck session log

## Session: Cover page + Part 2 merge + Answer key text sizing

### Goal
Enhance the exam-deck HTML presentation (cover page, answer keys, Part 2 error correction) for visual appeal and functional layout.

---

### Round 1: Cover page refresh
**Request**: Redesign the title slide with gradient background, centered content, accent bar, footer.

**Changes made to `index.html`**:
- Added multi-stop gradient background (`.title-slide` gradient: `#0f172a → #1e3a5f → #2d1b69`)
- Added gradient text title (`.gradient-text`)
- Added `.title-accent` bar (top blue/purple accent strip) — used a real `<div>` instead of `::before` to avoid `position:relative` on `.title-slide`
- Added decorative divider between title and subtitle
- Added `.parts-wrapper` frosted card for the Part 1–7 list
- Added animated arrow on `.click-hint`
- Added `© 2026 Mr. A.` footer (absolutely positioned at bottom)

**Bug fixed**: Blank lower-half of slide.
- **Cause**: `.title-slide { position: relative }` overrode `.slide { position: absolute; inset: 0 }`, breaking the full-height fill.
- **Fix**: Used `<div class="title-accent">` instead of `::before` pseudo-element, so `.title-slide` inherits `position: absolute; inset: 0` from `.slide` without needing `position: relative`.

---

### Round 2: Merge Part 2 passage slides (old slides 8 & 9)
**Request**: Combine the two Part 2 passage slides into a single slide (Q9–Q16).

**Changes**:
- Merged passage text and all 8 error words into one slide (`.slide#q9plus`)
- Added `data-explain` attributes to each `.error-word` with grammar explanations
- Added `.explanation-area` div below passage
- Updated JS click handler to populate explanation on click
- Renumbered subsequent slides; deck went from 23 → 22 slides

---

### Round 3: Answer key table sizing
**Request**: Answer key table was rendering as one column; fix layout.

**Changes**:
- Replaced CSS grid answer key layout with proper HTML `<table>` with `<tr>` and `<td>` elements
- Removed `.answer-grid` in favor of `.answer-table`

**Bug fixed**: Table rendered as a single column.
- **Cause**: Generic rule `.answer-item { display: flex }` (line 92+) overrode `.answer-table .answer-item` for `display`. Since the scoped rule didn't explicitly set `display`, the flex rule from the generic rule applied, breaking table layout.
- **Fix**: Added `display: table-cell` to `.answer-table .answer-item`.

---

### Round 4: Answer key fills available space
**Request**: The table/answer key should fill the remaining space in the slide.

**Changes**:
- Set `.answer-table { width: 100%; flex: 1; margin: 0 }`
- Removed `min-width` cap
- Set individual table cell styling with border, padding, centering

---

### Round 5: Text inside table is too small
**Request**: "the table is now big but the text inside of it is not"

**Attempt 1**: Bumped `--text-fit`-based clamp values.
- Q label: `clamp(0.85rem, 1.3vw, 1.5rem)` → bigger
- Answer letter: `clamp(2.5rem, 5.5vw, 7rem)` → bigger
- Hidden state: `display: block` instead of `inline-block`, bigger padding/min-width
- Cell padding: bumped to `clamp(16px, 1.8vw, 32px)`
- **Result**: User said "nothing has changed"

**Attempt 2 (current)**: Removed `--text-fit` from table font sizes entirely.
- **Root cause**: `fitSlides()` binary-searches `--text-fit` per-slide to prevent overflow. When font sizes using `calc(X * var(--text-fit))` were increased, `fitSlides()` just reduced `--text-fit` proportionally, cancelling out the increase.
- **Fix**: Use plain `clamp()` (no `var(--text-fit)`) for table text:
  - Q label: `clamp(.9rem, 1.4vw, 1.6rem)`
  - Answer letter: `clamp(2.5rem, 6vw, 7rem)`
  - Hidden state: `min-width: 80%` so grey block fills cell width
- **Result**: Pending user confirmation.

---

### Round 6: Added CSS pitfalls to AGENTS.md
**Request**: "add in your agent.md to double check ur implementation"

**Changes**:
- Added "CSS pitfalls to double-check" section covering:
  1. Specificity conflicts — always redeclare ALL layout properties in scoped rules
  2. `fitSlides()` counteraction — `--text-fit` can cancel size increases; use plain `clamp()` where needed
  3. Table vs flex — `<td>` + `display: flex` from generic rule breaks layout

---

## Session: Answer key table conversion + Part 5 redesign + Slide renumbering

### Goal
Convert remaining answer keys to proper tables, redesign Part 5 with inline card pools, fix slide numbering, add toggleable reveal/hide.

---

### Round 1: Convert Part 2/3/4 answer keys to tables
**Request**: "look at slide with answer keys. they need to implement tables properly."

**Changes**:
- Converted Part 2, 3, 4 answer keys from `div.answer-grid` to `<table class="answer-table word-keys">`
- Added `.word-keys` CSS class with smaller font (`clamp(1.2rem, 2.4vw, 2.4rem)`) for word-based answers
- Cleaned up unused `.answer-grid`, generic `.answer-item` flex CSS
- Removed `.answer-grid` from JS `revealAllAnswers` selector

---

### Round 2: Make click-to-reveal reversible
**Request**: "find all click to reveal buttons and make them reversible."

**Changes**:
- Answer items: `classList.toggle('hidden')` + `classList.toggle('revealed')` instead of one-way reveal
- `fillBlank`: Added un-fill branch (`remove 'filled'`, clear textContent)
- `fillShort`: Same toggle pattern

---

### Round 3: Answer key text visible bug on slides 7 & 21
**Bug**: Single-char answer keys (Part 1, Part 5) showed answers before clicking.
- **Cause**: My added `.answer-table .answer-item .q-answer` rule (line 92, 0,3,0 specificity) had same specificity as `.answer-table .q-answer.hidden` (0,3,0) but came later in the stylesheet, so `color: #16a34a` overrode `color: transparent` from the `.hidden` rule.
- **Fix**: Removed redundant `.answer-table .answer-item .q-answer` rule — `.answer-table .q-answer` (line 89, 0,2,0) already covers the non-hidden state.

---

### Round 4: Q33 & Q34 answers not hidden
**Bug**: Questions 33/34 `blank-cell` answers in `word-table` were visible.
- **Cause**: `blank-cell` styling was scoped under `.table-fill` only, but Q33/34 used `<table class="word-table">`.
- **Fix**: Added `.word-table .blank-cell` as parallel selector to all `.table-fill .blank-cell` rules.

---

### Round 5: Reveal All → Hide All toggle
**Request**: "when we have clicked reveal all answers it should turn to hide all answers."

**Changes**:
- `revealAllAnswers` now toggles: checks `btn.textContent` for "Hide All Answers" → hides all; otherwise reveals all
- Button text toggles between "Reveal All Answers" and "Hide All Answers"
- `restartDeck` resets all `.reveal-all-btn` text to "Reveal All Answers"

---

### Round 6: Merge Part 4 passage slides (slides 14 & 15)
**Request**: "slide 14 and 15 should be one slide."

**Changes**:
- Merged Part 4 passage pages 1 & 2 into one slide with combined text
- Removed "Continue reading" instruction and "Page 2" header
- Deck went from 22 → 21 slides (but see Round 9)

---

### Round 7: Part 5 redesign
**Request**: "for part 5 questions and answers they need better design."

**Changes**:
- **Gap slots**: Redesigned from underlined `[35]` to pill-shaped badges (`border-radius: 20px`, dashed blue border, light blue `#eff6ff` background). When filled, solid blue border with `#dbeafe` background.
- **Cards**: Colored circular letter badges (8 unique colors) via inline `style="background:..."` on `.card-label`. Left-border accent matching letter color. Hover lift effect (`translateY(-1px)`).
- **Card pools duplicated on both passage slides**: Instead of a separate cards-pool slide, each passage slide has its own inline card grid. JS updated: `handleCardClick` and `handleGapClick` use `document.querySelectorAll('.sentence-card[data-card="..."]')` to mark/unmark all copies across both pools.
- **Answer key**: Replaced Q→Letter table with full passage text showing correct sentences inline in green highlighted `<span class="ans-gap">` tags, with green-bordered container (`.passage-answers`).
- Removed separate cards-pool slide (old slide 21). Deck went from 21 → 20 slides.

---

### Round 8: Add Thank You slide
**Request**: "add thank you slide as the last slide."

**Changes**:
- Added new title slide with "Thank You" heading, accent bar, divider, subtitle, restart button
- `totalSlides` updated to 21

---

### Round 9: Last two slides blank (recurring bug)
**Bug**: Good Luck and Thank You slides appeared blank.
- **Attempt 1 fix**: Part 4 Answer Key had `data-slide="17"` (same as Part 5 Passage), creating a duplicate index. Renumbered to `data-slide="16"`.
  - **Result**: Still blank.
- **Root cause**: `.title-slide` CSS had `position: relative; width: 100%; height: 100%`, overring `.slide`'s `position: absolute; inset: 0`. Multiple `position: relative` title slides participate in normal flow — they stack vertically, pushing subsequent title slides below the container, clipped by `overflow: hidden`. Only the first title slide (DOM order) was visible.
- **Fix**: Removed `position: relative; width: 100%; height: 100%` from `.title-slide`. Title slides now inherit `position: absolute; inset: 0` from `.slide`, so all title slides overlap at the same position (visibility controlled by `.active` class). `.title-accent` still works because it uses `position: absolute` relative to `.slide-container` (which has `position: relative`).

---

### Key lessons (new)
5. `position: relative` on multiple slides in a stack causes them to participate in normal flow — they push each other out of the viewport. Only use `position: absolute; inset: 0` for stacked/overlapped slides, with visibility controlled by a class toggle.
6. When renumbering `data-slide` attributes after slide removal, verify there are no duplicates or gaps. Use `:not(.title-slide)` for grep filtering to get accurate counts.
7. `selector[classA]` and `selector[classA][classB]` have different specificity. Be precise — a 3-class rule wins over a 2-class-1-pseudo-class rule in newer browsers where `:not()` counts as a pseudo-class, but all class selectors weigh equally.

### Key lessons (updated)
1. `.slide { position: absolute; inset: 0 }` — never override with `position: relative`. Use a real child `<div>` for any accent/pseudo-element needs instead.
2. Generic class rules (fewer selectors) override scoped rules on properties the scoped rule doesn't explicitly set. Always explicitly set ALL relevant properties in scoped rules.
3. `fitSlides()` can counteract font size increases via `--text-fit`. For elements that should not be scaled, omit `var(--text-fit)` from their `clamp()`.
4. `display: flex` on a generic class will break `<td>` table layout unless the scoped rule explicitly sets `display: table-cell`.

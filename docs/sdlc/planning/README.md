# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Lets the user build numbers from digits 0-9 and a decimal point, the operands used in all calculations.

Covers number entry and decimal point input capabilities. Assumption: only plain decimal number entry is supported; scientific/advanced input (powers, roots, exponents) is excluded from this version.

**Related:** US-001, US-002

### EPIC-002 · approved · source: planning:EPIC-002

Performs the four basic arithmetic operations on entered numbers and shows the computed result, including chaining from a result and safe division-by-zero handling.

Covers addition, subtraction, multiplication, division and result display capabilities. Assumption: only the four basic operations plus decimal/clear are in scope; scientific/advanced functions (powers, roots, trig, memory) are excluded.

**Related:** US-003, US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

Lets the user correct mistakes or start over by clearing the current entry or resetting the calculator entirely.

Covers the clear-entry and clear-all capability.

**Related:** US-006, US-007

### EPIC-004 · approved · source: planning:EPIC-004

Provides two equivalent ways to operate the calculator -- an on-screen keypad and the physical keyboard -- within a responsive layout for desktop and mobile.

Covers on-screen keypad, physical keyboard input, and responsive layout capabilities.

**Related:** US-008, US-009, US-010

### EPIC-005 · approved · source: planning:EPIC-005

Establishes the calculator as a free, publicly accessible tool that runs entirely in the browser with no accounts and no saved data, plus an optional in-session history.

Covers open public access, in-browser computation with no data saved, free use with no payments, and the optional in-session (non-persisted) history. Assumptions surfaced: no login or user accounts; no server-side storage; any history is in-session only and not persisted; free to use with no payments; no energy & utilities domain features or related regulatory/data-sensitivity requirements apply.

**Related:** US-011, US-012, US-013
<!-- sdlc:auto:end narrative -->

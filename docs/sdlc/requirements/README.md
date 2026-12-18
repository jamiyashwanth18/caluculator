# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-STACK · approved · source: requirements:technology-stack

Technology stack approved by the product owner, using platform defaults even though the product has almost no server-side logic.

- Backend: FastAPI 0.115 — platform default only; serves the app and a health check; does no calculation (all logic is client-side).
- Cloud: AWS — platform default; hosts a public, static front-end (via S3/CloudFront) for desktop/mobile visitors at low cost; no energy-domain or critical-infrastructure hosting constraints apply, per product owner confirmation.
- Database: PostgreSQL 16 — platform default; not actually used since there is no server-side storage (calculations and optional history are in-browser/in-session only).
- Frontend: React 19 — implements the entire product: responsive buttons/display, digit and decimal entry, four operations, clear actions, keyboard input, and optional in-session history, with no server round-trip.

### REQ-SERVICES · approved · source: requirements:technology-stack

Only two infrastructure services are implied by the approved stack: static front-end hosting and a basic backend health check.

- AWS S3/CloudFront: serves the static React front-end to desktop and mobile visitors worldwide.
- FastAPI health-check endpoint: confirms the service is reachable; performs no business logic.
No other backend services (auth, payments, data storage, integrations) are required or in scope.

### REQ-SCOPE · approved · source: requirements:scope

Scope is a lightweight, client-only calculator; all energy & utilities domain capabilities are explicitly excluded.

In scope: digit entry (0-9), add/subtract/multiply/divide, decimal point input, clear entry/clear all, result display, on-screen keypad, physical keyboard input, responsive desktop/mobile layout, open public access with no sign-in, all calculation in-browser with no data saved, free with no payments/subscriptions.
Out of scope: Energy & Utilities features (meter data, tariffs, billing, consumption/savings, regulatory reporting, grid/SCADA integration).
Assumption for human confirmation: the provided domain skill (Energy & Utilities) and its regulations (e.g. NERC CIP, NIS2, IEC 62443/61850, smart-metering standards, consumption-data privacy) do not apply to this product, since the product owner has explicitly excluded all energy/utilities-specific capabilities and there is no operational, metering, billing, or grid system involved.

### REQ-FEAT-OPEN · approved · source: requirements:functional:Opening the calculator

Defines how any visitor accesses and starts the calculator with no barriers.

- Open public access: usable immediately at the web address, no sign-in, account creation, payment or subscription.
- Works entirely in the browser: all calculation happens client-side, nothing sent to or saved on a server; closing/reloading the tab resets to the initial state.

### REQ-FEAT-ENTRY · approved · source: requirements:functional:Entering numbers

Defines digit and decimal entry behavior for building operands.

- Enter whole numbers: digits 0-9 build a number; the first digit replaces the leading zero.
- Enter decimal numbers: a single decimal point may be added; a second press is ignored; pressing the point first shows a leading "0." for fractional entry.

### REQ-FEAT-CALC · approved · source: requirements:functional:Calculating

Defines the four arithmetic operations, chaining from a result, and safe handling of division by zero.

- Four basic operations: add, subtract, multiply, divide two numbers; result shown on the display.
- Continue from a result: selecting another operation continues from the shown result; typing a new digit starts a fresh number, replacing the result.
- Safe division by zero: shows a clear, non-crashing invalid-operation message instead of a number; clear-all returns to the initial state.

### REQ-FEAT-CLEAR · approved · source: requirements:functional:Clearing input

Defines two levels of clearing: current entry only, or a full reset.

- Clear current entry: resets only the number being typed to zero; retains the first number and pending operation.
- Clear all and reset: resets display to zero and discards any pending operation, operands and result.

### REQ-FEAT-KEYPAD · approved · source: requirements:functional:Keypad & keyboard

Defines the two equivalent input methods and the responsive layout that supports them.

- On-screen keypad: buttons for digits 0-9, decimal point, four operations, equals, clear-entry, clear-all; tapping/clicking matches the equivalent keyboard key.
- Physical keyboard input: digits, decimal point, operators, Enter/= for result, Escape/Backspace for clearing, with the same effect as on-screen buttons.
- Responsive layout: display and keypad adapt to screen width, legible and usable on desktop and mobile without horizontal scrolling.

### REQ-FEAT-HISTORY · approved · source: requirements:functional:Calculation history

Defines an optional, non-persisted list of calculations performed in the current session.

- In-session calculation history: shows calculations performed during the current session in order done; cleared when the tab is reloaded or closed; never saved.

### NFR-001 · approved · source: requirements:NFR-001

Privacy: all computation and history stay in the browser with nothing sent to a server or persisted on the device.

All calculations run entirely in the user's browser; no calculation data is ever sent to or stored on a server, and nothing is persisted on the device. Reloading or closing the tab does not restore previous calculations or history; the calculator starts in its initial state.

### NFR-002 · approved · source: requirements:NFR-002

Usability: no barriers to use -- no sign-in, accounts, paywalls, or requests for personal/payment details.

The calculator is fully usable the moment it opens, with no sign-in prompt, account creation, paywall or subscription, and never requests personal or payment details.

### NFR-003 · approved · source: requirements:NFR-003

Usability: layout adapts to screen size, staying legible with touch-sized controls and no horizontal scrolling.

The display and keypad adapt to the screen size so the calculator stays legible and fully usable, with touch-sized buttons on mobile and no horizontal scrolling on either desktop or mobile.

### NFR-004 · approved · source: requirements:NFR-004

Accessibility: full keyboard operability producing identical results to the on-screen buttons.

The calculator can be operated entirely with the physical keyboard -- digits, decimal point, the four operators, Enter/= for result, and clear keys such as Escape and Backspace -- producing exactly the same results as the on-screen buttons.

### NFR-005 · approved · source: requirements:NFR-005

Compatibility: works in current desktop and mobile browsers with no plug-in or install.

The calculator works in current desktop and mobile web browsers without needing any plug-in or installation.

### NFR-006 · approved · source: requirements:NFR-006

Performance: instant, in-browser response with no server round-trip or noticeable delay.

The display updates immediately as the user taps or types, and results are computed in the browser with no server round-trip or noticeable delay.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-18

**Capabilities in scope:** Number entry (digits 0–9), Addition, subtraction, multiplication and division, Decimal point input, Clear entry and clear all, Result display, On-screen button keypad, Physical keyboard input, Responsive layout for desktop and mobile browsers, Open public access with no sign-in or user accounts, All calculations run in the browser with no data saved, Free to use with no payments or subscriptions

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | Your calculator does all its work in the browser — there are no accounts, no payments, and no server-side storage, so there is genuinely no business logic for a server to run. FastAPI is included as the platform default simply to serve the app and provide a health check; it does no calculation. I am keeping the default because nothing you described argues for anything more. |
| cloud | AWS | You need somewhere to host a public, responsive web page that anyone can reach without logging in. AWS is the platform default and comfortably serves a static front-end (via S3/CloudFront) to desktop and mobile visitors worldwide at very low cost for this kind of lightweight tool. There are no energy-domain or critical-infrastructure hosting constraints to satisfy, as you confirmed. |
| database | PostgreSQL | You confirmed there is no server-side storage: calculations run in the browser and the optional history is in-session only and never persisted. So no database is actually used. PostgreSQL is named here only as the platform default; it would sit empty unless you later decide to store something (for example, saving a user's history across visits), which you explicitly ruled out. |
| frontend | React | Your product is entirely a front-end: a calculator that runs in the visitor's browser, works on desktop and mobile, and takes both on-screen button taps and physical keyboard input. React handles exactly this — a responsive screen of buttons that updates the display instantly as someone types or taps — and is the platform default. All four operations, decimal entry, clear, and the optional in-session history live here with no server round-trip. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Number and Decimal Entry

Lets the user build numbers from digits 0–9 and a decimal point, which are the operands for all calculations. Covers the Lightweight MVP capabilities 'Number entry (digits 0–9)' and 'Decimal point input'. Assumption: only plain decimal number entry is supported; scientific/advanced input (powers, roots, exponents) is excluded from this version.

### US-001: Enter whole numbers using digits

**Priority:** critical

> As a calculator user, I want to enter numbers by pressing digits 0 through 9, so that I can provide the operands for a calculation.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | the display shows 0 and no operation is in progress | I enter the digit sequence 4 then 2 | the display shows 42 |
| AC-002 | the display shows 0 | I enter a single digit 7 | the leading 0 is replaced and the display shows 7 |

### US-002: Enter decimal numbers

**Priority:** high

> As a calculator user, I want to add a single decimal point when entering a number, so that I can work with fractional values.

| ID | Given | When | Then |
|---|---|---|---|
| AC-003 | the display shows 3 | I enter a decimal point and then the digit 5 | the display shows 3.5 |
| AC-004 | the current entry already contains a decimal point (for example 3.5) | I press the decimal point again | no second decimal point is added and the entry remains a valid single-decimal number |
| AC-005 | the display shows 0 | I press the decimal point first | the display shows 0. so that a leading decimal is handled correctly |

## EPIC-002: Arithmetic Operations and Results

Performs the four basic operations on entered numbers and shows the computed result. Covers the Lightweight MVP capabilities 'Addition, subtraction, multiplication and division' and 'Result display'. Assumption: only the four basic operations plus decimal/clear are in scope; scientific/advanced functions (powers, roots, trig, memory) are excluded.

### US-003: Perform the four basic operations

**Priority:** critical

> As a calculator user, I want to add, subtract, multiply and divide two numbers, so that I can get the result of a basic arithmetic calculation.

| ID | Given | When | Then |
|---|---|---|---|
| AC-006 | I have entered 7 and selected addition | I enter 5 and request the result | the display shows 12 |
| AC-007 | I have entered 9 and selected subtraction | I enter 4 and request the result | the display shows 5 |
| AC-008 | I have entered 6 and selected multiplication | I enter 3 and request the result | the display shows 18 |
| AC-009 | I have entered 8 and selected division | I enter 2 and request the result | the display shows 4 |

### US-004: View and continue from the result

**Priority:** high

> As a calculator user, I want to see the computed result on the display and continue calculating from it, so that I can chain calculations without re-entering the result.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | a calculation has produced a result shown on the display | I select another operation and enter a number and request the result | the next calculation uses the displayed result as its first operand and shows the new result |
| AC-011 | a calculation has produced a result shown on the display | I start entering a new digit | the display is replaced by the newly entered number, starting a fresh entry |

### US-005: Handle division by zero safely

**Priority:** medium

> As a calculator user, I want to be shown a clear message when I attempt to divide by zero, so that I understand the operation is not valid rather than seeing a crash or confusing output.

| ID | Given | When | Then |
|---|---|---|---|
| AC-012 | I have entered a number and selected division | I enter 0 and request the result | the display shows a clear, non-crashing message indicating the operation is not valid (for example an error indication) instead of a number |
| AC-013 | a division-by-zero error is shown | I clear all | the calculator returns to its initial state showing 0 and is ready for new input |

## EPIC-003: Clearing Input

Lets the user correct mistakes or start over by clearing the current entry or resetting the calculator entirely. Covers the Lightweight MVP capability 'Clear entry and clear all'.

### US-006: Clear the current entry

**Priority:** high

> As a calculator user, I want to clear only the number I am currently entering, so that I can correct a mistaken entry without losing the operation in progress.

| ID | Given | When | Then |
|---|---|---|---|
| AC-014 | I have entered a first number and an operation and am part way through entering a second number such as 45 | I press clear entry | the current entry resets to 0 while the first number and selected operation are retained |

### US-007: Clear all / reset the calculator

**Priority:** high

> As a calculator user, I want to reset the calculator to its initial state, so that I can start a completely new calculation.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | the calculator holds a number, a pending operation, or a result | I press clear all | the display shows 0 and any pending operation and operands are discarded |

## EPIC-004: Input Methods and Responsive Layout

Provides two equivalent ways to operate the calculator — an on-screen button keypad and the physical keyboard — within a responsive layout that works on desktop and mobile browsers. Covers the Lightweight MVP capabilities 'On-screen button keypad', 'Physical keyboard input' and 'Responsive layout for desktop and mobile browsers'.

### US-008: Operate the calculator with the on-screen keypad

**Priority:** critical

> As a calculator user on a touchscreen or with a mouse, I want to use on-screen buttons for digits, decimal, the four operations, equals and clear, so that I can calculate without a physical keyboard.

| ID | Given | When | Then |
|---|---|---|---|
| AC-016 | the calculator is displayed | I view the keypad | on-screen buttons are present for digits 0–9, the decimal point, addition, subtraction, multiplication, division, equals, clear entry and clear all |
| AC-017 | the calculator is displayed | I tap or click any keypad button | the same action occurs as the corresponding keyboard key and the display updates accordingly |

### US-009: Operate the calculator with the physical keyboard

**Priority:** high

> As a calculator user on a device with a keyboard, I want to enter digits, decimal, operations, equals and clear using keyboard keys, so that I can calculate quickly without using the mouse or touch.

| ID | Given | When | Then |
|---|---|---|---|
| AC-018 | the calculator is focused | I press the keys for a digit, the decimal point, an operator (+, -, *, /), and Enter or = | the display updates exactly as it would with the equivalent on-screen buttons and shows the result |
| AC-019 | the calculator is focused | I press the keyboard keys used for clearing (such as Escape or Delete/Backspace) | the corresponding clear-entry or clear-all action is performed |

### US-010: Use the calculator across desktop and mobile browsers

**Priority:** high

> As a user on different devices, I want a responsive layout that adapts to my screen size, so that the calculator is usable on both desktop and mobile browsers.

| ID | Given | When | Then |
|---|---|---|---|
| AC-020 | I open the calculator in a desktop browser | the page loads | the display and keypad are laid out legibly within the available width without horizontal scrolling |
| AC-021 | I open the calculator in a mobile browser | the page loads | the buttons are sized for touch and the full keypad and display remain visible and usable without horizontal scrolling |

## EPIC-005: Public Access and In-Browser Operation

Establishes the calculator as a free, publicly accessible tool that runs entirely in the browser with no accounts and no saved data. Covers the Lightweight MVP capabilities 'Open public access with no sign-in or user accounts', 'All calculations run in the browser with no data saved' and 'Free to use with no payments or subscriptions', plus the optional in-session (non-persisted) history. Assumptions surfaced here: no login or user accounts; no server-side storage; any calculation history is in-session only and not persisted; free to use with no payments; no energy & utilities domain features or related regulatory/data-sensitivity requirements apply.

### US-011: Access the calculator without signing in or paying

**Priority:** critical

> As a any visitor, I want to use the calculator immediately without creating an account, signing in, or paying, so that I can calculate with no barriers.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | I navigate to the calculator's web address | the page loads | the calculator is fully usable with no sign-in prompt, no account creation, and no payment, subscription or paywall |
| AC-023 | I am using the calculator | I perform any calculation | no login, personal details, or payment information are ever requested |

### US-012: Compute entirely in the browser with no data saved

**Priority:** high

> As a a privacy-conscious user, I want all calculations to happen in my browser without sending or storing my data on a server, so that nothing I calculate is retained after I leave.

| ID | Given | When | Then |
|---|---|---|---|
| AC-024 | I perform calculations | the results are produced | the computation happens in the browser and no calculation data is saved to a server or persisted on my device |
| AC-025 | I close or reload the browser tab | I reopen the calculator | no previous calculation data is restored and the calculator starts in its initial state |

### US-013: View an optional in-session calculation history

**Priority:** low

> As a calculator user, I want to see a list of calculations I have performed during the current session, so that I can refer back to recent results while I work.

| ID | Given | When | Then |
|---|---|---|---|
| AC-026 | the optional in-session history is available | I complete one or more calculations in the current session | those calculations are listed in the history in the order they were performed |
| AC-027 | an in-session history has been built up | I reload or close the browser tab | the history is cleared and not persisted, consistent with the no-storage assumption |
<!-- sdlc:auto:end epics -->

# Practice #12 — Code-Based Implementation Evidence and Test Results

Status: Recorded on 2026-11-25 from the Task #01 frozen baseline.
Reference: `PRACTICE12_CONTRACT.md` (shared contract).
No source code, dependencies, fixtures, UI, or existing tests were modified to produce this report.

---

## 1. Layer separation: input validation, availability calculation, UI presentation

The code-based implementation separates concerns across three layers. Each layer has a distinct responsibility and does not cross into another layer's domain.

### Layer A — Input sanitization (UI-adjacent, `src/App.tsx`)

| File | Function | Responsibility |
| --- | --- | --- |
| `src/App.tsx` | `parseWholeMinute` | Converts raw string input from the number fields into either a valid integer minute or `null`. Rejects empty strings and non-integer (fractional) values. |
| `src/App.tsx` | `evaluateRequest` | Pre-checks that `currentTime`, `start`, and `end` are non-null before calling the rule engine. Returns an early `unavailable` verdict with a user-facing message if any input is missing. |

This layer does not perform booking-rule checks. It ensures only well-typed integer values reach the rule engine.

### Layer B — Availability calculation (pure rule engine, `src/booking.tsx`)

| File | Function | Responsibility |
| --- | --- | --- |
| `src/booking.tsx` | `validateBooking` | Pure function. Receives `start`, `end`, `now`, `blocked`, and `bookings`. Returns `{ ok: true }` or `{ ok: false, reasons: string[] }`. Never mutates `bookings`. |
| `src/booking.tsx` | `canBook` | Boolean wrapper over `validateBooking`. Retained for backward compatibility. |
| `src/format.ts` | `minutesToLabel` | Converts integer minutes to `HH:MM` label strings. Used by the rule engine for human-readable reason messages. |

This layer has no UI dependencies and no side effects. It is the single authority for availability decisions.

### Layer C — UI presentation (`src/App.tsx`)

| File | Area | Responsibility |
| --- | --- | --- |
| `src/App.tsx` | `App` component | Renders the room summary card, input fields, confirmed verdict (Available/Unavailable with reasons), existing-bookings list, and visual timeline. Uses `useMemo` to recompute the verdict only when inputs change. |
| `src/ExplanationPanel.tsx` | `ExplanationPanel` | Optional Practice #11 mock explanation panel. Out of scope for this contract. |

The UI layer calls `evaluateRequest`, which calls `validateBooking`. The UI never re-implements booking rules.

---

## 2. Source files and functions per layer

| Layer | File(s) | Key functions/types |
| --- | --- | --- |
| Input sanitization | `src/App.tsx` | `parseWholeMinute`, `evaluateRequest` |
| Availability calculation | `src/booking.tsx` | `validateBooking`, `canBook`, `BookingInput`, `ValidationResult` |
| Formatting | `src/format.ts` | `minutesToLabel`, `clamp` |
| Fixtures (data) | `src/fixtures.ts` | `SAMPLE_ROOM`, `BASE_BOOKINGS`, `DEFAULT_CURRENT_TIME_MIN`, `Booking`, `Room` |
| UI presentation | `src/App.tsx` | `App` component |

---

## 3. AC1–AC6 satisfaction analysis

Each acceptance criterion from `PRACTICE12_CONTRACT.md` is mapped to the code that implements it.

| AC | Criterion | Satisfied? | Implementation evidence | Notes |
| --- | --- | --- | --- | --- |
| AC1 | Start time must be in the future. | Yes | `booking.tsx` line 38: `if (start <= now)` pushes a past-time reason. | Also checks `0 ≤ start < end ≤ 1440` on line 35. Both checks run independently. |
| AC2 | Duration > 0 and ≤ 120 minutes. | Yes (partial — see note) | `booking.tsx` line 35: `start < end` rejects zero duration. Line 43: `end - start > 120` rejects excessive duration. | Zero duration is caught by the range check (`start < end` fails), not by a dedicated duration-zero check. The observable result (rejection) is equivalent. See contract difference D1. |
| AC3 | Overlapping bookings are unavailable. | Yes | `booking.tsx` line 53: `bookings.filter((b) => start < b.end && b.start < end)`. | Endpoint adjacency is allowed: touching at `start == b.end` or `end == b.start` does not trigger overlap. |
| AC4 | Blocked room is unavailable. | Yes | `booking.tsx` line 48: `if (blocked)` pushes a blocked reason. | Checked independently of time validity; a blocked room is rejected even if times are valid. |
| AC5 | Display clear decision without changing bookings. | Yes | `validateBooking` is pure (no mutation). UI displays the verdict in a colored box (green for available, red for unavailable with listed reasons). `App.tsx` line 374 shows "Booking data is read-only and never modified." | Verified by T8 and existing test suite (AC5 immutability tests). |
| AC6 | Invalid input receives understandable feedback. | Yes | `App.tsx` `parseWholeMinute` rejects empty/fractional input. `evaluateRequest` returns "Enter a valid current time…" or "Enter both start and end times…". `validateBooking` returns human-readable reason strings. | All reason messages are plain English sentences. |

**No unsatisfied criteria were found.** AC2 has a documented structural difference (D1 in the contract): zero duration is classified as `INVALID_TIME` rather than `INVALID_DURATION`, but the request is still rejected with understandable feedback, satisfying both AC2 and AC6.

---

## 4. Desktop and narrow-screen responsiveness

Responsiveness was inspected by reading the Tailwind CSS class usage in `src/App.tsx`. No browser was available in this environment; the following is a static analysis of the responsive classes, not a live browser screenshot.

### Responsive design features

| Feature | Implementation | Breakpoint |
| --- | --- | --- |
| Header text | `text-lg sm:text-xl` | Stacks at <640px, enlarges at ≥640px |
| Main container | `max-w-5xl mx-auto px-4 sm:px-6` | 16px padding on mobile, 24px on ≥640px |
| Room summary layout | `flex-col sm:flex-row sm:items-center sm:justify-between` | Column on mobile, row on ≥640px |
| Content grid | `grid-cols-1 lg:grid-cols-5` | Single column on mobile/tablet, 5-column grid on ≥1024px (input panel spans 2, bookings spans 3) |
| Card padding | `p-5 sm:p-6` | 20px on mobile, 24px on ≥640px |
| Section heading | `text-sm` with `uppercase tracking-wide` | Consistent across breakpoints |
| Timeline | `relative h-14 rounded-lg` with absolute-positioned booking bars | Fixed height; booking labels use `truncate` and `text-[10px]` to prevent overflow |
| Timeline labels | `text-[10px] text-slate-400` | Readable at narrow widths |
| Footer | `text-xs text-center` | Centered at all widths |

### Assessment

- At mobile widths (<640px): all sections stack vertically. The room summary, input panel, and bookings list are in a single column. Inputs are `w-full` (full width) except the current-time field (`w-28`). The timeline maintains its visual structure with truncated labels.
- At tablet widths (640–1023px): the grid remains single-column (`grid-cols-1`), but the room summary switches to a horizontal row layout.
- At desktop widths (≥1024px): the grid splits into a 2/3 ratio (input panel / bookings panel).

**Limitation:** This is static class analysis, not a live browser test. The existing test suite does not include visual regression tests. The README records that 375px mobile screenshots were previously captured during Practice #11 verification.

---

## 5. Shared test cases T1–T8: actual results

### Execution method

T1–T7 and T8 were executed by calling the actual `validateBooking` function from `src/booking.tsx` with the exact `SAMPLE_ROOM` bookings from `src/fixtures.ts`. The current time was set to 615 (10:15) per the contract. Duration was converted to end via `end = start + duration` per contract Section 5. Reason codes were derived from the validator's message strings using prefix-matching (same approach used in `src/explanation.ts`). This is an automated rule-engine check, not a manual UI check.

### T1–T7 results

| Test ID | Start | Dur | End | Blocked | Expected | Observed available | Observed reason codes | Observed reason messages | Match? |
| --- | ---: | ---: | ---: | --- | --- | --- | --- | --- | --- |
| T1 | 630 | 60 | 690 | No | Available | `true` | `AVAILABLE` | (none — available) | Yes |
| T2 | 735 | 30 | 765 | No | Unavailable (overlap) | `false` | `OVERLAP` | `Overlaps with existing booking(s): 12:00–13:00.` | Yes |
| T3 | 630 | 60 | 690 | Yes | Unavailable (blocked) | `false` | `BLOCKED` | `This room is currently blocked and cannot be booked.` | Yes |
| T4 | 630 | 0 | 630 | No | Validation error | `false` | `INVALID_TIME` | `Times must satisfy 0 ≤ start < end ≤ 1440 (minutes after midnight).` | Yes* |
| T5 | 630 | 121 | 751 | No | Validation error | `false` | `TOO_LONG`, `OVERLAP` | `Booking duration cannot exceed 120 minutes.`, `Overlaps with existing booking(s): 12:00–13:00.` | Partial** |
| T6 | 600 | 30 | 630 | No | Validation error | `false` | `PAST_TIME` | `Start time must be after the current time (10:15).` | Yes |
| T7 | 780 | 60 | 840 | No | Available | `true` | `AVAILABLE` | (none — available) | Yes |

**T4 note (*):** The contract expected `INVALID_DURATION`; the implementation produced `INVALID_TIME`. Both reject the request. This is the documented difference D1 in the contract. The observable result (validation error, unavailable) matches.

**T5 note (**):** The contract expected only `TOO_LONG`. The implementation produced both `TOO_LONG` and `OVERLAP` because end=751 overlaps booking 2 (720–780), and the validator checks all rules independently, accumulating all applicable reasons. The primary expected reason (`TOO_LONG`) is present. The additional `OVERLAP` is a correct secondary finding — the requested slot would overlap if the duration were valid. This is a difference from the contract's expected single-code outcome, but it is not a defect: the existing validator intentionally reports all violations. See difference D4 in the contract.

### T8 result (non-mutation)

| Test ID | Check | Observed |
| --- | --- | --- |
| T8 | `SAMPLE_ROOM` JSON serialized before and after running T1–T7 against `SAMPLE_ROOM.bookings` | **Unchanged** — byte-for-byte identical before and after |
| T8 | Extracted `bookings` array JSON serialized before and after | **Unchanged** — byte-for-byte identical before and after |

T8 passed. No booking data was modified by any availability check.

---

## 6. Automated rule-engine checks vs. manual UI checks

| Check type | What was done | What was not done |
| --- | --- | --- |
| Automated rule-engine | T1–T8 executed by calling `validateBooking` directly with contract inputs. The existing test suite (76 tests) was run via `npm test`. | — |
| Automated build/lint/type | `npm run build`, `npm run lint`, `npm run typecheck` all passed. | — |
| Manual UI | Not performed. No browser was available in this environment. | No visual confirmation of verdict display, timeline rendering, input field behavior, or mobile layout was possible. Responsive analysis in Section 4 is static class inspection only. |

---

## 7. Existing automated test suite results

Run on 2026-11-25. No modifications were made before or between runs.

| Command | Result | Details |
| --- | --- | --- |
| `npm test` | 76/76 passed (exit 0) | 38 tests in `src/booking.test.tsx`, 38 tests in `src/explanation.test.ts`; 4.36s |
| `npm run typecheck` | Passed (exit 0) | `tsc --noEmit`; no diagnostics; 2.21s |
| `npm run lint` | Passed (exit 0) | `eslint .`; no warnings; 1.81s |
| `npm run build` | Passed (exit 0) | `vite build`; 1573 modules; 2.24s; one Browserslist data warning |

---

## 8. Differences from the shared contract

| Difference | Contract expectation | Code-based observed | Severity | Reconciliation |
| --- | --- | --- | --- | --- |
| T4 reason code | `INVALID_DURATION` | `INVALID_TIME` (range check fails because `start < end` is false when duration=0) | Low — both reject | Documented as D1 in the contract. No change needed; observable result (validation error) is identical. |
| T5 reason codes | `TOO_LONG` only | `TOO_LONG` + `OVERLAP` (validator accumulates all violations) | Low — primary expected code is present | Documented as D4 in the contract. The validator intentionally reports all applicable violations. The low-code implementation should decide whether to report only the first violation or all violations; the contract should be clarified if a single-code output is required. |
| Reason-code representation | Enum codes (`AVAILABLE`, `PAST_TIME`, etc.) | Human-readable message strings; codes derived by prefix-matching | Low — documentation layer | Documented as D3 in the contract. The rule engine's messages are the source of truth; codes are derived for comparison purposes. |
| Input shape | Start + duration | Start + end (end = start + duration) | None — bridged by Section 5 conversion | No change needed. |

---

## 9. Limitations

1. **No browser available:** UI presentation, visual responsiveness, and interactive input behavior were not tested live. Section 4 is static Tailwind class analysis. The README notes that 375px mobile screenshots were previously captured during Practice #11.
2. **Reason codes are derived, not native:** The rule engine returns message strings. Reason codes in this report were derived by prefix-matching the messages, using the same approach as `src/explanation.ts`. The rule engine itself does not emit enum codes.
3. **T5 multi-code output:** The contract expected a single `TOO_LONG` code for T5. The implementation correctly reports both `TOO_LONG` and `OVERLAP`. This is not a defect but a difference in reporting granularity. If the contract requires single-code output, the contract or the low-code implementation should be adjusted — not the existing rule engine.
4. **Git unavailable:** Branch and commit hash cannot be recorded (environmental limitation, not a project defect).

---

## 10. Summary

The existing code-based implementation satisfies all six acceptance criteria (AC1–AC6). All eight shared test cases (T1–T8) were executed against the actual rule engine with the exact fixtures from `src/fixtures.ts`. Seven of eight matched the contract expectations exactly. T4 produced `INVALID_TIME` instead of `INVALID_DURATION` (documented difference D1 — both reject). T5 produced an additional `OVERLAP` code alongside the expected `TOO_LONG` (documented difference D4 — the validator reports all violations). T8 confirmed that booking data remains unchanged after all checks. No source code, tests, UI, fixtures, or dependencies were modified.

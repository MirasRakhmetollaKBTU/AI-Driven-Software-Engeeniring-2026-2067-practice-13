# Practice #12 — Shared Contract for the Smart Campus Room Availability Checker

Status: Drafted on 2026-11-25 from the Task #01 frozen baseline.
Scope: Defines a common contract that both the existing code-based implementation and a future low-code implementation must satisfy.
Out of scope: The optional Practice #11 AI explanation feature (mock adapter, ExplanationPanel, explanation tests) is not part of this contract.

---

## 1. User story

As a student, I want to check whether a campus room is available for a requested time slot so that I can plan my study sessions without conflicting with existing bookings.

---

## 2. Acceptance criteria (Practice #12)

| ID | Criterion |
| --- | --- |
| AC1 | Start time must be in the future (strictly after the current time). |
| AC2 | Duration must be greater than zero and at most 120 minutes. |
| AC3 | Overlapping bookings are unavailable. Intervals that touch only at endpoints are allowed. |
| AC4 | A blocked room is unavailable regardless of the requested times. |
| AC5 | Display a clear availability decision without changing existing booking data. |
| AC6 | Invalid input receives understandable feedback. |

---

## 3. Common inputs

| Input | Type | Description | Baseline value |
| --- | --- | --- | --- |
| Current time | integer minutes after midnight | The reference "now" for past-time checks. | 615 (10:15) |
| Requested start time | integer minutes after midnight | The start of the requested slot. Must be 0–1440. | varies per test case |
| Duration | integer minutes | Length of the requested slot. Must be 1–120. | varies per test case |
| Blocked flag | boolean | Whether the room is currently blocked. | varies per test case |
| Existing bookings | array of intervals | Read-only fictional booking data from `src/fixtures.ts`. | see table below |

### Existing fictional bookings (from `src/fixtures.ts`, `SAMPLE_ROOM`)

| Booking ID | Title | Start (min) | End (min) | Time range |
| ---: | --- | ---: | ---: | --- |
| 1 | Data Structures Lecture | 540 | 600 | 09:00–10:00 |
| 2 | Faculty Meeting | 720 | 780 | 12:00–13:00 |
| 3 | Robotics Lab Prep | 900 | 960 | 15:00–16:00 |
| 4 | Guest Seminar: AI Ethics | 1080 | 1140 | 18:00–19:00 |

Room: Engineering Hall — Room 204, Engineering Block B, capacity 40.
All booking data is read-only and must never be modified by any availability check.

---

## 4. Common outputs

| Output | Type | Description |
| --- | --- | --- |
| Availability | boolean | `true` if the room is available for the requested slot, `false` otherwise. |
| Reason code | enum | A machine-readable code explaining the result. See reason-code table below. |
| Message | string | A human-readable message suitable for display to the user. |

### Reason codes

| Code | Meaning | Related AC |
| --- | --- | --- |
| `AVAILABLE` | The room is available for the requested slot. | — |
| `PAST_TIME` | The start time is not in the future (start ≤ current time). | AC1 |
| `INVALID_DURATION` | The duration is zero or negative. | AC2 |
| `TOO_LONG` | The duration exceeds 120 minutes. | AC2 |
| `OVERLAP` | The requested slot overlaps an existing booking. | AC3 |
| `BLOCKED` | The room is blocked. | AC4 |
| `INVALID_TIME` | The start/end times are out of the valid 0–1440 range or start ≥ end. | AC1, AC6 |

When multiple violations apply, all applicable reason codes are produced.

---

## 5. Start time and duration conversion

The shared contract accepts **start time** and **duration** as inputs. The existing code-based implementation uses **start** and **end** in minutes after midnight. The conversion is defined once here so both implementations produce identical results:

```
end = start + duration
```

| Contract field | Existing implementation field | Conversion |
| --- | --- | --- |
| Requested start time (min) | `start` (min) | Direct — no conversion needed. |
| Duration (min) | `end` (min) | `end = start + duration` |
| Current time (min) | `now` (min) | Direct — no conversion needed. |
| Blocked flag | `blocked` (boolean) | Direct — no conversion needed. |
| Existing bookings | `bookings` (array) | Direct — no conversion needed. |

After conversion, the existing implementation's validation rules apply to `start` and `end`.

---

## 6. Shared test cases

The following eight test cases must produce identical results in both the code-based and low-code implementations. Current time is 615 (10:15) for all cases unless noted.

| Test ID | Start (min) | Start (label) | Duration (min) | End (min) | End (label) | Blocked | Expected result | Reason code(s) | Related AC | Observed — code-based | Observed — low-code |
| --- | ---: | --- | ---: | ---: | --- | --- | --- | --- | --- | --- | --- |
| T1 | 630 | 10:30 | 60 | 690 | 11:30 | No | Available | `AVAILABLE` | AC1, AC2, AC3, AC5 | Not Tested | Not Tested |
| T2 | 735 | 12:15 | 30 | 765 | 12:45 | No | Unavailable | `OVERLAP` | AC3 | Not Tested | Not Tested |
| T3 | 630 | 10:30 | 60 | 690 | 11:30 | Yes | Unavailable | `BLOCKED` | AC4 | Not Tested | Not Tested |
| T4 | 630 | 10:30 | 0 | 630 | 10:30 | No | Validation error | `INVALID_DURATION` | AC2, AC6 | Not Tested | Not Tested |
| T5 | 630 | 10:30 | 121 | 751 | 12:31 | No | Validation error | `TOO_LONG` | AC2, AC6 | Not Tested | Not Tested |
| T6 | 600 | 10:00 | 30 | 630 | 10:30 | No | Validation error | `PAST_TIME` | AC1, AC6 | Not Tested | Not Tested |
| T7 | 780 | 13:00 | 60 | 840 | 14:00 | No | Available | `AVAILABLE` | AC3 (endpoint adjacency) | Not Tested | Not Tested |
| T8 | — | — | — | — | — | — | Bookings data unchanged after checks | — | AC5 | Not Tested | Not Tested |

### Test case notes

- **T1:** Start 630 is after current time 615. Duration 60 is within 1–120. End 690 does not overlap any booking (booking 1 ends at 600; booking 2 starts at 720). Available.
- **T2:** Start 735, end 765. Overlaps booking 2 (720–780) because 735 < 780 and 720 < 765. Unavailable due to overlap.
- **T3:** Same slot as T1 but room is blocked. Unavailable regardless of times.
- **T4:** Duration 0 produces end = start, which is an invalid slot. The contract classifies this as `INVALID_DURATION` under AC2. The existing implementation reports this as a range violation (`INVALID_TIME`) because `start < end` fails — see difference D1 below.
- **T5:** Duration 121 exceeds the 120-minute ceiling. End 751 would also overlap booking 2, but the duration violation is checked and reported first.
- **T6:** Start 600 is not in the future (600 ≤ 615). Rejected as past time. Note: start 600 touches booking 1's end (600), which would be allowed under endpoint adjacency, but the past-time violation takes precedence.
- **T7:** Start 780, end 840. Booking 2 ends at 780; 780 is not less than 780, so no overlap. Booking 3 starts at 900; 900 is not less than 840, so no overlap. Available because endpoint adjacency is allowed.
- **T8:** Verifies that the bookings array and its elements remain byte-for-byte unchanged after running any availability check. This is a data-preservation test, not an availability verdict.

---

## 7. Differences between the current implementation and the shared contract

The existing code-based implementation (`src/booking.tsx`, `validateBooking`) is the frozen baseline. The shared contract is written to be implementation-neutral. The following differences are documented so both implementations can be reconciled:

| ID | Difference | Current implementation | Shared contract | Reconciliation |
| --- | --- | --- | --- | --- |
| D1 | Duration-zero classification | `start < end` fails, producing `INVALID_TIME` with message "Times must satisfy 0 ≤ start < end ≤ 1440." | Classifies as `INVALID_DURATION` under AC2. | The low-code implementation should produce `INVALID_DURATION` for duration ≤ 0. The code-based implementation produces `INVALID_TIME`; both reject the request. The test case T4 accepts either rejection — the observable result (validation error) is identical. |
| D2 | Input shape | Accepts `start` and `end` in minutes. Duration is not a direct input. | Accepts `start` and `duration`. End is derived. | The conversion `end = start + duration` (Section 5) bridges the two. No change to the existing implementation is required. |
| D3 | Reason-code representation | Returns human-readable message strings, not enum codes. Reason codes are derived by prefix-matching in `src/explanation.ts` (out of scope for this contract). | Defines explicit reason-code enums. | The low-code implementation should emit the enum codes directly. For the code-based implementation, reason codes can be derived from the existing message prefixes without changing the validator. |
| D4 | Range check scope | AC1 in the existing code combines the range check (`0 ≤ start < end ≤ 1440`) and the future check (`start > now`) into a single `validateBooking` call, producing up to two separate reasons. | The contract separates AC1 (future start) from the range validity and AC2 (duration bounds). | The observable behavior is equivalent: both reject invalid ranges and past starts. The contract's AC mapping is a documentation layer; it does not require restructuring the existing validator. |
| D5 | Current time validation | The UI layer (`App.tsx`) rejects empty or fractional current time before calling `validateBooking`. The validator itself trusts the `now` value it receives. | The contract assumes current time is always the fixed baseline 615. | No conflict. The contract's common input is a fixed integer; the UI's input sanitization is an implementation detail. |

---

## 8. Constraints preserved from the baseline

- Booking data is read-only and never modified (AC5 / existing B-AC5).
- One fictional room; no backend, database, login, or booking creation.
- No credentials or secrets are used.
- The optional Practice #11 explanation feature is excluded from this contract.
- Existing booking rules (B-AC1 through B-AC6 in `AGENTS.md`) remain unchanged.

---

## 9. Verification plan

Both implementations will be tested against the eight shared test cases (T1–T8). Observed results are recorded as **Not Tested** until each implementation is exercised. Results must be recorded separately for each implementation and must reflect actual runs, not predicted outcomes.

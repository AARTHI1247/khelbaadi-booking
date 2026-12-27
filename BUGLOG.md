# Bug log

Write one row per bug you fixed. A "bug" is one root cause; one complaint can point to two bugs,
and two complaints can point to the same bug.

| # | Complaint(s) | Symptom (what people saw) | Root cause (file, function, why it was wrong) | Fix | Test that proves it |
| --- | --- | --- | --- | --- | --- |
| 1 | C2 | Vijay Nagar showed no 11 pm slot on Fridays and Saturdays even though the board says open till 12. | `src/slots.js`, `openHours()`: always read `venue.closes` (`23:00`) and ignored `venue.lateClose` (`24:00` on `Fri` and `Sat` in `data/venues.json`). | Check `venue.lateClose?.days.includes(day)` and use `venue.lateClose.closes` when it matches the weekday. | `test/slots.test.js`: "VN-C1 on a Saturday also has the late 23:00 slot" |
| 2 | C3 | A Thursday 5 pm box cricket slot was charged ₹800 (off-peak) instead of ₹1,400 (peak). | `src/pricing.js`, `priceFor()`: used `if (hour > 17)`, which skipped hour `17` (5 pm) and only applied peak pricing from 6 pm (`18`). | Changed the condition to `if (hour >= 17)` so peak pricing starts at 5 pm sharp. | `test/pricing.test.js`: "weekday box cricket: off-peak before 17:00, peak from 17:00" |
| 3 | C5 | Valid Indian mobile numbers typed with `+91` (e.g., `+91 98xxx xxxxx`) were rejected as invalid. | `src/phone.js`, `normalisePhone()`: only stripped spaces (`' '`), causing numbers with `+91`, `91`, leading `0`, hyphens, or parentheses to fail `/^[6-9]\d{9}$/`. | Strip whitespace, hyphens, and parentheses (`[\s\-()]`), then strip leading `+91`, 12-digit `91`, or 11-digit `0` before validating the 10-digit number. | `test/holds.test.js`: "one phone number may hold at most 2 slots at a time, however it is written" |

## The migration I added

Not applicable for the C2, C3, and C5 fixes — no new database migration was added.

## Replay results

- Self-check day 2026-11-28: *(not run yet)*
- Proof day 2026-12-05: *(not run yet)*

## One thing I learned

Even small boundary and input-handling mistakes—like using `>` instead of `>=` for peak pricing, forgetting to check optional config fields like `lateClose`, or only stripping spaces from phone numbers—can break real customer bookings while looking fine at a glance. Fixing one root cause per commit and verifying each change with automated tests makes debugging much easier to track and safer to review.

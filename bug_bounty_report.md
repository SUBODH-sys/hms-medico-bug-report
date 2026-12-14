# Bugs

- **P1 expired medicine — Page:** Dispensing; **Steps:** Twice dispense TEST ExpiredMedA (2020). **Expected:** Block expired stock. **Actual:** Both saved.
- **P1 doctor mismatch — Page:** Medical records; **Steps:** Twice link TEST appointment for CodexQA doctor to CodexInv Doc record. **Expected:** Match doctors. **Actual:** Both saved.
- **P1 quantity ignored — Page:** Billing; **Steps:** Twice invoice TEST: 2×₹50, ₹25, tax ₹10, discount ₹20. **Expected:** ₹125 subtotal, ₹115 total. **Actual:** ₹75 subtotal, ₹65 total.
- **P1 excess discount — Page:** Billing; **Steps:** Twice invoice TEST ₹100, tax ₹10, discount ₹200. **Expected:** Reject/cap. **Actual:** Total −₹90.
- **P2 appointment duration — Page:** Appointments; **Steps:** Twice save TEST visits with reversed/equal times. **Expected:** End after start. **Actual:** Four saved.
- **P2 future birth date — Page:** Patients; **Steps:** Twice add TEST patient born 2998/2999. **Expected:** Reject future date. **Actual:** Both saved.
- **P2 phone validation — Page:** Patients; **Steps:** Twice add TEST phone “letters”/“abc-555.” **Expected:** Validate phone. **Actual:** Both saved.
- **P2 past appointment — Page:** Appointments; **Steps:** Twice book TEST past dates. **Expected:** Reject past date. **Actual:** Both saved Scheduled.
- **P2 duplicate lab code — Page:** Test catalog; **Steps:** Twice add TEST test code TEST-DUP-7001. **Expected:** Unique codes. **Actual:** Both saved.
- **P2 reversed follow-up — Page:** Medical records; **Steps:** Twice set TEST follow-up before visit. **Expected:** Follow-up on/after visit. **Actual:** Both saved.
- **P2 swapped totals — Page:** Overview; **Steps:** Compare cards/lists after reload. **Expected:** Counts match. **Actual:** Cards: 478/479 patients, 1246 team; lists: 1246 patients, 479 team.


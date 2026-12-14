# Prompts

1. ```sql
   Open https://hms-medico-77w5.vercel.app in a real browser. List every page, form and button. Use only dummy data, don't attack or flood the site, don't delete anything, and ask before submitting anything that could affect real records. These rules apply to all later steps.
   ```

2. You may save clearly fake records starting with "TEST", using @example.com emails. Don't edit, deactivate or cancel existing records. Ask before sending any notification. For each suspected bug, note page, steps, expected and actual result.

3. I checked myself both the bugs are valid :
   1. **Dashboard patient and care-team totals appear swapped**
   2. **Appointment form allows an end time earlier than the start time**

   Now,

   Test Add patient and Add team member: empty fields, invalid email and phone, future birth date, negative fee and experience, impossible experience, duplicates. Then check View, Edit, Deactivate and Patient history using only TEST records.

4. Test appointments: past dates, end time before start, zero duration, overlapping bookings. Test medical records: unrealistic vitals, follow-up before visit date, appointment or doctor that doesn't match the patient.

5. Test lab tests, test orders, medications and dispensing: negative price or stock, expired medicine, duplicate test code, quantity zero or above stock. Check stock updates correctly.

6. Test invoices: negative values, discount larger than total, add/remove items, tax and total calculations. Test payments above the balance, repeated payments and cancellation on TEST invoices only.

7. On every list page, test search, filters, Clear, pagination and records per page. Test Overview counts against the lists, Service status, refresh, back button and mobile width.

8. True,
   scheduled visit on overview page says, '1626' and on appointment page also it is '1626'.

   on overview page total patients is '478' and care team is 1246 which needs to be vice-versa.

   Now, check once for any spelling mistake or cosmetic bugs.
   Then,
   Reproduce each suspected bug twice. Remove anything unconfirmed. Rank by severity, keep at most 12, and save report.md in 200-250 words with page, steps, expected and actual. Show the file and word count.

9. Reproduce these twice from a fresh form, using only TEST records:
   1. Future birth date accepted
   2. Letters accepted as phone number
   3. Past appointment date accepted
   4. Expired medicine can be dispensed
   5. Duplicate lab test code accepted
   6. Follow-up date before visit date accepted
   7. Appointment linked to a record with a different doctor

   Add only the confirmed ones to the four bugs in report.md.
   Merge zero-duration with the reversed-time bug.
   Leave out the scheduled-count mismatch.
   Keep 200-250 words total, short lines, and for every bug:
   page, steps, expected, actual. Most severe first.
   Show the full report and word count.

10. Document all the prompts I gave you in a numbered-bulleted list as prompt.md

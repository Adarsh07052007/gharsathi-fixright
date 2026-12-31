# Ghar Sathi Repair Services — Client Questions List
**Project:** FixRight, Release 1.0 (LV/DEL/BRD/2026-212)  
**Prepared for:** Priyanka Jain, Partner, Operations (Ghar Sathi Repair Services)  
**Note:** Each question below is answerable with **Yes**, **No**, or a short fact.

---

## 1. BRD Gaps
1. **R11 (Three emergency questions):** What are the exact three questions used to decide if a call is an emergency?
2. **R4 (Travel time):** How many minutes of travel time buffer should be added between two consecutive jobs for a technician?
3. **R15 (Job status order):** What is the exact agreed sequence of job statuses from booking to completion?
4. **R10 (Renewal reminders):** Should the 30-day renewal list only appear on the office screen, or should it also send an automated alert (e.g., email/SMS)?
5. **R12 (Moving a booked job):** When an emergency forces a booked job to move, how should that customer be notified (SMS, phone call, or in-app)?
6. **R1 (Areas):** Are the 7 service areas fixed, or will the office need to add/edit areas and pincodes in Release 1.0?
7. **R17 (Photos):** Are before-and-after photos required to close a job, or optional?
8. **R16 (Estimate validity):** Does an estimate expire if the customer does not approve it within a set number of hours or days?

## 2. Data Formats
1. **SERVICES — Duplicate S103 (`Motor not working`):** Should `Motor not working` (S103) use a visit fee of **Rs 249** or **Rs 299**?
2. **SERVICES — Blank Warranty:** For `S201` (*Switch or fan repair*) and `S303` (*Pipe change*), should the warranty be **30 days / 1 month** or **0 days (none)**?
3. **SERVICES — Warranty standardization:** Should `"1 month"` and `"30"` all be standardized to **30 days**?
4. **SERVICES — Certification (`S202` *No power*):** Does `S202` (*No power*) require a certified technician (`CERT_NEEDED = Yes`), since Business Rule 5 states all electrical work needs certification?
5. **SERVICES — Category spellings:** Should all category spellings (`plumber`, `Nal`, `electric`, `Bijli`, `Chulha`, `Lakdi`, `Carpentry`) be standardized to four trades: **Plumbing**, **Electrical**, **Gas**, and **Carpentry**?
6. **TECHNICIANS — Blank Off Day:** For technicians with a blank `OFF` day (`T04`, `T05`, `T10`), do they have no weekly off, or is a specific day missing?
7. **TECHNICIANS — Duplicate name (`Ravi B`):** Are `T12` (*Ravi B*) and `T17` (*Ravi B*) two different people with the same name?
8. **TECHNICIANS — Duplicate name (`Salim R`):** Are `T04` (*Salim R*) and `T10` (*Salim R*) two different people with the same name?
9. **TECHNICIANS — Missing certifications:** Should technicians listed with Gas or Electrical skills but blank `CERTIFIED_FOR` (`T12` *Bijli*, `T15` *Gas stove*) be treated as **uncertified**?
10. **TECHNICIANS — Hours format:** Should `9-6`, `9 to 6`, and `9:00-18:00` all be imported as **09:00–18:00** (and `10-7` as **10:00–19:00**)?
11. **JOBS — Legacy slots (`morning`, `evening`, `anytime`):** Should `morning`, `evening`, and `anytime` slots in historical data be mapped to specific 2-hour windows, or kept as-is for reference only?
12. **JOBS — Status mapping:** Should `"Done"` and `"Completed"` both be treated as **Completed**?
13. **JOBS — Unapproved billing:** In historical jobs where `APPROVED` is `No` or blank but `BILLED` is filled (e.g., `J20517`, `J20049`), should those rows be flagged as anomalies in the report?
14. **Members list:** What is the exact date format and column list that will be used in the separate members file (mentioned in the Excel `Note` sheet)?

## 3. Client Rules
1. **Open Point 1 (RM — Due Day 7):** When an emergency comes in, which booked job should be moved first (e.g., lowest priority, latest slot, or farthest away)?
2. **Open Point 2 (HJ — Due Day 7):** Does an emergency visit use up one of a member's four free visits?
3. **Open Point 3 (PJ — Due Day 7):** Can a single family have two addresses on one membership plan?
4. **Open Point 4 (PJ — Before loading):** Should the visit fee for **S302 (`Gas smell check`)** be **Rs 0** for all customers, including non-members?
5. **Half-fee after 4 visits (Rule 3):** If a member's 5th visit is for a service with a Rs 0 fee (like `Gas smell check`), does it stay Rs 0?
6. **Cancellation / No-show (Rule 2):** If a customer cancels before the technician departs, does that count as a used visit or a no-show?
7. **Reopened jobs:** When a job is marked `Reopened` (e.g., "same problem again"), does it count as a new visit or stay free under warranty?
8. **Emergency surcharge:** Is there any extra fee for emergencies outside regular working hours (e.g., after 7 PM)?

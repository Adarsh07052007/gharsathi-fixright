# FixRight Phase 1 | Booking and the Visit

**Team 12 · Ghar Sathi Repair Services · Indore · 1 January 2027**

**Draft for review.** Week 1 runs from 30 December 2026 to 5 January 2027. Release v1.0.0 is due on 30 January 2027.

## Team roles and responsibilities

Please confirm your role and the seven headings in the design outline, or suggest a change. Four students cover five roles. Satyam Sir would handle imports in Week 2 and billing in Week 4.

### Five proposed project roles

| Role | Proposed owner | What the owner will show |
| --- | --- | --- |
| Booking and live board | Tejas Rathore | Build phone booking, the office queue and the technician’s offline day view. |
| Platform and release | Ramnath Shanbhag J Sir | Run the stack, deliver live updates and automate tests and deployment. |
| Imports and tenant access | Satyam Kumar Sir | Load the sheets, report invalid rows and isolate each company’s records. |
| Booking API and dispatch | Adarsh Agrawal Sir | Prevent double bookings, check certificates and prioritize emergencies. |
| Membership and billing | Satyam Kumar Sir | Track free visits, record estimate approval and calculate bills on the server. |

### Week 1 progress

| Owner | Dashboard status | Progress and next step |
| --- | --- | --- |
| Tejas Rathore | In progress | The role table and outline are ready for review. Record team agreement and link the pull request in LogicVeda. |
| Adarsh Agrawal Sir | Done | Priyanka Jain received the numbered questions. Adarsh Sir volunteered as the client contact. Team confirmation is pending. |
| Satyam Kumar Sir | Done | Collected the business requirements document (BRD), data sheets and formats, and confirmed the client name. |
| Ramnath Shanbhag J Sir | In progress | The setup files are in the team repository. A teammate still needs to verify the setup on a second machine. |

**Team repository** · [Adarsh07052007/gharsathi-fixright](https://github.com/Adarsh07052007/gharsathi-fixright)

## Design document outline

A family should be able to book a real opening, get a qualified technician and pay only for approved work. The office serves about 900 members with 18 technicians in Indore.

### 1. Scope and client rules

**Tejas** · Reports of a gas smell, a burst pipe or sparks take priority over routine work. A technician must start within 60 minutes. Track the report, assignment and actual start as separate events.

### 2. Customer, office and technician screens

**Tejas** · Verify the customer’s phone with a one-time password (OTP). Show available slots and booking confirmation. Update the office board without refreshing. Keep the technician’s day available offline and sync changes when the connection returns.

### 3. Client data and access

**Satyam Sir** · A background job imports service fees, durations and warranties, plus technician trades, certificates, areas, hours and weekly days off. Report each row and make repeat imports safe. Requests for another company’s records must return “not found” (404).

### 4. Booking and dispatch

**Adarsh Sir** · Filter slots by trade, area, hours, days off, travel time and existing jobs. The server must reject gas or electrical assignments without the relevant certification.

For every schedule change, start a PostgreSQL `READ COMMITTED` transaction. Use `SELECT ... FOR UPDATE` to lock the technician’s row by company ID and technician ID. If several technicians are involved, lock their rows in ID order.

After acquiring the locks, recheck availability and travel time in a separate query so a waiting request sees any booking that just committed. If the slot is unavailable, roll back and return `409 Conflict`. Otherwise, save the change and commit before confirming it.

### 5. Application and live updates

**Ramnath Sir** · Use React 18 with Vite and a Node.js 22 API, both in TypeScript. Use Prisma with PostgreSQL, Redis and BullMQ for background work, and Socket.IO for live updates. Publish saved changes only to the right company and refresh its board after reconnection.

### 6. Membership, estimates and bills

**Satyam Sir** · Members get four free visits per plan year. Parts remain chargeable. Require the customer to approve the estimate in the system before extra work begins. Calculate the bill on the server and apply the visit allowance only once per eligible visit.

### 7. Tests and release

**Ramnath Sir** · Run tests on every push through GitHub Actions, including the cross-company access test. Check booking conflicts, emergency timing, offline recovery and billing. Deploy to Render and verify each role before tagging v1.0.0.

## Review and release checks

### Acceptance tests for the team demo

| Scenario | Expected result |
| --- | --- |
| Two customers simultaneously request the same technician’s last slot | Verify exactly one saved booking and one confirmation. Return `409 Conflict` to the other customer and prompt them to choose another slot. |
| Gas report arrives behind a loose tap | Show the gas job first. If the clock starts at 10:00, assignment at 10:15 and a start at 11:01 mean work began one minute late. |
| Technician lacks a gas certificate | Reject the assignment on the server. Keep the job visible. |
| Same file loads twice | Show a row report for both runs with no duplicate records. |
| Company A requests a job from B | Return 404. Keep B’s changes off A’s live board. |
| Technician loses the network | Keep the day visible and sync each pending update once. |
| Fourth visit needs ₹250 in parts | Block unapproved extra work. The server bills ₹0 for the visit and ₹250 for approved parts. |

### Client decisions and milestones

Get client approval for the design before building beyond the first working feature.

[Review the existing numbered client questions](https://github.com/Adarsh07052007/gharsathi-fixright/blob/main/docs/client-questions.md) before following up. The team must confirm its single point of contact and notify Priyanka Jain. She replies once a day.

| When | Action |
| --- | --- |
| By 5 January | Confirm the client contact and tell Priyanka Jain. Check the existing list before asking about emergency triage, displaced jobs or membership exceptions. |
| Every Friday | Check in with the client. Record decisions, open questions and any changes to the agreed design. |
| Week 2 | Reply to the change request within two working days. Explain its impact, effort and risks. |
| Day 24 and final week | Record acceptance findings on day 24. Walk the client through the system in the final week. |

### Release checklist for 30 January

- [ ] Tag the source as v1.0.0. Provide the live URL, a test login for each role and the import row report.
- [ ] Include the design document, release note, one-page staff guide, test results and security scan results.
- [ ] Record a narrated demo with timestamps for each acceptance check. Aim for 3 to 5 minutes and stay within the 8-minute release limit.

## Team repository and review process

The [team repository](https://github.com/Adarsh07052007/gharsathi-fixright) contains the [setup files](https://github.com/Adarsh07052007/gharsathi-fixright/tree/main/FixRight) and [client questions](https://github.com/Adarsh07052007/gharsathi-fixright/blob/main/docs/client-questions.md). Use that repository for shared work. The setup README still points to an earlier repository.

### Week 1 approval checklist

- [ ] Tejas creates a branch such as `docs/week-1-design` from `main` using his own GitHub account and adds this document under `docs/`.
- [ ] Open a pull request and ask each member to confirm their role and all seven headings or propose a change. Confirm that Satyam Sir can take both assignments.
- [ ] Record team agreement and any swaps in the pull request. Get a teammate’s review before merging. Never commit directly to `main`.
- [ ] Link the pull request or commit in LogicVeda, check the agreed document is accessible in the team repository, then mark the task done and send the weekly mentor update by 5 January.

### Setup check on a second machine

- [ ] Correct the clone instructions in `FixRight/README.md`. From the repository root, the current setup directory is `FixRight/`.
- [ ] Supply a placeholder-only `FixRight/.env.example` for `POSTGRES_PASSWORD` and `REDIS_PASSWORD`. Ignore local `.env` files. Keep client records and real credentials out of Git.
- [ ] Clone the team repository on another machine. Create a local `.env` from the example, set local values and follow the corrected README.
- [ ] Check PostgreSQL 16 on host port `5433`, Redis 7 on `6380` and Node.js 22 on `3000`. Verify database and Redis connectivity separately from the basic HTTP response. Record the commit and results.

Ramnath Sir reported local success. The starter server provides a basic response. The full booking API, Prisma, BullMQ and Socket.IO remain planned work.

### Client decisions to verify

Use the BRD, the data workbook, the format guide and Priyanka Jain’s replies to resolve the following before implementing the affected rules.

1. Confirm the emergency screening questions, the clock start and stop events, and which booking moves when a technician is needed urgently.
2. Confirm the travel buffer, job states, off-day handling and certification gaps. Keep uncertified technicians off gas and electrical jobs.
3. Resolve duplicate fees, blank warranties, historical job anomalies and the membership file format before relying on imported data.
4. Confirm when a plan year resets, how emergency visits and cancellations affect the allowance, and how to charge after the fourth visit. Keep warranty revisits separate until clarified.

## Delivery calendar

| Dates | Checkpoint |
| --- | --- |
| 30 Dec 2026 to 5 Jan 2027 | Agree on ownership and design headings, verify setup, attach evidence and send the mentor update. |
| 6 to 12 Jan | Review the design with the client, test the import twice and verify tenant separation. Respond to the change request. |
| 13 to 19 Jan | Connect booking, dispatch and the live board. Demonstrate a slot conflict and an emergency. |
| 20 to 30 Jan | Finish estimates and billing, address acceptance findings, test the release and walk the client through it. |

### Individual submissions

Submissions open 25 January and are due 30 January 2027. Each person submits five links from their own account. Check every link in a private window without signing in.

1. Public team repository with the project description, setup instructions and each member’s own commits.
2. Working live deployment matching the source, with dedicated demo access for each role.
3. A narrated 3 to 5 minute walkthrough with timestamps for each acceptance check.
4. A 1 to 2 minute on-camera feedback video in your own words.
5. A project report with your name, team and project title on the first page, plus an overview, technology stack, screenshots, architecture, personal contribution and conclusion.

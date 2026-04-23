Welcome to the specs wiki!

# Feature Spec · `<Zero Waste Thimphu Portal>` · v<0.1>

> Focus: Status: READY FOR IMPLEMENTATION

Target: Full-stack deployment (mobile-responsive web).

Context: Thimphu Thromde Environment Section Digital Transformation.

---

## § 01 · General Background

| Field | Value |
|---|---|
| **Title** | `<Zero Waste Bhutan · Resident & Official Portal · vN>` |
| **Status** | Draft|
| **Version** | `0.1` |
| **Author(s)** | `<Deki Pelden>` |
| **Reviewers** | Dev Lead, Thromde Sanitary Inspector, Design Lead |
| **Last updated** | `2026-04-21` |
| **Ticket / epic** | `<ZWB-EPIC-01>` |

## § 02 · TL;DR

A dual-access portal (Resident/Official) synchronizes waste collection in Thimphu. Residents receive real-time proximity alerts for waste trucks based on their zone (e.g., Babena, Motithang), while officials manage illegal dumping logs, fleet tracking, and regulatory updates.

## § 03 · Problem Statement

Residents currently rely on vague schedules or the sound of a "musical horn" to know when to bring their waste out.

- **User segment:** `<20,000+ residents and Thromde Environment Officers>`
- **Pain:** `<Users wait 30+ mins on curbs; officials lack a centralized digital log for penalties>`
- **Scale:** `<~20,000+ households in Thimphu alone.>`
- **Evidence:** `<Increasing Nu. 500 fines for littering and non-segregation in the Thromde database>`
- **Why now:** `<Bhutan’s Zero Waste Hour initiative requires digital support to reach the "Zero Waste by 2030" goal>`

## § 04 · Goals & Non-goals

### Goals (measurable)
- `<99% Notification Delivery: Alerts sent when truck is < 500m>`
- `<Users receive a "2-minute away" notification with 99% reliability>`
- `<Reduce "missed collection" support tickets by 30% in the first quarter>`
- `<Fleet Transparency: 100% of municipal trucks visible to Officials>`

### Non-goals (explicit)
- Not: `<Offline Payments: Fine payments must currently be handled via external mBoB/ePay links (v1)>`
- Not: `<Public Shaming: Dumping logs are for Official eyes only; not a public "wall of shame.">`


## § 05 · Users & Personas

### Primary — `<Pema (Resident)>`
- `<Thimphu · 32 · Lambroz Residency, Babena lives in an apartment on the 4th floor · Business>`
- `<Wants to know High-precision map data. She won't descend 4 flights of stairs until the truck is confirmed 2 minutes away>`

### Secondary — `<Tshewang (Official)>`
- `<Thinmphu Thromde . 45. Sanitary Inspector>`
- `<Data entry tools to log illegal dumping and update the "Waste Management Act" PDF links>`

### Edge — `<Dorji (Low-Bandwidth User)>`
- `<3G connection in peripheral Thimphu zones, older Android phone>`
- `<Needs the app to work on 3G/EDGE speeds and have an SMS alert fallback>`

## § 06 · Functional Requirements

- FR-01: Role-Based Auth — As a user, I want to select "Resident" or "Official" at login so I see the relevant tools.
- FR-02: Live GPS Map — As a resident, I want to see the truck icon move (simulated or real) so I can gauge arrival time.
- FR-03: Regulatory Library — As a user, I want a sidebar containing the "Waste Management Act 2009" for legal reference.
- FR-04: Admin Fleet Management — As an official, I want a table view of all active trucks (T-001, T-005) and their current drivers.
- FR-05: Penalty Logging — As an official, I want to issue penalties (Nu. 500) for non-segregation directly in the portal.<Proximity Alert — As a user, I want a push notification when the truck is within 500 meters so I can prepare to go outside>`.


## § 07 · Acceptance Criteria

AC-01 · Map Icon Movement (simTruck Logic)
- Given a resident is logged into the resident-page.
- When the internal 1000ms interval triggers.
- Then the truck-res element must update its CSS left and top properties to simulate progress through Thimphu streets.

AC-02 · Proximity Alert Trigger
- Given the truck's coordinates are within the "approaching" threshold.
- When the truck is less than 2 minutes away.
- Then the approaching-popup div must change from display: none to display: flex with a 0.5s animation.

AC-03 · Admin Panel Switching
- Given an official is in the admin-main section.
- When a user clicks the "Illegal Dumping Logs" pill.
- Then the panel fleet must hide, and panel dumping must display the penalty table.

## § 08 · Non-Functional Requirements


| Category | Requirement |
|---|---|
| **Performance** | `<Map latency < 500ms; truck position updates every 10s>` |
| **Security** | `<User home locations must be encrypted; no public mapping of individual user houses and Official CID numbers must be validated against the Thromde HR database>` |
| **Reliability** | `<99.9% uptime for the notification server>` |
| **Accessibility** | `<WCAG 2.1 Level AA Compliance. Must support screen readers (VoiceOver/TalkBack). Target size: All buttons must be at least 44x44 points. Bilingual Support: 100% of UI strings must be available in both Dzongkha and English, with a toggle accessible from the home screen>` |
| **Scalability** | `<Horizontal Auto-scaling. System must support a "Morning Spike" of 5,000 concurrent GPS pings per minute between 08:00 and 10:00 (Thimphu peak hours) with < 1% error rate. Database must be indexed to handle up to 500,000 collection logs without query degradation>` |
| **Compatibility** | `<support Android 8+ and iOS 13+ (common in Bhutan)>` |

## § 09 · UX & UI

- Entry point: login page featuring glass styling and Thromde branding.
- Primary Dashboard: a resident page with a 320px sidebar and a responsive map-view.
- Official Interface: admin-nav-pills for quick context switching between Fleet, Dumping, and Users.
- States:
- Empty: "No active trucks in your zone" message.
- Offline: Persistent banner: "Connection lost. Showing last known truck location."

## § 10 · Data Model

interface User {
  name: string;
  cid: string (11 digits);
  role: "resident" | "official";
  area?: "Babena" | "Babesa" | "Motithang" | "CFM";
}

interface Truck {
  id: string; // e.g., T-001
  driver: string;
  wasteType: "Dry" | "Wet";
  status: "Collecting" | "En route" | "Full";
  coords: { lat: number; lng: number; };
}

interface PenaltyLog {
  reporterId: string;
  location: string;
  issue: "Littering" | "Non-Segregation";
  amount: 500; // Fixed Nu. value
  status: "Pending" | "Paid";
}

- **Volume:** `<~10 trucks updating every 10 seconds>`
- **Limits:** `<max per user · enforced at app/db layer>`
- **Migration:** `<Data older than 24 hours is archived to cold storage>`

## § 11 · Dependencies, Risks, Open Questions

### Dependencies
- `<GPS hardware installed on Thromde waste trucks>`
- `<Google Maps API or OpenStreetMap integration>`


### Risks
- `<GPS Drift: High-rise buildings in Thimphu might cause GPS inaccuracy. (Mitigation: Use "Snap to Road" algorithms)>`

### Open Questions
- `<API Access: Can we get a direct stream from Thromde's current GPS provider?>`
- `<Alert Sound: Should the app notification mimic the actual physical truck's musical horn?>`
-`<Zone Accuracy: How do we handle narrow Thimphu alleys where trucks can't physically enter?>`

## § 12 · Out of Scope (v1)

- In-app payment processing (Nu. transfers).
- Public community leaderboards for "Greenest Neighborhood."
- Citizen-to-driver direct chat.

---

## Changelog

- `v0.1` · Initial UI Logic & Map Simulation · 2026-04-21`
- `v0.5` · Added Official Dashboard & Penalty Log Specs · 2026-04-22`
- `v1.0` · Finalized NFRs, Data Models, and Acceptance Criteria · 2026-04-22`

---

## Spec Author's Pre-Review Checklist

- [x] Metadata block complete (title, status, version, author, reviewers, date, ticket)
- [X] TL;DR is 2–3 sentences and stands alone
- [X] Problem names whose pain · how big · with evidence (not the solution)
- [X] Goals are measurable; non-goals are explicit
- [X] 2–4 named personas with concrete details
- [X] Functional requirements numbered (FR-01, FR-02…)
- [X] Acceptance criteria in Given/When/Then; ≥1 edge per FR
- [X] NFRs named in numbers, not adjectives
- [X] UX/UI names every state (incl. error, loading, offline)
- [X] Data model sketched — entities, fields, volumes, constraints
- [X] Dependencies, risks, open questions each listed separately
- [X] Out of scope is explicit and specific
- [X] A mid-level engineer could start coding after reading this
- [X] Reads end-to-end in < 20 minutes
- [X] No adjectives a QA can't test ("fast", "intuitive", "user-friendly")
- [] Changelog present


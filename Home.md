Welcome to the specs wiki!

# Feature Spec · `<Waste Tracker & Alerts>` · v<0.1>

> **Template** · Feature-level, sprint-sized. Focus: Real-time Thromde waste truck tracking. Target length: 2–5 pages. A mid-level engineer should be able to read this end-to-end in under 20 minutes and start coding.
> **How to use:** fill in every section. If a section genuinely doesn't apply, write "N/A — <reason>" rather than deleting it.

---

## § 01 · General Background

| Field | Value |
|---|---|
| **Title** | `<Waste Tracker · Zero Waste Bhutan · vN>` |
| **Status** | Draft|
| **Version** | `0.1` |
| **Author(s)** | `<Deki Pelden>` |
| **Reviewers** | Product lead · QA lead · Design lead · Thromde Technical Rep |
| **Last updated** | `2026-04-21` |
| **Ticket / epic** | `<ZWB-001 (Core Tracking)>` |

## § 02 · TL;DR

We are building a real-time GPS tracking and notification system for municipal waste trucks in Bhutan. This allows residents to see exactly when the "dry" or "wet" waste truck is approaching their neighborhood. We aim to reduce missed pickups by 40% and eliminate street-side littering caused by early bag placement.

## § 03 · Problem Statement

Residents currently rely on vague schedules or the sound of a "musical horn" to know when to bring their waste out.

- **User segment:** `<Urban residents (e.g., Thimphu, Phuntsholing)>`
- **Pain:** `<Users miss the truck because they can't hear the horn from inside, leading to waste sitting in homes or dumped illegally on streets>`
- **Scale:** `<~20,000+ households in Thimphu alone.>`
- **Evidence:** `<Citizen feedback in social media groups; Thromde reports on illegal dumping sites increasing on non-collection days>`
- **Why now:** `<Bhutan’s Zero Waste Hour initiative requires digital support to reach the "Zero Waste by 2030" goal>`

> ⚠️ **Don't describe the solution here.** "Users need favourites" is wrong. "Users re-type account numbers 36×/year" is right.

## § 04 · Goals & Non-goals

### Goals (measurable)
- `<90% accuracy in truck location vs. app display>`
- `<Users receive a "10-minute away" notification with 99% reliability>`
- `<Reduce "missed collection" support tickets by 30% in the first quarter>`

### Non-goals (explicit)
- Not: `<Paying waste management bills through the app (v2)>`
- Not: `<Tracking private industrial waste disposal>`
- Not: `<In-app reporting of illegal dumping (separate feature)>`

## § 05 · Users & Personas

Name **2–4 concrete personas**. Real details — location, age, context, constraints.

### Primary — `<Pema>`
- `<Thimphu · 32 · Lambroz Residency, Babena lives in an apartment on the 4th floor · Business>`
- `<Wants to know the exact time to run down with her waste. Frustrated by waiting 30 minutes on the curb in the rain>`

### Secondary — `<Tshewang>`
- `<Paro . 67. Taju, Retired Army>`
- `<Needs loud, clear audio alerts and a simple "The truck is here" visual>`

### Edge — `<Dorji>`
- `<Remote suburb, older Android phone>`
- `<Needs the app to work on 3G/EDGE speeds and have an SMS alert fallback>`

## § 06 · Functional Requirements

Numbered list. Each is one user-visible behaviour. Format: "As a X, I want Y, so that Z".

- **FR-01** · `<Real-time Map>` — As a `<user>`, I want to `<I want to see the live GPS location of the waste truck on a map>`, so that `<I know its progress>`.
- **FR-02** · `<Waste Category Toggle — As a user, I want to filter between "Wet" and "Dry" waste trucks so I bring out the correct bags>`.
- **FR-03** · `<Proximity Alert — As a user, I want a push notification when the truck is within 500 meters, so I can prepare to go outside>`.

> If a single FR needs more than a sentence, split it into two.

## § 07 · Acceptance Criteria

Every FR gets 1–3 AC in **Given / When / Then** form. At least one edge case per FR.

### AC-01 · `<Map Visibility>`
- **Given** `<a user has granted location permissions>`
- **When** `<the app is opened during scheduled hours (8 AM - 5 PM)>`
- **Then** `<the map shows a truck icon representing the actual GPS coordinate within a 15-meter margin of error>`

### AC-02 · `<Notification Trigger>`
- **Given** `<the app is in the background>`
- **When** `<the truck enters a 500m radius of the user's saved "Home" location>`
- **Then** `<a high-priority notification is sent saying "Dry Waste Truck is 10 mins away>`

### AC-03 · `<Disposal Confirmation>`
- **Given** `<the waste truck has entered and then exited the 500m radius of the user's "Home" location>`
- **When** `<the user receives the "Did you catch the truck?" push notification and selects "Yes, disposed>`
- **Then** `<the user's daily "Waste Point" count increments by 1, and the status is logged in the CollectionLogs table with a timestamp>`

> Each Then must be **specific, observable, testable**. No adjectives ("fast", "easy", "clear") that a QA can't pass or fail.

## § 08 · Non-Functional Requirements

Only NFRs that apply to **this feature**. Use numbers, not adjectives.

| Category | Requirement |
|---|---|
| **Performance** | `<Map latency < 500ms; truck position updates every 10s>` |
| **Security** | `<User home locations must be encrypted; no public mapping of individual user houses>` |
| **Reliability** | `<99.9% uptime for the notification server>` |
| **Accessibility** | `<WCAG 2.1 Level AA Compliance. Must support screen readers (VoiceOver/TalkBack). Target size: All buttons must be at least 44x44 points. Bilingual Support: 100% of UI strings must be available in both Dzongkha and English, with a toggle accessible from the home screen>` |
| **Scalability** | `<Horizontal Auto-scaling. System must support a "Morning Spike" of 5,000 concurrent GPS pings per minute between 08:00 and 10:00 (Thimphu peak hours) with < 1% error rate. Database must be indexed to handle up to 500,000 collection logs without query degradation>` |
| **Compatibility** | `<upport Android 8+ and iOS 13+ (common in Bhutan)>` |

> ⚠️ **The sin here is silence.** If you don't name an NFR, it doesn't exist as a requirement.

## § 09 · UX & UI

- **Entry point:** `<App Home Screen (Dashboard)>`
- **Primary screen:** `<Interactive Map with "Truck Pulse" animation>`
- **Secondary flows:** `<Loading (fetching GPS), No Truck Active (out of hours), Offline (No internet)>`
- **States to cover:** empty · populated · loading · error · offline · disabled
- **Design file:** `<[Link to Figma: Bhutan-Zero-Waste-V1]>`

> Every state you forget becomes a bug in QA.

## § 10 · Data Model

Sketch new or changed entities. Field name · type · constraints · relationships.

```
TruckLocation {
  truckId:    uuid (pk)
  wasteType:  string ("wet" | "dry")
  currentLat: decimal
  currentLon: decimal
  lastUpdated: timestamp
}
```

- **Volume:** `<~10 trucks updating every 10 seconds>`
- **Limits:** `<max per user · enforced at app/db layer>`
- **Migration:** `<Data older than 24 hours is archived to cold storage>`

## § 11 · Dependencies, Risks, Open Questions

### Dependencies
- `<GPS hardware installed on Thromde waste trucks>`
- `<Google Maps API or OpenStreetMap integration>`


### Risks
- `<what could go wrong · likelihood · mitigation>`

### Open Questions
- `<GPS Drift: High-rise buildings in Thimphu might cause GPS inaccuracy. (Mitigation: Use "Snap to Road" algorithms)>`

## § 12 · Out of Scope (v1)

Explicit "we are NOT doing this" list. Each line potentially prevents a week of rework.

- `<Complaint filing system>`
- `<Rewards/Gamification for zero waste>`
- `<Composting tutorials>`


---

## Changelog

- `v0.1` · initial draft · `<author>` · `YYYY-MM-DD`
- `v0.5` · added NFRs, refined AC · `<author>` · `YYYY-MM-DD`
- `v1.0` · approved · `YYYY-MM-DD`

---

## Spec Author's Pre-Review Checklist

Tick before marking **Ready for Review**:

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


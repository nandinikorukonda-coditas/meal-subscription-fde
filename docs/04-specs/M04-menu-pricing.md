# Module Spec: M04 Menu and Pricing

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4).
Depends on: M03, M02, M01 (module-breakdown 1.1). M04 **receives** availability pushed by M05 and the rating summary pushed by M14 and **never calls them** (DEC-050 rule 3). M04 uses M01 `ConfigService`, `CalendarService`, `AuditService`, `Clock`, `EventPublisher`, `Idempotency`, `Jobs`, `FileStorage`, `Translations` and the auth ports exactly as named in the M01 spec section 7.1.
Roles: Cook (menu, dishes, own price), Customer (discover, filter, view), Ops (on behalf of a Cook, overrides, rules), Finance (no write). Callers (read): M05 (`GetMenu`), M06 (`GetPrice`, `GetMenu`), M11 (`SearchCooks`, `GetPrice`, `GetMenu`, `CheckMenuCompatibility`); pushes received from M05 and M14 only (7.1.2).
Sources: [CALL] 00:00:44, 00:01:29, 00:01:51, 00:02:27, 00:03:53, [REF] 6, 9.1, [BKL] C-02, C-03, S-02, S-03. Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M04), 4 (O7, O8), 4.1, 5, 6; `architecture.md` (P5, 8.3, 10); M01, M02, M03 specs.

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as shown in section 3.1 |
| **Proposed (M04-Pn)** | A design choice made in this spec that no source or decision states. **Not a decision.** It becomes one only when the FDE approves this spec. Listed in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is configurable or provisional |

### 0.3 What this spec does not contain
No code, no table definitions, no API contracts, no screen layouts, no provider or product names.

### 0.4 Terms
Glossary terms are used as defined. Terms added for this spec (Proposed glossary additions, section 12): **Dish** (one item the Cook can serve, with name, description, photo and tags), **Menu day** (the one fixed meal a Cook serves on one business date, made of one or more Dishes served together), **Price version** (one per-meal price with the business date from which it applies; never edited), **Listable** (a Cook who may appear in discovery, 4.6.2), **Menu lock** (the moment after which a published Menu day cannot be edited by the Cook).

## 1. Purpose and responsibility

M04 is what a Cook offers and for how much, and how Customers find it. It does five things:

1. **Menu authoring** ([BKL] C-02, FR-11): Dishes with photo, description, diet and allergen tags; one fixed Menu day per working day (DEC-011); weekly authoring; copy last week; publication; menu lock.
2. **Pricing** ([BKL] C-03, FR-13, BR-07, BR-08): a per-meal price set by the Cook, versioned and effective-dated, with **future-periods-only** effect (DEC-012) made structural rather than a convention.
3. **Discovery** ([BKL] S-02, FR-01): list nearby Cooks with diet filters and ratings, ordered by a configurable ordering that **only orders** the list (DEC-009, BR-14).
4. **Cook detail view** ([BKL] S-03): weekly menu, allergens, price, availability summary, rating summary.
5. **Read interfaces** for M05, M06 and M11: the menu and price **on a date**, with version IDs, and a compatibility check.

**In scope:** everything above, including the Cook-side menu and price screens and the Customer-side discovery and detail screens (hosted in the cook app shell of M03 and the customer app shell of M02).

**Not here:**
- Choosing between dishes on a day (out of scope, DEC-011); other meals than lunch (BR-17, DEC-014).
- Capacity and the authoritative availability check (M05; the atomic reservation at subscribe time is the only authority, architecture P1). M04 shows an indicative summary only.
- Rating calculation, ranking score, trial and referral (M14). M04 stores and displays what M14 pushes, including M14's `isNew` flag (M14-P18, rule `rating.new_cook_days`); M04 computes no "new cook" itself (M04-P14).
- The diet and allergen **vocabulary** and the customer's preferences (M02). The Cook's kitchen profile (M03).
- Snapshotting the price into a subscription (M06, ownership rule O7), money (M09), commission (M09).
- Tax treatment of the price (G-17).

## 2. Requirements covered

| ID | Requirement | Source | Status | How M04 covers it |
|---|---|---|---|---|
| FR-01 | Customer discovers cooks nearby with diet filters and ratings | CALL 00:00:44; BKL S-02 | Confirmed-Client (need) | Section 4.6, 4.7 |
| FR-06 (tags) | Dietary preferences; dish diet and allergen tags | CALL 00:01:29 | Confirmed-Client | Section 4.2 (tags), 4.6.4 (filters); preferences are M02's |
| FR-11 | Cook publishes weekly menu (fixed meal per day) | CALL 00:01:51 | Confirmed-Client | Sections 4.1 to 4.4 |
| FR-13 | Cook sets own per-meal prices | CALL 00:02:27 | Confirmed-Client | Section 4.5 |
| BR-07 | Dabba does not control cook prices | CALL 00:02:27 | Confirmed-Client | 4.5.9: no cap, no floor, no approval |
| BR-08 | Price changes affect future periods only | BKL C-03 | User-Decision | Section 4.5 (structural, M04-P2) |
| BR-14 | Good cooks more orders, new cooks get a chance | CALL 00:03:53 | Confirmed-Client | Ordering mechanism 4.6.6; inputs from M14 |
| BR-17 | Lunch only | | User-Decision | One Menu day per date; no meal-type field |
| NFR-06 | Simple, mobile-first, low-data | BKL C-01; A-05 | Assumption | Cook-side screens (4.4.8) |
| NFR-07 | English and Hindi | BKL I-06; DEC-006 | User-Decision | Section 4.9 |
| NFR-03 (supporting) | Audit | REF 7.1 | Proposed | Section 4.10 |
| NFR-05 (sizing) | 50 cooks, 2,000 subscribers | DEC-001 | User-Decision | Section 8 |
| NFR-04 (baseline) | Data protection | REF 7.1 | Proposed | Kitchen address never exposed (via M03 public subset) |

[BKL] coverage: C-02 (4.1 to 4.4), C-03 (4.5), S-02 (4.6, 4.7), S-03 (4.8). Not in [BKL]: menu lock, missing-menu check, service area, price notice rule, ordering rule, summaries from M05 and M14, compatibility check (X-10 widened). C-02's "Copy last week" is 4.3.

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-001 | 50 cooks, 2,000 subscribers | User-Decision | **assumes** this scale, pending client validation | Section 8 |
| DEC-005 | Roles Customer, Cook, Rider, Ops, Finance | User-Decision | **assumes** these roles, pending client validation | Permissions (7.3) |
| DEC-006 | English + Hindi at launch | User-Decision | **assumes** both languages, pending client validation | Section 4.9 |
| DEC-009 | Customer picks the cook; ranking only orders the list | User-Decision | **assumes** this, pending client validation | 4.6.6 (no hiding, no auto-assignment) |
| DEC-011 | One fixed menu per day; customer receives it (no dish choice) | User-Decision | **assumes** this, pending client validation | 4.1 |
| DEC-012 | Price changes apply to future subscription periods only | User-Decision | **assumes** this, pending client validation | 4.5 |
| DEC-013 | Pricing unit is a per-meal price set by the Cook | User-Decision | **assumes** this, pending client validation | 4.5 |
| DEC-014 | Lunch only at launch | User-Decision | **assumes** this, pending client validation | 4.1.1 |
| DEC-018 | Working days Mon-Fri minus public holidays | User-Decision | **assumes** this, pending client validation | Menu days exist only on working days (4.1.2); notice counted in working days (4.5.4) |
| DEC-024 | Calendar-month term, prorated by remaining working days | FDE-Default | **assumes** this, pending client validation | Price version effective date is a month start (M04-P2) |
| DEC-025 | Cutoff configurable; default previous working day 18:00 | FDE-Default | **assumes** this, pending client validation | Reference for the Proposed starting position of `menu.lock_time` (4.3.6) |
| DEC-045 | Ratings only for delivered meals; minimum count before affecting ranking | FDE-Default | **assumes** this, pending client validation | The `showAverage` and `isUnrated` flags in the rating summary are M14's (4.7.3) |
| DEC-047 | Rules as versioned, effective-dated, audited runtime configuration | FDE-Default | **assumes** this, pending client validation | M04 rule keys (4.11) |
| DEC-050 | Dependency rules; graph acyclic; events never create a dependency | User-Decision | **assumes** these rules, pending client validation | Section 7; summaries are pushed, never pulled |
| DEC-056 | Renewal manual; a changed cook price applies at renewal | FDE-Default | **assumes** this, pending client validation | 4.5.5, NEW-M04-2 |
| DEC-034 | Commission is a flat percentage deducted at payout | FDE-Default | **assumes** this, pending client validation | The listed price is the customer price (M04-P1, Q5) |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
These have no source. None is in the decision log.

| ID | Proposal | Reason and cost |
|---|---|---|
| M04-P1 | **One price per Cook at a time**: no variation by weekday and no tiers. The listed price **is the customer price per meal**, an integer number of paise; Cooks enter whole rupees. Commission is taken at payout from it (**assumes** DEC-034, pending client validation; commission inside or on top is Q5) | DEC-013 and DEC-053 (period price = price x working days, prorated) work with one price. A variable price would break proration. Cost: no premium or small variants. NEW-M04-1, NEW-M04-7 |
| M04-P2 | A Price version's `effective_from` must be (a) **the first day of a calendar month**, (b) **after today**, and (c) at least `price.min_notice_working_days` working days after today. **Exception:** the Cook's **first** price version (no non-cancelled version exists) may take effect on any date from today. Versions are append-only; a scheduled version can be cancelled; current and past versions never change | Reads DEC-012 and DEC-024 together: a calendar-month period never straddles a price change, so an active period is protected structurally (as M01-P1 does for rules). Cost: a Cook cannot raise the price mid-month. Alternative for the FDE: allow any future date and rely on M06's snapshot |
| M04-P3 | The notice rule `price.min_notice_working_days` (owner M04, count, **Pending**, `launchCritical`; 0 is a valid explicit value) exists so that renewing subscribers can see the next price before their renewal window; it should be **at least the renewal window** (DEC-056) but M04 does not read M06's rule | G-32 and DEC-056 leave the renewal window Pending. Cross-module validation would add a dependency on M06's rule value. NEW-M04-2 |
| M04-P4 | **Ops may create or cancel a Price version only on a Cook's behalf, with a mandatory reason**, and never sets or changes the amount on their own initiative; Dabba applies no cap, floor or approval to the amount (BR-07) | Cooks may not be comfortable using the app (A-05). The audit shows the actor so the "Dabba does not control prices" principle can be checked |
| M04-P5 | **Dish and Menu day model.** A Cook keeps a library of Dishes. A Menu day (Cook, business date) is a set of Dishes with an optional localized meal title. **Publishing copies each Dish's content into the Menu day** (a snapshot); later edits to a Dish never alter a published or past Menu day. Authoring is by week; storage and publication are per date | A published menu is a promise that complaints may refer to (A9; FR-26). Needs a snapshot to stay true |
| M04-P6 | **Menu lock.** For a date D, once the lock moment (rule `menu.lock_time`: N working days before D at a time of day) has passed, a Menu day can neither be published nor edited by the Cook. Before the lock a published day may be edited and re-published (a new version). After the lock only Ops may change it, with a reason, audited. Rule value **Pending**, `launchCritical`; the **Proposed starting position** is the same moment as the skip cutoff (**assumes** DEC-025, pending client validation) | Customers decide to skip based on the menu, cooks buy ingredients early (BR-02), and a changed allergen after cutoff is a safety risk. Cost: a Cook who forgot to publish cannot do so after the lock. NEW-M04-3 |
| M04-P7 | **Explicit allergen declaration.** A Dish cannot be published without an explicit allergen declaration: either one or more allergen tags from the M02 vocabulary, or "none declared". A missing tag is never read as "safe". Diet tags (Jain, no onion/garlic and others) are claims and are shown as such | FR-06 and the allergy example in [CALL] 00:01:29. Prevents "no tag" being mistaken for "allergen-free". The legal status of labels is open (NEW-M04-5, G-27) |
| M04-P8 | **Missing-menu check.** A job `menu.missing_check` (time rule `menu.missing_check_time`, **Pending**, `launchCritical`) publishes `MenuMissing` for each Listable Cook that has no published Menu day for a working day whose lock moment has passed or is due. M04 does not know reservations (M05 does), so it cannot restrict to Cooks with subscribers | A fixed menu is promised daily (BR-06). Without a check, a missing menu is discovered by the Cook or customer on the day. M13 turns the event into an Ops alert. NEW-M04-4 |
| M04-P9 | **Listable.** A Cook appears in discovery only if: Active in M03 (`ListActiveCooks`); has a **current price** for the evaluation date; and has at least one published Menu day in the **listing window** (the current calendar week and the next, a code constant). Cooks failing a test are **not shown** in discovery and the Cook sees what is missing | A Cook without a price or menu cannot be subscribed to. DEC-009 forbids hiding Cooks by rating; this hides only incomplete listings |
| M04-P10 | **Filters** (diet tags required, allergen tags excluded) are evaluated against the Menu days **published in the listing window**: a Cook matches a required diet tag only if **every** Dish of **every** published day in the window carries it; a Cook is excluded for an allergen if **any** Dish of any published day contains it; a Cook with no published day is not Listable. The filter result is a guide, not a guarantee | FR-01 asks for diet filters but not their semantics. Strict-all is the safe side for a Jain or allergy customer. Cost: one non-conforming day removes a Cook from a filter. NEW-M04-6 |
| M04-P11 | **Distance** is straight-line (great-circle) distance between the customer's location and the Kitchen coordinates, rounded to 0.1 km for display; the customer's location is a saved address (M02) or a typed locality geocoded through the maps port. The **radius** is the rule `search.radius_km`; the **service area** is the rule `service.area` (shape Pending, G-26). Both owner M04 | T18: geocoding only, no routing. G-26 is open. Straight-line understates road distance |
| M04-P12 | **Ordering** is a rule: `listing.ordering` (owner M04, structured: an ordered list of sort keys from `availability_first`, `rating_desc`, `distance_asc`; the earlier key `new_cook_first` is removed, audit item 11). **Value Pending** (G-13, Q16), `launchCritical`. Ties break by Cook ID ascending (deterministic). Ordering **never removes** a Cook (DEC-009). Richer exposure schemes (interleaving, rotation, boost) would be a new key and are G-13 | BR-14 and DEC-045 give the principle, not the formula. Making the ordering a rule lets Ops change it without a release (DEC-047) |
| M04-P13 | **Availability summary** pushed by M05 `SetAvailabilitySummary(cook, items, asOf?)`; per date an item carries M05's own fields `maximum`, `remainingNew`, `band` and `capacitySet` (M05 4.10.1). `band` is **Open**, **Limited** or **Full**. **M05 maps remaining slots to the band** with its rule `capacity.low_threshold_bps` (owner M05, basis points of the maximum; Limited when `remainingNew` is above zero and at most that share of `maximum`; Full when `remainingNew` is zero or no capacity is set; with the rule NotSet M05 sends no Limited band) and M04 stores the band as pushed: M04 holds **no threshold, reads no M05 rule and does no arithmetic**. `maximum`, `remainingNew` and `capacitySet` are stored and shown only to the Cook and Ops, never to Customers (they would expose Cook capacity). A date with no item (outside M05's push horizon), or an item older than a technical staleness setting, is shown as **Unknown** (never shown as Open). Unknown Cooks still appear in discovery. Summaries are indicative; the reservation at subscribe time is the authority | module-breakdown M04 provides `SetAvailabilitySummary`; audit item 12. Field names are M05's (4.10.1); M05 lists no `asOf`, so M04 takes it as optional and otherwise stamps the receipt time from `Clock` (NEW-M04-12). Cost: larger payload |
| M04-P14 | **Rating summary** pushed by M14 `SetRatingSummary(cook, summary)`, with **M14's payload adopted unchanged** (M14 4.5.1, 4.5.3, M14-P18, M14-P19, AC-30): `visibleCount` (visible ratings counted), `averageRating` (integer hundredths of a star, 100 to 500; null when `visibleCount` is 0), `showAverage` (count at least M14's `rating.min_count`), `isUnrated` (the opposite of `showAverage`), `isNew` ("new cook" per M14-P18: within M14's `rating.new_cook_days` of the Cook's first activation; display only), `rankingScore` (integer 0 to 500; for a Rated cook the average, for an Unrated cook the score of M14's `ranking.unrated_score`), `summaryVersion` (integer, strictly increasing per Cook) and `asOf` (date-time of M14's computation). M04 **computes nothing, applies no minimum count and has no new-cook window of its own**. M04 shows the average only when `showAverage`, otherwise "not enough ratings"; it shows a **"New" label** when `isNew` is true; it orders by `rankingScore` (key `rating_desc`) and **`isNew` never changes the order** (M14: display only; exposure of new Cooks is by `rankingScore`, BR-14, M14-P13). **Stale push:** a push is ignored with `IgnoredStale` when its `summaryVersion` is not greater than the stored one or its `asOf` is older than the stored `asOf` (idempotent; a late retry cannot overwrite a newer summary). The earlier M04 fields `eligible` (is `showAverage`) and the sort key `new_cook_first` are **removed**; was also: `averageHundredths` (now `averageRating`), `summaryVersion` as a separate parameter | DEC-045 puts the minimum count in M14. Audit item 11: M14 is the producer; names and "new cook" definition closed against M14's final text (was NEW-M04-10, NEW-M04-11). M14 (4.5.3) sends an Unrated, `isNew` summary when `CookApproved` arrives, so a row exists for every Cook. Cost: none |
| M04-P15 | Cook-authored text (dish name, description, meal title) is stored as a **localized text value** (English required, Hindi optional), displayed in the viewer's language with fallback | Same as M03-P6. G-34 open. Dish **tags** and system text are translated; Dish names are not machine-translated |
| M04-P16 | A Dish photo is **optional**; a photo is stored in the `media` area, compressed on the device before upload. [BKL] C-02 says "with photo" | Low-data Cooks (A-05). Cost: menus without photos |
| M04-P17 | New events and interfaces beyond module-breakdown sections 3 and 5: event `MenuMissing`; defined payloads for `MenuPublished` and `PriceChanged`; interfaces `CheckMenuCompatibility`, `CheckServiceArea`, `GetMenu` returning a version, `GetPrice` returning a version ID | M11 has no access to Customer diet data (M11 calls M05, M03, M04, M09), so compatibility is answered here from requirements the snapshot carries |
| M04-P19 | **`SearchCooks(location, filters, forDate, paging)`** (Proposed addition, audit item 30; M04 is the provider): `forDate` (default today, never in the past) is the business date the result is evaluated for. Listable, current price, the listing window (the calendar week containing `forDate` and the next), availability and the `listing.ordering` rule version are all evaluated **as of `forDate`**. Cooks come from M03 `ListActiveCooks(asOfDate = forDate)`. **Ordering rule:** the result is one list in the order of `listing.ordering` effective on `forDate`, final tie-break Cook ID ascending, so the same inputs give the same list (M11 relies on this); M04 applies no price grouping (that is M11's, M11-P3). **Availability for `forDate`** is the pushed band of M05 for that date (Open, Limited, Full), or **Unknown** when M05 has pushed no item for that date (beyond its horizon) or the item is stale; a Full or Unknown Cook is **still returned** unless the caller sets `hideFull` (M11 must not set it, because M05 `GetAvailability`, not this band, decides replacement slots). Leave and Same-day reports are **not** filtered here (M04 does not call `IsCookAvailable`; NEW-M04-12); a caller that needs it (M11) checks M03. `location` may be a coordinate pair, so M11 can pass the meal's address snapshot without M04 calling M02. Rating values are the latest pushed values (no history is kept) | Audit item 30: M11 needs an ordered list for a date. Cost: ratings are not as of `forDate`; the band depends on M05's push horizon |
| M04-P20 | **Structured diet identifiers (audit item 14)**: M04 stores and returns diet and allergen as M02 tag IDs only (`dietTagIds[]`, `allergenTagIds[]`, allergen declaration `Tags` or `NoneDeclared`). `CheckMenuCompatibility` takes **ID sets** (`requiredDietTagIds[]`, `excludedAllergenTagIds[]`), never text. Callers map the reservation snapshot of M05 (`dietTagIds[]`, `allergenIds[]`, M05 4.4.2) as: snapshot `dietTagIds` become `requiredDietTagIds`, snapshot `allergenIds` (M05's field name; M02 names the same vocabulary IDs `allergenTagIds` in `GetDietPreferences`) become the check's own parameter `excludedAllergenTagIds`. Labels come from M02 at display time | M02-P20. Free-text allergy notes are not matched. M05 calls these IDs "M04 catalogue IDs"; the vocabulary is M02's `diet.tag_catalogue` and M04 holds no catalogue (mismatch of wording, NEW-M04-13) |
| M04-P18 | Customer-facing views show a **scheduled future price** (amount and effective date) beside the current price | Transparency for a customer about to renew (DEC-056). Cost: a Cook's pending change is visible |

**On approval,** the FDE should record M04-P1..P20 as decisions.

## 4. Business rules

### 4.1 Meals and the Menu day (DEC-011, DEC-014, FR-11)
**Assumes** one fixed menu per day with no dish choice, and lunch only, pending client validation (DEC-011, DEC-014).

4.1.1 A **Menu day** is the one meal a Cook serves on one business date. There is **no** meal-type field and no choice between Dishes: the Customer receives the Menu day (DEC-011, BR-17).
4.1.2 A Menu day can exist only for a **working day** per `CalendarService` (BR-16). A holiday or non-working weekday has no Menu day; if the holiday list or the working weekdays change later, a Menu day on a date that has become non-working remains stored and is flagged to the Cook and Ops (effect on subscriptions is G-37 and not decided here).
4.1.3 A Menu day has: Cook, business date, optional localized meal title, an ordered list of Dishes (snapshots once published), status (Draft, Published), version number, published by and at.
4.1.4 A Menu day must contain at least one Dish to be published. All Dishes of the day are served together.

### 4.2 Dishes and tags ([BKL] C-02, FR-06, M04-P5, M04-P7)
4.2.1 A **Dish** has: name (localized, M04-P15), description (localized, optional), photo (optional, `media` area, M04-P16), **diet tags**, **allergen declaration**, status (Active, Retired). A Dish belongs to one Cook.
4.2.2 Tags come from the vocabulary rule `diet.tag_catalogue` owned by M02 (`ListDietTags`): tags of kind **diet** (for example Jain, No onion/garlic) and of kind **allergen**. A Cook can pick only tags active on the date of editing. A tag retired later stays on existing Dishes and published Menu days.
4.2.3 **Allergen declaration** (M04-P7): either one or more allergen tags, or "none declared". A Dish without one of these cannot be published. The product shows the declaration to Customers as the Cook's declaration.
4.2.4 A Dish is **Retired** instead of deleted when no longer served (published Menu days refer to snapshots, so retirement never changes them).
4.2.5 Dish text is cook-authored data (not translated by the system, G-34).

### 4.3 Weekly authoring, copy and publication ([BKL] C-02)
4.3.1 **Authoring unit** is a calendar week: the Cook sees each working day of the week (via `CalendarService`) with one slot per day. Each day is saved as Draft.
4.3.2 **Publish** is per day or for the whole week. Publishing a day validates 4.1.4 and 4.2.3 and the lock (4.3.6), copies Dish content into the Menu day (M04-P5), sets status Published, increments the version if the day was already published, writes an audit entry, and publishes `MenuPublished` in one transaction. A week publish publishes every complete Draft day and lists the incomplete ones.
4.3.3 **Copy last week** ([BKL] C-02): the Cook picks a target week; the system takes the most recent earlier week that has Menu days, maps weekday to weekday, creates **Draft** Menu days from the earlier day's Dishes (Dishes are referenced, photos are shared, not duplicated), skips target dates that are not working days, and leaves empty any target working day for which the source weekday had no Menu day. Retired Dishes are skipped and reported. Nothing is published by the copy.
4.3.4 **Edit after publish, before lock:** allowed; the day goes back to Draft only if the Cook chooses "unpublish"; otherwise the edit is saved as a new Published version atomically when the Cook confirms. The previously published version remains stored and readable. `MenuPublished` is published again with the new version.
4.3.5 **Unpublish** (before lock only): removes the day from customer view; allowed if no later requirement conflicts (M05 reads `GetMenu` at order generation, after the lock). `MenuPublished` is not republished; a `MenuUnpublished` condition is shown by `GetMenu` returning NotPublished.
4.3.6 **Lock** (M04-P6). Rule `menu.lock_time` (owner M04; structured: whole working days before the menu date, and time of day IST; `launchCritical` yes; value **Pending**; G-29 class). The lock moment for date D is `addWorkingDays(D, -N)` at the time of day, per `CalendarService` and `Clock`. **Proposed starting position:** equal to the skip cutoff (**assumes** DEC-025, pending client validation), but M04 reads its own key and does not read `skip.cutoff`. If the rule is NotSet, **publishing and editing are refused** for the Cook (fail closed, M01-P3).
4.3.7 **After the lock,** only Ops may change a Menu day, with a reason; it creates a new version, audited (category `override`), and publishes `MenuPublished`. How subscribers are told of a change after the lock is **not defined** (NEW-M04-3).
4.3.8 **Missing menus** (M04-P8). Job `menu.missing_check` at the time of rule `menu.missing_check_time` (Pending, `launchCritical`) checks each Listable Cook for each working day whose lock moment has passed and publishes `MenuMissing` (Cook, date) once. Idempotent per (job, business date, Cook, date). What the customer receives when no menu exists is **not defined** (NEW-M04-4).
4.3.9 A Menu day for **today** or a past date cannot be edited by the Cook; the lock normally precedes it. A Menu day created for a date whose lock moment has already passed is refused for the Cook (Ops may create it with a reason).

### 4.4 Cook-side menu screens (NFR-06)
4.4.1 Week view with one large tile per working day: Draft, Published or Locked state; add or copy Dishes; allergen declaration prompt; publish day or week.
4.4.2 Dish form: name, description, photo (camera or file, compressed on the device), tag picker (diet and allergen, English and Hindi labels from M02), allergen declaration.
4.4.3 Large touch targets, few fields, English and Hindi switch always available (A-05, NFR-07). Screens live in the cook app shell (M03 4.9).
4.4.4 Ops can open any Cook's week and act on the Cook's behalf only within the lock rule (4.3.7), always audited.

### 4.5 Pricing ([BKL] C-03, FR-13, BR-07, BR-08, M04-P1 to P4)
**Assumes** a per-meal price set by the Cook and price changes for future subscription periods only, pending client validation (DEC-013, DEC-012). **Assumes** the commission is taken at payout from this price (DEC-034); commission inside or on top is Q5.

4.5.1 A **Price version** has: Cook, amount (integer paise, positive), `effective_from` (business date), reason (optional for the Cook, mandatory for Ops), status (Scheduled or Cancelled stored; Current or Superseded derived by date), created by (Cook or Ops with role), created at, cancelled by, cancelled at and reason.
4.5.2 **Value on a date.** The price on date D is the non-cancelled version with the greatest `effective_from` not after D. No version covering D is **NotPriced**: callers (M06, M11) must refuse, never default (as M01-P3).
4.5.3 **Month alignment (M04-P2).** `effective_from` must be the first day of a calendar month, so a price is constant for a whole calendar month. This is how DEC-012 ("future subscription periods only") is made structural: no price change can fall inside an active calendar-month period (DEC-024).
4.5.4 **Lead time.** `effective_from` must be after today and at least `price.min_notice_working_days` working days after today, counted with `CalendarService.workingDaysBetween`. The rule: owner M04, count, **Pending**, `launchCritical`, value 0 allowed as an explicit "no minimum". A NotSet rule refuses new price versions except the first (fail closed).
4.5.5 **First version (exception).** If the Cook has no non-cancelled version, the first may take effect on any date from today. The Cook is not Listable until a current price exists (M04-P9). **Renewal:** a changed price applies when M06 renews (DEC-056); M06 reads `GetPrice` for the new period's start date and snapshots amount and version ID (ownership rule O7). **Assumes** DEC-056, pending client validation.
4.5.6 **Cancel and replace.** A Scheduled version may be cancelled (reason, audit, row kept); a correction is a new version; "replace" is cancel plus create in one transaction. A Current or past version is never changed or cancelled.
4.5.7 **Uniqueness.** Two non-cancelled versions of one Cook cannot share an `effective_from` (database-enforced).
4.5.8 **Amount rules.** Positive integer paise, entered in whole rupees by the Cook (M04-P1). No other validation of the amount.
4.5.9 **Dabba does not control prices (BR-07).** There is no cap, floor, markup or approval step. Ops acts only on a Cook's behalf with a reason (M04-P4). The system shows the Cook, before saving, the amount and the date it will start.
4.5.10 **Event.** `PriceChanged` is published when a version is created or cancelled (payload: Cook ID, version ID, amount, `effective_from`, action). It informs M13 and M15; it never changes M06 state.
4.5.11 **Display.** A price is shown with Indian digit grouping (M01 4.7.5). Scheduled future price shown to Customers (M04-P18). Tax treatment of the amount (inclusive, GST) is not specified (G-17, NEW-M04-7).
4.5.12 M04 stores only the current Cook price. It stores no wallet, period total or proration; that is M06 and M09.

### 4.6 Discovery ([BKL] S-02, FR-01, M04-P9 to P12)
**Assumes** the Customer picks the Cook and ranking only orders the list, pending client validation (DEC-009).

4.6.1 **Inputs:** a location (a saved address from M02 `GetAddresses`, or typed text geocoded through the maps port, or a dropped pin or coordinate pair), optional diet and allergen filters (ID sets, M04-P20), `forDate` (default today; M04-P19), an optional period (from and to dates) for availability, paging (M01 convention).
4.6.2 **Candidate Cooks:** `ListActiveCooks(asOfDate = forDate)` (M03) filtered to **Listable** Cooks as of `forDate` (M04-P9: current price on `forDate`, at least one published Menu day in the listing window anchored at `forDate`).
4.6.3 **Location filter.** Cooks farther than `search.radius_km` are excluded (rule owner M04, type count in kilometres, **Pending**, `launchCritical`, G-26). If `service.area` is set (rule owner M04; structure Pending, G-26) and the location is outside it, the result is empty with a localized "outside our service area" message; if `service.area` is NotSet, only the radius applies. A NotSet radius refuses discovery with a localized message (fail closed, M01-P3).
4.6.4 **Diet filters** (M04-P10). The Customer can switch on "use my preferences" (default **on** when the Customer has preferences in M02, read with `GetDietPreferences`); allergy state **Not answered** applies no allergen filter and shows a prompt to answer, never "no allergy"; state **None** applies none. Manual filters can be added or removed.
4.6.5 **Availability filter.** The availability shown is that of `forDate` (M04-P19). If a period is given, a Cook is shown with the status derived from the pushed bands (M04-P13) of all working dates in the period: **Open** if all are Open or Limited, **Full** if any date is Full, **Unknown** if any date is Unknown and none Full. Customers may hide Full Cooks. The status is indicative.
4.6.6 **Ordering** (M04-P12). Sort keys from rule `listing.ordering`:
| Key | Meaning |
|---|---|
| `availability_first` | Open before Limited before Unknown before Full (the band for `forDate`, M04-P13) |
| `rating_desc` | Higher `rankingScore` (M14's pushed value) first. M14 gives an Unrated Cook the score of its rule `ranking.unrated_score`, so new Cooks are placed by M14, not by M04 (BR-14); `isNew` is a display label only and does not affect the order (M14-P18). A Cook with no stored summary counts as lower than every pushed score (Proposed; M14 sends a summary on `CookApproved`, so this is a fallback only) |
| `distance_asc` | Nearer first |
The rule is an ordered list read **as of `forDate`** (rule versions are effective-dated); the first key dominates, later keys break ties; the final tie-break is Cook ID ascending. **No Cook is removed by ordering** (DEC-009). The list contents are decided only by 4.6.2 to 4.6.5. **Value Pending** (G-13, Q16); NotSet refuses discovery (fail closed) so a launch cannot start without a decision.
4.6.7 **Each list item** shows: public Cook data (name, locality, food types, photo), distance, rating label (average when `showAverage`, otherwise "not enough ratings"), a "New" label when `isNew`, current price, today's or the next published meal title, availability status, and per active filter whether the Cook **matches**.
4.6.8 No result is cached across requests at launch (T10). At 50 Cooks the list is computed per request (section 8).
4.6.9 `CheckServiceArea(location)` returns InArea, OutOfArea or NotConfigured (for M06 to refuse subscriptions outside the area if the FDE decides; M04 does not decide that).

### 4.7 Summaries received from other modules (DEC-050 rule 3)
4.7.1 **Availability** (M05 pushes `SetAvailabilitySummary(cook, items, asOf?)`; M05 4.10.1): each item is `{date, band, maximum, remainingNew, capacitySet}`; `band` is Open, Limited or Full; `maximum` and `remainingNew` are non-negative integers; `capacitySet` is a boolean. **M05 maps slots to the band** with its rule `capacity.low_threshold_bps` (owner M05; M05-P27) and pushes the band; M04 holds no threshold and never derives a band from `remainingNew` (so a push of Open with `remainingNew` 0 stays Open). M04 stores the latest per (Cook, date) for dates from today forward and purges older; an item with an `asOf` (or receipt time when none is sent) older than the stored one for that (Cook, date) is ignored. `maximum`, `remainingNew` and `capacitySet` are shown only to the Cook and Ops (M04-P13). It never reads M05. A push that fails is M05's to retry (M05-P9). Staleness is a technical setting (M04-P13). Errors: `NotPermitted` (caller is not M05), `UnknownCook`, `InvalidItem` (past date, unknown band, negative figure).
4.7.2 The summary is **indicative**. The subscribe action (M06 calling M05's atomic reservation) is the only authority (architecture P1); the app says so when a reservation later fails.
4.7.3 **Ratings** (M14 pushes `SetRatingSummary(cook, summary)`; M14 4.5.1, 4.5.3; M04-P14). The **single payload is M14's** and `summary` contains `summaryVersion`:
| Field | Type | Meaning |
|---|---|---|
| `cook` | Cook ID | Subject (a parameter next to `summary`) |
| `visibleCount` | non-negative integer | Number of visible ratings counted |
| `averageRating` | integer hundredths of a star (for example 433), 100 to 500; null when `visibleCount` is 0 | As computed by M14 |
| `showAverage` | bool | True when M14's minimum count (`rating.min_count`, DEC-045) is met; the only gate for showing the average |
| `isUnrated` | bool | The opposite of `showAverage` (M14 4.5.1) |
| `isNew` | bool | "New cook" per M14-P18 (rule `rating.new_cook_days`, Proposed default 30 days); display label only, never used to sort |
| `rankingScore` | integer 0 to 500 | M14's ranking input (M14-P13, 4.5.2); the value `rating_desc` sorts on; never shown to Customers |
| `summaryVersion` | integer, 1 or more, strictly increasing per Cook | See stale rule below |
| `asOf` | date-time | When M14 computed the summary |
M04 stores the latest, displays per 4.6.7, and never reads M14. M04 does not apply the minimum count, computes no score and has no new-cook window. **Stale rule:** a push whose `summaryVersion` is not greater than the stored one, or whose `asOf` is older than the stored `asOf`, returns `IgnoredStale` and changes nothing (not an error; M14 does not retry it). Errors: `NotPermitted` (caller is not M14), `UnknownCook`, `InvalidPayload` (for example `showAverage` true with null `averageRating`, or `showAverage` equal to `isUnrated`, or a missing field). A Cook with no summary is shown as unrated ("not enough ratings"). Was: `averageHundredths`, `summaryVersion` as a separate parameter, and `isNew`/`asOf` rejected (NEW-M04-10, NEW-M04-11 closed).
4.7.4 An unauthorised or unknown caller of these two push interfaces is refused: only M05 may call the first and only M14 the second (permission catalogue, M02-P7, with module identity).

### 4.8 Cook detail view ([BKL] S-03)
4.8.1 Shows: public Cook data from M03 (`GetCook` public subset), the published Menu days of the current and next calendar week with every Dish (photo, description, diet tags, allergen declaration), the current price and any scheduled change (M04-P18), the availability status per date (4.7.1), and the rating summary label.
4.8.2 For a day with no published Menu day: "menu not yet published".
4.8.3 The Customer's preferences are checked against each day: **conflict markers** are shown where a Dish contains an allergen the Customer excluded or lacks a diet tag the Customer requires (informational, same semantics as 4.6.4). The Customer can still subscribe (DEC-009); M06 decides any confirmation prompt.
4.8.4 A button starts subscription in M06's screen (M06 owns checkout).

### 4.9 Internationalisation (NFR-07)
**Assumes** English and Hindi at launch, extensible, pending client validation (DEC-006).
4.9.1 System text, tag labels (from M02), status names and errors are translated; a key without Hindi fails the build (M01-P7).
4.9.2 Cook-authored text is a localized value with English required and Hindi optional (M04-P15); display falls back to the language that exists. G-34 (language the Cook writes in, translation) is not decided.

### 4.10 Audit (NFR-03)
4.10.1 In the same transaction as the change, through `AuditService`: Price version created and cancelled (category `money`, as it affects what is charged), Menu day published, re-published and changed after lock (category `override` for Ops changes after the lock and for any Ops action on a Cook's behalf), Dish retire (not audited: low value; stored history is enough).
4.10.2 Audit entries name the actor and role; for on-behalf actions both the Ops actor and the Cook (M04-P4).

### 4.11 Rule keys owned by M04
Keys are provisional names; additions to the M01 4.1.9 catalogue. All values are Pending; none is seeded.
| Key | Type | Initial value | Value status | Source |
|---|---|---|---|---|
| `price.min_notice_working_days` | count | none | Pending (`launchCritical`) | DEC-012, DEC-056, G-32 |
| `menu.lock_time` | working days before + time of day | none | Pending (`launchCritical`); starting position equals skip cutoff (**assumes** DEC-025, pending client validation) | M04-P6, G-29 |
| `menu.missing_check_time` | time of day | none | Pending (`launchCritical`) | M04-P8, G-29 |
| `search.radius_km` | count (km) | none | Pending (`launchCritical`) | G-26, Q24 |
| `service.area` | structured (shape Pending) | none | Pending (`launchCritical`) | G-26, Q24 |
| `listing.ordering` | ordered list of sort keys | none | Pending (`launchCritical`) | G-13, DEC-009, DEC-045, Q16 |
Technical settings (not rules, M01-P8): staleness of an availability summary; maximum Dishes per Menu day; maximum photo size; the listing window (current and next calendar week).

## 5. Workflows

### 5.1 Cook builds and publishes a weekly menu (happy path)
1. Cook opens the Menu tab; the week shows each working day.
2. Cook taps **Copy last week**, or adds Dishes (name, description, photo, tags, allergen declaration) to each day.
3. Cook reviews and taps **Publish week**.
4. System checks each day (at least one Dish, allergen declaration, before the lock); in one transaction each valid day becomes Published with a snapshot, audit entry and `MenuPublished`.
5. Customers see the menu in discovery and the detail view.

**Exceptions:**
| Case | Result |
|---|---|
| A Dish has no allergen declaration | That day is not published; the day is listed with the missing item |
| Lock moment has passed for a date | That date is refused for the Cook; message to contact Ops |
| `menu.lock_time` NotSet | Publishing and editing refused with a localized message (launch-readiness item) |
| Retired Dish in a copied day | Skipped and reported |
| Target date is a holiday | No day created |
| Two devices edit the same day | The second save is rejected as stale (version carried) |

### 5.2 Cook sets or changes the price
1. Cook opens Price: current price, scheduled change if any, history.
2. Cook enters the new amount (whole rupees) and picks a start month from the **eligible** list (first days of months that meet the notice rule).
3. The screen states the amount and the date it starts and asks to confirm.
4. One transaction: Price version saved, audit, `PriceChanged`.
First version: the Cook may choose any start date from today.

**Exceptions:**
| Case | Result |
|---|---|
| Start date not a month start | Not offered; if forced, rejected |
| Start within notice, or today or past (not first version) | Rejected with the earliest permitted date |
| `price.min_notice_working_days` NotSet | Rejected (except first version) |
| Scheduled version exists for that month | Offer to replace (cancel plus create in one transaction) |
| Two simultaneous saves | One wins; the other sees a stale message |

### 5.3 Ops acts on a Cook's behalf
Ops selects the Cook, the action (price version, cancel scheduled version, change a Menu day after the lock), and enters a reason. The actions follow the same validations (the lock is the only rule Ops may override; price rules are never overridden). Audit records both actors.

### 5.4 Customer discovers Cooks
1. Customer opens Discover in the customer app (M02 shell), chooses an address or enters a locality.
2. System geocodes if needed, applies the radius, area, Listable test, filters and ordering (4.6).
3. Customer sees a list with distance, price, rating label, availability, match flags.
4. Customer opens a Cook's detail view (5.5).

**Exceptions:** `search.radius_km` or `listing.ordering` NotSet: discovery refused with a localized message; location cannot be resolved: asks for a pin; no Cook matches: empty state with the filters shown and "clear filters"; Customer not signed in: discovery needs sign-in (**Proposed**; sign-in-free browsing is not specified, NEW-M04-9).

### 5.5 Customer views a Cook
Detail view per 4.8. If the Customer's preferences conflict with a day, markers are shown. The Customer proceeds to subscribe in M06.

### 5.6 Summaries pushed in
M05 calls `SetAvailabilitySummary` whenever capacity or reservation changes cross a threshold; M14 calls `SetRatingSummary(cook, summary)` when a Cook's summary changes (including when `isNew` changes). M04 stores and returns "Unknown" when a summary is missing or stale.

### 5.7 Daily missing-menu check
At `menu.missing_check_time` the job lists Listable Cooks without a published day for each working day whose lock moment has passed; publishes `MenuMissing` once per (Cook, date); records the run (M01 4.5.10). A failed or late run raises `JobRunFailed` or `JobRunLate` (M01).

### 5.8 Another module reads menu and price
M05 at order generation calls `GetMenu(cook, date)` and stores the menu version on the order. M06 at subscribe or renewal calls `GetPrice(cook, onDate)` and snapshots amount and version ID. M11 calls `GetMenu`, `GetPrice` and `CheckMenuCompatibility` for candidate Cooks.

## 6. Data entities and key constraints

### 6.1 Entities owned by M04
Conceptual, not table definitions.
| Entity | Key fields | Constraints |
|---|---|---|
| Dish | dish ID, cook, name (localized), description (localized), photo reference, diet tag IDs, allergen declaration (tag IDs or None declared), status | Allergen declaration required to publish; no delete (Retired) |
| MenuDay | cook, business date, version, status, meal title (localized), items (snapshot: name, description, photo reference, diet tag IDs, allergen declaration), published by/at | Versions insert-only; at most one **current** published version per (cook, date); date is a working day at creation |
| PriceVersion | ID, cook, amount (paise), effective_from, reason, status (Scheduled/Cancelled stored), is_initial, created by/role/at, cancelled by/at/reason | Unique (cook, effective_from) among non-cancelled; amount, cook, effective_from and creation fields immutable; no delete; `effective_from` is a month start **or** `is_initial` (check constraint); one `is_initial` per Cook |
| AvailabilitySummary | cook, date, band (Open/Limited/Full), maximum, remainingNew, capacitySet, as-of (or receipt time) | One per (cook, date); upsert by M05; older as-of ignored |
| RatingSummary | cook, visibleCount, averageRating (nullable), showAverage, isUnrated, isNew, rankingScore, summaryVersion, asOf | One per Cook; upsert by M14 only when `summaryVersion` is greater than stored and `asOf` is not older than stored |
Rule keys: section 4.11. Dish tags are M02 vocabulary IDs, not M04 data.

### 6.2 Invariants the database must enforce
1. No overlapping Price versions: unique (cook, effective_from) among non-cancelled.
2. Price versions and Menu day versions are insert-only after creation (status of Scheduled may move to Cancelled only).
3. Month alignment: `effective_from` is the first of a month unless the version is the Cook's single initial version.
4. A positive amount.
5. One current published version per (cook, date).
6. The push interfaces write only their own summary tables.

### 6.3 Events published
Names are Proposed (architecture P6). Payloads carry IDs only.
| Event | When | Main consumers | Note |
|---|---|---|---|
| `MenuPublished` | A Menu day published, re-published after an edit, or changed by Ops after lock; payload: Cook ID, dates, version | M13, M15 | In module-breakdown section 5. Payload defined here |
| `PriceChanged` | Price version created or cancelled | M13, M15 | In module-breakdown. Payload defined here (4.5.10) |
| `MenuMissing` | Listable Cook has no published day for a due date | M13, M15 | **New**, Proposed (M04-P8) |

## 7. Interfaces

### 7.1 Provided (called by other modules)
| Interface | Operations | Called by |
|---|---|---|
| `GetMenu(cook, date)` | the current published Menu day (snapshot items with tags, allergen declaration, version number), or NotPublished | M05 (order generation), M11, M06 (display) |
| `GetPrice(cook, onDate)` | amount (paise) and Price version ID, or NotPriced | M06, M11 |
| `SearchCooks(location, filters, forDate, paging)` | ordered list per 4.6, evaluated as of `forDate` (Proposed, M04-P19) | Customer app, M11 (M06 does not call it today) |
| `CheckMenuCompatibility(cook, date, requirements)` | requirements = `requiredDietTagIds[]` and `excludedAllergenTagIds[]` (ID sets carried in the caller's snapshot); returns Compatible, Incompatible with reasons, or Unknown (no published day) | M11 |
| `CheckServiceArea(location)` | InArea, OutOfArea, NotConfigured | none yet: M06's spec does not call it (Proposed for M06 if the FDE wants refusal outside the area) |
| `SetAvailabilitySummary(cook, items, asOf?)` | push (4.7.1) | **M05 only** |
| `SetRatingSummary(cook, summary)` | push (4.7.3) | **M14 only** |
Cook and Ops use cases (menu, Dish, price) are called by the Cook app and the admin app, not by modules.

### 7.1.1 Final provider signatures after the cross-spec audit
Parameters in order. Callers outside the list are refused (permission catalogue with module identity, M02-P7).
| Operation | Parameters | Returns | Errors | Allowed callers |
|---|---|---|---|---|
| `GetMenu` | `cook`, `date` | current published Menu day: `version`, optional `mealTitle` (localized), `items[{name, description, photo, dietTagIds[], allergenTagIds[], allergenDeclaration (Tags or NoneDeclared)}]`; or `NotPublished` | `UnknownCook` | M05, M06, M11 |
| `GetPrice` | `cook`, `onDate` | `amountPaise`, `priceVersionId`, `effectiveFrom`; or `NotPriced` | `UnknownCook` | M06, M11 |
| `SearchCooks` | `location` (saved address ref, or coordinate pair, or typed text), `filters` {`requiredDietTagIds[]`, `excludedAllergenTagIds[]`, `hideFull`, optional `period` {from, to}}, `forDate` (default today), `paging` | page of `{cookId, public Cook data, distanceKm (0.1), price {amountPaise, priceVersionId}, scheduledPrice?, rating {averageRating?, visibleCount, showAverage, isUnrated, isNew}, availability (Open, Limited, Full, Unknown) for `forDate` and period, matches per active filter, nextPublishedMealTitle}`, in the order of `listing.ordering` as of `forDate`; plus `evaluatedFor`, `outsideServiceArea` | `DiscoveryNotConfigured` (radius or ordering NotSet), `LocationUnresolved`, `InvalidDate` (past), `InvalidPaging` | Customer app, M11 |
| `CheckMenuCompatibility` | `cook`, `date`, `requirements` {`requiredDietTagIds[]`, `excludedAllergenTagIds[]`} | `Compatible`; or `Incompatible` with `reasons[{code (MissingDietTag, ContainsAllergen), tagId, itemName}]`; or `Unknown` (no published day) | `UnknownCook`, `UnknownTag` | M11 |
| `CheckServiceArea` | `location` | `InArea`, `OutOfArea`, `NotConfigured` | `LocationUnresolved` | M06 |
| `SetAvailabilitySummary` | `cook`, `items[{date, band (Open, Limited, Full), maximum, remainingNew, capacitySet}]`, `asOf?` | `Applied` count (older items ignored) | `NotPermitted`, `UnknownCook`, `InvalidItem` | **M05 only** |
| `SetRatingSummary` | `cook`, `summary` {`visibleCount`, `averageRating`, `showAverage`, `isUnrated`, `isNew`, `rankingScore`, `summaryVersion`, `asOf`} | `Applied` or `IgnoredStale` | `NotPermitted`, `UnknownCook`, `InvalidPayload` | **M14 only** |
`CheckMenuCompatibility` semantics: a day is Compatible when every item of the published Menu day carries every required diet tag ID and no item lists an excluded allergen tag ID; an item with `NoneDeclared` contains no excluded allergen and is reported in the result as `declaredNone` (informational). A published Menu day always has a declaration on every item (M04-P7), so an "undeclared" item cannot occur in a published day; a day that is not published returns `Unknown`, which a fail-closed caller (M11-P14) treats as not compatible. The caller decides how to treat `NoneDeclared`.
**Event payloads:** unchanged (`MenuPublished`, `PriceChanged`, `MenuMissing`).

### 7.1.2 Inbound calls checked against the callers' specs (2026-12-17)
| Caller | Calls as written in the caller's spec | Match with 7.1.1 |
|---|---|---|
| M05 | `GetMenu(cook, date)` at order generation (M05 4.6.3); pushes `SetAvailabilitySummary` with `maximum`, `remainingNew`, `band`, `capacitySet` (M05 4.10.1) | Matches. M05 sends no `asOf` (NEW-M04-12) |
| M06 | `GetPrice(cook, startDate)`, `GetPrice(cook, nextPeriodStart)`, `GetPrice(newCook, fromDate)`; `GetMenu` in validation (M06 4.3.3, 4.4.2, 4.5.2, 4.7.3) | Matches: M06 and M05 `MoveMeal` use `amountPaise` and `priceVersionId`. M06 calls neither `SearchCooks` nor `CheckServiceArea` |
| M11 | `SearchCooks(location, filters)` for a date, `GetMenu`, `GetPrice(C, D)` (M11 4.2, 7.2); does **not** call `CheckMenuCompatibility` and evaluates tags itself from `GetMenu` | M11 must pass `forDate`, ID-set filters and no `hideFull`; M11's own check could be replaced by `CheckMenuCompatibility` (NEW-M04-13) |
| M14 | `SetRatingSummary(cook, summary)` | Matches M14's final text (4.5.1, 4.5.3, M14-P19, AC-30): all eight fields incl. `isNew`, `asOf` |

### 7.2 Called by M04
| Module or port | Operations | Why |
|---|---|---|
| M01 | `ConfigService` (rules in 4.11), `CalendarService` (`isWorkingDay`, `addWorkingDays`, `workingDaysBetween`, `listWorkingDays`), `AuditService`, `Clock`, `EventPublisher`, `Idempotency`, `Jobs`, `FileStorage`, `Translations` | Section 4 |
| M02 | `ListDietTags(onDate, kind?)`, `GetAddresses(user)`, `GetDietPreferences(user)`, `GetProfile(user)` (locale of the viewer), auth ports | Tags, location, preferences, display language |
| M03 | `ListActiveCooks(asOfDate, filters, paging)`, `GetCook` / `GetCooks` (Public shape only) | Candidates and display |
| Maps port (INT-02) | geocode a typed locality | Discovery |
M04 does **not** call M05, M14, M06, M09, M11 or M13. M04 does not read another module's rule values (it reads only its own keys; it does not read `skip.cutoff` or `renewal.window_working_days`).

### 7.3 Screens and permissions
Cook app: Menu (week), Dish form, Publish, Price. Customer app: Discover, filters, list, Cook detail. Admin app: on-behalf actions (Ops). Permissions registered with M02: cook manages own menu and price (ownership-scoped through M03's registered policy); Customer reads; Ops on behalf; the two push interfaces are restricted to M05 and M14. All in English and Hindi.

### 7.4 External adapters
Object storage through `FileStorage` (`media`, INT-05); maps geocoder (INT-02, T18). No SMS or payment adapter.

## 8. Non-functional requirements

Targets are **Proposed**; no number has been given by the client or decided (architecture 12). Sizing basis: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001): at most 50 Listable Cooks, about 5 Menu days each per week, about 250 Menu days a week.

| Attribute | Target (Proposed) | Requirement |
|---|---|---|
| Discovery | 95th percentile under 500 ms for a list of up to 50 Cooks, computed per request without a cache (T10) | NFR-05, architecture 12 |
| Price read | One indexed read for `GetPrice`; M06 and M11 call it once per subscription or candidate | NFR-10 analogue |
| Price protection | A price change can never alter an active calendar-month period (structural, 4.5.3) | BR-08, DEC-012 |
| Menu integrity | A published Menu day is an immutable snapshot version | A9 |
| Cook usability | Week view and publish within a few taps; copy last week one action | NFR-06, A-05 |
| Low data | Photos compressed on the device; list shows small images | NFR-06 |
| Language | Every M04 screen and system text in English and Hindi | NFR-07 |
| Audit | Price and override changes audited in the same transaction | NFR-03 |
| Constraint | React, NestJS, PostgreSQL, modular monolith (**assumes** DEC-002, 003, pending client validation) | NFR-09 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-26 | Service area, "near me" radius, delivery window | 4.6.3: rules `search.radius_km` and `service.area` Pending; NotSet radius refuses discovery |
| G-13 | Ranking factors, minimum sample, manipulation | 4.6.6: `listing.ordering` is a Pending rule; richer exposure schemes not specified |
| G-32 | When a new price starts for a renewing subscriber | 4.5.3 to 4.5.5: month-aligned effective date and a notice rule; renewal window Pending (M06) |
| G-34 | Language of cook-authored menu | 4.9.2: localized values; no decision |
| G-29 | Timeline (menu lock, missing check) | 4.3.6, 4.3.8: rules Pending |
| G-20 | Festival days | Not handled |
| G-17 | Tax treatment of the price | 4.5.11: not specified |
| G-27 | Retention of photos and menu history | Not specified; snapshot retention configurable |
| G-37 | Holiday change after menus or reservations exist | 4.1.2: flagged only |
| Q11 | Capacity by diet type | If the client wants it, Dish tags are the input; not designed here |
| Q5 | Commission inside or on top of the listed price | M04-P1 assumes the listed price is what the Customer pays |
| **NEW-M04-1** | One price per Cook, or weekday variation or tiers | M04-P1 |
| **NEW-M04-2** | Price notice versus the renewal window | M04-P3: independent rule; FDE/client to align |
| **NEW-M04-3** | Menu change after the lock and notifying subscribers | 4.3.7: Ops only; notification undefined |
| **NEW-M04-4** | What the Customer receives when the Cook publishes no menu | 4.3.8: alert only |
| **NEW-M04-5** | Legal status of allergen and diet labels (Cook's declaration; disclaimers) | M04-P7: declaration required; wording needs legal review (G-27) |
| **NEW-M04-6** | Filter semantics (all days versus any day) and veg or non-veg categories | M04-P10; links NEW-M02-1 |
| **NEW-M04-7** | Whether the price is tax-inclusive | 4.5.11 |
| **NEW-M04-9** | Whether discovery needs sign-in | 5.4: assumed sign-in required |
| X-10 | [BKL] estimates low | M04 scope exceeds 35 draft hours; re-estimate after Approval |
| **X-M04-1** | [BKL] C-03 "changes apply to future periods only" does not say when | Read with DEC-024 as month-aligned (M04-P2) |
| **X-M04-2** | module-breakdown M04 Calls list shows M02 for addresses only; M04 also needs M02's diet vocabulary and preferences | Section 7.2 |
| **NEW-M04-10** | **Closed.** Was: M14 defined no "new cook" flag. Now M14-P18 defines it (`isNew`, rule `rating.new_cook_days`, Proposed default 30 days, M14 NEW-M14-8) and M04 shows a "New" label from it; ordering is by `rankingScore` alone (no `new_cook_first` key) | 4.6.6, 4.6.7, M04-P14. Whether new Cooks need a boost beyond the Unrated score is M14's NEW-M14-8 |
| **NEW-M04-11** | **Closed.** Was: exact field spellings of M14's payload unconfirmed (`averageHundredths`, `summaryVersion` separate). Now M04 uses M14's names exactly: `averageRating`, `isNew`, `summaryVersion` and `asOf` inside `summary` | M04-P14, 7.1.1 |
| **NEW-M04-12** | **Open for M05 only** (ratings closed: M14 sends `summaryVersion` and `asOf`, M04-P14). M05's availability push has no `asOf` or sequence, so a late retry could overwrite a newer item; also M05 4.10.1 says M04 merges Cook leave days from M03, which M04 does not do and its call list (7.2) does not allow without a `GetUnavailableDates` call | M04-P13, M04-P19: Proposed that M04 uses receipt time when no `asOf` and does not merge leave (callers check M03). M05 to add `asOf`; FDE to rule on leave in discovery |
| **NEW-M04-13** | M11 evaluates diet and allergens itself from `GetMenu` and does not call `CheckMenuCompatibility`; M05's snapshot calls the tag IDs "M04 catalogue IDs" though they are M02's vocabulary | 7.1.2, M04-P20: M11 to choose one evaluation path (the check is fail-closed capable); M05 wording to say M02 |

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`; calendar tests supply a fixed holiday list. Tests run against a real PostgreSQL.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | A Menu day cannot be created on a Saturday, Sunday or holiday (fixed calendar); adding Saturday to `calendar.working_weekdays` effective a future date allows a Menu day for Saturdays on and after it | 4.1.2, M01 AC-12 |
| AC-02 | Publishing refuses a day with no Dish or with a Dish lacking an allergen declaration, listing the missing items; "none declared" counts as a declaration; a published Menu day shows tags and declaration as snapshots | 4.1.4, 4.2.3, M04-P7 |
| AC-03 | Editing or retiring a Dish after publication does not change any published or past Menu day (snapshot test) | M04-P5 |
| AC-04 | Copy last week: from a source week with Monday to Friday days and a holiday on Wednesday in the target week, the target has Draft days for Monday, Tuesday, Thursday, Friday, none for Wednesday, nothing published, photos shared, Retired Dishes skipped and reported | 4.3.3 |
| AC-05 | Lock: with `menu.lock_time` of 1 working day before at 18:00 (fixed clock), a Cook can publish and edit date D at 17:59 on the previous working day and cannot at 18:00; Ops can with a reason and an audit entry in category `override`; the change creates a new version and publishes `MenuPublished` | 4.3.6, 4.3.7 |
| AC-06 | `menu.lock_time` NotSet: publishing and editing are refused for the Cook; reading and discovery still work | 4.3.6, M01-P3 |
| AC-07 | Re-publishing after an edit before lock stores version 2, keeps version 1 readable, and `GetMenu` returns version 2; `MenuPublished` is published for each publication | 4.3.4 |
| AC-08 | Missing-menu job: a Listable Cook with no published day for a date whose lock has passed produces one `MenuMissing`; re-running the same business date produces none; a Cook with a published day produces none | 4.3.8, M01 AC-19 |
| AC-09 | Price: with Cook price version V1 effective 2027-01-01, creating V2 effective 2027-01-15 is rejected (not a month start); effective 2027-02-01 accepted when notice permits; `GetPrice` on any date in January returns V1 with its ID and on 2027-02-01 returns V2 | 4.5.2, 4.5.3 |
| AC-10 | Price lead time: with `price.min_notice_working_days` = 5 and a fixed calendar, a version whose start is 4 working days away is rejected showing the earliest permitted month start; 5 working days is accepted; 0 accepts any later month start; NotSet rejects (except the first version) | 4.5.4 |
| AC-11 | First version: a Cook with no version can save a price effective today or any later date; a second version obeys month alignment; the database rejects a second `is_initial` version and any non-month-start version that is not initial, even with the application bypassed | 4.5.5, 6.2 |
| AC-12 | A price change never alters an active period: after creating a Scheduled version for next month, `GetPrice` for every date this month is unchanged (property test over all dates) | BR-08, DEC-012 |
| AC-13 | Scheduled version can be cancelled; the row remains Cancelled with reason and audit entry; `GetPrice` ignores it; a Current or past version has no cancel path | 4.5.6 |
| AC-14 | Two non-cancelled versions of one Cook with the same effective date are rejected by the database; two concurrent saves yield one success and one stale rejection | 4.5.7, 5.2 |
| AC-15 | No cap, floor or approval: a 1-rupee price and a 100,000-rupee price are accepted (positive integer paise); zero or negative rejected; Ops cannot create a version without a reason and the audit entry shows the Ops actor and the Cook | 4.5.8, 4.5.9, M04-P4, BR-07 |
| AC-16 | No version covering a date returns NotPriced; a Cook with no current price is not Listable | 4.5.2, M04-P9 |
| AC-17 | `PriceChanged` is published once for creation and once for cancellation, in the same transaction as the change (a forced failure rolls back both) | 4.5.10 |
| AC-18 | Discovery inclusion: a Cook is returned only when Active, priced for the date, and with a published day in the listing window; Paused, Deactivated, unpriced and no-menu Cooks are absent; no Cook is excluded because of rating or ordering | M04-P9, DEC-009 |
| AC-19 | Radius: with `search.radius_km` set and fixed coordinates, Cooks beyond the radius are excluded and distances are straight-line to 0.1 km; NotSet radius refuses discovery with a localized message; outside a set `service.area` returns the empty result with the area message | 4.6.3, M04-P11 |
| AC-20 | Diet filter: a required tag matches only Cooks whose every Dish of every published day in the window carries it; an excluded allergen removes a Cook with any Dish containing it; a Dish with "none declared" does not match an allergen exclusion that it does not contain but is flagged "declared none" in detail | M04-P10 |
| AC-21 | Preferences: with allergy state Not answered no allergen filter applies and the answer prompt is shown; with None no allergen filter; with Has allergies the selected allergens are applied; "use my preferences" is on by default only when preferences exist | 4.6.4 |
| AC-22 | Ordering: with `listing.ordering` = [availability_first, rating_desc, distance_asc] and a fixed data set (including Unrated Cooks pushed with M14's `rankingScore` from `ranking.unrated_score`, and a Cook with `isNew` true whose position is the same as with `isNew` false), the order matches the expected list; ties break by Cook ID; changing the rule version effective tomorrow changes the order tomorrow and not today; a Cook with a low `rankingScore` still appears; a rule value containing `new_cook_first` is rejected as an unknown key | 4.6.6, DEC-009, M04-P12 |
| AC-23 | `listing.ordering` NotSet refuses discovery; it appears in the launch-readiness report with the other M04 `launchCritical` rules | 4.6.6, M01 5.10 |
| AC-24 | Availability summary: after M05 (stub) pushes items `{date, band, maximum, remainingNew, capacitySet}` with Open, Limited, Full, the list shows the band; `maximum`, `remainingNew` and `capacitySet` are returned to the Cook and Ops views and never in a Customer response; a push with an older `asOf` (or an earlier receipt time when none is sent) for the same (Cook, date) is ignored; a date with no item or a stale item shows Unknown, never Open; Unknown Cooks still appear; M04 derives no band from `remainingNew` (a push of band Open with `remainingNew` 0 stays Open) and reads no `capacity.low_threshold_bps`; only M05 may push (another caller is refused with `NotPermitted`) | 4.7.1, M04-P13 |
| AC-25 | Rating summary: after M14 (stub) pushes the payload (`visibleCount` 3, `averageRating` 433, `showAverage` true, `isUnrated` false, `isNew` false, `rankingScore` 433, `summaryVersion` 1, `asOf` 2027-03-31T10:00), the average 4.33 is shown; a push with `showAverage` false and `isUnrated` true shows "not enough ratings" and the Cook sorts by its `rankingScore`; M04 performs no calculation (changing `visibleCount` alone does not change `showAverage`); a push with `summaryVersion` not greater than stored returns `IgnoredStale` and changes nothing; a push with a greater `summaryVersion` but an older `asOf` also returns `IgnoredStale`; `showAverage` true with null `averageRating`, `showAverage` equal to `isUnrated`, or a payload missing `isNew` or `asOf`, returns `InvalidPayload`; a push with `isNew` true shows the "New" label in list and detail and does not change the order; `rankingScore` never appears in a Customer response; only M14 may push | 4.7.3, M04-P14 |
| AC-26 | Detail view shows the published days of the current and next weeks with tags and declarations, the current price and a scheduled change with its date, per-day availability, conflict markers against a stub customer preference, and "menu not yet published" for an empty day | 4.8 |
| AC-27 | `CheckMenuCompatibility` takes tag ID sets and returns Compatible, Incompatible with reasons (`MissingDietTag` or `ContainsAllergen` with the tag ID), or Unknown for each of: all Dishes carry required tag; one Dish lacks it; one Dish contains an excluded allergen; no published day; an unknown tag ID returns `UnknownTag`; passing label text instead of IDs is not possible; a snapshot of M05 (`dietTagIds[]` mapped to `requiredDietTagIds`, `allergenIds[]`, M05's field name, mapped to the check's parameter `excludedAllergenTagIds`) is accepted as is | 7.1.1, M04-P17, M04-P20 |
| AC-28 | `GetMenu` returns the current published version with snapshot items and version number, or NotPublished; M05 can store the version number | 7.1 |
| AC-29 | Cook-authored text saved in English only shows in English to a Hindi user; saved in both shows each in the user's locale; tag labels and status text render in both languages; a Dish name is not machine-translated | 4.9, M04-P15 |
| AC-30 | Call graph: a static check finds M04 calls only M01, M02, M03 and the maps port; no call to M05 or M14; no read of `skip.cutoff`; no system clock | 7.2, DEC-050, M01 AC-22 |
| AC-31 | Photos: stored in `media`; the Cook app compresses before upload; an oversize or wrong-type upload is rejected with a localized message; a Dish without a photo can be published | M04-P16, M01 AC-20 |
| AC-32 | A scan of logs and audit finds no personal data beyond IDs; the customer-facing responses of `SearchCooks` and the detail view contain no Kitchen address, pickup note or phone | NFR-04, M03-P7 |
| AC-33 | `SearchCooks` with `forDate` three weeks ahead: a Cook with a Pause effective before that date is absent, a Cook with a price version starting before that date is priced at that version, the listing window is the week of `forDate` and the next, and the order follows the `listing.ordering` version effective on `forDate`, final tie by Cook ID; `forDate` in the past is refused; with the default the result equals a search for today; a coordinate-pair location needs no call to M02 | 4.6, M04-P19 |
| AC-34 | `SearchCooks` for M11 returns the same order twice for the same inputs (deterministic), including ties by Cook ID; the result carries `evaluatedFor` and does not exclude a Cook on Leave (M11 checks M03) | M04-P12, M04-P19 |
| AC-35 | Diet and allergen data in `GetMenu` and `SearchCooks` appear only as tag IDs; a Dish saved with a tag ID that is not in the M02 catalogue is rejected | M04-P20 |
| AC-36 | Availability for a date: M05 (stub) has pushed bands for the next 10 working dates; `SearchCooks` with `forDate` inside the horizon returns that date's band per Cook; with `forDate` beyond the horizon returns Unknown for every Cook, all Cooks still appear, and `hideFull` removes only Cooks with band Full | 4.6.5, M04-P19 |
| AC-37 | `SearchCooks` for M11 with the meal's coordinate pair, `forDate` and ID-set filters returns the Listable Cooks in `listing.ordering` order; a Cook with band Full for that date is still returned when `hideFull` is not set; M04 makes no call to M02 or M05 | M04-P19, 7.1.2 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| FR-11, DEC-011, [BKL] C-02 | 4.1 to 4.4 | AC-01..08 |
| FR-13, BR-07, DEC-013, [BKL] C-03 | 4.5 | AC-09..17 |
| BR-08, DEC-012, DEC-024, DEC-056 | 4.5.3 to 4.5.5 | AC-09, 11, 12 |
| FR-01, [BKL] S-02 | 4.6 | AC-18..23 |
| FR-06, CALL 00:01:29 | 4.2, 4.6.4 | AC-02, 20, 21 |
| BR-14, DEC-009, DEC-045 | 4.6.6, 4.7.3 | AC-22, 25 |
| [BKL] S-03 | 4.8 | AC-26 |
| DEC-050 (push summaries) | 4.7, 7.2 | AC-24, 25, 30 |
| NFR-07, DEC-006 | 4.9 | AC-29 |
| NFR-03 | 4.10 | AC-05, 15, 17 |
| NFR-06 | 4.4 | AC-31 |
| NFR-04 | 4.8, 7.3 | AC-32 |
| G-26 | 4.6.3 | AC-19 |
| G-13 | 4.6.6 | AC-22, 23 |
| Audit item 11 (rating payload from the producer M14; `isNew`, `asOf`) | 4.7.3, M04-P14 | AC-22, 25 |
| Audit item 12 (availability band) | 4.7.1, M04-P13 | AC-24, 36 |
| Audit item 14 (structured tag IDs) | 7.1.1, M04-P20 | AC-27, 35 |
| Audit item 30 (`SearchCooks` with `forDate`) | 4.6.1, 7.1.1, M04-P19 | AC-33, 34, 36, 37 |

## 12. Approval

### 12.1 Changes to other documents proposed by this spec (apply only after approval)
| # | Document | Change |
|---|---|---|
| C-1 | module-breakdown section 3 (M04) | Calls M02 also for `ListDietTags` and `GetDietPreferences`; provides `CheckMenuCompatibility`, `CheckServiceArea`; `GetMenu` and `GetPrice` return version identifiers; restrict `SetAvailabilitySummary` to M05 and `SetRatingSummary` to M14 |
| C-2 | module-breakdown section 5 | Add `MenuMissing`; define payloads of `MenuPublished`, `PriceChanged` |
| C-3 | M01 spec 4.1.9 | Add `price.min_notice_working_days`, `menu.lock_time`, `menu.missing_check_time`, `search.radius_km`, `service.area`, `listing.ordering` (owner M04) |
| C-4 | M05 spec | Push `SetAvailabilitySummary(cook, items[{date, band, maximum, remainingNew, capacitySet}], asOf?)` with the band mapped by M05's `capacity.low_threshold_bps` (already so in M05 4.10.1; add `asOf`); store the menu version on the order; M06 spec: snapshot price amount and version ID |
| C-5 | M14 spec | None required: M04 adopts M14's final payload (4.7.3): `visibleCount`, `averageRating`, `showAverage`, `isUnrated`, `isNew`, `rankingScore`, `summaryVersion`, `asOf` (NEW-M04-10 and NEW-M04-11 closed) |
| C-6 | glossary | Add Dish, Menu day, Price version, Listable, Menu lock |

### 12.2 Registers (to be entered by the FDE; this spec does not edit them)
New gaps NEW-M04-1..7, 9..13; conflicts X-M04-1, 2. New client questions: **Q-M04-1** Can a cook offer more than one price (for example by weekday or a premium meal), and is the price the customer pays inclusive of tax and of Dabba's commission? **Q-M04-2** How many days before a month starts must a cook set a new price, and should customers be told before they renew? **Q-M04-3** What time should a cook's menu for tomorrow be fixed, and what should happen if a cook has not published a menu by then? **Q-M04-4** If a menu changes after customers have subscribed or the cutoff has passed, who tells them? **Q-M04-5** Should a vegetarian filter apply when only some days are vegetarian? Which diet categories and allergens must be shown, and what wording should Dabba use about the cook's own declaration? **Q-M04-6** May a customer browse cooks before signing in?
New risks: **R-M04-1** A wrong or missing allergen declaration harms a customer (cook error); mitigation: explicit declaration (M04-P7), Cook's declaration shown as such, legal wording (G-27). **R-M04-2** Month-aligned prices may cause cooks to underprice for a full month after cost rises; mitigation: notice rule is a configurable rule; the client may prefer mid-month changes (FDE alternative in M04-P2).

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M04-P1..P20 | Proposed; to be approved, changed or rejected by the FDE. M04-P2 (month alignment) needs a specific ruling because it interprets DEC-012 |
| New event `MenuMissing`; defined payloads | Proposed; add to module-breakdown on approval |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Update `docs/05-traceability/matrix.md`; record decisions; apply 12.1; then wave 2 (M09 first) |

### 12.3 Changes after cross-spec audit (2026-12-17)
Source: `_cross-spec-audit.md` items 11, 12, 14, 30. Only this spec was edited here; callers align to 7.1.1.
| Audit item | Change in M04 | Status |
|---|---|---|
| 11 | **Re-done in the third pass against M14's final text:** M04 adopts M14's payload exactly: `visibleCount`, `averageRating`, `showAverage`, `isUnrated`, `isNew`, `rankingScore`, `summaryVersion`, `asOf`, pushed as `SetRatingSummary(cook, summary)`. Was: `averageHundredths`, `summaryVersion` as a separate parameter, `isNew` and `asOf` rejected, no "New" label. `rating_desc` sorts on `rankingScore`; `isNew` drives a "New" label only; `asOf` and `summaryVersion` reject a stale push (M04-P14; 4.6.6; 4.6.7; 4.7.3; AC-22, AC-25) | Proposed. NEW-M04-10 and NEW-M04-11 closed; M14 `rating.new_cook_days` is itself Proposed (NEW-M14-8) |
| 12 | `SetAvailabilitySummary(cook, items[{date, band, maximum, remainingNew, capacitySet}], asOf?)` uses M05's pushed fields; M05 maps slots to the band with its rule `capacity.low_threshold_bps` (was named `capacity.low_threshold_basis_points` here and `status`/`remaining`); M04 keeps no threshold (M04-P13; 4.7.1; AC-24) | Proposed. M05 sends no `asOf` (NEW-M04-12) |
| 14 | Diet and allergen data are M02 tag IDs only; `CheckMenuCompatibility(cook, date, {requiredDietTagIds[], excludedAllergenTagIds[]})`; mapping from M05's snapshot `dietTagIds[]` and `allergenIds[]` stated; `GetMenu` items carry ID sets (M04-P20; 7.1.1; AC-27, AC-35). M11 does not call the check (NEW-M04-13) | Proposed |
| 30 | `SearchCooks(location, filters, forDate, paging)` (Proposed addition by M04 as provider): ordering rule and what is returned for a date given M05's push (band for that date, or Unknown beyond M05's horizon; Full Cooks still returned) added; M03 `ListActiveCooks(asOfDate)` used (M04-P19; 4.6.1, 4.6.5; AC-33, 34, 36, 37) | Proposed |

Rule keys owned by M04 (unchanged; all Pending and `launchCritical`): `price.min_notice_working_days` (count, working days), `menu.lock_time` (whole working days before the menu date plus time of day IST), `menu.missing_check_time` (time of day IST), `search.radius_km` (kilometres), `service.area` (structured, shape Pending), `listing.ordering` (ordered list of sort keys). M04 reads no rule owned by another module (`capacity.low_threshold_bps` is M05's, `rating.min_count` and `ranking.unrated_score` are M14's). Event payloads unchanged. New proposals M04-P19, M04-P20 and gaps NEW-M04-10..13 are to be entered in the registers by the FDE.

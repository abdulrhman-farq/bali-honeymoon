# Bali Honeymoon Website — Build-Ready Specification

> **Purpose:** A single, private, two-person website for one couple to plan, track, remember, and reflect on their Bali honeymoon. This document is the implementation blueprint. It does **not** include code; it defines what to build so a designer and developer can implement without guessing.
>
> **Scope rule:** Implement exactly the modules below. No extra features. Where the request is ambiguous, the simplest valid interpretation is chosen and the remaining decisions are listed in **§13 Open Questions**.

---

## Table of Contents

1. [Product Summary & Principles](#1-product-summary--principles)
2. [Sitemap + Page-by-Page Breakdown](#2-sitemap--page-by-page-breakdown)
3. [Recommendations Module](#3-recommendations-module)
4. [Reservations Tracker Module](#4-reservations-tracker-module)
5. [Memories Module](#5-memories-module)
6. [Diary Module (His / Hers)](#6-diary-module-his--hers)
7. [Playlist Module](#7-playlist-module)
8. [Roles & Privacy](#8-roles--privacy)
9. [Data Model](#9-data-model)
10. [User Flows](#10-user-flows)
11. [Notifications Catalog](#11-notifications-catalog)
12. [Non-Functional Requirements](#12-non-functional-requirements)
13. [Open Questions](#13-open-questions)

---

## 1. Product Summary & Principles

| Item | Definition |
|---|---|
| **Product** | A private honeymoon companion website for **exactly two people** (a couple). |
| **Primary jobs** | Plan the trip (itinerary), discover romantic options (recommendations), keep logistics straight (reservations), preserve memories (media), reflect privately then share (diary), and collect songs (playlist). |
| **Users** | Two named accounts only: **"His"** and **"Hers."** No guests, no admin tier beyond these two, no public access. |
| **Tone (UX writing)** | Warm, intimate, calm. Short sentences. Use the couple's names where possible (set in Settings). Never clinical. Empty states should feel inviting, not like errors. |
| **Trip context** | One trip ("Bali Honeymoon") with a fixed start date and number of days. The whole app is scoped to this single trip. |

### Core principles
1. **Two people, full trust, but private-by-default reflection.** The diary lets each person write privately, then reveals on their own terms. Everything else (itinerary, recommendations, reservations, memories, playlist) is **shared and visible to both**.
2. **No vendor integrations.** Booking links, Spotify/Apple/YouTube links, and maps are **stored and displayed as links/placeholders only**. The app never calls a third-party API.
3. **Read receipts are a feature, not surveillance creep.** They exist only in the Diary, only between these two people, and are explained in plain language.
4. **Simplicity over completeness.** When in doubt, fewer fields and fewer states.

---

## 2. Sitemap + Page-by-Page Breakdown

### 2.1 Sitemap

```
/ (Home)
├── /overview            Trip Overview
├── /itinerary           Day-by-Day Itinerary
│   └── /itinerary/:day  Single day detail
├── /recommendations     Recommendations (filter by category)
│   └── /recommendations/:id  Single recommendation detail
├── /reservations        Reservations tracker
│   └── /reservations/:id     Single reservation detail
├── /memories            Memories vault (albums by day)
│   └── /memories/:albumId    Single album / day gallery
├── /diary               Diary (His / Hers)
│   └── /diary/:day      Single day diary (entries + replies)
├── /playlist            Honeymoon playlist
├── /settings            Settings (accounts, privacy, export, lock)
└── /help                Help / how-to
```

Global navigation (persistent): **Home · Overview · Itinerary · Recommendations · Reservations · Memories · Diary · Playlist**. **Settings** and **Help** live in a top-right menu under the user's avatar/name.

### 2.2 Page-by-page

#### Home (`/`)
- **Goal:** A warm landing dashboard that orients both people.
- **Contents:**
  1. Hero greeting using both names + trip title + countdown ("X days until Bali" before trip; "Day N of M" during; "X days of memories" after).
  2. **Today card** (during trip): today's itinerary summary + today's reservations + a "Write today's diary" button.
  3. Quick-access tiles: Itinerary, Memories, Diary, Playlist.
  4. **Diary nudge:** "Hers wrote an entry you haven't opened" / "His left a reply" (links into Diary). Driven by read receipts (see §6).
  5. Recent memories strip (latest 6 thumbnails).
- **Empty state:** Before any data, show a friendly setup checklist linking to Itinerary, Recommendations, Playlist.

#### Trip Overview (`/overview`)
- **Goal:** The big picture in one screen.
- **Contents:**
  1. Trip name, dates, number of days, destination notes (free text).
  2. **Itinerary at a glance:** a vertical list of all days with one-line summaries (links to each day).
  3. **Reservation summary:** count + total cost (sum of `cost`), next upcoming reservation.
  4. **Budget snapshot:** total reservation cost only (no separate budgeting feature — derived value).
  5. **Counts:** memories uploaded, diary entries written, songs in playlist.
- **Edit:** Trip name, dates, day count, and destination notes editable here (either account can edit).

#### Day-by-Day Itinerary (`/itinerary`, `/itinerary/:day`)
- **List view (`/itinerary`):** Days 1…M as cards. Each card: date, day title, count of itinerary items, count of linked reservations, count of memories, diary status (✍️ written / ◻️ empty per person).
- **Day detail (`/itinerary/:day`):**
  1. Day header (date, editable title, free-text day note).
  2. **Itinerary items** — ordered list. Each item: time (optional), title, location note, type tag (e.g., Travel, Meal, Activity, Rest), free-text note, optional link to a saved Recommendation, optional link to a Reservation.
  3. Add / reorder / edit / delete items (drag handle for reorder).
  4. Cross-links: "Reservations on this day," "Memories from this day," "Diary for this day," "Songs for this day."
- **Visibility:** Shared (both see and edit).

#### Recommendations (`/recommendations`, `/recommendations/:id`)
- See **§3** for full content model. List view supports filtering by **category** and a "Saved/Shortlisted" toggle. Detail view shows all recommendation fields plus "Add to Itinerary" and "Create Reservation from this."

#### Reservations (`/reservations`, `/reservations/:id`)
- See **§4**. List view: table sorted by date/time, status chips. Detail view: all fields + attachments + linked itinerary day.

#### Memories (`/memories`, `/memories/:albumId`)
- See **§5**. Vault landing shows albums (one album per day by default + an "Unsorted" album). Album view shows the grid with captions/tags and the highlight-reel entry point.

#### Diary (`/diary`, `/diary/:day`)
- See **§6**. Landing shows a per-day list with His/Hers status and unread badges. Day view shows the two private entries (subject to visibility rules), optional shared note, and threaded replies.

#### Playlist (`/playlist`)
- See **§7**. Single page: the shared list of songs with mood-tag filters, ordering controls, optional per-day grouping toggle, and per-song notes/links.

#### Settings (`/settings`)
- **Sections:**
  1. **Accounts:** display names ("His"/"Hers" labels + each person's name), avatar/initials, change password.
  2. **Sessions & devices:** list active sessions, sign out a session, sign out everywhere (see §8).
  3. **Privacy:** explanation of diary read receipts (read-only informational; receipts are always on for diary — see §6.4 and Open Questions).
  4. **Notifications:** toggle in-app notification categories (diary opened, reply received, etc. — see §11).
  5. **Export / Backup:** download a full export (see §8.4).
  6. **Emergency lock / Breakup mode:** the lock controls (see §8.5).
- **Edit rights:** Each account edits only its own name/avatar/password; trip-level settings editable by both.

#### Help (`/help`)
- Static how-to content: how each module works, plain-language explanation of diary read receipts and visibility, how export works, and what emergency lock does. No support ticketing.

---

## 3. Recommendations Module

### 3.1 Categories (fixed set)
1. Hotels / Villas
2. Restaurants
3. Beaches
4. Spas
5. Activities
6. Sunsets
7. Photography Spots

> These seven are the only categories. No custom categories (keeps it simple).

### 3.2 Fields per recommendation

| Field | Type | Required | Notes |
|---|---|---|---|
| `name` | text | Yes | Place / experience name. |
| `category` | enum (the 7 above) | Yes | |
| `whyRomantic` | long text | Yes | The editorial "why this is romantic" blurb. |
| `bestTime` | text | No | e.g., "Golden hour ~17:30", "Weekday lunch". |
| `mapNotes` | text | No | Area/landmark guidance, e.g., "Uluwatu, south cliffs near temple." **No live map embed** — text + optional `mapLink`. |
| `mapLink` | url (placeholder) | No | Stored/displayed only; not validated against a map provider. |
| `budgetMin` | number (currency) | No | Lower bound. |
| `budgetMax` | number (currency) | No | Upper bound. Display as range "Min–Max" or "—" if empty. |
| `bookingLink` | url (placeholder) | No | Stored/displayed only. Labeled "Booking link." |
| `shortlisted` | boolean | No | "Saved/Shortlisted" toggle for couple's picks. Default false. |
| `notes` | long text | No | Free notes either person adds. |

### 3.3 Behavior
- Either account can add, edit, shortlist, or delete recommendations (shared content).
- From a recommendation detail page, two actions:
  - **Add to Itinerary** → opens "add itinerary item" prefilled with name + map notes, asks which day.
  - **Create Reservation from this** → opens "add reservation" prefilled with `what = name`, `location = mapNotes`.
- List view filters: by category, and by shortlisted (on/off).

### 3.4 Per-category UX-writing guidance (for the designer's placeholder copy)
For each category, the "why romantic" prompt label nudges intimate framing:
- **Hotels/Villas:** "Why you'll love waking up here."
- **Restaurants:** "Why this dinner will feel special."
- **Beaches:** "Why this shore is yours."
- **Spas:** "Why this is your reset together."
- **Activities:** "Why this adventure brings you closer."
- **Sunsets:** "Why this view is worth the timing."
- **Photography Spots:** "Why this frame is worth keeping."

> These are **placeholder prompts only**; no category-specific data fields beyond §3.2.

---

## 4. Reservations Tracker Module

### 4.1 Fields per reservation

| Field | Type | Required | Notes |
|---|---|---|---|
| `what` | text | Yes | What is reserved (hotel night, dinner, tour, transfer). |
| `dateTime` | datetime | Yes | Date and time of the reservation. |
| `confirmationNumber` | text | No | Confirmation / booking reference. |
| `location` | text | No | Address or area note. |
| `cost` | number (currency) | No | Total cost. Used for Overview total. |
| `cancellationPolicy` | long text | No | Free text: deadline, penalty, "free until DD/MM." |
| `attachments` | file[] | No | PDFs/images (vouchers, tickets). Stored in app storage. |
| `linkedDay` | reference → TripDay | No | Auto-suggested from `dateTime`; editable. |
| `linkedRecommendationId` | reference → Recommendation | No | If created from a recommendation. |
| `status` | enum | No | `Planned`, `Confirmed`, `Cancelled`. Default `Planned`. Manual; no integration. |

### 4.2 Behavior
- List view: sortable table by `dateTime`; status chip; quick filter by status; total cost shown in footer.
- Detail view: all fields + attachment thumbnails/downloads + link to the linked itinerary day.
- Either account can create/edit/delete (shared).
- **Attachments:** uploaded to the app's own storage. Show file name, size, type icon, download/view. Max size and allowed types in §12.
- **Reminders:** out of scope as push/email. Upcoming reservation surfaced on Home/Overview only (derived, no scheduler).

---

## 5. Memories Module

### 5.1 Structure
- **Albums:** One album auto-created per **TripDay** (named by date/day title). Plus a permanent **"Unsorted"** album for items with no day.
- **MediaItem:** a photo or video uploaded by either person.

### 5.2 Fields per MediaItem

| Field | Type | Required | Notes |
|---|---|---|---|
| `file` | image/video | Yes | Stored in app storage. |
| `type` | enum `photo`/`video` | Yes | Derived from file. |
| `albumId` | reference → album (day or Unsorted) | Yes | Defaults to the day chosen at upload, else Unsorted. |
| `caption` | text | No | |
| `tags` | text[] | No | Free-form tags (e.g., "beach", "us", "sunset"). |
| `uploadedBy` | reference → User | Yes | Auto. |
| `createdAt` | datetime | Yes | Auto. |
| `favorite` | boolean | No | Used by highlight-reel logic. Default false. |

### 5.3 Behavior
- Upload one or many files; choose a day (album) or leave Unsorted.
- Album grid: thumbnails, caption on hover/tap, tag chips, filter by tag within an album.
- Either account can upload, caption, tag, favorite, move between albums, or delete (shared).
- Move item between days = change `albumId`.

### 5.4 Highlight Reel (selection logic only — no editing)
> The "highlight reel" is a **curated read-only view**, not a video editor. It simply **selects and orders** existing MediaItems for a slideshow-style display.

**Selection logic (in priority order):**
1. Include every item with `favorite = true`.
2. If fewer than **N = 20** favorites, fill remaining slots with the most recent items by `createdAt`, skipping ones already included.
3. Cap total at **N = 20** items.
4. Ensure spread across days: if more than 20 favorites exist, take favorites round-robin across days (one per day in rotation) until 20 reached, so no single day dominates.

**Ordering of the reel:**
- Chronological by `createdAt` (earliest → latest), so the reel reads like the trip's story.

**Display:**
- Full-screen sequential view with caption overlay; manual next/prev. **No transitions engine, no export, no audio sync** (a song *can* be displayed alongside as a suggestion via the playlist link, but nothing is rendered/encoded).

---

## 6. Diary Module (His / Hers)

This is the emotional core. It must translate *"I should know when she opens it / she should know when I open it"* into precise, predictable UX.

### 6.1 Per-day structure
For each TripDay there are up to three artifacts:
1. **His private entry** — written by His account.
2. **Her private entry** — written by Hers account.
3. **Optional shared note** — a single note for the day either can write/edit; always visible to both.

Plus **threaded replies** attached to an entry (see §6.5).

### 6.2 Visibility rules (the simplest valid model)

> **Decision:** A private entry becomes visible to the partner **the moment its author publishes it.** "Private" means *authored solely by that person and not co-editable* — it is **not** hidden from the partner after publishing. This is the simplest interpretation that makes "open/read receipts" meaningful. (A draft-only / time-locked alternative is listed in Open Questions.)

| Artifact | Author | Visible to author | Visible to partner | Editable by partner |
|---|---|---|---|---|
| His entry | His | Always | After His **publishes** it | No |
| Her entry | Hers | Always | After Hers **publishes** it | No |
| Shared note | Either | Always | Always | Yes |

**Draft state:** While `status = draft`, only the author sees it. The partner sees "Hers hasn't written today yet" (or "is writing…" is **not** shown — no live presence, keeps it simple). On **Publish**, `status = published`, `publishedAt` set, and the entry becomes readable by the partner; this is what can later be "opened."

### 6.3 Open / Read receipts — exact behavior

A **ReadReceipt** records that **the partner opened (viewed) a published entry.**

**What counts as "opened":** The partner navigates to the day's diary view **and the entry is rendered on screen** (the entry is the focus of the view). Scrolling past in a list does **not** count; opening the day detail where the full entry text is shown **does** count. First open sets `firstOpenedAt`; every subsequent open updates `lastOpenedAt` and increments `openCount`.

**Who sees what, where, and when:**

| Viewer | What they see about His entry | Where | When it updates |
|---|---|---|---|
| **His (author)** | Status of *his own* entry: "Hers opened this · {relative time}" or "Hers hasn't opened this yet." Plus open count if >1: "Opened 3 times, last {time}." | Under his entry on `/diary/:day`; summarized as a badge on the Diary list and a Home nudge. | Real-time on next page load / refresh after Hers opens. No live socket required; refresh-based is acceptable (see §12). |
| **Hers (reader)** | A subtle "Seen by you {time}" marker on His entry once she's opened it, so she knows he can see she's read it. | Under His entry. | Set on her first open. |

The mirror applies symmetrically for Her entry (Hers is author, His is reader).

**Plain-language summary shown in Help & Settings:**
> "When you publish your diary entry, your partner can read it. The moment they open it, you'll see *'Opened · just now.'* And when you open theirs, they'll see that you've read it. Read receipts apply to diary entries only."

**No "unsend," no read-receipt opt-out** for diary (always on) — chosen for simplicity; opt-out is an Open Question.

### 6.4 Notification rules (diary)
In-app notifications (badges + Home nudges; see §11). Triggered:
1. **Partner published an entry you haven't opened** → "Hers wrote Day 4. Tap to read." Clears when you open it.
2. **Your published entry was opened by your partner** → "Hers opened your Day 4 entry." (Author-facing.)
3. **New reply on a thread you're part of** → "His replied to your Day 4 entry."

No email/SMS/push — in-app only (no scheduler/integration). See Open Questions for push.

### 6.5 Threaded replies
- Replies attach to a **published** entry (His or Hers) or to the **shared note**.
- A reply has: author, text, `createdAt`, and a parent (the entry, or another reply for one level of nesting).
- **Nesting depth:** **one level** (reply to entry, and reply to a reply — no deeper). Keeps threads readable for two people.
- Either person can reply to either entry once it's published.
- Replies also generate **ReadReceipts**? **Decision: No.** Read receipts apply to **entries only**, not replies (simplest). Replies instead trigger the "new reply" notification (§6.4 #3), which clears when the recipient opens the thread.
- Edit/delete: an author can edit/delete their own reply; deletion shows "reply removed" placeholder to preserve thread shape.

### 6.6 Diary day view layout
1. Day header (date / title, links back to itinerary day).
2. **Your entry** panel: write/edit (draft), Publish button, status line (publish time + partner-open receipt).
3. **Partner's entry** panel: if published, full text + "Seen by you" marker + reply thread; if not, empty-state copy.
4. **Shared note** panel: editable by both.
5. Reply composer under each published entry / shared note.

---

## 7. Playlist Module

A single shared honeymoon playlist. **No vendor integration** — links are stored and displayed only.

### 7.1 Fields per PlaylistItem

| Field | Type | Required | Notes |
|---|---|---|---|
| `title` | text | Yes | Song title (manual entry). |
| `artist` | text | Yes | Artist (manual entry). |
| `spotifyLink` | url (placeholder) | No | Stored/displayed only. |
| `appleLink` | url (placeholder) | No | Stored/displayed only. |
| `youtubeLink` | url (placeholder) | No | Stored/displayed only. |
| `moodTags` | enum[] | No | From fixed set: `sunset`, `dinner`, `beach`, `drive`. (Multi-select.) |
| `linkedDay` | reference → TripDay | No | Optional per-day association. |
| `order` | integer | Yes | Manual ordering within the playlist (and within a day group when grouped). |
| `notes` | text | No | Per-song note ("our first dance idea"). |
| `addedBy` | reference → User | Yes | Auto. |
| `createdAt` | datetime | Yes | Auto. |

> Mood tags are the fixed set **sunset / dinner / beach / drive** only (matches the request; no custom tags).

### 7.2 Behavior
- Add a song with title + artist (links optional).
- **Ordering:** drag-to-reorder; `order` persisted. Default sort = `order`.
- **Per-day association (optional):** a toggle "Group by day" switches the view between one flat ordered list and day-grouped sections; songs without a `linkedDay` appear under "Anytime."
- **Mood filter:** filter the list by one or more mood tags.
- Clicking a stored link opens it in a new tab (plain external link; app does nothing else).
- Either account can add/edit/reorder/delete (shared).

### 7.3 "Played / opened" activity log — **minimal, opt-in by necessity only**
> The request says include this **only if explicitly needed; otherwise keep minimal.** Decision: keep minimal. We log a lightweight **PlaylistActivity** record **only** for the action the app can actually observe without integration: **a user clicked a song's external link.**

| Logged event | When | Stored fields |
|---|---|---|
| `link_opened` | User clicks any of the three link fields | `playlistItemId`, `userId`, `linkType` (spotify/apple/youtube), `openedAt` |

- This is **not** "playback" (the app can't know if the song actually played — no integration). It's purely "this link was opened from here."
- Display: a tiny, optional "last opened by {name} {time}" line on the song row. **No notifications** for playlist activity.
- If even this is unwanted, it can be disabled — see Open Questions.

---

## 8. Roles & Privacy

### 8.1 Accounts (exactly two)
- Two fixed accounts: **His** and **Hers.** No self-service signup, no third user, no role hierarchy — both have equal edit rights to all shared content; each privately authors only their own diary entries.
- Account creation: seeded at setup (Settings shows the two; each sets their own name, avatar/initials, password).

### 8.2 Secure login
- Email + password (or username + password) with hashed+salted password storage (e.g., a modern KDF — bcrypt/argon2id; exact choice in §12).
- Login rate-limiting / lockout after repeated failures.
- **Optional second factor:** out of scope for v1 (Open Question) — keep simple, but design login screen to not preclude adding it.
- Sessions via secure, httpOnly cookies (or equivalent); CSRF protection on state-changing requests.

### 8.3 Device / session handling
- **Sessions list** in Settings: each entry shows device/browser, approximate location/IP (best-effort, optional), created time, last-active time, "current session" marker.
- Actions: **Sign out this session**, **Sign out everywhere** (invalidates all sessions but the current, or including current per choice).
- Session expiry: idle timeout + absolute max lifetime (values in §12).
- Changing password offers "sign out all other devices."

### 8.4 Export / Backup
- **Full export** (either account can trigger): a downloadable archive containing:
  - JSON of all structured data (trip, days, itinerary, recommendations, reservations metadata, diary entries + replies + receipts, playlist + activity).
  - All media files and reservation attachments in folders.
  - A human-readable `README` describing the contents.
- Export is **complete** (both perspectives included) — these two people share full trust; export is for backup, not for hiding.
- No scheduled/auto backup in v1 (manual download only). Auto-backup is an Open Question.

### 8.5 Emergency lock / Breakup mode
> Translate the emotional requirement into concrete, reversible/irreversible options. Two distinct controls:

**A. Emergency Lock (reversible).**
- Either account can trigger **Lock now.**
- Effect: immediately signs out **all sessions on both accounts** and requires re-login. Optionally requires a re-confirmation step (password) to unlock. Nothing is deleted.
- Use case: lost/stolen device, or wanting to freeze access fast.

**B. Breakup Mode (destructive, heavily guarded).**
- Either account can initiate, but it requires:
  1. Explicit typed confirmation (type a phrase, e.g., "DELETE EVERYTHING").
  2. A **prompt to export first** ("Download a backup before you do this?") with a one-click export.
  3. A final confirm.
- Effect (choose scope at confirm time):
  - **Soft:** locks the account out and hides all content from the initiating user's view but retains data for a **grace period (e.g., 30 days)** before permanent deletion — allows reversal.
  - **Hard:** permanent deletion of all trip data, media, diary, and accounts after the grace prompt.
- **Decision (simplest valid):** default to **Soft with a 30-day grace + offered export**, with a clearly labeled "Permanently delete now" sub-option. Exact grace length is an Open Question.
- Audit: the action and its initiator are recorded in the export/README if a backup was taken.

> **Important UX-writing note:** Breakup mode copy must be calm and non-judgmental, never playful. It is a serious, guarded action.

---

## 9. Data Model

> Notation: `PK` primary key, `FK` foreign key, `?` optional. All entities have `id` (PK), `createdAt`, `updatedAt` unless noted. Currency stored as integer minor units + a single trip currency code (Open Question: which currency).

### 9.1 User
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | |
| `role` | enum `his`/`hers` | Yes | Exactly two rows ever. |
| `displayName` | text | Yes | The person's name. |
| `loginIdentifier` | text (email/username) | Yes | Unique. |
| `passwordHash` | text | Yes | KDF hash. |
| `avatar` | image/initials | No | |
| `notificationPrefs` | json | No | Toggles per §11. |

### 9.2 Trip (singleton)
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | One row. |
| `name` | text | Yes | "Bali Honeymoon." |
| `startDate` | date | Yes | |
| `dayCount` | integer | Yes | M days. |
| `destinationNotes` | long text | No | |
| `currencyCode` | text | Yes | e.g., "USD" (Open Q). |

### 9.3 TripDay
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | |
| `dayNumber` | integer | Yes | 1…M. |
| `date` | date | Yes | Derived from trip start + dayNumber; editable. |
| `title` | text | No | Day theme/title. |
| `dayNote` | long text | No | |
| `itineraryItems` | ItineraryItem[] | — | Children. |

### 9.4 ItineraryItem
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | |
| `tripDayId` | FK → TripDay | Yes | |
| `time` | time | No | |
| `title` | text | Yes | |
| `type` | enum (Travel/Meal/Activity/Rest) | No | |
| `locationNote` | text | No | |
| `note` | long text | No | |
| `order` | integer | Yes | Within the day. |
| `recommendationId` | FK → Recommendation `?` | No | |
| `reservationId` | FK → Reservation `?` | No | |

### 9.5 Recommendation
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | |
| `name` | text | Yes | |
| `category` | enum (7) | Yes | |
| `whyRomantic` | long text | Yes | |
| `bestTime` | text | No | |
| `mapNotes` | text | No | |
| `mapLink` | url `?` | No | Placeholder only. |
| `budgetMin` | int (minor units) `?` | No | |
| `budgetMax` | int (minor units) `?` | No | |
| `bookingLink` | url `?` | No | Placeholder only. |
| `shortlisted` | boolean | Yes | Default false. |
| `notes` | long text | No | |

### 9.6 Reservation
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | |
| `what` | text | Yes | |
| `dateTime` | datetime | Yes | |
| `confirmationNumber` | text | No | |
| `location` | text | No | |
| `cost` | int (minor units) `?` | No | |
| `cancellationPolicy` | long text | No | |
| `status` | enum Planned/Confirmed/Cancelled | Yes | Default Planned. |
| `linkedDayId` | FK → TripDay `?` | No | |
| `linkedRecommendationId` | FK → Recommendation `?` | No | |
| `attachments` | Attachment[] | — | Children (files in storage). |

### 9.7 MediaItem
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | |
| `type` | enum photo/video | Yes | |
| `storageKey` | text | Yes | Path/key in app storage. |
| `albumId` | FK → Album | Yes | Day album or Unsorted. |
| `caption` | text | No | |
| `tags` | text[] | No | |
| `favorite` | boolean | Yes | Default false. |
| `uploadedById` | FK → User | Yes | |

> **Album** is a lightweight entity: `{ id, tripDayId? (null = Unsorted), name }`. One per TripDay + one Unsorted.

### 9.8 DiaryEntry
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | |
| `tripDayId` | FK → TripDay | Yes | |
| `authorId` | FK → User | Yes | His or Hers. |
| `kind` | enum `private`/`shared` | Yes | `shared` = the day's shared note (single row, editable by both). |
| `body` | long text | Yes | |
| `status` | enum draft/published | Yes | `shared` notes are always effectively published. |
| `publishedAt` | datetime `?` | No | Set on publish. |

> Uniqueness: at most **one private entry per (tripDay, author)** and **one shared note per tripDay**.

### 9.9 Reply
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | |
| `entryId` | FK → DiaryEntry | Yes | The entry/shared note it belongs to. |
| `parentReplyId` | FK → Reply `?` | No | For one level of nesting. |
| `authorId` | FK → User | Yes | |
| `body` | long text | Yes | |
| `deleted` | boolean | Yes | Default false (tombstone for thread shape). |

### 9.10 ReadReceipt
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | |
| `entryId` | FK → DiaryEntry | Yes | The published entry that was opened. |
| `readerId` | FK → User | Yes | The partner who opened it (not the author). |
| `firstOpenedAt` | datetime | Yes | |
| `lastOpenedAt` | datetime | Yes | |
| `openCount` | integer | Yes | ≥1. |

> One ReadReceipt per (entry, reader). Receipts exist for **entries only**, never replies.

### 9.11 PlaylistItem
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | |
| `title` | text | Yes | |
| `artist` | text | Yes | |
| `spotifyLink` | url `?` | No | |
| `appleLink` | url `?` | No | |
| `youtubeLink` | url `?` | No | |
| `moodTags` | enum[] (sunset/dinner/beach/drive) | No | |
| `linkedDayId` | FK → TripDay `?` | No | |
| `order` | integer | Yes | |
| `notes` | text | No | |
| `addedById` | FK → User | Yes | |

### 9.12 PlaylistActivity (minimal)
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | |
| `playlistItemId` | FK → PlaylistItem | Yes | |
| `userId` | FK → User | Yes | |
| `linkType` | enum spotify/apple/youtube | Yes | |
| `openedAt` | datetime | Yes | |

> Only `link_opened` events are recorded. No playback events (no integration).

### 9.13 Session (supporting)
| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | PK | Yes | |
| `userId` | FK → User | Yes | |
| `deviceLabel` | text | No | UA/browser. |
| `ipApprox` | text `?` | No | Best-effort. |
| `lastActiveAt` | datetime | Yes | |
| `expiresAt` | datetime | Yes | |

### 9.14 Relationships (summary)
```
Trip 1───* TripDay 1───* ItineraryItem
TripDay 1───1 Album(day)         Album 1───* MediaItem
TripDay 1───* DiaryEntry (≤2 private + ≤1 shared)
DiaryEntry 1───* Reply (≤1 nesting level)
DiaryEntry 1───* ReadReceipt (≤1 per reader)
TripDay 1───* Reservation (via linkedDayId)
TripDay 1───* PlaylistItem (via linkedDayId, optional)
Recommendation 1───* ItineraryItem / Reservation (optional links)
PlaylistItem 1───* PlaylistActivity
User 1───* Session ; User authors DiaryEntry/Reply/MediaItem/PlaylistItem
```

---

## 10. User Flows

Each flow is numbered, with success end-state. Both accounts can perform shared flows; diary authoring is per-person.

### 10.1 Add an itinerary item
1. Go to **Itinerary → Day N** (`/itinerary/:day`).
2. Tap **Add item**.
3. Enter title (required); optionally time, type, location note, note.
4. Optionally **link a Recommendation** and/or **link a Reservation**.
5. Save → item appears in the day list at the bottom; drag to reorder.
- **End state:** ItineraryItem persisted under that TripDay; counts on Itinerary list update.

### 10.2 Save / shortlist a recommendation
1. Go to **Recommendations**; tap **Add** (or open an existing one).
2. Choose **category**; enter **name** + **why romantic** (required).
3. Fill optional best time, map notes/link, budget min/max, booking link, notes.
4. Toggle **Shortlist** to mark it a pick.
5. Save.
- Optional next: from detail, **Add to Itinerary** or **Create Reservation from this** (prefilled).
- **End state:** Recommendation stored; visible/filterable by both.

### 10.3 Add a reservation
1. Go to **Reservations → Add** (or use "Create Reservation from this" on a recommendation).
2. Enter **what** + **date/time** (required).
3. Optionally: confirmation #, location, cost, cancellation policy, status.
4. **Attach files** (vouchers/tickets) — drag/drop or pick.
5. Confirm/adjust **linked day** (auto-suggested from date).
6. Save.
- **End state:** Reservation in the table, surfaced on its itinerary day and (if upcoming) on Home/Overview; cost added to Overview total.

### 10.4 Upload memories
1. Go to **Memories** (or **Memories → Day album**).
2. Tap **Upload**; select one or many photos/videos.
3. Choose target **day album** (or leave **Unsorted**).
4. Optionally add captions and tags (per item or batch tag).
5. Save → items appear in the album grid.
6. Optionally **favorite** items (for highlight reel) and move items between days.
- **End state:** MediaItems stored, attributed to uploader, organized by album.

### 10.5 Write, read, and reply in the diary
**Write (author):**
1. Go to **Diary → Day N**.
2. In **Your entry**, write text → it's a **draft** (only you see it).
3. Tap **Publish** → `publishedAt` set; partner can now read it; status line shows "Published {time} · Not opened yet."

**Read (partner):**
4. Partner sees a Home/Diary nudge "Hers wrote Day N."
5. Partner opens **Diary → Day N**; the entry renders → a **ReadReceipt** is created (`firstOpenedAt`), and the partner sees **"Seen by you {time}"** on the entry.
6. Author, on next load, sees **"Opened · {relative time}"** (and "Opened k times" if reopened).

**Reply (threaded):**
7. Under a published entry (or the shared note), either person uses the **reply composer**.
8. Reply posts under the entry; one level of nesting allowed (reply-to-reply).
9. Recipient gets a "new reply" notification that clears when they open the thread.

**Shared note:**
10. Either person edits the day's **shared note**; always visible to both; no draft state.
- **End state:** Entries published with accurate open receipts; replies threaded; notifications consistent with §11.

### 10.6 Add and reorder playlist songs
1. Go to **Playlist → Add song**.
2. Enter **title** + **artist** (required).
3. Optionally paste Spotify/Apple/YouTube links, choose **mood tags**, add a note.
4. Optionally set a **linked day**.
5. Save → song appended at end (`order` = max+1).
6. **Reorder:** drag rows; `order` persists.
- **End state:** Song in the shared list, filterable by mood, attributed to who added it.

### 10.7 Link a song to a day
1. Open a song (or its inline menu) in **Playlist**.
2. Set **Linked day** = Day N (or clear it).
3. Toggle **Group by day** to view songs grouped; unlinked songs appear under "Anytime."
- **End state:** Song associated with the day; appears in that day's "Songs for this day" cross-link on the itinerary.

### 10.8 Manage sessions / emergency lock (privacy flows)
1. **Settings → Sessions:** review devices; **Sign out this session** or **Sign out everywhere**.
2. **Settings → Emergency Lock → Lock now:** all sessions on both accounts are invalidated; re-login required. Nothing deleted.
3. **Settings → Breakup Mode:** typed confirmation → **export prompt** → final confirm → Soft (30-day grace, reversible) or "Permanently delete now."

### 10.9 Export / backup
1. **Settings → Export.**
2. App assembles JSON + media + attachments + README into one archive.
3. Download begins.
- **End state:** Local backup of the entire trip in the user's hands.

---

## 11. Notifications Catalog

> In-app only (badges + Home nudges). No email/SMS/push in v1 (Open Question). Each is toggleable in Settings → Notifications.

| # | Event | Audience | Surface | Clears when |
|---|---|---|---|---|
| 1 | Partner published a diary entry you haven't opened | Reader | Home nudge + Diary list badge | Reader opens the entry |
| 2 | Your published entry was opened | Author | Under entry + Home nudge | Auto (informational; dismiss) |
| 3 | New reply in a thread you're part of | Recipient | Diary list badge + thread | Recipient opens the thread |
| 4 | Upcoming reservation (next one) | Both | Home/Overview card (derived, not a push) | Time passes |

No notifications for: memories upload, recommendation/itinerary edits, playlist changes, or playlist link-opens (kept minimal).

---

## 12. Non-Functional Requirements

| Area | Requirement |
|---|---|
| **Platforms** | Responsive web (mobile-first; usable on phone during the trip, comfortable on desktop for planning). |
| **Auth** | Password hashing with argon2id or bcrypt; secure httpOnly session cookies; CSRF protection; login rate-limiting. |
| **Sessions** | Idle timeout (suggested 14 days) + absolute max (suggested 90 days); both configurable. (Exact values — Open Q.) |
| **Storage** | Media + attachments in app-controlled storage (object storage or server filesystem). Suggested limits: images ≤ 25 MB, videos ≤ 500 MB, attachments ≤ 25 MB; allowed types: jpg/png/heic/webp, mp4/mov, pdf. (Exact limits — Open Q.) |
| **Read-receipt freshness** | Refresh/poll-based is acceptable; real-time sockets optional. Receipt accurate within one page load. |
| **Privacy** | All content gated behind the two accounts; no public/unauthenticated routes except the login page. No third-party analytics/trackers. |
| **External links** | Spotify/Apple/YouTube/booking/map links stored as plain strings, displayed as outbound links (`rel="noopener"`); never fetched/embedded server-side. |
| **Accessibility** | WCAG 2.1 AA target: keyboard navigable, sufficient contrast, alt text on media (caption used as fallback). |
| **Data integrity** | Enforce uniqueness: 2 Users; 1 Trip; ≤2 private + ≤1 shared DiaryEntry per day; ≤1 ReadReceipt per (entry, reader). |
| **Localization** | Single locale + single currency in v1 (Open Q on which). Dates shown in trip's timezone. |
| **Backups** | Manual export (§8.4). No auto-backup in v1. |

---

## 13. Open Questions

These were left undecided to avoid inventing details. Each has a chosen **default** so the build can proceed, but confirm before finalizing:

1. **Diary visibility model.** Default chosen: entry is visible to partner **on publish** (so receipts mean "opened"). Alternative: keep entries hidden until a "reveal" / mutual-reveal / end-of-day unlock. → *Confirm which.*
2. **Read-receipt opt-out.** Default: always on for diary. Should either person be able to disable receipts? (Changes the emotional contract.)
3. **Reply read receipts.** Default: receipts on entries only, not replies. Confirm replies don't need them.
4. **Playlist activity logging.** Default: minimal `link_opened` log + tiny "last opened by" line. Confirm this is wanted at all, or drop PlaylistActivity entirely.
5. **Breakup mode scope & grace period.** Default: Soft delete, 30-day grace, export offered, with a "permanently delete now" sub-option. Confirm grace length and whether hard-delete should be available.
6. **Emergency lock unlock.** Default: re-login (+ optional password re-confirm) unlocks. Confirm whether unlock needs both accounts or either.
7. **Currency & timezone.** Default: single currency (USD?) + trip timezone (Bali / WITA, UTC+8?). → *Confirm.*
8. **Two-factor auth.** Default: out of scope v1. Confirm.
9. **Email/SMS/push notifications.** Default: in-app only. Confirm whether email digests/push are wanted later (would need an external provider — currently excluded by "no integrations").
10. **Highlight-reel size N.** Default: 20 items, chronological. Confirm count and whether a song should be merely *displayed* alongside (no audio rendering either way).
11. **Storage limits & allowed file types.** Confirm the suggested caps in §12.
12. **Session timeout values.** Confirm idle/absolute lifetimes.
13. **Account seeding.** Default: two accounts seeded at setup; each sets own password on first login. Confirm the exact onboarding (invite link vs. preset credentials).
14. **Itinerary item `type` set.** Default: Travel/Meal/Activity/Rest. Confirm this fixed set is sufficient.

---

*End of specification. This document defines exactly the requested modules — itinerary, recommendations, reservations, memories, dual-perspective diary with open/read receipts and threaded replies, and a honeymoon playlist — with roles/privacy, data model, and user flows. No additional features were introduced; deferred decisions are captured as Open Questions above.*

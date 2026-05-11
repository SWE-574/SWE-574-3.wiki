# The Hive — Customer Milestone Presentation
## "Three Mother's Days Away from Home" — A Day-in-the-Life Scenario

---

## 🎯 Presenter's Intent

This scenario runs in under 10 minutes. It follows Yusuf — a financial risk underwriter who relocated from İzmir to İstanbul three years ago for work and built a new community life in Bebek entirely through The Hive. On Mother's Day he uses The Hive to demonstrate a new QR check-in feature at a live event, then revisits three years of participated history to prepare a heartfelt gift for his mum back in İzmir. Every feature shown is real and shipped. The emotional core is simple: The Hive didn't just record that Yusuf booked events — it verified that he actually showed up.

---

## 🧑‍🦰 The Persona: Yusuf Arslan

| Detail | Value |
|---|---|
| Name | Yusuf Arslan |
| Age | 32 |
| Occupation | Financial and Special Risk Underwriter |
| Originally from | İzmir |
| Moved to İstanbul | May 2023 — relocated for this role |
| Current neighborhood | Bebek, İstanbul |
| Member since | May 2023 — exactly 3 years ago |
| TimeBank balance | 10 hours |
| Karma score | 87 |
| Featured badges | Punctual Pro · Super Helper · Time Giver Bronze |
| Skills on profile | Photography · Turkish cooking · Financial literacy |

Yusuf relocated from İzmir to İstanbul three years ago for a position at a specialty insurance firm in Levent. He knew no one in the city on arrival. The Hive was how he found his neighbourhood. His mother, Fatma Hanım, stayed behind in İzmir. This Mother's Day, Yusuf wants to give her something real — a window into the life he has built here.

---

## 🆕 The Second Persona: Selman Demir

| Detail | Value |
|---|---|
| Name | Selman Demir |
| Age | 28 |
| Occupation | Software engineer; part-time math tutor |
| Neighborhood | Beşiktaş, İstanbul |
| Member since | **3 days ago** — registered May 7, 2026 |
| Device | **Mobile** — React Native app on iPhone |
| TimeBank balance | 3 hours (starting credit) |
| Karma score | 0 |
| Badges | None yet |
| Skills on profile | None — onboarding not completed |
| Follows | Nobody |

Selman is new to İstanbul — just moved to Beşiktaş from Ankara for a software job. He helps high school students with maths on weekends (algebra, geometry, exam prep) and has already posted a Need asking a neighbour to teach him basic home cooking. He heard about The Hive from a colleague, downloaded the app, and registered — but has not completed onboarding, has not added skills, and has not followed anyone yet.

**He is used exclusively in Scene 1** to contrast what the Home page looks like for a newcomer on mobile vs. a three-year member on desktop. All other scenes follow Yusuf.

---

## 🗓️ Scene 1 — The Same Page, Two Very Different Views

### Narration:

> "It's Mother's Day, May 11th. Two neighbours open The Hive at the same time — Yusuf in Bebek on his laptop, Selman in Beşiktaş on his phone. Both land on the Home page. Let's look at both screens side by side."

---

### 1A — Yusuf's Home Page (3-year member, onboarded, skills set, 12 follows)

### What to show: **Yusuf's Home Page**

Yusuf's feed is fully populated. Walk through the key sections:

- **"For You" section** — personalised service cards ranked by The Hive's recommendation engine. His skills (photography, Turkish cooking, financial literacy) and past exchange history drive the picks. Examples: *"Street Photography: The Art of Waiting — Karaköy"* (matches photography), *"Aegean Home Cooking: Zeytinyağlı Edition"* (matches Turkish cooking), *"Your First Brokerage Account: Getting Started"* (matches financial literacy). Each card shows tags, distance, and a hot score badge where applicable.

- **Events section** — amber event cards with capacity bars:
  - *"Mother's Day Photo Morning — Print & Post from Bebek Park"* — 16/20 filled, "Filling up" label
  - *"Türkiye Match Night — Watch Party at Kuruçeşme"* — 34/40, upcoming UEFA qualifier, outdoor screen by the Bosphorus
  - *"Book Circle: Hızlı ve Yavaş Düşünme — Session 5"* — 7/12, bi-weekly reading group (Kahneman in Turkish)
  - *"Friday Night LOL: 5v5 Casual Ranked — Online"* — 8/10, free-to-join online event, organised by Kaan Yılmaz

- **Nearby section** — service cards within 3 km. Click the map icon: the **BigMapModal** opens with pins clustered around Bebek, Etiler, and Beşiktaş.
  - *"High School Maths Help — Algebra, Geometry & Exams"* — Selman Demir, 1.2 km (Beşiktaş) — Offer
  - *"Teach Me to Cook: Simple Home Recipes for Beginners"* — Selman Demir, 1.2 km — Need
  - *"Beginner Guitar Lessons"* — Deniz Çelik, 0.8 km (Bebek) — Offer
  - *"Botanical Watercolour for Beginners"* — Ayşe Kaya, 2.1 km (Arnavutköy) — Offer

- **Follows section** — live activity cards from the 12 people Yusuf follows:
  - *Ayşe Kaya completed "Botanical Watercolour for Beginners — Arnavutköy" · 2h exchanged*
  - *Murat Demir posted "Analog Film Development — Bring Your Own Roll"*
  - *Can Yıldız joined Elif Öztürk on "Homemade Tarhana from Scratch"*

- **"People to follow" section** — **SuggestedUserCard** tiles showing neighbours Yusuf doesn't follow yet, each with a Follow button.

> "Three years of participation shaped every card on this screen. The platform knows what Yusuf cares about — because he showed up."

---

### 1B — Selman's Home Page (3 days old, no skills, no follows — on mobile)

### What to show: **Selman's Home Page — mobile app on phone**

Switch to the mobile device running the React Native client, logged in as Selman. The contrast with Yusuf's desktop feed is immediate.

Selman's feed is mostly empty — no personalised picks, no events, no nearby section. The platform shows him a clear nudge to complete onboarding.

**What Selman does see:**

- **Recently active services** — a generic, unranked list. A few visible cards:
  - *"Mother's Day Photo Morning — Print & Post from Bebek Park — Today, 11:00"* — this is Yusuf's event. Selman's mum is back in Ankara; the description immediately speaks to him. He taps to RSVP. *This is how he ends up at the event in Scene 3.*
  - *"Friday Night LOL: 5v5 Casual Ranked — Online"* — Kaan Yılmaz, online event
  - *"High School Maths Help"* — Selman Demir *(yes, his own service appears here)*
  - *"Budget Meal Prep for Students — Beşiktaş"* — Zeynep Arslan, Offer

  Point to the contrast with Yusuf's curated picks: *"Same city, same moment — completely different signal quality."*

- **"People to follow" section** — the same **SuggestedUserCard** grid Yusuf sees. The fastest path to a useful feed is to follow a few active neighbours. *"This is the platform's nudge: follow people first, and your activity feed comes alive immediately."*

Point out Selman's **TimeBank balance: 3 hours** — shown in the mobile header. He starts with 3 hours of credit, enough to request help from a neighbour immediately, before he has offered anything himself. *"The platform lowers the barrier to entry: you can ask before you give."*

> "Selman's screen is not a failure state. It's a starting line. The platform is showing him exactly what to do next — on whatever device he has in his pocket. Three years from now, his feed will look like Yusuf's — if he shows up."

---

> "Now let's follow Yusuf for the rest of the morning."

---

## 🗂️ Scene 2 — Three Years of Participating

### Narration:

> "This is his profile — not what he created, but what he lived. Let's open his History tab."

### What to show: **User Profile → History Tab**

The History tab shows every **service and event Yusuf participated in** — as a requester, an attendee, a learner. These are not events he organised; they are things he showed up for.

Point to the following entries, scrolling chronologically from oldest to newest:

| Date | Service | Type | Yusuf's role | Partner / organiser | Hours |
|---|---|---|---|---|---|
| Jun 2023 | Türkiye Match Night — Watch Party at Kuruçeşme | Event | Attendee | Berk Koçak + 17 members | 3h |
| Aug 2023 | Sourdough & Fermentation Basics | Offer | Learner | Yasemin Kaya | 2h |
| Oct 2023 | Manual Transmission Crash Course | Need → fulfilled | Learner | Ahmet Koç | 2h |
| Mar 2024 | Street Photography Walk — Balat | Offer | Learner | Murat Demir | 2h |
| Aug 2024 | Book Circle: Hızlı ve Yavaş Düşünme | Event | Attendee | 9 members | 2h |
| Jan 2025 | Homemade Tarhana from Scratch | Offer | Learner | Can Yıldız | 2h |
| Mar 2025 | Plant-Based Aegean Cooking | Offer | Learner | Zeynep Arslan | 2h |
| May 2025 | Bebek Park Picnic & Games | Event | Attendee | 17 members | 3h |
| Sep 2025 | Coffee & Finance: Smart Money Basics | Offer | **Provider** | Leyla Şahin | 1h |
| Feb 2026 | Early Morning Bosphorus Walk | Event | Attendee | 8 members | 1h |

**Talking points while scrolling:**

- *"Every row is a verified, completed exchange — not self-reported. The platform recorded this because a handshake was accepted, a service was delivered, and both sides confirmed completion."*
- Point to the variety: a football watch party by the Bosphorus, learning to drive a manual car, a photography walk through Balat, a book circle on Kahneman, an afternoon making tarhana from scratch, a park picnic, advising a neighbour on personal finance, a sunrise walk. *"These are the textures of a real neighbourhood life — not curated highlights."*
- Point to the **"Provider"** row — September 2025. *"This is Yusuf giving, not receiving. He posted a service — 'Coffee & Finance: Smart Money Basics' — not as a professional product, just as a neighbour who knows the subject. The platform handles both directions equally."*
- Point to the **Need** row — October 2023. *"He didn't know how to drive a manual car. He posted a Need. Ahmet Koç offered to teach him. One session, 2 hours, done. The platform makes asking for help as easy as offering it."*
- Point to the multi-participant events. Clicking one opens the **MultiUse Details Modal** — a list of all attendees with their avatars, showing Yusuf was part of a real group.
- The calendar icon on the profile shows the **CalendarMonthGrid** — nearly three years of activity dots spread across the grid.

> "Three years of weekends, workshops, walks. All here, all verified. Now he wants to give them to his mum."

---

## 📱 Scene 3 — QR Check-In: A New Feature (Yusuf as Organizer)

### Narration:

> "Yusuf doesn't just attend events — he organises them too. He set up a Mother's Day photo morning in Bebek Park — he's bringing his portable printer so neighbours with their mums far away can print a photo and write a postcard on the spot. And he turned on a new feature when he created it: QR check-in."

### What to show: **Event Edit Page → EventDetailModal → Roster → Complete**

**Step 1 — The `requires_qr_checkin` toggle.**
Open the event's **edit page**. Point to the `requires_qr_checkin` toggle — it's enabled. 

*"One toggle. That's all the organizer does at setup. The platform handles everything else on the day."*

**Step 2 — Yusuf starts the event and opens the QR.**
On the day, Yusuf opens the **EventDetailModal** and goes to the **Roster tab** (only visible to him as organizer). He clicks **"Show Attendance QR"**.

The QR panel appears:
- A large scannable **QR code**
- A short **attendance code** in large monospace font (e.g., `BPK-041`) — for anyone who can't scan

*"The code refreshes automatically before it expires. Yusuf just shows the screen."*

**Step 3 — Selman scans.**
Remember Selman from Scene 1 — the newcomer in Beşiktaş, three days on the platform, mum back in Ankara? He spotted the event in his feed this morning and RSVPd. He arrives at Bebek Park, opens The Hive on his iPhone, and scans the QR code. His roster entry flips from `Registered` → **`Checked In`** instantly.

*"Selman's name goes green on Yusuf's screen the moment he scans. No paper list, no manual tick. Selman picks a photo of his mum on his phone, they print it together, and he writes a postcard. Three days on the platform, no skills added yet — and he just sent something real home."*

**Step 4 — Complete the event.**
After the morning wraps up, Yusuf clicks **"Mark Event Complete"**. The platform prompts him about any participants who never scanned — they become `No-Show`.

*"Three no-shows earn a 14-day event ban. It protects every organiser from ghost RSVPs."*

Selman's status updates to **`Attended`** — physically verified, permanently on his profile.

> "An RSVP records intent. QR check-in records presence. That's a different kind of trust."

---

## 🎁 Scene 4 — Preparing the Gift

### Narration:

> "Yusuf works in risk and finance — but photography is what he does on weekends. He has been taking photos at every Hive event since he arrived. Now he opens his History tab one more time — not to do anything on the platform, but to remember."

### What to show: **History Tab + Profile**

Scroll through the History tab slowly. Let the list speak for itself — eight entries across nearly three years.

*"Every row here is a verified event. The platform didn't just log a booking — for the Mother's Day Photo Morning, it logged that he was physically present. Attended. That is a different kind of record."*

Narrate the gift:

- **June 2023 — Türkiye Match Night — Watch Party at Kuruçeşme** — *"His third week in İstanbul. He didn't know anyone. He RSVPd to a football watch party by the Bosphorus and stood in a crowd of strangers cheering the same goal."*
- **March 2024 — Street Photography Walk — Balat** — *"His first spring in the city. He had his camera and an afternoon free. Murat Demir showed him how to see a street."*
- **January 2025 — Homemade Tarhana from Scratch** — *"A Sunday afternoon in Can's kitchen. He went home with flour on his jacket and a jar of fermented soup base."*
- **May 2025 — Bebek Park Picnic & Games** — *"Seventeen neighbours on a blanket. The Bosphorus behind them. He knew every one of them by name."*

Yusuf closes the laptop and opens his camera roll. He picks photos he took at these events — his own photographs, from his own phone — and uses them outside The Hive to put together a small printed photo book through a photo printing service. The cover reads: *"Three years in İstanbul. For you, Mum. — Yusuf"*

**The "Aha!" moment. Pause here.**

> "His mum in İzmir will receive a printed booklet of his son's three years in a new city. None of these photos would mean anything without the record behind them. The Hive gave him the proof that each moment was real — a verified exchange, a trusted community, a physical presence confirmed. Not a selfie. Not a travel shot. Proof of belonging. That is what The Hive made possible — without Yusuf ever intending to build an archive. He was just showing up."

---

## 🏆 Scene 5 — What Three Years Builds (Retention Proof)

### Narration:

> "And here is what the platform sees after three years of someone simply showing up."

### What to show: **Achievement View + Transaction History**

1. **Achievements page.** Yusuf's earned badges with rarity:
   - 🌟 *First Service* — Common — his first completed exchange, June 2023
   - ⚡ *Super Helper* — Rare — 15 helpful recognitions from completed exchanges
   - ⏱️ *Punctual Pro* — Rare — 15 punctual recognitions from partners
   - 🎖️ *Time Giver Bronze* — Uncommon — 10+ hours shared with the community
   - Progress rings visible for next milestones: *Trusted Member* at 18/25, *Community Voice* at 7/10.

2. **Transaction History.** The summary banner:
   - Current balance: **10 hours**
   - Total earned: **31 hours**
   - Total spent: **21 hours**
   Each row: service title, partner name, hours credited or debited, date. *"He has 10 hours in his balance. That is a reason to come back."*

3. **Profile Hero.** Karma 87, follower count, following count, featured badges displayed. *"Any neighbour who visits his profile sees this. Not a self-description — a record earned through peer feedback on completed exchanges."*

---

## 🎬 Presentation Cheat Sheet

| Scene | Feature shown | Time |
|---|---|---|
| 1A — Yusuf's Home Page | For You section, Events, Nearby map, Follows activity feed (3-year member) | ~1.5 min |
| 1B — Selman's Home Page (mobile) | Empty feed, recently active services, People to follow, 3h starting balance | ~2 min |
| 2 — Profile History | History tab, 3 years of participated events, CalendarMonthGrid, MultiUse modal | ~2 min |
| 3 — QR Check-In (new feature) | Event edit toggle, Roster tab, Show QR, Selman scans → Checked In, Mark Complete, no-show warning | ~2 min |
| 4 — The Gift | History tab scroll, attended badge, camera roll narrative, photo book, Aha! moment | ~1.5 min |
| 5 — Retention Proof | Achievements, Transaction History, TimeBank, karma | ~1.5 min |

**Total: ~11.5 minutes**

---

## 💡 Key Talking Points

- **"History without effort"** — Yusuf never intended to build an archive. The handshake lifecycle captured every exchange automatically. The History tab is a verified record, not a diary.
- **"QR check-in closes the last gap"** — an RSVP proves intent; QR check-in proves presence. The `requires_qr_checkin` flag turns any event into a physically verified attendance record. No paper lists, no manual check-ins, no ghost RSVPs.
- **"Live, expiring codes protect integrity"** — the attendance code auto-regenerates before expiry. A screenshot from last week is useless. Only someone standing in front of the screen can check in.
- **"No-show enforcement protects organisers"** — three no-shows trigger a 14-day event ban. The platform makes reliable attendance a community norm, not a personal favour.
- **"Attended vs. Completed is a trust signal upgrade"** — most platforms record bookings. The Hive records presence. The `Attended` badge in History is a stronger trust signal than any star rating because it cannot be gamed.
- **"TimeBank creates invested stakeholders"** — 10 hours in Yusuf's balance means he has a reason to come back. Retention is built into the mechanics, not bolted on.
- **"The gift is a proof of belonging"** — this framing resonates with any prospect whose product serves community, retention, or local engagement. The Hive doesn't just track activity; it proves the activity happened.

---

*Document prepared for Customer Milestone 1 presentation — The Hive (SWE-574-3) · May 2026*

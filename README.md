# BookBuds 📚

> **A free neighbourhood book-sharing app for kids.** List the books your child has read. Borrow from other kids in your society. Built solo by a non-technical PM.

🔗 **Live app:** [bookbuds.in](https://bookbuds.in)
📅 **Launched:** April 2026
🏗️ **Status:** MVP live in production, early users onboarded

---

## The Problem

Kids' bookshelves outgrow themselves every few months. A 7-year-old's favourite *Magic Treehouse* sits forgotten while the kid next door is begging their parent for a new book. Across a single housing society there are hundreds of perfectly good kids' books gathering dust — and parents repeatedly buying new ones.

There's no easy way for neighbours to share. WhatsApp groups don't scale. Public libraries don't carry every title. Buying gets expensive fast.

## The Solution

BookBuds turns every housing society into a peer-to-peer kids' library.

- **List** the books your child has read using a one-tap AI-powered scan. Just point your camera at the book cover — AI reads the cover, identifies the book, and auto-populates the title, author, genre, age range, summary, and even fetches a clean cover image. The whole listing takes seconds, not minutes.
- **Browse** books listed by other kids in your society
- **Request** any book you want — once the lister approves, their contact details are made available. The borrower can call and coordinate the pickup at a convenient time and spot. Both pickup and return happen offline, between families.
- **Mark as returned** — once the book is back with the lister, they mark it returned in the app and it becomes available to lend to other kids again.

The physical pickup and return happen entirely offline, outside the scope of the app. BookBuds' job is to help neighbours **discover books and connect** — the rest happens the way it always has between families in a society.

---

## Product Walkthrough

📸 **All screenshots available here:** [Google Drive folder](https://drive.google.com/drive/folders/1yL53-UEAO2QwpC-_TbIWvBllhSedAw9z?usp=sharing)

---

## Key Features

### 📷 Two-tier AI vision OCR for book listing
Listing a book takes seconds — snap the cover and the form auto-fills. Here's what AI populates and how:

**Title & Author:**
- **Primary — Groq Vision** (`meta-llama/llama-4-scout-17b-16e-instruct`) reads the cover directly like a human. Handles angles, decorative fonts, and glare. Called from `identifyBookFromImage` in `src/lib/bookLookup.ts`.
- **Fallback — Tesseract.js** (`src/lib/ocr.ts`) runs pure on-device OCR when Groq returns nothing. Free, always works.
- **Cleanup — Llama 3.3 70B via Groq** (`llama-3.3-70b-versatile`) powers `extractBookInfoFromOcrLLM` to turn raw OCR text into clean title/author fields.

**Genre / Category:**
- Pulled from Google Books or Open Library subject tags and mapped to BookBuds' 20-genre flat list (Adventure, Fantasy, Sci-Fi, Comics, Mythology, Mystery, Sports, etc.).
- If no category exists in the metadata, Llama 3.3 70B infers it from the title and author via `inferBookDetails`.

**Age Range:**
- Pulled from the book's target audience metadata (Google Books / Open Library).
- If missing, inferred by Llama 3.3 70B and mapped to BookBuds' age brackets (Below 5, 6–8, 9–12, 12+).

**1-line Summary:**
- Pulled from the book's description in Google Books / Open Library and condensed into one kid-friendly sentence.
- If no description exists, Llama 3.3 70B generates one from title + author + genre.

**Cover Image:**
- Primary: official publisher cover from Google Books / Open Library.
- Fallback: user's own photo, enhanced (crop + background removal + upscale).

### 🗺️ Society auto-detection via Nominatim (OpenStreetMap)
The goal: reduce the effort parents put in while entering their society name. Here's the flow:

1. User gives the app access to their phone location.
2. App calls **Nominatim** (OpenStreetMap's free reverse-geocoding service) to fetch the society name from the GPS coordinates. We picked Nominatim over Google Maps/Places because it's free, no API key needed.
3. If Nominatim returns a society name → autofill it.
4. If Nominatim doesn't recognize the location → check BookBuds' internal society list (built up from previous registrations in that area).
5. If still no match → user types their society name manually, and it gets added to the internal list for future users.

**Endpoints used:**
- Reverse-geocoding: `https://nominatim.openstreetmap.org/reverse` (GPS → coordinates → society name)
- Forward search: `https://nominatim.openstreetmap.org/search` (typeahead suggestions when the user types)

**Usage notes:** Nominatim has a policy of 1 request/second per IP and requires a real `User-Agent`. For BookBuds' current volume this is more than enough. At scale, we'd migrate to Google Maps / Places.

**Used in:** `src/app/library/page.tsx` (unauthenticated picker) and `src/app/auth/child-setup/page.tsx` (registered picker).

### 👀 Browse before you register
Visitors can give one-tap location access and **browse books listed in their society without signing up**. Lowers the curiosity-to-engagement barrier — see what's available first, register only when you find a book you want.

### 🤝 Society-scoped community
Only people in your housing society can see each other's books. Trust is built into the boundary.

### 📚 20 pre-defined genres
Adventure, Fantasy, Sci-Fi, Comics, Mythology, Mystery, Sports, and more. AI pre-selects based on the book's metadata or inferred context.

### 🎯 Offline coordination
Once a borrow request is approved, the lister's contact is shared. Parents arrange pickup themselves — no in-app chat, no artificial time slots.

### 🔁 Give-first listing
You must list one book before you can borrow. Solves cold start and freeloading simultaneously.

### 🔔 Web Push notifications via VAPID
Borrow requests, approvals, and status changes are pushed instantly to the user's device. No SMS costs.

### 📧 Email notifications
Transactional emails for key events — registration confirmation, borrow request received, request approved, etc. Sent via Resend (free tier).

### 🛠️ Admin dashboard
A lightweight dashboard for managing registered societies, monitoring user activity, and handling support requests. Built for the operator (me, for now), not exposed to end users.

### ♾️ Infinite scroll with smart ranking
In-stock books rank above borrowed ones. Available books are always discoverable.

---

## Tech Stack

**Frontend:** Next.js 14 (App Router), React, TypeScript, Tailwind CSS
**Backend & Auth:** Supabase (PostgreSQL + Edge Functions + Auth)
**Hosting:** Vercel

**Book listing AI pipeline:**
- Vision OCR: Groq Vision (`meta-llama/llama-4-scout-17b-16e-instruct`)
- OCR fallback: Tesseract.js (on-device)
- Metadata inference: Llama 3.3 70B via Groq (`llama-3.3-70b-versatile`)
- Book metadata + cover: Google Books API (primary), Open Library (fallback)

**Location detection:**
- Nominatim (OpenStreetMap) — reverse geocoding + forward search typeahead
- No Google Maps, no API key, no credit card on file

**Push notifications:** Web Push API + VAPID (keys signed via Supabase Edge Function)
**Transactional email:** Resend (free tier)
**Inbox email:** Zoho Mail
**Domain & DNS:** GoDaddy
**Engineering partner:** Claude Code (built almost entirely through pair programming)

**Total infrastructure spend:** under ₹1,500/year (excluding token cost).

---

## Early Learnings

Some honest reflections from the first few weeks post-launch.

**The give-first rule turned out to be necessary, but not for the reason I expected.**
Going in, I assumed there would be more borrowers than listers — that the supply side would be the hard part, and the demand side would flood in. That's why I mandated listing at least one book before being able to borrow. Turns out the opposite happened. The initial users very enthusiastically listed their books… but didn't borrow. The bottleneck wasn't supply. It was activation on the demand side.

**Cold-starting a new society is genuinely hard.**
In societies where no one has listed yet, getting that very first parent to list — and then evangelize the product to their neighbours — is the steepest part of the climb. Without books to browse, new visitors bounce. Without active borrowers, listers lose motivation to list more. Network effects work in both directions, including against you.

**This product needs offline ignition.**
BookBuds isn't an instant-gratification product. There's no dopamine hit on signup. The value compounds over weeks as more books get listed and more borrows happen. That means traction won't come from a polished WhatsApp message or a LinkedIn post alone — it needs offline campaigns, in-person connects, and dedicated champions inside each society. Awareness has to happen face-to-face before the app can do its job.

**Building was the fun part. Distribution is the work.**
Going from idea to a live, working app in under a week — with AI handling vision, OCR, metadata, geocoding, push notifications, and email — was genuinely thrilling. Especially testing the hypothesis right in time for summer vacations, when kids are home, restless, and looking for new books. The build phase was the dopamine. The next phase is the discipline.

Lots to learn. More to ship.

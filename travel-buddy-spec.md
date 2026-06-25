# Travel Buddy — Product Specification & Architecture

## Overview

Travel Buddy is a simple web app that connects people traveling to the same destination. Users post a trip request, others apply, and once both accept, they exchange social media contacts to coordinate. The app is not a social network — it is a functional matchmaking tool for travelers.

---

## Core Concept

- User posts a trip request (destination, dates, purpose)
- Other users with similar plans find the request and apply
- The requester reviews applicants and accepts or rejects
- On acceptance, both users see each other's social media links
- All further communication happens off-platform (WhatsApp, Instagram, etc.)

---

## What This App Is NOT

- Not a social media app (no feed, no followers, no likes, no in-app chat)
- Not a payment processor (no bill splitting handled in-app)
- Not a dating app

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (React) |
| Backend | Next.js API Routes or Node.js + Express |
| Database | PostgreSQL via Supabase |
| Auth | Supabase Auth (email + Google OAuth) |
| Identity Verification (KYC) | Jumio or Veriff (3rd party) |
| Payments | Stripe |
| Hosting — Frontend | Vercel |
| Hosting — Backend/DB | Supabase |
| Notifications | Supabase Realtime + Email (Resend or SendGrid) |

---

## Database Schema

### `users`
```sql
id              uuid PRIMARY KEY
name            text
email           text UNIQUE
avatar_url      text
verified        boolean DEFAULT false   -- set to true after KYC passes
instagram_url   text
twitter_url     text
whatsapp_number text
bio             text (max 200 chars)
created_at      timestamp
```

### `trip_requests`
```sql
id                uuid PRIMARY KEY
user_id           uuid REFERENCES users(id)
destination       text              -- city or country
departure_from    text
start_date        date
end_date          date
purpose           enum('split_bills', 'companion', 'both')
group_size_wanted integer           -- how many buddies they want (1, 2, 3+)
budget_range      enum('low', 'mid', 'high')
description       text (max 400 chars)
status            enum('open', 'matched', 'closed') DEFAULT 'open'
created_at        timestamp
```

### `matches`
```sql
id                uuid PRIMARY KEY
trip_request_id   uuid REFERENCES trip_requests(id)
requester_id      uuid REFERENCES users(id)
applicant_id      uuid REFERENCES users(id)
status            enum('pending', 'accepted', 'rejected') DEFAULT 'pending'
created_at        timestamp
```

---

## App Pages & Features

### 1. Landing Page (`/`)
- Headline, short explanation of how it works
- CTA: "Find a Travel Buddy" → goes to browse or sign up
- How it works section (3 steps: Post → Match → Connect)

### 2. Browse Page (`/browse`)
- Search bar: destination + date range
- Filter options:
  - Purpose: Split Bills / Companion / Both
  - Verified users only (toggle)
  - Budget: Low / Mid / High
- Trip request cards showing:
  - User avatar, name, verified badge (if applicable)
  - Destination, travel dates
  - Purpose, budget range, group size wanted
  - Short description preview
  - "View & Apply" button
- Pagination or infinite scroll

### 3. Post a Trip (`/post`)
- Form fields:
  1. Where are you going? (destination)
  2. Departing from? (city)
  3. Travel dates (start + end date picker)
  4. What are you looking for? (split bills / companion / both)
  5. How many buddies? (1 / 2 / 3+)
  6. Budget range (low / mid / high)
  7. Short description (max 400 chars)
- Preview card before submitting
- Requires login to post

### 4. Trip Detail Page (`/trip/[id]`)
- Full trip request details
- Poster's name, avatar, verified badge
- Social links — hidden until match is accepted
- "Apply" button (logged-in users only, cannot apply to own trip)
- Shows "Already Applied" state if user has applied

### 5. My Trips Page (`/my-trips`)
- Two tabs: **My Requests** and **My Applications**
- My Requests tab:
  - Lists all trips the user posted
  - Shows applicant count per trip
  - Button to view applicants → Accept or Reject each one
  - Option to close/delete a request
- My Applications tab:
  - Lists trips the user applied to
  - Shows status: Pending / Accepted / Rejected
  - On accepted: shows the requester's social links

### 6. Profile Page (`/profile/[id]`)
- Name, avatar, verified badge
- Short bio
- Social links (visible only to matched users)
- Number of past trips

### 7. My Profile / Settings (`/settings`)
- Edit name, avatar, bio
- Add/update social media links (Instagram, Twitter, WhatsApp)
- Identity verification CTA (triggers Jumio/Veriff flow)
- Subscription/billing (Stripe portal)

### 8. Notifications
- In-app notification bell + email notifications for:
  - "Someone applied to your [destination] trip"
  - "Your application to [name]'s trip was accepted"
  - "Your application to [name]'s trip was rejected"

---

## User Flow

```
User visits site
    ↓
Signs up / logs in (Supabase Auth)
    ↓
Optionally completes KYC → gets Verified badge (paid, one-time)
    ↓
Posts a trip request OR browses existing requests
    ↓
Applies to a request (one click)
    ↓
Requester receives notification → views applicant profile
    ↓
Requester accepts or rejects
    ↓
Both users receive notification
    ↓
Accepted users can now see each other's social media links
    ↓
They coordinate off-platform (WhatsApp, Instagram, etc.)
```

---

## Monetization

### 1. Verified Badge (Priority)
- One-time fee: ~$10–20 via Stripe
- Triggers 3rd party KYC (Jumio/Veriff)
- Displays a visible verified checkmark on profile and trip cards
- Unverified users have lower visibility in browse results

### 2. Freemium Limits
- Free: Post up to 2 trip requests per month, apply to up to 5
- Pro (~$8/month or $50/year via Stripe): Unlimited posts and applications, priority placement in browse results

### 3. Per-Match Fee (Phase 2)
- Charge a small fee ($1–3) when both users accept each other
- Only charge when real value is delivered

### 4. Travel Affiliate Links (Phase 2)
- Show flight/hotel deals relevant to the user's posted destination
- Affiliate programs: Booking.com, Skyscanner, GetYourGuide
- Display on trip detail pages and post-match confirmation screen

### 5. Travel Insurance Upsell (Phase 2)
- Partner with SafetyWing or World Nomads
- Show CTA on trip post confirmation page
- Earn commission per sale

---

## Security & Privacy Rules

- Social media links are hidden from all users until a match is accepted by both parties
- WhatsApp number is never shown publicly
- KYC handled entirely by 3rd party (Jumio or Veriff) — no sensitive ID data stored in app
- Users can report or block other users
- Trip requests auto-close after the end date passes

---

## MVP Build Order (6–8 Weeks)

| Week | Milestone |
|---|---|
| 1 | Project setup, Supabase config, auth (sign up/login) |
| 2 | User profile page + social links + settings |
| 3 | Post a trip form + browse page with filters |
| 4 | Apply to trip + requester accept/reject flow |
| 5 | Social links reveal on match + email notifications |
| 6 | Stripe integration (verified badge + freemium) |
| 7 | KYC integration (Jumio or Veriff) |
| 8 | Polish, bug fixes, mobile responsiveness, launch |

---

## What Is Out of Scope (Do Not Build)

- In-app messaging or chat
- Bill splitting or payment between users
- Native mobile app (ship web first, add later)
- Map or GPS features
- Ratings or review system (Phase 2 at earliest)

---

## Design Guidelines

- Mobile-first responsive design
- Clean, minimal UI — no clutter
- Verified badge must be visually prominent (blue checkmark)
- Social links section on profile should be clearly labeled as "Visible after match only"
- Color palette: suggest travel-inspired (sky blue, white, warm accent)
- No dark patterns — keep actions clear and honest

---

## Environment Variables Required

```
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY
STRIPE_SECRET_KEY
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY
STRIPE_WEBHOOK_SECRET
VERIFF_API_KEY (or JUMIO_API_KEY)
RESEND_API_KEY (or SENDGRID_API_KEY)
NEXT_PUBLIC_APP_URL
```

---

## Contact

Product Owner: David  
Email: davidtolu110@gmail.com

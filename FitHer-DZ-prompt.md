# FitHer DZ: builder prompts

Paste the prompts **one at a time**, in order. Test each result before sending the next.

---

## Prompt 1: Design system and public website

```
Build "FitHer DZ", an Algerian digital marketplace that connects women with qualified female sports coaches for online training. It is a serious digital business, not a generic fitness site or a video library.

STACK
Next.js (App Router), TypeScript, Tailwind CSS. Responsive web app. In this first step build only the public pages, with realistic sample data kept in one file so a database can replace it later.

LANGUAGE
French by default, with Arabic (full right-to-left layout) and English. Keep all text in translation files. Prices in DZD.

VISUAL IDENTITY: cinematic, calm, elegant, feminine. No childish graphics, no excess pink.
- Deep purple #2E1A47, lavender #CBB8E6, page background #F3EEFA, white, ink #1F1728, muted #5F5668, accent rose #A83E6C for main buttons.
- Fonts: Urbanist for interface and giant titles, Gilda Display for section headings and coach names. Use Tajawal for Arabic.
- Easing: cubic-bezier(.65,0,.35,1) for layout moves, cubic-bezier(.16,1,.3,1) for reveals.

NAVIGATION
Fixed, 74px, transparent with white text over the hero. After scrolling 30% of the screen it becomes frosted light lavender with dark text.
Logo "FitHer DZ". Links: Coaches, Programs, How it works. Right side: "Become a coach", language switcher, account pill button.

HERO (full screen, min-height 680px, edge to edge)
- Three slides that advance every 5.2s. Each has a full-bleed photo, a purple tint at the top, and a giant uppercase title (Urbanist 700, about 8vw) filled with a white gradient that fades toward the bottom.
  1. "TRAIN YOUR WAY"  2. "FIND YOUR COACH"  3. "STRONGER TOGETHER"
- Signature transition: a soft, misty right-to-left wipe lasting 1.25s. A gradient mask with a soft edge (35% wide) reveals the new photo and title together, with a blurred lavender mist band riding the edge. No crossfade. In Arabic, mirror the direction.
- Drifting white clouds at the bottom (screen blend, masked so no hard edges show). On scroll they rise and swell, and the hero melts into the page background. Cloud image (white on black): https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261115_005635_6590354a-216c-40a2-9f84-93abe97dc7b1.png&w=2400&q=85
- Right side: three round thumbnails in a column on two thin concentric rings. The active one is large with a soft halo. Clicking one changes the slide. A short caption with a vertical white bar sits beside it.
- A large white rounded search bar with four fields: Sport (yoga, pilates, strength, cardio, postnatal...), Goal, Level, Language. Each opens a popover. The send button filters the coach list and scrolls to it.

COACHES SECTION
"Recommended Coaches" with a "See all" pill. Grid of 8 portrait cards (203:268, radius 12px): photo, price per month pill, heart button, name, speciality, rating, number of reviews. Cards rise in on scroll and lift on hover.

COACH DETAIL PAGE
Clicking a card makes its photo fly smoothly (900ms) into the main image of the detail page.
Two columns: left has the photo and three thumbnails; right has name, biography, qualifications and certifications, speciality, experience, training approach, programs, and a subscription card (plan choice and "Subscribe" button), then reviews and "Similar coaches".

OTHER PAGES
Coach list with search and filters, coach comparison (up to 3), How it works, login, and two separate sign-up forms (member, coach).

RESPONSIVE AND ACCESSIBILITY
- Under 1000px: menu icon, 2-column grid, detail page in 1 column.
- Under 640px: titles wrap, search bar becomes 2x2 with a full-width button, hide the hero caption.
- No horizontal scrolling. Readable contrast, keyboard navigation, respect "reduced motion". Custom dot cursor only on devices with a mouse.

PHOTOS
Use local placeholders in /public/images (soft purple gradients, clearly named) so I can add my own licensed photos. Label all sample coaches and reviews as demo data.
```

---

## Prompt 2: Accounts and database

```
Keep the design exactly as it is. Connect Supabase for authentication, database and file storage.

Roles: member, coach, admin. A user can never choose or change her own role to admin.

Tables: profiles, coach_profiles, certifications, programs, sessions, exercises, subscription_plans, subscriptions, payments, session_completions, reviews, favorites.

Rules:
- A coach profile is public only after an admin approves her certifications.
- Members see paid program content only while their subscription is active.
- Coaches see only their own clients and programs.
- Certificates and payment receipts are stored privately.
- Only members who subscribed to a coach can review her.

Enforce all of this with Row Level Security, not only in the interface. Replace the sample data with database queries. Tell me step by step which keys and settings I need to add.
```

---

## Prompt 3: Dashboards, programs and subscriptions

```
Build two clearly different dashboards in the same visual identity, clean and calm (no hero animation here).

Member: active subscriptions, her coach, current program, weekly schedule, mark session as done, progress, notifications.

Coach: client list, active subscriptions, client progress, create and edit programs (days, sessions, videos, instructions, duration, target level), subscription plans.

Admin: approve coaches, confirm payments, manage reports.

Payments for this first version are manual: the member pays by CCP or BaridiMob and uploads the receipt; the admin checks it, then the subscription becomes active. Store the platform commission on each payment. Keep the code ready for an online payment gateway (Edahabia / CIB) later.
```

---

## Prompt 4: Messaging and community

```
Add private messaging between a member and the coach she subscribes to, and a women-only community space with posts, comments, encouragement reactions and group challenges. Add report, block and admin moderation tools. Members can use a display name, and progress data is private by default. Then check security and mobile layout across the whole app and list anything still unfinished.
```

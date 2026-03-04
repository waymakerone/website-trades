# Trades & Home Services Website — Product Requirements

**Status:** Approved
**Author:** Waymaker
**Date:** 2026-03-03

## Problem Statement

Trades businesses — plumbers, electricians, builders, painters, cleaners, landscapers, HVAC technicians — depend on trust more than almost any other industry. Customers are letting a stranger into their home, often to work on critical systems like water, electricity, or gas. Before picking up the phone, they need to verify licences, check insurance, read reviews, and get a sense of whether this person is reliable. The stakes feel personal in a way that buying a product online never does.

Most tradies rely on word-of-mouth referrals and a Google Business profile. This works until it doesn't — when a new homeowner moves to the area and doesn't know anyone, they search "plumber near me" or "electrician [suburb]." Without a website, the tradie is invisible in that search. A Google Business profile helps, but a dedicated website ranks better, converts more visitors into quote requests, and communicates professionalism that a bare-bones listing cannot.

The barrier to entry for trades websites has historically been cost and complexity. A tradie shouldn't need to spend $3,000 on a web agency or wrestle with WordPress. They need a fast, trustworthy, mobile-first site that puts the phone number front and centre, shows their licence and insurance, displays photos of completed work, surfaces Google Reviews, and makes it dead simple to request a quote. That's exactly what this blueprint delivers.

## Goals

1. **Generate quote requests** — The primary conversion action. Every section should funnel the visitor toward requesting a quote or calling directly.
2. **Establish trust immediately** — Licence numbers, insurance details, years of experience, and guarantees must be visible within the first scroll.
3. **Rank in local search** — Appear for "[trade] [suburb/city]" searches and Google Maps results.
4. **Showcase completed work** — Before/after photos are the most persuasive proof of quality for trades work.
5. **Make calling effortless** — Phone number in the header, clickable on mobile, visible on every screen.

## Non-Goals

- **This is not a job management or scheduling system.** The site does not manage bookings, dispatch, or calendars. Those are handled by trade-specific software (ServiceM8, Tradify, Fergus).
- **This is not an invoicing or payment platform.** No payment processing or invoice generation.
- **This is not a multi-location franchise site.** The blueprint is designed for a single business, even if it services a wide area.
- **This is not a blog.** No blog section. Content marketing is a separate initiative.

## Sections

### Hero Banner

**Purpose:** Immediate trust. The hero must answer three questions in under 3 seconds: What trade? Where? Can I trust them? Tradies compete on reliability and locality — the hero should communicate both instantly. A visitor from a Google search has high intent; don't waste it with vague messaging.

**Content Questions:**
- What is the business name?
- What trade or service do you provide? (e.g. "Licensed Plumber," "Residential Electrician," "House Painting")
- What area do you service? (e.g. "Servicing Sydney's Northern Beaches," "Melbourne's Inner West")
- Do you have a photo of your team, vehicle, or work in progress?

**Design Notes:** Full-width hero with a strong, clear headline: "[Business Name] — Licensed [Trade] in [Area]." Phone number prominently displayed in the hero, not just the header. A high-contrast CTA button: "Get a Free Quote" in orange or yellow on dark background. Trust badges (licensed, insured, years of experience) visible in the hero section or immediately below it. The photo should show real people and real work — a branded vehicle, a team on-site, or a completed project. Avoid stock photos of smiling people in hard hats.

---

### Services

**Purpose:** List all services clearly so a customer can confirm "yes, they do what I need" without guessing. Trades businesses often offer a wider range of services than customers expect — a plumber might also do gas fitting, a builder might do renovations and new builds. Make it explicit.

**Content Questions:**
- What are all the services you offer? (List every service, not just the main ones)
- Do you have any specialisations? (e.g. "Specialising in heritage home rewiring," "Commercial and residential")
- Do you offer emergency or after-hours services?
- Are there services you do NOT offer that people commonly ask about?

**Design Notes:** Icon + text grid layout. Each service gets a card with an icon (or simple illustration), service name, and a one-sentence description. If emergency services are offered, highlight them with a distinct colour or badge ("24/7 Emergency Call-outs"). Group services into logical categories if there are more than 8 (e.g. "Residential," "Commercial," "Emergency"). Each card should link or scroll to the quote form.

---

### Trust Signals

**Purpose:** Licences, insurance, experience, and guarantees. This is the section that separates a professional tradesperson from a random person on Gumtree. For regulated trades (electrical, plumbing, gas), displaying the licence number is not just good practice — customers actively look for it.

**Content Questions:**
- What is your licence or registration number?
- Do you have public liability insurance? What is the coverage amount?
- How many years of experience do you have?
- Do you offer any workmanship guarantees? (e.g. "12-month guarantee on all work")
- Are you a member of any trade associations? (e.g. Master Plumbers, Master Electricians)

**Design Notes:** Horizontal bar or badge grid, ideally placed just below the hero so it is visible without scrolling. Each trust signal as a compact badge: a shield icon + "Licensed: #12345", a shield + "Fully Insured", a clock + "15+ Years Experience", a checkmark + "Satisfaction Guaranteed." Trade association logos displayed alongside. This section should be dense with information but visually clean — badges, not paragraphs.

---

### Work Gallery

**Purpose:** Before/after photos are the most powerful sales tool for trades businesses. A customer can read 10 reviews, but one set of before/after photos of a bathroom renovation is worth more than all of them. This section proves competence visually.

**Content Questions:**
- Do you have photos of completed work?
- Do you have before/after photo pairs?
- Roughly how many projects could you showcase? (Recommended: 6-10 projects)
- Can you add brief descriptions? (e.g. "Full bathroom renovation — Mosman, 2025")

**Design Notes:** Grid layout with before/after pairs where available. Each project gets a card with the photo(s), a brief description, and the suburb or area. Clicking opens a lightbox with larger images. Photos should be well-lit and show the quality of workmanship. If before/after pairs are available, display them side-by-side with a "Before" and "After" label. Lazy load all images.

---

### Reviews

**Purpose:** Customer reviews are everything for trades businesses. Over 90% of consumers read reviews before hiring a tradie. This section surfaces the best reviews and displays the aggregate Google rating prominently. Real names and real reviews build the trust needed to pick up the phone.

**Content Questions:**
- What is your Google Reviews rating and how many reviews do you have?
- Can you provide 3-5 standout reviews to feature?
- Are you on any other review platforms? (e.g. Hipages, ServiceSeeking, ProductReview)
- Do you have any video testimonials?

**Design Notes:** Large aggregate rating displayed first: "4.9 stars from 87 Google Reviews" with a Google icon. Below that, 3-5 featured review cards with the review text, customer first name, suburb, and star rating. If the tradie is on multiple platforms, show a row of platform badges with ratings. Keep reviews concise — if a review is long, truncate with "Read more" expanding inline. A link to the Google Reviews page for visitors who want to see all reviews.

---

### Quote / Contact Form

**Purpose:** The primary conversion point. For trades businesses, the quote request is the equivalent of a reservation for a restaurant. The form must be simple, mobile-friendly, and ask only what is needed to start a conversation. Every unnecessary field reduces submissions.

**Content Questions:**
- What information do you need to provide a quote? (Name, phone, email, service type, description of work)
- What is your preferred method of contact? (Phone call, text, email)
- What is the main phone number? (This will be displayed prominently)
- Do you offer free quotes?

**Design Notes:** High-contrast section background (dark blue or the primary colour) to visually separate it from the rest of the page. Large headline: "Get a Free Quote" or "Request a Call Back." Form fields: name, phone number (required), email, service type (dropdown), and description of work (textarea). Phone number displayed in large bold text next to the form: "Prefer to call? [phone number]." On mobile, a sticky "Call Now" or "Get a Quote" button fixed to the bottom of the screen for the entire page. The phone number must be a `tel:` link.

---

### Service Areas

**Purpose:** Clearly define the suburbs, regions, or postcodes the business services. This is critical for local SEO — listing specific suburbs helps the site rank for "[trade] [suburb]" searches. It also sets customer expectations so they don't enquire from outside the service area.

**Content Questions:**
- What suburbs, cities, or regions do you service?
- Is there a maximum travel distance from your base?
- Do you charge travel fees for distant locations?
- Are there areas you specifically do NOT service?

**Design Notes:** Clean list or grid of suburb/area names, optionally grouped by region. If the service area is defined by radius, include a statement: "We service all suburbs within 30km of [base location]." A simple embedded map with the service area highlighted is a bonus but not required. The suburb list should be formatted as plain text (not images) for SEO — search engines need to read these location names.

---

## Design Specification

| Token | Value |
|-------|-------|
| Colour Palette | Bold and trustworthy — dark blue or green as primary, white background, orange or yellow for CTAs (high contrast = more clicks). Avoid pastels. |
| Typography | Strong sans-serif (e.g. Inter, Poppins). Large headings, readable body. Phone numbers in a large, bold font. |
| Mood | Reliable, professional, local. The site should feel like a trusted tradie, not a faceless corporation. |
| Layout | Full-width sections. Phone number in the header. Sticky "Get a Quote" button on mobile. Trust badges visible above the fold. |

## Content Requirements

What the user must provide:

- Business name, trade type, and service area
- Photo of team, vehicle, or work in progress (not stock photos)
- Full list of services offered, including specialisations and emergency availability
- Licence or registration number
- Insurance details (type and coverage amount)
- Years of experience
- Workmanship guarantees (if offered)
- Trade association memberships and logos
- 6-10 photos of completed work, ideally including before/after pairs with brief descriptions
- Google Reviews rating and review count
- 3-5 featured customer reviews with first names and suburbs
- Phone number (primary — will be displayed prominently throughout the site)
- Email address
- Quote form field preferences (recommended: name, phone, email, service type, description)
- List of suburbs, regions, or postcodes serviced

## Technical Requirements

- Single-page layout with smooth scroll navigation
- Semantic HTML: `nav`, `main`, `section`, `footer`
- Mobile-first responsive design (375px → 768px → 1024px+)
- Performance: compressed images, lazy loading, minimal JS
- Accessibility: proper heading hierarchy, alt text, colour contrast (WCAG AA)
- SEO: meta title + description, Open Graph tags, semantic markup
- `tel:` links on all phone numbers for one-tap mobile calling
- Phone number displayed in the site header, visible at all scroll positions
- Quote request form with fields: name, phone (required), email, service type (dropdown), description (textarea)
- Sticky "Call Now" or "Get a Quote" button on mobile, fixed to the bottom of the viewport
- `LocalBusiness` and `HomeAndConstructionBusiness` (or relevant sub-type) structured data (JSON-LD)
- Service area suburbs listed as semantic HTML text content (not images) for local SEO indexing
- Before/after photo pairs displayed side-by-side with labels
- Lightbox component for work gallery with lazy loading
- Trust badges rendered as inline elements visible above the fold without scrolling
- Google Reviews aggregate rating displayed with structured `AggregateRating` data

## Success Criteria

| Metric | Target |
|--------|--------|
| Mobile responsive | Works on 375px+ screens |
| Page load | < 3 seconds on 3G |
| Accessibility | WCAG AA compliant |
| SEO ready | Meta tags, semantic HTML, LocalBusiness structured data, suburb names indexable |
| Build time (with AI) | < 30 minutes |
| Phone number visible | Displayed in header and hero, clickable on mobile |
| Quote form accessible | Sticky CTA on mobile; form reachable in 1 tap from any scroll position |
| Trust signals visible | Licence, insurance, and experience visible within first viewport |
| Service areas listed | All suburbs/regions listed as indexable text for local SEO |

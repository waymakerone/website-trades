---
sync:
  type: doc
  layer: Website — Trades & Home Services
build:
  status: todo
  phase: 1
  priority: P0
  depends_on: []
  started_at: null
  completed_at: null
---

# Phase 1: Build Trades & Home Services Website

**Goal:** A complete, deployed trades website with all sections — hero, services, trust signals, work gallery, reviews, quote/contact form, service areas. Mobile-first, semantic HTML, performance-optimised.

**PRD Reference:** `docs/01-planning/product-requirements/website-trades-prd.md`

---

## Build Path Detection

Detect your environment:

- **IDE Path** (Claude Code, Cursor, Codex) — you have filesystem access, can create files, run dev servers
- **Conversational Path** (Claude Desktop, Host Direct) — you have MCP tools, build in conversation, deploy via `host_app_upload`

Both paths produce the same output — a deployed website. Follow the instructions for your environment below.

---

## IDE Path

### 1. Project Setup

Create a single-page website project:

```
website-trades/
├── index.html          # Main page with all sections
├── styles.css          # All styles (mobile-first)
├── script.js           # Minimal JS (smooth scroll, mobile menu toggle, form validation, tel: links)
└── assets/             # Images and icons
    ├── hero.jpg            # Hero image (tradesperson at work or completed project)
    ├── gallery/            # Work photos, before/after shots (optimised WebP/JPG)
    ├── trust/              # Trust badge icons (licensed, insured, etc.)
    ├── favicon.svg         # Business icon
    └── og-image.jpg        # Social sharing image (1200x630)
```

### 2. HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="[Business Name] — Licensed [trade] in [area]. [X] years experience. Call [phone] for a free quote.">
  <title>[Business Name] — [Trade] in [City/Region]</title>
  <link rel="icon" href="assets/favicon.svg" type="image/svg+xml">
  <meta property="og:title" content="[Business Name] — [Trade] in [City/Region]">
  <meta property="og:description" content="Licensed [trade] serving [area]. Free quotes. Call [phone].">
  <meta property="og:image" content="assets/og-image.jpg">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Poppins:wght@600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">

  <!-- Structured Data: LocalBusiness + HomeAndConstructionBusiness -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "HomeAndConstructionBusiness",
    "name": "[Business Name]",
    "image": "[hero image URL]",
    "description": "Licensed [trade] serving [area]. [X] years experience.",
    "address": {
      "@type": "PostalAddress",
      "addressLocality": "[City]",
      "addressRegion": "[State]",
      "postalCode": "[Postcode]",
      "addressCountry": "[Country Code]"
    },
    "geo": {
      "@type": "GeoCoordinates",
      "latitude": "[lat]",
      "longitude": "[lng]"
    },
    "telephone": "[Phone Number]",
    "url": "[Website URL]",
    "areaServed": [
      { "@type": "City", "name": "[City 1]" },
      { "@type": "City", "name": "[City 2]" }
    ],
    "hasOfferCatalog": {
      "@type": "OfferCatalog",
      "name": "[Trade] Services",
      "itemListElement": [
        { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "[Service 1]" } },
        { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "[Service 2]" } }
      ]
    },
    "aggregateRating": {
      "@type": "AggregateRating",
      "ratingValue": "[4.9]",
      "reviewCount": "[85]"
    }
  }
  </script>
</head>
<body>
  <!-- Sticky mobile phone bar -->
  <div id="phone-bar" class="phone-bar">
    <a href="tel:[phone]" class="phone-bar-link">
      <!-- Phone SVG icon --> Call [Phone Number]
    </a>
  </div>

  <nav id="navbar"><!-- Nav with logo + links + Call Now / Get a Quote CTA --></nav>
  <main>
    <section id="hero"><!-- Bold headline, phone number, Get a Quote CTA --></section>
    <section id="trust"><!-- Trust badges: Licensed, Insured, X Years, Free Quotes --></section>
    <section id="services"><!-- Full services list --></section>
    <section id="gallery"><!-- Work gallery with before/after --></section>
    <section id="reviews"><!-- Google Reviews + testimonials --></section>
    <section id="quote"><!-- Quote request form --></section>
    <section id="areas"><!-- Service areas list --></section>
  </main>
  <footer><!-- Phone number, quick links, copyright --></footer>

  <!-- Lightbox for gallery (hidden by default) -->
  <div id="lightbox" class="lightbox" role="dialog" aria-label="Photo viewer" hidden>
    <button class="lightbox-close" aria-label="Close">&times;</button>
    <img class="lightbox-img" src="" alt="">
    <button class="lightbox-prev" aria-label="Previous">&lsaquo;</button>
    <button class="lightbox-next" aria-label="Next">&rsaquo;</button>
  </div>

  <script src="script.js"></script>
</body>
</html>
```

### 3. Build Sections

#### 3.1 Sticky Phone Bar

A mobile-only bar fixed at the bottom of the screen with a large, tappable phone number. This is the single most important conversion element for a trades website.

```html
<div id="phone-bar" class="phone-bar">
  <a href="tel:[phone-number]" class="phone-bar-link">
    <svg class="phone-icon" viewBox="0 0 24 24" width="20" height="20" fill="currentColor">
      <path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/>
    </svg>
    Call Now: [Formatted Phone Number]
  </a>
</div>
```

- Fixed to the bottom of the viewport on mobile (below 768px). Hidden on desktop (phone is in the nav and hero instead).
- Large font, high-contrast background (accent colour), full-width tap target.
- `z-index: 999` so it stays above all other content.

#### 3.2 Navigation

Sticky nav with the phone number prominently displayed on desktop.

```html
<nav id="navbar" class="navbar">
  <div class="nav-inner container">
    <a href="#hero" class="nav-logo">[Business Name]</a>
    <button class="nav-toggle" aria-label="Toggle menu" aria-expanded="false">
      <span class="hamburger"></span>
    </button>
    <ul class="nav-links">
      <li><a href="#services">Services</a></li>
      <li><a href="#gallery">Our Work</a></li>
      <li><a href="#reviews">Reviews</a></li>
      <li><a href="#areas">Areas</a></li>
      <li class="nav-phone">
        <a href="tel:[phone-number]" class="nav-phone-link">
          <!-- Phone icon --> [Phone Number]
        </a>
      </li>
      <li><a href="#quote" class="nav-cta">Get a Free Quote</a></li>
    </ul>
  </div>
</nav>
```

- Phone number visible in the desktop nav bar (not hidden in mobile menu).
- CTA button: "Get a Free Quote" in the accent colour (orange or yellow for high visibility).
- Bold, strong font — trades websites need to feel solid and reliable, not delicate.

#### 3.3 Hero (`#hero`)

Direct, no-nonsense hero. Phone number, services, and a strong CTA above the fold.

```html
<section id="hero" class="hero">
  <div class="hero-overlay"></div>
  <div class="container hero-content">
    <h1 class="hero-title">[Trade] You Can Trust in [City/Region]</h1>
    <p class="hero-subtitle">Licensed & insured. [X] years of experience. Residential & commercial.</p>

    <div class="hero-phone">
      <a href="tel:[phone-number]" class="hero-phone-link">[Formatted Phone Number]</a>
      <span class="hero-phone-note">Call for a free quote</span>
    </div>

    <div class="hero-actions">
      <a href="#quote" class="btn btn-primary btn-lg">Get a Free Quote</a>
      <a href="#services" class="btn btn-secondary btn-lg">Our Services</a>
    </div>
  </div>
</section>
```

- Background image of the tradesperson at work or a completed project. Dark overlay for text contrast.
- The **phone number must be large** — at least 2rem on mobile, 2.5rem on desktop. It is the primary conversion mechanism.
- H1 includes the trade type AND the location for SEO (e.g., "Electricians You Can Trust in Sydney's Northern Beaches").
- Two CTAs: primary (Get a Free Quote — scrolls to form) and secondary (Our Services).

#### 3.4 Trust Signals (`#trust`)

A row of trust badges immediately below the hero. These are critical for trades — customers need to know you are licensed and insured before they scroll any further.

```html
<section id="trust" class="trust">
  <div class="container">
    <div class="trust-grid">
      <div class="trust-badge">
        <div class="trust-icon">
          <!-- Shield/checkmark SVG icon -->
        </div>
        <h3 class="trust-title">Fully Licensed</h3>
        <p class="trust-detail">Licence #[number]</p>
      </div>
      <div class="trust-badge">
        <div class="trust-icon">
          <!-- Insurance/umbrella SVG icon -->
        </div>
        <h3 class="trust-title">Fully Insured</h3>
        <p class="trust-detail">$[X]M public liability</p>
      </div>
      <div class="trust-badge">
        <div class="trust-icon">
          <!-- Clock/calendar SVG icon -->
        </div>
        <h3 class="trust-title">[X]+ Years</h3>
        <p class="trust-detail">Serving [area] since [year]</p>
      </div>
      <div class="trust-badge">
        <div class="trust-icon">
          <!-- Star SVG icon -->
        </div>
        <h3 class="trust-title">[4.9] Star Rating</h3>
        <p class="trust-detail">[85]+ Google Reviews</p>
      </div>
    </div>
  </div>
</section>
```

- 4 badges in a horizontal row (2x2 on mobile, 4 columns on desktop).
- Each badge: icon + title + supporting detail.
- Background colour: light surface colour or the primary colour with white text.
- No fluff — just facts. Licence number, insurance amount, years, rating.

#### 3.5 Services (`#services`)

A comprehensive list of all services with clear descriptions.

```html
<section id="services" class="services">
  <div class="container">
    <h2 class="section-title">Our Services</h2>
    <p class="section-subtitle">[Trade] services for residential and commercial properties in [area].</p>

    <div class="services-grid">
      <div class="service-card">
        <div class="service-icon">
          <!-- Service-specific SVG icon -->
        </div>
        <h3 class="service-name">[Service Name]</h3>
        <p class="service-description">[2-3 sentence description of the service, what it includes, typical scenarios]</p>
      </div>
      <!-- Repeat for each service -->
    </div>

    <div class="services-cta">
      <p>Not sure what you need? We can help.</p>
      <a href="tel:[phone-number]" class="btn btn-primary">Call Us: [Phone]</a>
    </div>
  </div>
</section>
```

- **Grid layout**: 1 column mobile, 2 tablet, 3 desktop.
- Each card has an icon, service name, and description.
- After the grid, include a "Not sure what you need?" section with a phone CTA. Trades customers often do not know the exact service name — make it easy to call.

#### 3.6 Work Gallery (`#gallery`)

Photo gallery showcasing completed work. Before/after shots are extremely effective for trades.

```html
<section id="gallery" class="gallery">
  <div class="container">
    <h2 class="section-title">Our Work</h2>
    <p class="section-subtitle">Recent projects across [area].</p>

    <div class="gallery-grid">
      <!-- Standard photo -->
      <div class="gallery-item" data-index="0">
        <img src="assets/gallery/project-1.jpg" alt="[Descriptive alt — e.g., Kitchen renovation in Mosman — new cabinetry and stone benchtops]" loading="lazy">
        <div class="gallery-caption">
          <span class="gallery-location">[Suburb/Location]</span>
          <span class="gallery-service">[Service Type]</span>
        </div>
      </div>

      <!-- Before/After pair -->
      <div class="gallery-item gallery-before-after" data-index="1">
        <div class="ba-container">
          <img src="assets/gallery/project-2-before.jpg" alt="Before: [description]" loading="lazy">
          <div class="ba-label ba-before">Before</div>
        </div>
        <div class="ba-container">
          <img src="assets/gallery/project-2-after.jpg" alt="After: [description]" loading="lazy">
          <div class="ba-label ba-after">After</div>
        </div>
      </div>

      <!-- Repeat for 6-12 photos -->
    </div>
  </div>
</section>
```

- **Grid layout**: 2 columns on mobile, 3 on tablet, 4 on desktop.
- **Before/after items**: Display side by side within a single grid cell (span 2 columns on desktop). Label each with "Before" and "After" overlays.
- **Captions**: Show the suburb/location and service type below each image. This helps with local SEO.
- **Lightbox**: Click to view full-size. Prev/next navigation. Close on Escape.
- **Alt text**: Every image must have descriptive, location-specific alt text.

#### 3.7 Reviews (`#reviews`)

Google Reviews are the single strongest trust signal for trades. Display them prominently.

```html
<section id="reviews" class="reviews">
  <div class="container">
    <h2 class="section-title">What Our Customers Say</h2>

    <div class="reviews-overall">
      <div class="overall-rating">
        <span class="rating-number">[4.9]</span>
        <div class="stars" aria-label="4.9 out of 5 stars">
          <!-- 5 star SVG icons -->
        </div>
        <span class="review-count">[85]+ reviews on Google</span>
      </div>
      <a href="https://g.page/[business]/review" class="btn btn-outline" target="_blank" rel="noopener">Leave a Review</a>
    </div>

    <div class="reviews-grid">
      <blockquote class="review-card">
        <div class="review-stars" aria-label="5 out of 5 stars"><!-- Star icons --></div>
        <p class="review-text">"[Review text — what the customer says about the work, professionalism, result]"</p>
        <footer class="review-author">
          <cite>[Reviewer Name]</cite>
          <span class="review-source">Google Review</span>
        </footer>
      </blockquote>
      <!-- Repeat for 4-6 reviews -->
    </div>
  </div>
</section>
```

- Overall rating displayed large at the top with star icons.
- "Leave a Review" button links to the Google Business review page.
- Review cards show stars, quote, and reviewer name. 1 column mobile, 2 tablet, 3 desktop.

#### 3.8 Quote / Contact Form (`#quote`)

The primary conversion form. Simple, not intimidating. Trades customers want to describe their problem, not fill in 20 fields.

```html
<section id="quote" class="quote">
  <div class="container quote-content">
    <div class="quote-info">
      <h2 class="section-title">Get a Free Quote</h2>
      <p class="quote-lead">Tell us about your job and we'll get back to you within [X] hours with a free, no-obligation quote.</p>

      <div class="quote-contact">
        <div class="quote-phone">
          <h3>Prefer to call?</h3>
          <a href="tel:[phone-number]" class="phone-link-large">[Formatted Phone Number]</a>
          <p>Available [hours] — [days]</p>
        </div>
        <div class="quote-email">
          <h3>Email us</h3>
          <a href="mailto:[email]">[email@example.com]</a>
        </div>
      </div>
    </div>

    <form class="quote-form" action="#" method="POST" novalidate>
      <div class="form-group">
        <label for="quote-name">Your Name *</label>
        <input type="text" id="quote-name" name="name" required>
        <span class="form-error" aria-live="polite"></span>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label for="quote-phone">Phone *</label>
          <input type="tel" id="quote-phone" name="phone" required>
          <span class="form-error" aria-live="polite"></span>
        </div>
        <div class="form-group">
          <label for="quote-email">Email</label>
          <input type="email" id="quote-email" name="email">
        </div>
      </div>
      <div class="form-group">
        <label for="quote-suburb">Suburb / Area *</label>
        <input type="text" id="quote-suburb" name="suburb" required placeholder="e.g., Mosman, Neutral Bay">
        <span class="form-error" aria-live="polite"></span>
      </div>
      <div class="form-group">
        <label for="quote-service">Type of Work</label>
        <select id="quote-service" name="service">
          <option value="">Select a service</option>
          <option value="[service-1]">[Service 1]</option>
          <option value="[service-2]">[Service 2]</option>
          <option value="other">Other / Not Sure</option>
        </select>
      </div>
      <div class="form-group">
        <label for="quote-details">Tell Us About the Job *</label>
        <textarea id="quote-details" name="details" rows="5" required placeholder="Describe what needs doing, any photos or measurements you have, and when you'd like the work done."></textarea>
        <span class="form-error" aria-live="polite"></span>
      </div>
      <button type="submit" class="btn btn-primary btn-lg">Request Free Quote</button>
      <p class="form-note">We respond to all enquiries within [X] hours.</p>
    </form>
  </div>
</section>
```

- Two-column layout on desktop: phone/email contact on the left, form on the right. Stacked on mobile.
- Fields: Name (required), Phone (required — trades prefer to call back), Email (optional), Suburb (required — need to confirm service area), Service type (dropdown), Job description (required, textarea).
- Phone number displayed large next to the form — many trades customers would rather call than fill in a form.
- Add a `TODO` comment noting the form needs a backend or form service.

#### 3.9 Service Areas (`#areas`)

A multi-column list of suburbs, regions, or cities the business services. This is important for local SEO.

```html
<section id="areas" class="areas">
  <div class="container">
    <h2 class="section-title">Areas We Service</h2>
    <p class="section-subtitle">Proudly serving [region] and surrounding areas.</p>

    <div class="areas-grid">
      <div class="area-column">
        <h3 class="area-region">[Region/District 1]</h3>
        <ul class="area-list">
          <li>[Suburb 1]</li>
          <li>[Suburb 2]</li>
          <li>[Suburb 3]</li>
          <li>[Suburb 4]</li>
          <li>[Suburb 5]</li>
        </ul>
      </div>
      <div class="area-column">
        <h3 class="area-region">[Region/District 2]</h3>
        <ul class="area-list">
          <li>[Suburb 6]</li>
          <li>[Suburb 7]</li>
          <!-- ... -->
        </ul>
      </div>
      <!-- Repeat for each region group -->
    </div>

    <div class="areas-note">
      <p>Don't see your area? <a href="tel:[phone-number]">Call us</a> — we may still be able to help.</p>
    </div>
  </div>
</section>
```

- **Multi-column list**: 2 columns mobile, 3 tablet, 4 desktop.
- Group suburbs by region or district with a heading for each group.
- Include a "Don't see your area?" note with a phone link.
- Every suburb listed helps with local SEO — search engines associate the business with these locations.

#### 3.10 Footer

```html
<footer class="footer">
  <div class="container footer-inner">
    <div class="footer-brand">
      <p class="footer-name">[Business Name]</p>
      <p class="footer-tagline">Licensed [Trade] — [Area]</p>
      <a href="tel:[phone-number]" class="footer-phone">[Formatted Phone Number]</a>
    </div>
    <div class="footer-links">
      <a href="#services">Services</a>
      <a href="#gallery">Our Work</a>
      <a href="#reviews">Reviews</a>
      <a href="#quote">Get a Quote</a>
    </div>
    <div class="footer-legal">
      <p>Licence #[number] | ABN [number]</p>
      <p>&copy; [Year] [Business Name]. All rights reserved.</p>
    </div>
  </div>
</footer>
```

- Phone number in the footer — always accessible.
- Licence number and ABN in the legal section for credibility.

### 4. CSS Architecture

Mobile-first with breakpoints at 768px and 1024px.

```css
/* ============================================
   Design Tokens
   ============================================ */
:root {
  /* Colours — Bold & Trustworthy */
  --color-primary: #1e3a5f;         /* Dark blue */
  --color-background: #ffffff;      /* Clean white */
  --color-surface: #f1f5f9;         /* Light grey */
  --color-text: #1e293b;            /* Dark slate */
  --color-text-muted: #64748b;      /* Medium grey */
  --color-accent: #f97316;          /* Orange — high visibility CTA */
  --color-accent-hover: #ea580c;
  --color-hero-overlay: rgba(0, 0, 0, 0.55);
  --color-border: #e2e8f0;
  --color-white: #ffffff;
  --color-success: #16a34a;         /* For trust badges */

  /* Alternative: Green primary with yellow CTA */
  /* --color-primary: #166534; --color-accent: #eab308; */

  /* Typography — Bold sans-serif */
  --font-heading: 'Poppins', system-ui, sans-serif;
  --font-body: 'Inter', system-ui, sans-serif;

  /* Spacing */
  --space-xs: 0.5rem;
  --space-sm: 1rem;
  --space-md: 2rem;
  --space-lg: 4rem;
  --space-xl: 6rem;
  --space-section: 8rem;

  /* Sizing */
  --container-max: 1200px;
  --nav-height: 64px;
  --border-radius: 8px;
  --border-radius-lg: 16px;
  --phone-bar-height: 56px;

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-base: 300ms ease;
}

/* ============================================
   Reset & Base
   ============================================ */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; scroll-padding-top: var(--nav-height); }
body {
  font-family: var(--font-body);
  color: var(--color-text);
  background: var(--color-background);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}
/* Add bottom padding on mobile for the sticky phone bar */
@media (max-width: 767px) {
  body { padding-bottom: var(--phone-bar-height); }
  html { scroll-padding-top: calc(var(--nav-height) + var(--phone-bar-height)); }
}
img { max-width: 100%; height: auto; display: block; }
a { color: inherit; text-decoration: none; }
ul { list-style: none; }

.container {
  max-width: var(--container-max);
  margin: 0 auto;
  padding: 0 var(--space-sm);
}
@media (min-width: 768px) {
  .container { padding: 0 var(--space-md); }
}

/* ============================================
   Key Patterns
   ============================================ */

section { padding: var(--space-xl) 0; }
@media (min-width: 768px) { section { padding: var(--space-section) 0; } }

.section-title {
  font-family: var(--font-heading);
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 700;
  margin-bottom: var(--space-xs);
  text-align: center;
}
.section-subtitle {
  text-align: center;
  color: var(--color-text-muted);
  margin-bottom: var(--space-lg);
  font-size: 1.1rem;
}

/* Sticky phone bar — mobile only */
.phone-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 999;
  background: var(--color-accent);
  padding: 0;
}
.phone-bar-link {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  color: var(--color-white);
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: 1.2rem;
  padding: 1rem;
  text-decoration: none;
  height: var(--phone-bar-height);
}
@media (min-width: 768px) {
  .phone-bar { display: none; }
  body { padding-bottom: 0; }
}

/* Hero */
.hero {
  position: relative;
  min-height: 90vh;
  display: flex;
  align-items: center;
  color: var(--color-white);
  background: url('assets/hero.jpg') center/cover no-repeat;
}
.hero-overlay {
  position: absolute; inset: 0;
  background: var(--color-hero-overlay);
}
.hero-content { position: relative; z-index: 1; }
.hero-title {
  font-family: var(--font-heading);
  font-size: clamp(2.5rem, 5vw, 4rem);
  font-weight: 800;
  line-height: 1.1;
  margin-bottom: var(--space-sm);
}
.hero-phone-link {
  display: inline-block;
  font-family: var(--font-heading);
  font-size: clamp(2rem, 4vw, 2.5rem);
  font-weight: 800;
  color: var(--color-accent);
  margin-bottom: var(--space-xs);
}

/* Trust badges */
.trust {
  background: var(--color-primary);
  color: var(--color-white);
  padding: var(--space-lg) 0;
}
.trust-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--space-md);
  text-align: center;
}
@media (min-width: 768px) {
  .trust-grid { grid-template-columns: repeat(4, 1fr); }
}
.trust-icon { font-size: 2.5rem; margin-bottom: var(--space-xs); }
.trust-title {
  font-family: var(--font-heading);
  font-size: 1.1rem;
  font-weight: 700;
}
.trust-detail { font-size: 0.85rem; opacity: 0.8; }

/* Services grid */
.services-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-md);
}
@media (min-width: 768px) {
  .services-grid { grid-template-columns: repeat(2, 1fr); }
}
@media (min-width: 1024px) {
  .services-grid { grid-template-columns: repeat(3, 1fr); }
}
.service-card {
  background: var(--color-surface);
  padding: var(--space-md);
  border-radius: var(--border-radius-lg);
  border-left: 4px solid var(--color-accent);
}
.service-icon { font-size: 2rem; margin-bottom: var(--space-xs); }
.service-name {
  font-family: var(--font-heading);
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: var(--space-xs);
}

/* Gallery grid */
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--space-xs);
}
@media (min-width: 768px) {
  .gallery-grid {
    grid-template-columns: repeat(3, 1fr);
    gap: var(--space-sm);
  }
}
@media (min-width: 1024px) {
  .gallery-grid { grid-template-columns: repeat(4, 1fr); }
}
.gallery-item {
  position: relative;
  overflow: hidden;
  border-radius: var(--border-radius);
  cursor: pointer;
}
.gallery-item img {
  width: 100%; height: 100%;
  object-fit: cover;
  aspect-ratio: 4/3;
  transition: transform var(--transition-base);
}
.gallery-item:hover img { transform: scale(1.05); }
.gallery-caption {
  position: absolute;
  bottom: 0; left: 0; right: 0;
  background: linear-gradient(transparent, rgba(0,0,0,0.7));
  color: white;
  padding: var(--space-sm);
  font-size: 0.8rem;
  display: flex;
  justify-content: space-between;
}

/* Before/After */
.gallery-before-after {
  grid-column: span 2;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2px;
}
.ba-container { position: relative; }
.ba-label {
  position: absolute;
  top: var(--space-xs);
  left: var(--space-xs);
  padding: 0.2rem 0.6rem;
  border-radius: 4px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
}
.ba-before { background: #ef4444; color: white; }
.ba-after { background: var(--color-success); color: white; }

/* Lightbox */
.lightbox {
  position: fixed; inset: 0; z-index: 1000;
  background: rgba(0, 0, 0, 0.95);
  display: flex; align-items: center; justify-content: center;
}
.lightbox[hidden] { display: none; }
.lightbox-img { max-width: 90vw; max-height: 85vh; object-fit: contain; }
.lightbox-close, .lightbox-prev, .lightbox-next {
  position: absolute; background: none; border: none;
  color: #fff; font-size: 2rem; cursor: pointer;
}
.lightbox-close { top: 1rem; right: 1rem; }
.lightbox-prev { left: 1rem; top: 50%; transform: translateY(-50%); }
.lightbox-next { right: 1rem; top: 50%; transform: translateY(-50%); }

/* Reviews */
.reviews { background: var(--color-surface); }
.reviews-overall {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-sm);
  margin-bottom: var(--space-lg);
}
.rating-number {
  font-family: var(--font-heading);
  font-size: 3rem;
  font-weight: 800;
}
.reviews-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-md);
}
@media (min-width: 768px) {
  .reviews-grid { grid-template-columns: repeat(2, 1fr); }
}
@media (min-width: 1024px) {
  .reviews-grid { grid-template-columns: repeat(3, 1fr); }
}
.review-card {
  background: var(--color-white);
  padding: var(--space-md);
  border-radius: var(--border-radius-lg);
}

/* Quote form */
.quote-content {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-lg);
}
@media (min-width: 768px) {
  .quote-content { grid-template-columns: 1fr 1fr; }
}
.phone-link-large {
  display: block;
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 800;
  color: var(--color-accent);
}
.quote-form .form-group { margin-bottom: var(--space-sm); }
.quote-form label {
  display: block;
  font-weight: 500;
  margin-bottom: 0.25rem;
  font-size: 0.9rem;
}
.quote-form input,
.quote-form select,
.quote-form textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius);
  font-family: var(--font-body);
  font-size: 1rem;
}
.form-row {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-sm);
}
@media (min-width: 768px) {
  .form-row { grid-template-columns: 1fr 1fr; }
}
.form-error {
  display: block;
  color: #dc2626;
  font-size: 0.85rem;
  min-height: 1.2rem;
}

/* Service areas */
.areas-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--space-md);
}
@media (min-width: 768px) {
  .areas-grid { grid-template-columns: repeat(3, 1fr); }
}
@media (min-width: 1024px) {
  .areas-grid { grid-template-columns: repeat(4, 1fr); }
}
.area-region {
  font-family: var(--font-heading);
  font-weight: 700;
  margin-bottom: var(--space-xs);
  color: var(--color-primary);
}
.area-list li {
  padding: 0.2rem 0;
  color: var(--color-text-muted);
}

/* Buttons */
.btn {
  display: inline-block;
  padding: 0.875rem 2rem;
  border-radius: var(--border-radius);
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: 1rem;
  cursor: pointer;
  transition: all var(--transition-fast);
  text-align: center;
  border: none;
}
.btn-primary {
  background: var(--color-accent);
  color: var(--color-white);
}
.btn-primary:hover { background: var(--color-accent-hover); }
.btn-secondary {
  background: transparent;
  color: var(--color-white);
  border: 2px solid var(--color-white);
}
.btn-secondary:hover { background: var(--color-white); color: var(--color-text); }
.btn-outline {
  background: transparent;
  color: var(--color-primary);
  border: 2px solid var(--color-border);
}
.btn-outline:hover { border-color: var(--color-primary); }
.btn-lg { padding: 1rem 2.5rem; font-size: 1.1rem; }
```

### 5. JavaScript (script.js)

Implement the following in vanilla JS (no frameworks):

1. **Smooth scroll** — handled by CSS `scroll-behavior: smooth`, but add JS fallback for anchor clicks with offset for the sticky nav (and phone bar on mobile).
2. **Mobile menu toggle** — toggle `nav-open` class on body, update `aria-expanded`.
3. **Navbar scroll effect** — add `scrolled` class to `#navbar` when `scrollY > 50`, adding a solid background and shadow.
4. **Gallery lightbox** — on gallery item click, show `#lightbox` with the corresponding image. Prev/next cycle through gallery images. Close on Escape, close button, or clicking backdrop. Trap focus inside lightbox when open.
5. **Form validation** — validate required fields (name, phone, suburb, job details) on submit. Check phone format. Display inline error messages in `.form-error` spans. Prevent submission if validation fails. Add a `TODO` comment noting the form needs a backend.
6. **Scroll reveal** — use `IntersectionObserver` to add `.revealed` class to sections as they enter the viewport. CSS handles the animation (fade-up).
7. **Phone bar visibility** — on mobile, show the phone bar when the user scrolls past the hero section. Hide it while the hero is visible (since the hero already has the phone number large).

### 6. Deploy

```bash
# Via Waymaker CLI
cd website-trades
waymaker push

# Or via MCP tool
# Use host_app_upload with all files
```

---

## Conversational Path

### Step 1: Gather Business Details

Ask the user these questions in order (skip any they've already answered):

**Essential (ask first):**

1. What is your business name and what trade do you do? (e.g., "Smith Electrical", "plumber", "carpenter", "landscaper")
2. What area do you service? (suburbs, regions, or cities)
3. What is your phone number? (This will be displayed prominently across the site.)

**Content (ask next):**

4. List all your services with a brief description of each (e.g., "General plumbing — taps, toilets, blocked drains, hot water systems").
5. What is your licence number? How many years of experience do you have? Do you have public liability insurance (and how much)?
6. Do you have work photos? Before/after shots are especially effective. I need 6-12 photos with a brief description and suburb for each.
7. What is your Google Reviews rating and how many reviews do you have? Share your 4-6 best reviews with the reviewer's name.
8. List the suburbs or areas you service, grouped by region if possible.

**Optional (ask last):**

9. Do you have an email address for enquiries?
10. Any social media? (Facebook, Instagram)
11. What are your business hours?
12. Do you have an ABN?
13. Do you have a preferred colour scheme? The default is dark blue with orange accents for high visibility, but I can adjust.

### Step 2: Build the Website

Using the information gathered, build the complete website:

1. **Create `index.html`** with all 7 sections populated with the user's content. Fill in the HomeAndConstructionBusiness structured data (JSON-LD) with real business details, service areas, and services.
2. **Create `styles.css`** with the complete design token system and responsive layout from the IDE path above. Adjust colours if the user has a brand palette. Ensure the phone number is large and prominent everywhere.
3. **Create `script.js`** with all interactive features — mobile menu, gallery lightbox, form validation, scroll effects, phone bar visibility.
4. Use placeholder text for any content the user hasn't provided yet (mark with `<!-- TODO: Replace with actual content -->` comments).
5. Ensure the phone number appears in: the sticky mobile bar, the nav, the hero, the quote section, and the footer. This is not optional — trades customers call.
6. Populate the service dropdown in the quote form with their actual services plus "Other / Not Sure".

### Step 3: Deploy

```
Use MCP tool: host_app_upload
Files: index.html, styles.css, script.js, plus any asset files
App name: "[business-slug]" or custom name
```

Confirm the live URL with the user. Walk through each section:
- Is the phone number correct and clickable everywhere?
- Are all services listed accurately?
- Do the trust badges show the right licence number, insurance, and years?
- Are the work photos displaying properly with correct descriptions?
- Are the reviews accurate with correct attribution?
- Does the quote form work (all required fields, validation)?
- Are all service areas listed?
- Does the sticky phone bar work on mobile?

---

## Design Tokens

| Token | Value |
|-------|-------|
| Primary | `#1e3a5f` (dark blue) |
| Background | `#ffffff` (white) |
| Surface | `#f1f5f9` (light grey) |
| Accent/CTA | `#f97316` (orange — high visibility) |
| Text | `#1e293b` (dark slate) |
| Text Muted | `#64748b` (medium grey) |
| Font Headings | Poppins (bold sans-serif) |
| Font Body | Inter (sans-serif) |
| Phone numbers | Poppins, 800 weight, large size |

**Alternative palettes** (ask the user):
- Green + yellow: `--color-primary: #166534; --color-accent: #eab308`
- Navy + orange: `--color-primary: #0f172a; --color-accent: #f97316`
- Charcoal + red: `--color-primary: #374151; --color-accent: #dc2626`

## Technical Requirements

- Semantic HTML5 (`nav`, `main`, `section`, `footer`, `address`, `blockquote`)
- Mobile-first CSS (375px base, 768px tablet, 1024px desktop)
- Compressed images, lazy loading for gallery and below-the-fold images
- `tel:` links for ALL phone numbers — large and tappable on mobile
- Proper heading hierarchy (one `h1` with trade + location, logical `h2`-`h4`)
- Alt text on all images with descriptive, location-specific content
- HomeAndConstructionBusiness + LocalBusiness structured data (JSON-LD) with service areas and services
- Smooth scroll navigation with offset for sticky nav and phone bar
- Sticky mobile phone bar (fixed bottom, high-contrast, full-width tap target)
- Trust badges section (Licensed, Insured, Years, Rating)
- Before/after photo support in gallery
- Quote form with client-side validation
- Service areas multi-column list for local SEO
- No dependencies — vanilla HTML, CSS, JS only
- No render-blocking resources — fonts loaded with `display=swap`

## Acceptance Criteria

- [ ] All 7 sections present and populated (hero, trust, services, gallery, reviews, quote form, service areas)
- [ ] Mobile responsive (375px through 1024px+)
- [ ] Phone number displayed large in hero, nav, quote section, footer, and sticky mobile bar
- [ ] All phone numbers are clickable `tel:` links
- [ ] Sticky phone bar visible on mobile, hidden on desktop
- [ ] Trust badges show licence, insurance, years, and rating
- [ ] Gallery displays work photos with lightbox navigation
- [ ] Before/after photos displayed side-by-side with labels
- [ ] Reviews show Google rating and individual testimonials with stars
- [ ] Quote form validates required fields (name, phone, suburb, job details)
- [ ] Service areas listed in a multi-column layout grouped by region
- [ ] Sticky nav with "Get a Free Quote" CTA
- [ ] Page loads < 3 seconds
- [ ] Semantic HTML with proper heading hierarchy
- [ ] HomeAndConstructionBusiness structured data is valid (test at https://validator.schema.org/)
- [ ] Deploy succeeds to Waymaker Host

## Complexity Advisory

Both build paths work well for website blueprints. Websites are single-phase builds with straightforward HTML/CSS — conversational and IDE paths produce equivalent results.

# Save Energy Systems — April 2026 Campaign

> **Live URL after deploy:** `https://save-energy-systems.github.io/newsletter/`

This repository contains the complete April 2026 newsletter campaign for Save Energy Systems — targeting CFOs and Facility Directors from NFMT 2026 and New York Build 2026 trade show lists.

---

## Files in this Repository

| File | Description | Status |
|------|-------------|--------|
| `index.html` | Campaign hub — links to all components | Ready |
| `landing-page.html` | SEO/AEO-optimized blog post (2,200 words) | Ready |
| `email-1-thankyou.html` | Email 1: Trade show thank you (Day 1-2) | Ready — remove preview bars before Mailchimp |
| `email-2-newsletter.html` | Email 2: April Intelligence Brief delivery (Apr 7) | Ready — remove preview bars before Mailchimp |
| `linkedin-posts.html` | 3 LinkedIn post mockups with clickable preview cards | Ready |

---

## Deploy to GitHub Pages

1. Go to your repo: `https://github.com/Save-Energy-Systems/newsletter`
2. Click **Settings** → **Pages**
3. Under **Source**, select: `main` branch → `/ (root)` folder
4. Click **Save**
5. Your live URL will be: `https://save-energy-systems.github.io/newsletter/`

Allow 2-5 minutes for the site to go live after first publish.

---

## After Publishing — Required URL Updates

Replace all instances of `landing-page.html` in the email files and LinkedIn posts with the live URL:

```
https://save-energy-systems.github.io/newsletter/landing-page.html
```

Anchor link examples:
- `https://save-energy-systems.github.io/newsletter/landing-page.html#timeline`
- `https://save-energy-systems.github.io/newsletter/landing-page.html#roi`
- `https://save-energy-systems.github.io/newsletter/landing-page.html#compliance`

---

## SEO / AEO — What's Embedded in landing-page.html

All SEO and AEO optimization is **in the HTML code itself**, not just documented externally.

### Schema Markup (5 types, JSON-LD in `<head>`):
1. Article schema
2. FAQPage schema (5 Q&As — eligible for Google FAQ accordion)
3. HowTo schema (4 steps — eligible for rich snippet)
4. Organization schema (builds Knowledge Panel)
5. BreadcrumbList schema

### External Authority Links (12 total, embedded as `<a href>` tags):
- EPA AIM Act (DA 97): `epa.gov/climate-hfcs-reduction/...`
- U.S. DOE Buildings Program (DA 95): `energy.gov/...`
- Energy Star (DA 94): `energystar.gov/...`
- ASHRAE (DA 72): `ashrae.org/...`
- IFMA (DA 68): `ifma.org/...`
- IBM Predictive Maintenance (DA 96): `ibm.com/...`
- Deloitte (DA 94): `deloitte.com/...`
- ACEEE (DA 71): `aceee.org/...`
- FacilitiesNet (DA 65): `facilitiesnet.com/...`
- Buildings.com (DA 60): `buildings.com/...`
- Facilities Dive (DA 72): `facilitiesdive.com/...`
- Facility Executive (DA 58): `facilityexecutive.com/...`

### Internal Links to saveenergysystems.com (10 total):
- `saveenergysystems.com/` (homepage)
- `saveenergysystems.com/solutions/hvac-savings/` (SmartPM Plus)
- `saveenergysystems.com/law97_compliance/` (LL97)
- `saveenergysystems.com/technology/how-it-works/` (Technology)
- `saveenergysystems.com/contact/` (Free Assessment)
- `saveenergysystems.com/resources/` (Resources)
- `saveenergysystems.com/category/blog/` (Blog)
- `saveenergysystems.com/ses_pro_kit_application/` (SES PRO Kit)
- `saveenergysystems.com/reseller/` (AHR Expo)

### Primary Keywords Targeted:
- predictive HVAC maintenance
- commercial HVAC maintenance
- facility management energy savings
- HFC refrigerant phase-down 2026
- LL97 compliance NYC
- SmartPM Plus

---

## Mailchimp Setup

### Before uploading email HTML to Mailchimp:
1. Remove the yellow preview bar at the top of each email file
2. Remove the orange Mailchimp notes box at the bottom
3. Update all `landing-page.html` links to the live GitHub Pages URL

### Merge fields used:
- `*|FNAME|*` — Contact first name (built-in Mailchimp field)
- `*|TRADE_SHOW|*` — Custom field, set per segment: "NFMT 2026" or "New York Build 2026"
- `*|UNSUB|*` — Mailchimp unsubscribe link (built-in)
- `*|UPDATE_PROFILE|*` — Mailchimp preferences link (built-in)

### Segments to create:
- NFMT 2026 Booth Contacts
- NY Build 2026 Booth Contacts
- (Optional) CFOs — for A/B subject line targeting
- (Optional) Facility Directors — for A/B subject line targeting

### Send schedule:
| Email | Date | Time |
|-------|------|------|
| Email 1 | Day 1-2 after trade show | 7:30–9:00 AM |
| Email 2 | April 7, 2026 | 7:30–9:00 AM |

---

## LinkedIn Posting Schedule

| Post | Date | Time | Audience | Anchor |
|------|------|------|----------|--------|
| Post 1 | April 7, 2026 | 8:00 AM | Facility Directors | #timeline |
| Post 2 | April 10, 2026 | 7:30 AM | CFOs | #roi |
| Post 3 | April 14, 2026 | 8:30 AM | Compliance/Risk | #compliance |

Copy post captions from `linkedin-posts.html`. Update all links to live URL before posting.

---

## Brand Notes

- Company name: **Save Energy Systems** (not SES PRO — that is a separate division)
- Product name: **SmartPM Plus™**
- Key stats: 30% energy savings · 40% fewer emergency calls · $0 CAPEX
- Case study: Manhattan commercial portfolio, 180,000 sq ft, 31% carbon reduction
- Contact: (617) 564-4800 · sales@saveenergysystems.com

---

## Questions

Contact the Save Energy Systems marketing team at sales@saveenergysystems.com

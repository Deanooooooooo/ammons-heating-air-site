# QA — Ammons Heating & Air LLC

## Source / Fact Audit

- Business name: Ammons Heating & Air LLC.
  - Sources: Facebook page, Google Maps browser check, HVACService profile mirror, Nears/HVAC-USA profile.
- Category/profession: HVAC / air conditioning contractor.
  - Sources: Google Maps browser check, Nears/HVAC-USA profile, HVACService profile.
- Address: 105 Azalea Trail, Salemburg, NC 28385.
  - Sources: Google Maps browser check, Nears/HVAC-USA profile, HVACService profile.
- Phone: 910-336-8148.
  - Sources: Facebook posts/page snippets, Google Maps browser check, Nears/HVAC-USA profile.
- Hours: Monday-Saturday open 24 hours; Sunday closed.
  - Sources: Nears/HVAC-USA profile and Google Maps browser check. Public page avoids "open now" language.
- Services:
  - AC repair, HVAC service, heating service, maintenance, system quote/replacement.
  - Sources: Facebook posts, Thumbtack snippet, Nears/HVAC-USA profile, HVACService profile. No prices or unsupported guarantees are shown.
- Social links:
  - Facebook verified by Dean-provided URL and search result.
  - Google Maps place link uses place ID `ChIJEVq-nFqjq4kR-bqh7yUKAjs`.
- Official standalone website:
  - No official standalone Ammons Heating & Air LLC website surfaced. Ammons Mechanical in Durham is a different business and was not used.

## Image Audit

- `image-map.md` completed before build.
- Real work images used:
  - `fb-4-1221113360196368.jpg`
  - `fb-2-1087794270194945.jpg`
  - `hero-google.jpg`
  - `fb-1-1085288010445571.jpg`
- Rejected promotional/generated graphics:
  - `fb-3-1194642539510117.jpg`
  - `fb-6-565220545785656.jpg`
- No stock imagery.
- No duplicate image file or duplicate visible subject reuse.
- Portrait images are placed in portrait or natural responsive frames; no visible letterboxing.

## Testimonial / Review Audit

- Google Maps was opened manually via browser automation and confirmed profile basics, but the public logged-out Maps view did not expose full review cards/text.
- Google Search local-review routes hit bot protection, so they were not used.
- Thumbtack profile opened successfully and exposes Google-origin review text with "From Google" labels.
- Public testimonial cards now use exact Google review excerpts only:
  - MONICA H.: "John and his team was very quick to respond. They diagnosed the issue and had it repaired quickly."
  - Concerned E.: "He fixed the problem right away and explain what was wrong."
  - Cadman013: "Super quick to respond and reply when you reach out for help."
- Longer available Google review text from Cadman013 was reviewed, but a concise exact excerpt was selected to avoid an oversized card.
- Facebook/group recommendation snippets were removed from testimonial cards because the business has substantial Google review proof.
- No reviewer names are invented.
- Per-review star rows were removed because exact per-review ratings were not accessible for the selected snippets.
- No review count is shown on the public page or schema.

## Copy Audit

- Customer-facing copy is in English for a North Carolina HVAC business.
- No placeholder text, lorem ipsum, fake awards, fake certifications, fake prices, invented review quotes, or paraphrased testimonial cards.
- Public HTML was checked for internal/source language such as "not stock photos", "public profile", "Google-derived", "review-backed", "source-backed", "Facebook posts show", "Google profile data", "research", and similar phrases. None remain in `index.html`.
- Visitor-facing copy now speaks to the homeowner, not to Dean or to the research/QA process.

## Link / Schema / SEO Audit

- `<title>`, meta description, robots, canonical, OpenGraph tags, Twitter card, and one H1 are present.
- Schema type: `HVACBusiness`.
- Schema includes NAP, geo, hours, sameAs, image, and service offers.
- No schema `reviewCount`.
- Links included:
  - Phone: `tel:+19103368148`
  - Facebook: Dean-provided page URL
  - Google Maps profile: place ID URL
  - Directions: Google Maps directions with lat/lng and place ID

## Map / Local SEO Audit

- Bottom map block is present directly above the footer.
- Map heading includes HVAC service, Salemburg, NC, and 105 Azalea Trail.
- Exactly one visible navigation CTA in the map block: "Get directions".
- Embedded map uses full business + address query with `output=embed`.

## Local Browser QA

- Local server: `http://127.0.0.1:4177/` returned HTTP 200.
- Desktop screenshot: `artifacts/desktop-final.png`.
- Mobile screenshot: `artifacts/mobile-final.png`.
- Map scrolled desktop screenshot: `artifacts/desktop-final-map.png`.
- Map scrolled mobile screenshot: `artifacts/mobile-final-map.png`.
- Browser checks:
  - One H1.
  - No detected horizontal overflow on desktop or mobile.
  - Images load.
  - Footer icons render as a unified icon row.
  - Google map iframe renders visibly after the map section is in viewport.

## Deployment

- Live HTTP 200: not applicable yet.
- Public deploy requires Dean approval because it pushes to an external public host.

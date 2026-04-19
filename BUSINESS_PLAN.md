# MenuStand — MicroSaaS Business Plan

*A one-person SaaS that sells beautiful, multilingual restaurant websites
and QR menus to ethnic/family restaurants — built on the same landing-page
skills already demonstrated in this repo.*

---

## 1. Why this, why you

This repo contains five polished landing-page concepts for a Balkan grill
restaurant (Etno Grill). That is exactly the proof-of-skill a microSaaS
needs:

- You can design and ship production-ready restaurant web pages in HTML/CSS.
- You understand the visual language of ethnic cuisine (rustic, festival,
  photo-grid, modern) — a segment most generic website builders get wrong.
- The designs already exist. Productizing them is a smaller leap than
  inventing a new product from scratch.

**Thesis:** Turn your design templates into a self-serve product that
ethnic/family restaurants can buy for $29/mo instead of paying $3,000 for
a custom site or fighting with Wix.

---

## 2. Product: MenuStand

A hosted website + digital menu builder aimed at one sharp vertical:
**independent ethnic restaurants** (Balkan, Turkish, Middle Eastern,
Mediterranean, Latin American, South Asian — any cuisine underserved by
Squarespace's generic templates).

### Core features (MVP — 6 weeks)

1. **Template picker** — the 5 designs in this repo become the launch
   templates. Each is themed, not generic.
2. **Menu editor** — sections, items, prices, allergens, photos. One
   source of truth that renders to both the website and a QR menu page.
3. **Multilingual toggle** — EN + one native language per site (e.g.
   Bosnian, Turkish). Big differentiator; most builders don't do this
   cleanly.
4. **Custom domain** — `yourrestaurant.com` via CNAME.
5. **QR code generator** — printable PDF for tables.
6. **Contact / hours / map block** — the 20% of features 80% of restaurants
   need.

### Explicitly out of scope (v1)

- Online ordering, payments, delivery integrations, reservations, POS
  sync, loyalty. Each is a tar pit. Link out to Toast / OpenTable / Square
  if the customer already has them.

### Pricing

| Plan     | Price     | Includes                                    |
|----------|-----------|---------------------------------------------|
| Starter  | $19/mo    | 1 site, MenuStand subdomain, 1 language     |
| Pro      | $29/mo    | Custom domain, 2 languages, QR menu PDF     |
| Agency   | $99/mo    | 5 sites, white-label (for local marketers)  |

Annual plans at 2 months free. Target ARPU ~$28.

---

## 3. Market & positioning

- **TAM proxy:** ~700k independent restaurants in the US, ~1.5M in the
  EU. Capture 0.05% at $29/mo = ~$380k ARR. Microbusiness scale, but
  enough for one person.
- **Beachhead:** Balkan/Turkish/Middle Eastern restaurants in the US +
  DACH region. Small, reachable via diaspora Facebook groups and
  industry associations. The Etno Grill work is literal portfolio.
- **Competitors & why you win:**
  - *Squarespace / Wix:* generic templates, no multilingual story, DIY.
    You win on taste and time-to-live (guided onboarding).
  - *BentoBox / Popmenu:* $150–$400/mo, aimed at upscale US chains.
    You win on price (~10x cheaper) and cultural fit.
  - *GloriaFood / MenuTiger:* QR-menu-only. You bundle the whole site.

### Positioning statement

> "A website and digital menu for your family's restaurant — in your
> language, live in an afternoon, for less than one table's check per month."

---

## 4. Go-to-market (first 100 customers)

1. **Weeks 1–2: Portfolio page.** Publish the five Etno Grill designs as
   `templates.menustand.com` with a "Use this template" CTA. This page
   alone is a marketing asset — show, don't pitch.
2. **Weeks 3–4: Manual onboarding.** Do things that don't scale. Offer
   "we'll build your site for you in 48h" for the first 20 customers at
   $49 setup + $29/mo. You get feedback; they get a site.
3. **Weeks 5–12: Outbound by hand.** Walk into 5 restaurants a day in
   your city. Show them the Etno Grill demo on your phone. Close 1 in
   10. That's 30–50 customers in 3 months.
4. **Month 4+: Diaspora channels.** Facebook groups, WhatsApp community
   admins, cultural association newsletters. Sponsor one Balkan food
   festival booth — the demographic overlaps almost perfectly.
5. **Month 6+: SEO long tail.** `"website for turkish restaurant"`,
   `"qr menu bosnian"`, etc. Programmatic pages per cuisine × city.

### Key metric, month-by-month

| Month | Target paying customers | MRR      |
|-------|-------------------------|----------|
| 1     | 5 (concierge)           | $145     |
| 3     | 30                      | $870     |
| 6     | 80                      | $2,320   |
| 12    | 200                     | $5,800   |
| 24    | 500                     | $14,500  |

$14.5k MRR (~$175k ARR) is a realistic 24-month ceiling for a
solo operator without paid ads. It's enough to quit a day job.

---

## 5. Tech stack (keep it boring)

- **Frontend / templates:** Astro or Next.js static export — the current
  HTML designs port over in a day.
- **Backend:** Supabase (Postgres + auth + storage). One table per
  entity; nothing fancy.
- **Hosting:** Cloudflare Pages for customer sites (wildcard subdomain +
  custom-domain SSL for free). Fly.io or Render for the dashboard.
- **Billing:** Stripe Checkout + Customer Portal. Don't build billing UI.
- **Email:** Resend or Postmark. Transactional only at first.
- **Infra cost at 100 customers:** ~$40/mo. At 500: ~$120/mo.

---

## 6. Costs & runway

| Item                            | Monthly    |
|---------------------------------|------------|
| Hosting + DB + email            | $40        |
| Domains (yours)                 | $2         |
| Stripe (2.9% + 30¢ on ~$2.9k)   | $100       |
| Tools (Figma, Linear, Loom)     | $40        |
| **Total fixed**                 | **~$180**  |

Break-even: ~7 paying customers on Pro. Achievable in month 1 with
concierge onboarding.

No outside funding needed. Bootstrap.

---

## 7. Risks & mitigations

- **Risk:** "Restaurants are a terrible market — low tech, low margin."
  **Mitigation:** Price accordingly ($29, not $299). Sell owner
  peace-of-mind ("your kid's cousin won't have to rebuild the site
  every year"), not features.
- **Risk:** Churn from restaurant closures (industry ~20%/yr).
  **Mitigation:** Annual plans, offer a "pause" at $5/mo during
  renovations/slow seasons.
- **Risk:** Someone bigger clones it.
  **Mitigation:** The moat is taste + vertical cultural fluency, not
  code. Keep shipping niche templates (Tex-Mex, Georgian, Ethiopian).

---

## 8. 90-day plan

**Days 1–14 — Validate, don't build.**
- Land 10 signed LOIs ("I'd pay $29/mo for this if it existed") from
  local ethnic restaurants. If you can't get 10, pivot vertical.

**Days 15–45 — Build the MVP.**
- Port the 5 designs to the template engine. Ship the menu editor,
  multilingual toggle, QR generator, Stripe checkout. No dashboard polish.

**Days 46–90 — Concierge + iterate.**
- Onboard the 10 LOIs manually. Watch where they get stuck. Rebuild
  the friction points. By day 90: 25 paying customers, first case
  study video (in the native language — that's the ad).

---

## 9. What to do tomorrow

1. Register `menustand.com` (or similar) — $12.
2. Publish the Etno Grill designs as live demo URLs today.
3. Write one cold-outreach email in your own voice, send to 20 local
   ethnic restaurants by Friday. Measure reply rate.
4. Only after ≥3 replies say "yes, I'd pay": start writing code.

The product is a bet. The market test is cheap. Run the test first.

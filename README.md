# Nexora — Billing, but make it interesting

**Nexora** is billing infrastructure for modern software companies:
subscriptions, metered billing, invoicing, dunning and checkout in
135 currencies — presented as a single-file interactive product site
(React via CDN, Tailwind via CDN, Three.js hero scene) with a strict
sharp-edge design system: flat ink black, warm stone and signal orange,
square corners everywhere, hard borders instead of soft glass effects.

**Repository:** https://github.com/adityawadibhasme00-dot/nexora

> Originally built as "Nexus", rebranded and completed as **Nexora**.

---

## What's inside

| Section | Highlights |
|---|---|
| Hero | Three.js animated credit-card scene (orange/amber lighting, orbiting currency spheres, floating stat sprites) with mounted-price **live monitoring graph** below |
| The problem | Manifesto — why billing became an engineering headache |
| Key benefits | Tilt cards for preemptive risk scouting and sectoral awareness |
| The receipts | Headline stats ($4.2B processed, 99.99% uptime) + **12-month processed-volume bar graph** |
| Capabilities | Six feature cards — click any card to inspect its **performance graph panel** (skill-style bars per capability) |
| The process | 3-step launch timeline (SDK → plans → ship) |
| Reviews | Testimonials with star ratings |
| Integrations | Stripe, PayPal, Razorpay, Slack, Zapier, HubSpot, Salesforce, QuickBooks |
| Changelog | v2.4 / v2.3 / v2.2 releases with **adoption bars** |
| Pricing | Monthly/yearly toggle that actually reprices every plan; plan buttons open a pre-addressed enquiry email |
| FAQ | Animated accordion |
| CTA + Footer | Section-scrolling CTAs, mailto contact actions, fully wired footer links |

^ Everything is interactive: the nav (Product / Pricing / Changelog / Docs)
smooth-scrolls to its section, feature cards open their graph panel, the
pricing toggle reprices plans, and footer links point at real sections.

## Graphs

No chart library needed — hand-built square-bar graphs in pure JSX:

1. **Live monitoring mini-graph** in the benefits card (8-period bars).
2. **Processed-volume graph** in The Receipts — 12 monthly bars,
   orange with amber every third bar, value + month labels, text summary.
3. **Capability performance panel** — horizontal bars per feature
   (recovery rate, delivery rate, accuracy…) that change on card click.
4. **Release adoption bars** in the changelog (per-version %).

All graphs carry `role="img"` text summaries for assistive technology.

## Design system

- **Palette:** ink `#0B0B0B`, panel `#141210`, paper `#F2EDE3`, stone
  neutrals, signal orange `#FF4D00`, amber `#EAAA00`, brick `#C1272D`.
  The Three.js scene uses the same orange/amber lighting — no blue/green
  lights, no tinted orbs.
- **Shape:** `border-radius: 0` enforced globally; square cursor
  (dot + ring), square buttons/cards/avatars, 2px orange featured-plan border.
- **Type:** Futura Md BT (display) + Instrument Serif italic accents +
  Inter (body) + JetBrains Mono (graph labels and eyebrows).
- **Background:** solid ink with a square SVG grid (no gradient washes,
  no blur blobs, no mask fades).

## Run

No build step — the whole app (markup, styles, React components and the
Three.js scene) lives in the single `index.html` and loads its libraries
from CDN. Open it directly in a browser, or serve it statically:

```bash
python -m http.server 4173
# then open http://127.0.0.1:4173
```

An internet connection is required for the CDN libraries and webfonts.
If WebGL is unavailable the hero canvas now degrades gracefully instead
of breaking the page.

---

Built by **Aditya Rajkumar Wadibhasme** · B.Tech CSE, Pune Vidyarthi Griha
College of Engineering and Technology, Pune.

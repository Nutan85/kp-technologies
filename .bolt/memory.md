# Project memory

## Product intent & audience

- Corporate marketing site for **KP Technologies** (a division/brand of **KP Industries**), showcasing IT services to businesses seeking digital/automation solutions.
- Single-page site with sections: header/nav, hero, services ("Our Core Services"), consultation/CTA, contact, footer.
- Target contact: **Vinod Palwade** — sales/consultation inquiries. Free consultation and demo is a key conversion offer.

## Brand personality & voice

- Professional, business-focused, service-oriented tone.
- Emphasizes business process automation, productivity improvement, and streamlined operations.
- Consultation copy is warm and direct: offering a free consultation/demo and asking for a convenient time to connect.

## Visual design & UX direction

- **Dark theme** site with an orange accent palette; visual hierarchy and section order are established and should be preserved.
- Brand logo is the **KP Insurance Solution** emblem: dark and orange circular design; rendered in a polished container/badge treatment so it stays crisp on the dark background (no clipping/distortion).
- Services presented as **card grid** (6 cards): Website Development, Mobile Applications, Digital Marketing & SEO Services, Custom ERP Software, CRM Software, Custom Software. Cards include concise descriptions/tags matching existing card style; section intro: "We help businesses streamline their operations with:".
- Contact info centralized (single source) and surfaced in header, contact section, and footer; contact cards used in the contact area.
- Responsive layout and navigation links must remain functional; avoid breaking existing buttons/sections when making content updates.

## Decisions, constraints & rationale

- Tech: Vite + React (JSX), Tailwind CSS, lucide-react icons; `@/` path alias for imports — per `.bolt/prompt` instructions.
- Existing bundle-size and browser-support build notices are pre-existing and acceptable; keep builds clean otherwise.
- Updates are content-level (branding, services, contact) — structural/layout changes avoided to preserve the existing design.
- Canonical contact data: Vinod Palwade · +91 7709536367 · Vinod@kpindustries.com · https://kpindustries.in — used everywhere contact appears.
- "KP Technologies" / "BY KP INDUSTRIES" branding kept consistent; site links point to kpindustries.in.

## Open questions & assumptions

- Assumed the uploaded logo file ("KP Insurance Solution Logo.png") is the final approved brand asset; no alternate versions provided.
- Email domain is `.com` while website is `.in` — assumed intentional; confirm with client if uncertain.
- Whether additional pages/services detail will be added later (currently single-page structure).
# Partner Portal — Coming Soon

> A responsive coming-soon landing page for a future partner portal, featuring value propositions, a rollout timeline and placeholder contact CTAs.

## The Problem

Before a partner portal exists, stakeholders need something to land on — a page that communicates what's coming, when it's coming, and how to get involved. A blank "under construction" notice wastes the opportunity to set expectations and capture early interest.

## The Solution

A single-page, zero-JavaScript landing built with HTML and CSS only. It presents the portal's planned value in three feature cards, lays out the rollout timeline in a vertical strip, and provides placeholder contact buttons and details. The whole thing loads instantly and works from 320px to wide desktop.

### Sections

- **Logo + heading** — gradient-filled title with a "Coming Soon" badge
- **Value propositions** — three feature cards (dashboards, priority access, shared workspace) on a responsive grid
- **Rollout timeline** — Q2/Q3/Q4 2026 milestones with orange left-border accent
- **Contact CTA** — mailto button, secondary roadmap link, and placeholder contact info (email, phone, location)
- **Footer** — simple brand line

## Technical Highlights

- **No JavaScript at all**: the page is pure HTML + CSS. No build step, no runtime.
- **Backdrop blur glass card**: `.construction-card` uses `backdrop-filter: blur(20px)` over a dark gradient background for a frosted-glass aesthetic.
- **CSS-only entrance animations**: the card and each feature card fade in with staggered `animation-delay` using a `fadeIn` keyframe.
- **Floating background shapes**: two decorative divs (`.decor-star`, `.decor-spiral`) animate with a slow 20-second `float` keyframe at low opacity, creating subtle ambient movement.
- **Responsive grid**: feature cards use `grid-template-columns: repeat(auto-fit, minmax(250px, 1fr))` to flow from one column on mobile to three on desktop.
- **Gradient text**: the main title uses `background-clip: text` with an orange-to-teal gradient.
- **Sanitized placeholders**: all contact data uses obvious placeholder values (`PARTNER_CONTACT@example.com`, `+00 00 00000-0000`, `CITY_NAME, STATE_NAME`).

## Stack

- **Markup**: Semantic HTML5
- **Styling**: Pure CSS with custom properties (~392 lines)
- **Fonts**: System font stack (`-apple-system, BlinkMacSystemFont, …`)
- **Dependencies**: None — no JS, no build, no framework

## Usage

Open `partner-portal-coming-soon.html` in a browser. That's it.

To adapt for a real project, replace the placeholder contact details, adjust the timeline dates and swap the feature descriptions.

## Status

This is a static placeholder page. No backend, no form submission, no data persistence. It exists to demonstrate a coming-soon landing pattern with clean visual execution.

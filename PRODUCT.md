# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary: a recruiter who opens the site from a job application or a LinkedIn message and gives it about 30 seconds. In that time they check the role, the core stack (PHP, Laravel), years of experience and the right to work in the EU, then decide whether to forward the candidate or download the CV.

## Product Purpose

A personal CV site for Octavian Vacarciuc that gets him to interviews for Senior Backend Engineer roles, including roles with team-lead responsibilities. Success means a recruiter understands the fit at a glance and contacts him or downloads the CV.

## Positioning

A Senior Backend Engineer (PHP, Laravel) who has also led a team of 5 with full people responsibilities. 12 years of production work across SaaS, logistics and route optimization, e-commerce and telecom. Romanian (EU) citizen based in Chisinau, Moldova, so no visa sponsorship is needed.

## Operating Context

Visitors arrive from links in job applications, LinkedIn and messages, on laptops and phones. Many skim on a phone first. The downloadable CV PDF is often forwarded to hiring managers, so the site and the PDF must say the same thing.

## Capabilities and Constraints

- One static `index.html` on GitHub Pages: no build step, no framework, no runtime dependencies beyond web fonts.
- Light and dark themes, responsive down to 360px, safe under `prefers-reduced-motion`.
- Downloadable CV in `cv/` as PDF and plain text.
- Content source of truth: the 2026 PDF resume ("Octavian Vacarciuc — Senior Backend Engineer.pdf"). Facts on the site must match it.
- Public contacts: email, Telegram @MalckolMD and LinkedIn. The phone number is not shown on the site.

## Evidence on Hand

- Resume facts: Laravel upgrades from 7 to 12, subscription billing (plans, seats, invoices), a driver-agnostic query builder adopted by an 8-person team, PostgreSQL tuning, queries on tables taking up to 1B rows a day, a team of 5 led with sprint blockers cut by about 50%, 40% fewer steps in a salon-chain CRM, about 30% faster e-commerce responses, 3+ startup MVPs, Stripe, Pusher, Mailgun and AWS SQS integrations.
- No testimonials, client logos, case-study links or public code samples exist. Do not invent them.

## Product Principles

- The recruiter's 30-second check comes first: role, stack, years, EU work rights and a CV download are visible without scrolling.
- Everything on the site is backed by the resume; numbers are quoted exactly as the PDF gives them.
- Backend depth leads; team leadership is shown as proven, not as the headline.
- Contact is one click away from anywhere on the page.

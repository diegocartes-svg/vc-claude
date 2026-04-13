# AGENTS.md

## Project Overview

G-Strata Fundraising Dashboard — an interactive deal flow tracker for a climate/deep-tech startup raising a seed round (~$250K target) from VCs, CVCs, and accelerators in the Boston ecosystem.

## Data Model

The pipeline tracks **24 investor targets** across these key dimensions:

### Investor Fields (Master Pipeline)
- **Name / Website** — Investor identity
- **Group** — VC, Strategic CVC, Program/Accelerator, Strategic Partner
- **Tier** — 1 (top priority) or 2 (secondary)
- **Score** (0–100) — Fit score with rationale
- **Priority** — P1, P2
- **Status** — Not contacted, Warm intro pending, Contacted, Replied, Meeting scheduled, In conversation, Passed, Nurture
- **Deal Funnel** — Cold → Warm → Meeting → IC → Close
- **Owner** — Diego, Migue, Jorge, Advisor
- **Last Touch / Meeting Date / Follow-up Alert**
- **Next Action / Suggested Action**
- **Warm Intro Source / Intro Contact Name**
- **Relationship (1–5)** — Closeness score
- **Probability %** — Likelihood of investment
- **Target Raise ($)** — Amount sought from each
- **Category** — VC, Corporate VC, VC + platform, VC (quasi-public)
- **Location** — Primarily Boston/Cambridge area
- **Stage / Ticket** — Seed, $1M–$3M typical
- **Compatible Model** — Hardware+software hybrid, tough tech, climate/infra
- **Thesis / Fit with G-Strata / Risks / Comparables**
- **Partners / Contacts / Recent Activity / Score Rationale**

### Deal Funnel Stages
1. **Cold** — No contact yet
2. **Warm** — Intro pending or warm connection exists
3. **Meeting** — Meeting scheduled or completed
4. **IC** — Investment committee review
5. **Close** — Term sheet / commitment

### Lists (Dropdowns)
- Status: Not contacted → Warm intro pending → Contacted → Replied → Meeting scheduled → In conversation → Passed → Nurture
- Priority: P1, P2, Advisor
- Relationship: 1–5 scale
- Owner: Diego, Migue, Jorge, Advisor
- Group: VC, Strategic CVC, Program/Accelerator, Strategic Partner
- Probability: 10% (Cold) → 25% (Warm) → 50% (Meeting) → 75% (IC) → 95% (Close)

## Tech Stack

- **Dashboard**: Single-page HTML/CSS/JS (static site)
- **Hosting**: GitHub Pages
- **Charts**: Chart.js
- **Data**: JSON embedded from Excel source

## Dashboard Views

1. **KPI Summary** — Total targets, P1 count, meetings scheduled, pipeline value
2. **Deal Funnel** — Visual funnel (Cold → Warm → Meeting → IC → Close)
3. **Score Distribution** — By tier and group
4. **Pipeline by Owner** — Who owns what
5. **Status Breakdown** — Current state of all deals
6. **Interactive Table** — Filterable, sortable list of all investors

## Operating Rules

1. Never leave "Next Action" empty
2. Update "Last Touch" after every interaction
3. Use "Warm intro pending" when a bridge contact exists
4. Score rationale must accompany every score change

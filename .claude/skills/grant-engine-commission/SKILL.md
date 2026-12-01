---
name: grant-engine-commission
description: "Grant Engine: Calculate or forecast Jun's commission and total comp. Use when Jun asks how much commission she has made, what a deal or award is worth to her, her total compensation, or to forecast commission from pending submissions and scores."
---

# Grant Engine: Jun's commission

Read-only work. Report in chat; never send invoices or email.
Source of truth: offer letter effective Nov 1, 2025 (Dropbox `/Jun Wang/Admin/Comp documents/Grant Engine Offer Letter - Jun Wang 2025.11.01_updated.docx`).

## Compensation terms
- **Base:** $103,000/yr guaranteed cash.
- **As primary PFE (Core and SNDF):** 1% of all upfront AND success fees paid to GE.
  - SNDF (awards >$5M) where GE's success fee is >3%: 3% instead of 1%.
  - GE success fee is typically 5% of total award (full writing; 6% after the Jan 2027 cycle), 2.5% for G+ER. So a $2M full-writing award -> $100K fee -> $1,000 to Jun.
- **As lead PM (per NoA):**
  - Phase I/equivalent: $1,000; $1,500 if second/further submission.
  - Phase II/FT/equivalent: $2,000; $3,000 if second/further submission (letter has a typo, "$301500"; Jun confirmed $3,000 for Hydrogene).
  - Referral client: $50 on contracting; $500 per Phase I and $1,000 per Phase II/FT NoA delivered by another PM.
- Paid only when the client pays GE. No double commission; splits only if all agree.

## Data sources
- **Deals Jun signed:** HubSpot deals, owner 83555331, `hs_is_closed_won = 'true'` (Contracted: LS 8b1ea9d3-afe8-4e05-85cd-3e59041ef4f3, SNDF 175179391), plus Verbal (6bb7a4c4-7a38-41d3-b2f4-8e46f444276f) when Jun asks to include it. Deal `amount` = upfront fee. Group by `closedate`.
- **Awards:** NoA PDFs in client Dropbox folders and `/Jun Wang/2. Program Management/NoA/NoA Tracking.xlsx`. Don't infer Jun's PM role from the tracker's PM column (see CLAUDE.md); confirm with Jun.
- **Paid/invoiced:** Jun's monthly "Success Fee and Commission Invoice" emails to Mae/Jeremae (cc Diane, Sam); HubSpot exports in the Comp documents folder.
- **Scores:** not tracked for 2026 cycles; check summary statements and Slack (#kudos, #tell-me-something-good), else ask Jun.

## Calculating total comp
1. Base $103,000.
2. Upfront commission: 1% of contracted (and, if asked, verbal) deal amounts; 3% on SNDF deals whose success fee is >3% (ask if unknown).
3. Success-fee commission: 1% of success fees GE received on awards for Jun's PFE deals.
4. PM NoA payouts per the table above.
5. Cross-check against what Jun has invoiced; flag anything unpaid by the client.

## Forecasting awards
- Award size: submitted budget if known; else typical (NIH PhI ~$300K, DtoPhII/PhII ~$2M, FT ~$2.3M, NSF PhI $305K, NSF FT ~$1.25M; ARPA-H varies).
- Weight by score: NIH impact <25 likely, 25-35 depends on IC payline, ND unlikely; foreign-risk flags or JIT deferrals lower odds.
- Show awarded, pending (with score) and upside separately; state assumptions.

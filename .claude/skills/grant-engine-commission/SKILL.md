---
name: grant-engine-commission
description: "Grant Engine: Calculate or forecast Jun's commission. Use when Jun asks how much commission she has made, what an award is worth to her, or to forecast commission from pending submissions and scores."
---

# Grant Engine: Jun's commission

Read-only work. Report in chat; never send invoices or email.

## How commission is calculated
1. **PFE commission (default):** 1% of Grant Engine's success fee.
   - Success fee = % of the **total award** (all years), on awards up to ~$20M, non-SNDF projects.
   - Full writing (Flagship): 5% (rises to 6% after the January 2027 cycle).
   - G+ER Base/Optimized: 2.5%.
   - So a full-writing award pays Jun ~0.05% of the award (e.g. $2M award -> $100K fee -> $1,000).
2. **Jun as PM on a repeat client (second submission and beyond):** flat **$3,000** instead of the % formula. Example: Hydrogene's Sept 2026 NoAs (R44DK148200, R44HL187020) = $3,000. If it's unclear whether $3,000 applies per award or per client, ask.
3. SNDF projects and anything else not covered: ask Jun.

## Data sources
- **Deals Jun signed:** HubSpot deals, owner 83555331, `hs_is_closed_won = 'true'`, by `submit_date__c`. Deal names show mechanism (PhI, DtoPhII, FT, G+ER, FARM). `grant_amount__c` is usually empty.
- **Awards and amounts:** NoA PDFs in the client's Dropbox folder (`/Jun Wang/JG PFE Proj/<client>` or `/Jun Wang/JW projects/<client>`); the company tracker `/Jun Wang/2. Program Management/NoA/NoA Tracking.xlsx` (Combined List: score, submitted budget, NoA date, invoiced/paid). The tracker's PM column is unreliable for ownership (see CLAUDE.md).
- **Paid/invoiced:** Jun's monthly "Success Fee and Commission Invoice" emails to Mae/Jeremae (cc Diane, Sam).
- **Scores:** not tracked in HubSpot or the tracker for 2026 cycles. Check summary statements in Dropbox/Gmail and Slack (#kudos, #tell-me-something-good), otherwise ask Jun.

## Forecasting
1. List award-bearing submissions (skip solution summaries, LOIs, hourly and registration deals).
2. Award size: use the submitted budget if known; otherwise typical caps (NIH PhI ~$300K, DtoPhII/PhII ~$2M, FT ~$2.3M, NSF PhI $305K, NSF FT ~$1.25M; ARPA-H varies widely).
3. Apply rule 1 or 2 above.
4. Weight by score when known: NIH impact <25 likely, 25-35 depends on the IC payline, ND unlikely. Foreign-risk flags and JIT deferrals lower the odds.
5. Show awarded, pending (with score), and upside separately; state every assumption.

# sunrise-hospital-48-hour-ai-challenge
MBA Healthcare Management case study using AI to verify dialysis research, write bilingual patient instructions, route complaints and evaluate a hospital’s dialysis investment.
# Sunrise Hospital | 48-Hour Healthcare AI Challenge

Should a 250-bed hospital invest in a dialysis unit if it expects to fill 70% of its available sessions? In this MBA Healthcare Management case, I used ChatGPT, Gemini and Claude to examine the evidence behind that decision. I also tested two everyday uses of AI in hospital operations: writing patient instructions and routing complaints.

**My recommendation to the CEO was conditional approval.** At 70% occupancy, the proposed unit generates ₹1,50,750 in monthly operating earnings. At 55%, it loses ₹10,125 a month. Even in the 70% scenario, the estimated payback of 8.29 years exceeds the 7–8-year machine life assumed in the case.

## What I tested

| Mission | What I did | What the exercise showed |
| --- | --- | --- |
| 1. Verify dialysis research | Compared seven citation entries from three AI tools against publication records, checking authors, dates and DOIs. | ChatGPT found the right paper but gave the wrong first name for a co-author. Claude flagged a missing author list. |
| 2. Write bilingual patient instructions | Used a structured prompt to draft a pre-surgery fasting leaflet in English and conversational Hindi. | The revised leaflet used plain language and directed patients to their surgical team for individual fasting times. |
| 3. Route patient complaints | Gave the model three worked examples and asked it to classify complaints by their underlying cause. | It matched the expected category on all 10 case examples. A discharge delayed by cashless insurance approval went to the billing and insurance desk. |
| 4. Assess dialysis feasibility | Compared two occupancy scenarios and examined how long it would take to recover the investment. | Monthly operations break even at about 437 sessions. Recovering the equipment investment takes longer. |

## The dialysis decision

| Monthly measure | At 70% occupancy | At 55% occupancy |
| --- | ---: | ---: |
| Dialysis sessions | 546 | 429 |
| Revenue at ₹2,500 per session | ₹13,65,000 | ₹10,72,500 |
| Operating earnings (EBITDA) | ₹1,50,750 | −₹10,125 |

At 55% occupancy, the unit is just eight sessions short of monthly operating break-even. That threshold assumes the hospital collects ₹2,500 per session. If insurance reimbursements bring in less, the hospital must revisit the calculation.

I recommended starting with five machines, seeking empanelment under PM-JAY and coordinating referrals with nephrology, intensive care and surgery. The figures above are projections for the original proposal. The five-machine pilot needs its own budget.

## Project files

- [Research verification matrix and prompt log (CSV)](./Sunrise_48_Hour_AI_Challenge_Complete%20%281%29.csv) — the Mission 1 prompts, citation checks, source links and tool comparison.
- [Decision note to the CEO (Word)](./Note_to_CEO%20%281%29.docx) — the four-mission summary, financial assumptions and conditions for approval.

## What I learned

A working DOI can lead to the right paper even when the AI gets an author's name wrong. A positive monthly operating result can also hide a payback period that stretches beyond the equipment's useful life. In both cases, checking one more detail changed what I was willing to present to the CEO.

**Pratham Mishra**  
MBA in Healthcare Management · Chitkara University, Rajpura, Punjab · Batch 2026–2028

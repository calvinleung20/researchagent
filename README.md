# Calvin's Investment Agent

Daily AI-driven analysis of public equities through the lens of AI disruption mispricing.

## Core Thesis

The market is pricing AI impact incorrectly in both directions:
- **Overvalued:** Companies where AI will structurally erode moats, but multiples haven't adjusted
- **Undervalued:** Companies unfairly punished by AI fear narrative, but with robust/protected cash flows

## Investment Framework

### AI Vulnerable (Short/Avoid Candidates)
- Labor-intensive services with commoditized outputs
- Middlemen/aggregators relying on information asymmetry
- Revenue tied to manual processes AI can automate
- "Picks and shovels" for activities AI will reduce demand for

### AI Resilient (Long Candidates)
- Physical-world moats (logistics, manufacturing, real assets)
- Regulatory moats (healthcare, defense, financial services)
- Relationship/trust-based businesses (complex B2B, high-stakes advisory)
- Companies benefiting from AI cost reduction without revenue disruption

## Earnings Analysis Signals

| Signal | What It Reveals |
|--------|-----------------|
| Gross margin trends | AI helping (cost reduction) or hurting (pricing power erosion)? |
| R&D spend direction | Defensive AI investment vs. offensive capability building |
| Customer concentration | Vulnerability to buyers switching to AI alternatives |
| Revenue per employee | Efficiency gains or headcount-dependent model? |
| Management AI commentary | Defensive/vague vs. concrete use cases with metrics |

## Daily Workflow

1. Identify companies reporting earnings today/yesterday
2. Pull earnings transcripts and key financials
3. Score against AI disruption framework
4. Flag opportunities (mispriced in either direction)
5. Generate daily briefing

## Project Structure

```
calvins-investment-agent/
├── README.md           # This file
├── config/             # Watchlists, parameters
├── analysis/           # Daily analysis outputs
├── data/               # Cached earnings data
└── prompts/            # Analysis prompt templates
```

## Open Questions (To Configure)

- [ ] Universe: S&P 500? Specific sectors? Market cap range?
- [ ] Data sources: SEC filings, earnings call transcripts, news?
- [ ] Output format: Daily summary? Watchlist with scores? Trade signals?
- [ ] Time horizon: Earnings plays vs. long-term accumulation?

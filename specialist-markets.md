# IMD PICKS | Stage 2 of 3 | Markets specialist

**Pre-match market snapshot:** 2026-12-11, 17:00–17:02 UTC. All three fixtures were displayed as pre-match, full-time football markets by [OddSeek's public comparison pages](https://oddseek.com/football/hamburger-sv-vs-schalke-04-13689720). The quoted source names **Betfair Exchange** for every price used below; the comparison page, not an authenticated Betfair screen, is the attributable price source. A direct follow-up to each linked Betfair Exchange market returned HTTP 403, so no price was placed and availability, liquidity, stake limits, exchange commission, and the exact market-information panel are **not verified**. Prices can move or disappear.

**Scope and method.** This stage reuses the probabilities, intervals, confidence labels, and football evidence in [the statistics-specialist handoff](specialist-stats.md); it does not create a second performance model. I batched one full-time snapshot by league and recorded both sides of each selected total and all three sides of each selected double-chance market at the same named venue and observation window. `Implied` is `1 / decimal odds`; `gross EV` is `p × odds − 1`, before any exchange commission. These are binary markets: no pushes, half wins, or half losses apply. “Not observed” is used rather than inventing an opening price or movement.

**Settlement rules.** The intended period is 90 minutes plus referee-added stoppage time; extra time and penalties do not count, per [Betfair Exchange's general rules](https://support.betfair.com/app/answers/detail/a_id/10620/). A double chance wins on either named result; a half-goal total has no push (Over 2.5 requires three or more; Under 3.5 requires three or fewer). This confirms the general rule, not that the inaccessible individual market carries no exceptional condition.

## Ranking by market support

1. **Hamburg SV vs Schalke 04** — strongest forecast support; the 1X quote remains below the statistical probability, but cannot be treated as executable.
2. **Udinese vs Frosinone** — the Over 2.5 arithmetic is strongest, but both lineup uncertainty and inaccessible execution matter.
3. **Elche vs Sevilla** — both supplied forecasts are below the observed gross break-even probabilities.

Overall risk is **high**: starting XIs were not confirmed in Stage 1, every usable quote is a comparison-page observation, and exchange commission may reduce every quoted gross EV. These ranks are not a recommendation to bet.

## 1. Schalke 04 at Hamburg SV

**Bundesliga · 2026-12-11 19:30 UTC · full time (90 minutes + stoppage).** Market snapshot: [Hamburg SV vs Schalke 04](https://oddseek.com/football/hamburger-sv-vs-schalke-04-13689720), observed 2026-12-11 17:00–17:02 UTC. The displayed Betfair Exchange double-chance sides were **1X 1.41, 12 1.36, X2 1.77**; the displayed 3.5-goal sides were **Over 3.5 2.85, Under 3.5 1.53**. Thus the comparison is within one named venue, period and line, not a cross-book synthetic price. Opening price and movement: **not observed**.

| Forecast | p (interval) | Decimal odds / book | Implied | Gross EV | Confidence / risk | Market result |
|---|---:|---|---:|---:|---|---|
| Primary: Hamburg or draw (1X) | 80% (73–84%) | 1.41 / Betfair Exchange | 70.9% | +12.8% | MODERATE / moderate | Arithmetic tier: HIGH PROBABILITY; **not executable** |
| Alternative: Under 3.5 goals | 66% (58–73%) | 1.53 / Betfair Exchange | 65.4% | +1.0% (0.98% unrounded) | LOW / high | Below the +1% threshold when unrounded; **NO BET** |

**Key evidence (inference from Stage 1):** Hamburg's home record and Schalke's away record support the 80% 1X forecast, while the current 70.9% gross break-even point is lower than that estimate. **Limitation:** Hamburg defensive absences, Schalke's xG-versus-goals gap, unconfirmed XIs, and unverified exchange execution mean the event verdict is **NO BET** despite the gross arithmetic.

**Disagreement and unanswered question:** The observed 1X market requires less certainty than the model estimate, whereas Under 3.5 is only 0.98% gross EV using the rounded 66% probability and is commission-sensitive. Whether a customer can actually obtain either displayed Betfair Exchange price and at what commission is unanswered.

## 2. Frosinone at Udinese

**Serie A · 2026-12-11 19:45 UTC · full time (90 minutes + stoppage).** Market snapshot: [Udinese vs Frosinone](https://oddseek.com/football/udinese-vs-frosinone-13689523), observed 2026-12-11 17:00–17:02 UTC. The displayed Betfair Exchange double-chance sides were **1X 1.72, 12 1.35, X2 1.45**; the displayed 2.5-goal sides were **Over 2.5 1.66, Under 2.5 2.48**. Opening price and movement: **not observed**.

| Forecast | p (interval) | Decimal odds / book | Implied | Gross EV | Confidence / risk | Market result |
|---|---:|---|---:|---:|---|---|
| Primary: Over 2.5 goals | 69% (61–74%) | 1.66 / Betfair Exchange | 60.2% | +14.5% | MODERATE / moderate | Arithmetic tier: HIGH PROBABILITY; **not executable** |
| Alternative: Frosinone or draw (X2) | 68% (63–73%) | 1.45 / Betfair Exchange | 69.0% | −1.4% | LOW / high | **NO BET** |

**Key evidence (inference from Stage 1):** Frosinone's goals and both teams' high xGA underpin the 69% Over forecast, materially above the displayed 60.2% gross break-even point. **Limitation:** expected attacking absences, unknown starting XIs and the direct-source access failure leave the event verdict **NO BET** until an eligible customer verifies the price, commission and market rules.

**Disagreement and unanswered question:** The total forecast clears the gross threshold but the X2 alternative is negative EV at the observed price, so the two forecasts must not be presented as equal-value alternatives. It remains unknown whether the displayed exchange price has enough available liquidity at the prospective stake.

## 3. Sevilla at Elche

**LaLiga · 2026-12-11 20:00 UTC · full time (90 minutes + stoppage).** Market snapshot: [Elche vs Sevilla](https://oddseek.com/football/elche-vs-sevilla-13689513), observed 2026-12-11 17:00–17:02 UTC. The displayed Betfair Exchange double-chance sides were **1X 2.02, 12 1.36, X2 1.29**; the displayed 3.5-goal sides were **Over 3.5 3.63, Under 3.5 1.37**. Opening price and movement: **not observed**.

| Forecast | p (interval) | Decimal odds / book | Implied | Gross EV | Confidence / risk | Market result |
|---|---:|---|---:|---:|---|---|
| Primary: Sevilla or draw (X2) | 72% (64–76%) | 1.29 / Betfair Exchange | 77.5% | −7.1% | LOW / high | **NO BET** |
| Alternative: Under 3.5 goals | 63% (52–74%) | 1.37 / Betfair Exchange | 73.0% | −13.7% | LOW / high | **NO BET** |

**Key evidence (inference from Stage 1):** Sevilla's away avoidance of defeat and Elche's home record support retaining X2 as the primary forecast, rather than forcing a winner market. **Limitation:** both observed break-even probabilities exceed the supplied central estimates, and Elche's new coach plus uncertain XIs widen the ranges, so the event verdict is **NO BET**.

**Disagreement and unanswered question:** The market is more confident in both X2 and Under 3.5 than the statistical central estimates; this is a substantive disagreement, not a reason to raise probabilities. The direct exchange pages were inaccessible, so regional eligibility, commission and any market-specific rule remain unanswered.

## Slate warnings, parlays and calibration

No parlay is proposed. Within each match, double chance and total outcomes share the scoreline and are correlated; multiplying their marginal probabilities would misstate the joint chance. Across matches, common modelling/calibration assumptions, late team news and the same unverified exchange-source constraint create shared uncertainty; different fixtures do not make a multi-leg offer executable. The settled record supplied in the request supports cautious interpretation of stated probabilities, especially given previous overconfidence; it is not evidence about these three matches and was not used to alter their probabilities.

## Agent

**Role and activity.** One markets specialist ran this stage, reusing the dated facts and forecasts recorded by the statistics specialist in `specialist-stats.md`. The specialist collected the public price-comparison batch, attempted one direct-book fallback for each event's selected Betfair Exchange market, received HTTP 403, and did not bypass it. No final reviewer ran in this stage, and none is claimed.

**Source and verification record.** The public comparison source supplied date, kickoff, market, decimal price and named book for each row: [Bundesliga](https://oddseek.com/football/hamburger-sv-vs-schalke-04-13689720) · [Serie A](https://oddseek.com/football/udinese-vs-frosinone-13689523) · [LaLiga](https://oddseek.com/football/elche-vs-sevilla-13689513). The official [Betfair Exchange rules](https://support.betfair.com/app/answers/detail/a_id/10620/) support the regular-time settlement description. The data establish observed comparison quotes, not a guarantee of customer availability or a recommendation; direct-book verification, price movement and exact commission are logged gaps.

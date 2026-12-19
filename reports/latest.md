# Macro Regime Update

## 1. Timestamp

- Fetch time UTC: 2026-12-19T02:28:01.413483+00:00
- Latest market date: 2026-12-18
- Overall data freshness: Fresh
- Missing fields: us2y, us10y, us30y, ig_oas
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R1 — Bear steepening + dollar pressure**
- Posterior probability: **55.5%**
- Previous regime: R1
- Model type: deterministic feature scoring + optional Markov prior

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | missing | missing | missing | missing | Long-end rate pressure |
| US 30Y yield | missing | missing | missing | missing | Term premium / fiscal supply pressure |
| DXY | 106.44 | 0.88% | 2.45% | 5.09% | Dollar pressure |
| SPY | 719.14 | 2.22% | -1.51% | -6.34% | Broad risk asset |
| QQQ | 667.39 | 5.50% | 1.19% | -9.96% | High-duration growth |
| IWM | 264.92 | 0.71% | -1.53% | -5.65% | Small-cap financing sensitivity |
| TLT | 80.58 | -1.19% | 0.85% | 1.38% | Long-duration bond stress |
| EEM | 57.53 | 2.35% | 0.79% | -13.84% | EM dollar/rate transmission |
| HYG | 76.26 | 0.41% | 0.01% | -0.90% | Credit market proxy |
| HY OAS | 3.71% | -5.0 bp | 19.0 bp | 91.0 bp | Credit spread stress |
| IG OAS | missing | missing | missing | missing | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | -0.01 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | 2.31 pp | n/a | EM relative stress |

## 4. Regime Probability

| Regime | Probability | Interpretation |
|---|---:|---|
| R0 | 16.9% | High-rate absorption |
| R1 | 55.5% | Bear steepening + dollar pressure |
| R2 | 14.5% | Credit / sovereign stress spillover |
| R3 | 13.1% | Rate decline / policy repair |

## 5. Signal Evidence

- **R0**: no strong evidence
- **R1**: DXY strengthened over 20D; credit spread pressure is not yet disorderly
- **R2**: no strong evidence
- **R3**: no strong evidence

## 6. Markov Prior

| Regime | Probability | Interpretation |
|---|---:|---|
| R0 | 25.0% | High-rate absorption |
| R1 | 43.0% | Bear steepening + dollar pressure |
| R2 | 18.0% | Credit / sovereign stress spillover |
| R3 | 14.0% | Rate decline / policy repair |

## 7. Risk Alerts

- R1 continuation: **ON**
- R2 upgrade warning: **not confirmed**
- R3 policy-repair signal: **not confirmed**

## 8. Interpretation

### Verified market data

The report uses FRED for US Treasury yields and credit OAS series, and Yahoo Finance for ETF/index market proxies where available.

### Computed indicators

The system computes 5D, 20D, and 60D changes. ETF/index moves are percentage returns. Yield and spread moves are basis-point changes.

### Model inference

The top regime is the highest posterior probability regime after combining cross-asset signal probability with the Markov transition prior when a previous regime is provided.

### Judgment call

Do not upgrade to R2 from rates and equity weakness alone. R2 requires credit-spread stress, sovereign-spread stress, or synchronized deleveraging across equities, EM, credit, and high-duration assets.

## 9. Next Data to Watch

1. HY OAS 20D change
2. HYG 20D return
3. DXY level and 20D return
4. IWM/SPY and EEM/SPY relative performance
5. US 10Y and 30Y yield levels


# Macro Regime Update

## 1. Timestamp

- Fetch time UTC: 2026-12-09T07:48:21.816118+00:00
- Latest market date: 2026-12-09
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R1 — Bear steepening + dollar pressure**
- Posterior probability: **50.1%**
- Previous regime: R1
- Model type: deterministic feature scoring + optional Markov prior

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 5.010% | 8.0 bp | 17.0 bp | 18.0 bp | Long-end rate pressure |
| US 30Y yield | 5.370% | 6.0 bp | 12.0 bp | 9.0 bp | Term premium / fiscal supply pressure |
| DXY | 104.82 | -0.02% | 2.54% | 5.19% | Dollar pressure |
| SPY | 724.36 | -1.99% | -3.76% | -4.56% | Broad risk asset |
| QQQ | 649.73 | -3.03% | -4.36% | -8.29% | High-duration growth |
| IWM | 270.49 | -1.83% | -4.25% | -5.81% | Small-cap financing sensitivity |
| TLT | 80.38 | 0.63% | -1.93% | 0.14% | Long-duration bond stress |
| EEM | 58.42 | -3.31% | -4.28% | -11.47% | EM dollar/rate transmission |
| HYG | 76.21 | -0.04% | -1.68% | -2.02% | Credit market proxy |
| HY OAS | 3.63% | 3.0 bp | 29.0 bp | 92.0 bp | Credit spread stress |
| IG OAS | 0.96% | 0.0 bp | 5.0 bp | 16.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | -0.49 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | -0.51 pp | n/a | EM relative stress |

## 4. Regime Probability

| Regime | Probability | Interpretation |
|---|---:|---|
| R0 | 24.5% | High-rate absorption |
| R1 | 50.1% | Bear steepening + dollar pressure |
| R2 | 13.4% | Credit / sovereign stress spillover |
| R3 | 12.0% | Rate decline / policy repair |

## 5. Signal Evidence

- **R0**: 10Y yield is high but not accelerating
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
- R2 upgrade warning: **ON**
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


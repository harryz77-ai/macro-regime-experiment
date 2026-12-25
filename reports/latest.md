# Macro Regime Update

## 1. Timestamp

- Fetch time UTC: 2026-12-25T03:17:54.327524+00:00
- Latest market date: 2026-12-24
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R1 — Bear steepening + dollar pressure**
- Posterior probability: **52.4%**
- Previous regime: R1
- Model type: deterministic feature scoring + optional Markov prior

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 5.020% | 18.0 bp | 10.0 bp | -16.0 bp | Long-end rate pressure |
| US 30Y yield | 5.410% | 17.0 bp | 12.0 bp | -6.0 bp | Term premium / fiscal supply pressure |
| DXY | 106.06 | 0.01% | 2.31% | 4.55% | Dollar pressure |
| SPY | 740.23 | 3.27% | 3.62% | -2.62% | Broad risk asset |
| QQQ | 680.84 | 2.19% | 7.59% | -7.81% | High-duration growth |
| IWM | 268.07 | 1.19% | 0.11% | -3.14% | Small-cap financing sensitivity |
| TLT | 79.67 | -0.73% | -2.34% | 4.11% | Long-duration bond stress |
| EEM | 57.11 | -0.73% | 2.68% | -13.29% | EM dollar/rate transmission |
| HYG | 76.37 | 0.70% | 0.88% | 0.94% | Credit market proxy |
| HY OAS | 3.55% | -34.0 bp | -22.0 bp | 43.0 bp | Credit spread stress |
| IG OAS | 0.96% | -7.0 bp | -3.0 bp | 12.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | -3.51 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | -0.94 pp | n/a | EM relative stress |

## 4. Regime Probability

| Regime | Probability | Interpretation |
|---|---:|---|
| R0 | 25.5% | High-rate absorption |
| R1 | 52.4% | Bear steepening + dollar pressure |
| R2 | 9.7% | Credit / sovereign stress spillover |
| R3 | 12.4% | Rate decline / policy repair |

## 5. Signal Evidence

- **R0**: 10Y yield is high but not accelerating; equity resilience with stable credit
- **R1**: DXY strengthened over 20D; IWM underperformed SPY over 20D; credit spread pressure is not yet disorderly
- **R2**: no strong evidence
- **R3**: SPY and QQQ rallied over 20D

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


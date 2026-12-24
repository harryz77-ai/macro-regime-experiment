# Macro Regime Update

## 1. Timestamp

- Fetch time UTC: 2026-12-24T03:34:41.775928+00:00
- Latest market date: 2026-12-23
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R1 — Bear steepening + dollar pressure**
- Posterior probability: **54.9%**
- Previous regime: R1
- Model type: deterministic feature scoring + optional Markov prior

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 5.020% | 18.0 bp | 10.0 bp | -16.0 bp | Long-end rate pressure |
| US 30Y yield | 5.410% | 17.0 bp | 12.0 bp | -6.0 bp | Term premium / fiscal supply pressure |
| DXY | 106.23 | -0.37% | 2.33% | 4.79% | Dollar pressure |
| SPY | 734.44 | 5.84% | 2.51% | -3.58% | Broad risk asset |
| QQQ | 677.26 | 6.18% | 6.32% | -8.06% | High-duration growth |
| IWM | 266.77 | 3.18% | 0.27% | -4.00% | Small-cap financing sensitivity |
| TLT | 79.89 | -1.75% | -1.17% | 3.80% | Long-duration bond stress |
| EEM | 56.94 | 1.95% | 1.85% | -14.33% | EM dollar/rate transmission |
| HYG | 76.20 | 0.71% | 0.77% | 0.52% | Credit market proxy |
| HY OAS | 3.58% | -33.0 bp | -14.0 bp | 50.0 bp | Credit spread stress |
| IG OAS | 0.97% | -6.0 bp | -1.0 bp | 13.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | -2.25 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | -0.66 pp | n/a | EM relative stress |

## 4. Regime Probability

| Regime | Probability | Interpretation |
|---|---:|---|
| R0 | 26.7% | High-rate absorption |
| R1 | 54.9% | Bear steepening + dollar pressure |
| R2 | 9.9% | Credit / sovereign stress spillover |
| R3 | 8.5% | Rate decline / policy repair |

## 5. Signal Evidence

- **R0**: 10Y yield is high but not accelerating; equity resilience with stable credit
- **R1**: DXY strengthened over 20D; IWM underperformed SPY over 20D; credit spread pressure is not yet disorderly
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


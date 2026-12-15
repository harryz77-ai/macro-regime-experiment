# Macro Regime Update

## 1. Timestamp

- Fetch time UTC: 2026-12-15T16:56:34.682543+00:00
- Latest market date: 2026-12-15
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R1 — Bear steepening + dollar pressure**
- Posterior probability: **42.7%**
- Previous regime: R1
- Model type: deterministic feature scoring + optional Markov prior

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 4.880% | -13.0 bp | -22.0 bp | -12.0 bp | Long-end rate pressure |
| US 30Y yield | 5.260% | -11.0 bp | -17.0 bp | -10.0 bp | Term premium / fiscal supply pressure |
| DXY | 105.85 | 1.06% | 2.22% | 5.39% | Dollar pressure |
| SPY | 694.75 | -4.09% | -6.11% | -10.18% | Broad risk asset |
| QQQ | 634.19 | -2.39% | -4.16% | -14.47% | High-duration growth |
| IWM | 258.83 | -4.31% | -5.17% | -9.37% | Small-cap financing sensitivity |
| TLT | 82.08 | 2.12% | 3.82% | 1.58% | Long-duration bond stress |
| EEM | 55.18 | -5.55% | -6.30% | -19.83% | EM dollar/rate transmission |
| HYG | 76.04 | -0.23% | -0.39% | -1.92% | Credit market proxy |
| HY OAS | 3.85% | 22.0 bp | 51.0 bp | 119.0 bp | Credit spread stress |
| IG OAS | 1.01% | 5.0 bp | 11.0 bp | 24.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | 0.94 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | -0.19 pp | n/a | EM relative stress |

## 4. Regime Probability

| Regime | Probability | Interpretation |
|---|---:|---|
| R0 | 21.2% | High-rate absorption |
| R1 | 42.7% | Bear steepening + dollar pressure |
| R2 | 18.7% | Credit / sovereign stress spillover |
| R3 | 17.3% | Rate decline / policy repair |

## 5. Signal Evidence

- **R0**: no strong evidence
- **R1**: DXY strengthened over 20D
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


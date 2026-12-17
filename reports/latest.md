# Macro Regime Update

## 1. Timestamp

- Fetch time UTC: 2026-12-17T03:25:51.597989+00:00
- Latest market date: 2026-12-16
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R1 — Bear steepening + dollar pressure**
- Posterior probability: **55.5%**
- Previous regime: R1
- Model type: deterministic feature scoring + optional Markov prior

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 4.840% | -17.0 bp | -28.0 bp | -10.0 bp | Long-end rate pressure |
| US 30Y yield | 5.240% | -14.0 bp | -22.0 bp | -5.0 bp | Term premium / fiscal supply pressure |
| DXY | 106.48 | 1.75% | 2.89% | 5.85% | Dollar pressure |
| SPY | 696.15 | -3.95% | -4.95% | -9.99% | Broad risk asset |
| QQQ | 638.94 | -2.26% | -2.74% | -14.52% | High-duration growth |
| IWM | 258.54 | -4.72% | -3.52% | -9.62% | Small-cap financing sensitivity |
| TLT | 81.64 | 0.70% | 3.04% | 1.09% | Long-duration bond stress |
| EEM | 55.85 | -4.01% | -2.81% | -18.04% | EM dollar/rate transmission |
| HYG | 76.08 | -0.34% | -0.20% | -1.85% | Credit market proxy |
| HY OAS | 3.91% | 31.0 bp | 48.0 bp | 123.0 bp | Credit spread stress |
| IG OAS | 1.03% | 8.0 bp | 11.0 bp | 26.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | 1.44 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | 2.15 pp | n/a | EM relative stress |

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


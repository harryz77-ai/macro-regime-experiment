# Macro Regime Update

## 1. Timestamp

- Fetch time UTC: 2026-12-29T04:48:04.783864+00:00
- Latest market date: 2026-12-28
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R1 — Bear steepening + dollar pressure**
- Posterior probability: **65.7%**
- Previous regime: R1
- Model type: deterministic feature scoring + optional Markov prior

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 5.040% | 5.0 bp | 19.0 bp | -20.0 bp | Long-end rate pressure |
| US 30Y yield | 5.430% | 5.0 bp | 19.0 bp | -13.0 bp | Term premium / fiscal supply pressure |
| DXY | 106.44 | 0.14% | 2.34% | 4.25% | Dollar pressure |
| SPY | 738.58 | 1.54% | 1.74% | -3.01% | Broad risk asset |
| QQQ | 678.67 | 0.29% | 4.43% | -8.38% | High-duration growth |
| IWM | 267.21 | 0.15% | -2.01% | -3.84% | Small-cap financing sensitivity |
| TLT | 79.67 | -0.83% | -1.18% | 3.79% | Long-duration bond stress |
| EEM | 56.77 | -0.49% | -0.92% | -13.83% | EM dollar/rate transmission |
| HYG | 76.29 | 0.33% | 0.65% | 0.80% | Credit market proxy |
| HY OAS | 3.53% | -18.0 bp | -24.0 bp | 29.0 bp | Credit spread stress |
| IG OAS | 0.96% | -3.0 bp | -3.0 bp | 10.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | -3.75 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | -2.66 pp | n/a | EM relative stress |

## 4. Regime Probability

| Regime | Probability | Interpretation |
|---|---:|---|
| R0 | 19.0% | High-rate absorption |
| R1 | 65.7% | Bear steepening + dollar pressure |
| R2 | 8.4% | Credit / sovereign stress spillover |
| R3 | 7.0% | Rate decline / policy repair |

## 5. Signal Evidence

- **R0**: 10Y yield is high but not accelerating; equity resilience with stable credit
- **R1**: DXY strengthened over 20D; IWM underperformed SPY over 20D; EEM underperformed SPY over 20D; credit spread pressure is not yet disorderly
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


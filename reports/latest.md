# Macro Regime Update

## 1. Timestamp

- Fetch time UTC: 2026-12-12T12:24:59.745452+00:00
- Latest market date: 2026-12-11
- Overall data freshness: Fresh
- Missing fields: none
- Stale fields: none

## 2. Current Regime Conclusion

- Most likely regime: **R1 — Bear steepening + dollar pressure**
- Posterior probability: **37.5%**
- Previous regime: R1
- Model type: deterministic feature scoring + optional Markov prior

## 3. Evidence Table

| Indicator | Latest | 5D | 20D | 60D | Regime Signal |
|---|---:|---:|---:|---:|---|
| US 10Y yield | 4.930% | -15.0 bp | -5.0 bp | -4.0 bp | Long-end rate pressure |
| US 30Y yield | 5.300% | -12.0 bp | -5.0 bp | -4.0 bp | Term premium / fiscal supply pressure |
| DXY | 105.51 | 0.58% | 2.27% | 5.28% | Dollar pressure |
| SPY | 705.29 | -3.13% | -6.85% | -7.29% | Broad risk asset |
| QQQ | 640.57 | -2.11% | -6.92% | -10.56% | High-duration growth |
| IWM | 263.25 | -4.55% | -5.46% | -7.77% | Small-cap financing sensitivity |
| TLT | 81.78 | 1.58% | 2.99% | 1.23% | Long-duration bond stress |
| EEM | 57.30 | -3.09% | -6.28% | -14.36% | EM dollar/rate transmission |
| HYG | 76.12 | -0.30% | -0.60% | -1.86% | Credit market proxy |
| HY OAS | 3.76% | 28.0 bp | 56.0 bp | 106.0 bp | Credit spread stress |
| IG OAS | 0.97% | 4.0 bp | 8.0 bp | 19.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | 1.39 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | 0.57 pp | n/a | EM relative stress |

## 4. Regime Probability

| Regime | Probability | Interpretation |
|---|---:|---|
| R0 | 31.2% | High-rate absorption |
| R1 | 37.5% | Bear steepening + dollar pressure |
| R2 | 16.4% | Credit / sovereign stress spillover |
| R3 | 15.0% | Rate decline / policy repair |

## 5. Signal Evidence

- **R0**: 10Y yield is high but not accelerating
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


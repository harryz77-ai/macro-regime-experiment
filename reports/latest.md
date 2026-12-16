# Macro Regime Update

## 1. Timestamp

- Fetch time UTC: 2026-12-16T10:15:54.199638+00:00
- Latest market date: 2026-12-16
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
| US 10Y yield | 4.860% | -15.0 bp | -29.0 bp | -15.0 bp | Long-end rate pressure |
| US 30Y yield | 5.240% | -13.0 bp | -23.0 bp | -11.0 bp | Term premium / fiscal supply pressure |
| DXY | 106.20 | 1.39% | 2.56% | 5.75% | Dollar pressure |
| SPY | 697.43 | -3.29% | -7.55% | -8.44% | Broad risk asset |
| QQQ | 631.80 | -1.92% | -7.07% | -12.34% | High-duration growth |
| IWM | 260.92 | -3.88% | -5.99% | -8.16% | Small-cap financing sensitivity |
| TLT | 82.34 | 2.12% | 4.14% | 2.59% | Long-duration bond stress |
| EEM | 56.46 | -2.71% | -7.32% | -15.77% | EM dollar/rate transmission |
| HYG | 76.10 | -0.08% | -0.58% | -1.65% | Credit market proxy |
| HY OAS | 3.85% | 22.0 bp | 51.0 bp | 119.0 bp | Credit spread stress |
| IG OAS | 1.01% | 5.0 bp | 11.0 bp | 24.0 bp | Investment-grade credit stress |
| IWM - SPY relative | n/a | n/a | 1.56 pp | n/a | Small-cap relative stress |
| EEM - SPY relative | n/a | n/a | 0.23 pp | n/a | EM relative stress |

## 4. Regime Probability

| Regime | Probability | Interpretation |
|---|---:|---|
| R0 | 18.8% | High-rate absorption |
| R1 | 37.5% | Bear steepening + dollar pressure |
| R2 | 16.4% | Credit / sovereign stress spillover |
| R3 | 27.3% | Rate decline / policy repair |

## 5. Signal Evidence

- **R0**: no strong evidence
- **R1**: DXY strengthened over 20D
- **R2**: no strong evidence
- **R3**: TLT rallied over 20D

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
- R3 policy-repair signal: **ON**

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


# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T08:52:31.059179+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-3.2461` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.215` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-3.1958` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.7132` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0144` n `13`; crypto_alt avg `0.4818` n `240`; crypto_major avg `0.2678` n `8`; equity avg `-0.1675` n `168`; fx avg `-0.0111` n `6`; index avg `-0.0214` n `27`; metal avg `0.0356` n `21`; unknown avg `0.1336` n `1265`
- 1h: commodity avg `-0.0415` n `13`; crypto_alt avg `0.6706` n `240`; crypto_major avg `0.3597` n `8`; equity avg `-0.1111` n `168`; fx avg `-0.0423` n `6`; index avg `-0.0327` n `27`; metal avg `-0.1002` n `21`; unknown avg `20.506` n `1205`
- 4h: commodity avg `-0.1332` n `13`; crypto_alt avg `-2.4747` n `240`; crypto_major avg `-3.329` n `8`; equity avg `-0.6158` n `168`; fx avg `0.0345` n `6`; index avg `-0.114` n `27`; metal avg `-0.0829` n `21`; unknown avg `-0.1582` n `1173`
- 24h: commodity avg `-0.3838` n `13`; crypto_alt avg `-3.099` n `240`; crypto_major avg `-5.5476` n `8`; equity avg `2.4516` n `168`; fx avg `-0.2374` n `6`; index avg `0.1662` n `27`; metal avg `0.7518` n `21`; unknown avg `285.7392` n `965`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.059`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0535`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0499`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0462`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0453`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0451`, n `668`, weak_sample_signal

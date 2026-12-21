# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T11:16:43.730987+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.6012` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.592` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0169` n `13`; crypto_alt avg `-0.1865` n `240`; crypto_major avg `-0.1179` n `8`; equity avg `-0.1645` n `172`; fx avg `-0.0071` n `6`; index avg `-0.0158` n `27`; metal avg `0.0135` n `21`; unknown avg `0.19` n `1287`
- 1h: commodity avg `0.1972` n `13`; crypto_alt avg `-0.3417` n `240`; crypto_major avg `-0.2648` n `8`; equity avg `-0.4205` n `172`; fx avg `-0.0076` n `6`; index avg `-0.0208` n `27`; metal avg `0.0386` n `21`; unknown avg `1.3219` n `1263`
- 4h: commodity avg `0.1542` n `13`; crypto_alt avg `-1.42` n `240`; crypto_major avg `-1.6019` n `8`; equity avg `-0.2803` n `172`; fx avg `0.0238` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0099` n `21`; unknown avg `186.2314` n `1039`
- 24h: commodity avg `0.011` n `13`; crypto_alt avg `-3.1093` n `240`; crypto_major avg `-2.6941` n `8`; equity avg `1.0378` n `172`; fx avg `-0.1124` n `6`; index avg `0.1054` n `27`; metal avg `0.0083` n `21`; unknown avg `1.434` n `875`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0557`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0552`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0551`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal

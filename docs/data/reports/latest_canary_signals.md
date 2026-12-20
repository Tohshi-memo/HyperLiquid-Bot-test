# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T22:52:32.497197+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3905` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0171` n `13`; crypto_alt avg `0.0699` n `240`; crypto_major avg `-0.0798` n `8`; equity avg `-0.004` n `170`; fx avg `0.0055` n `6`; index avg `-0.0081` n `27`; metal avg `-0.0076` n `21`; unknown avg `0.6314` n `1285`
- 1h: commodity avg `-0.0326` n `13`; crypto_alt avg `-1.015` n `240`; crypto_major avg `-0.9444` n `8`; equity avg `-0.2575` n `170`; fx avg `-0.0255` n `6`; index avg `-0.0202` n `27`; metal avg `-0.0063` n `21`; unknown avg `0.1739` n `1253`
- 4h: commodity avg `-0.044` n `13`; crypto_alt avg `-1.5327` n `240`; crypto_major avg `-1.4208` n `8`; equity avg `-0.2642` n `170`; fx avg `-0.0335` n `6`; index avg `-0.0303` n `27`; metal avg `-0.0124` n `21`; unknown avg `219.5039` n `1097`
- 24h: commodity avg `-0.048` n `13`; crypto_alt avg `-3.2659` n `240`; crypto_major avg `-2.1299` n `8`; equity avg `-0.6882` n `170`; fx avg `-0.0417` n `6`; index avg `-0.0501` n `27`; metal avg `-0.0197` n `21`; unknown avg `-0.369` n `1020`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0704`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0564`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T20:52:42.493885+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0461` n `13`; crypto_alt avg `-0.0135` n `240`; crypto_major avg `-0.0435` n `8`; equity avg `-0.2805` n `170`; fx avg `0.0083` n `6`; index avg `-0.015` n `27`; metal avg `-0.055` n `21`; unknown avg `3.846` n `1281`
- 1h: commodity avg `0.0812` n `13`; crypto_alt avg `0.1671` n `240`; crypto_major avg `0.2672` n `8`; equity avg `-0.1808` n `170`; fx avg `0.0096` n `6`; index avg `-0.0042` n `27`; metal avg `-0.043` n `21`; unknown avg `9.8206` n `1249`
- 4h: commodity avg `0.0489` n `13`; crypto_alt avg `0.7818` n `240`; crypto_major avg `0.5595` n `8`; equity avg `0.1684` n `170`; fx avg `0.0042` n `6`; index avg `0.0648` n `27`; metal avg `0.2084` n `21`; unknown avg `255.3437` n `1246`
- 24h: commodity avg `0.305` n `13`; crypto_alt avg `5.8992` n `240`; crypto_major avg `5.7828` n `8`; equity avg `4.7677` n `170`; fx avg `-0.1053` n `6`; index avg `0.4642` n `27`; metal avg `0.7626` n `21`; unknown avg `290.575` n `1098`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1893`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1869`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1779`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1625`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1417`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal

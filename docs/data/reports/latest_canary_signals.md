# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T02:22:28.698172+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0258` n `13`; crypto_alt avg `0.1677` n `240`; crypto_major avg `0.2258` n `8`; equity avg `-0.2513` n `188`; fx avg `-0.0128` n `6`; index avg `-0.0319` n `27`; metal avg `-0.0342` n `21`; unknown avg `0.0941` n `1292`
- 1h: commodity avg `-0.0422` n `13`; crypto_alt avg `0.2988` n `240`; crypto_major avg `0.362` n `8`; equity avg `-0.0708` n `188`; fx avg `0.0256` n `6`; index avg `-0.0077` n `27`; metal avg `0.113` n `21`; unknown avg `0.4305` n `1276`
- 4h: commodity avg `-0.0579` n `13`; crypto_alt avg `-0.1517` n `240`; crypto_major avg `0.037` n `8`; equity avg `-0.1316` n `188`; fx avg `0.0285` n `6`; index avg `-0.0437` n `27`; metal avg `0.0069` n `21`; unknown avg `3.8389` n `1248`
- 24h: commodity avg `0.1482` n `13`; crypto_alt avg `-2.4913` n `240`; crypto_major avg `-2.1782` n `8`; equity avg `-0.2857` n `187`; fx avg `-0.0154` n `6`; index avg `-0.018` n `27`; metal avg `-0.3486` n `21`; unknown avg `0.5283` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1216`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0771`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0641`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal

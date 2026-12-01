# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T16:37:33.645859+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0805` n `13`; crypto_alt avg `-0.2493` n `240`; crypto_major avg `-0.2229` n `8`; equity avg `-0.0612` n `168`; fx avg `-0.0011` n `6`; index avg `-0.0104` n `27`; metal avg `0.0119` n `21`; unknown avg `3.231` n `1264`
- 1h: commodity avg `0.1379` n `13`; crypto_alt avg `0.1833` n `240`; crypto_major avg `-0.2333` n `8`; equity avg `0.1539` n `168`; fx avg `-0.0062` n `6`; index avg `0.0338` n `27`; metal avg `-0.0661` n `21`; unknown avg `3.3509` n `1228`
- 4h: commodity avg `0.9938` n `13`; crypto_alt avg `-0.0157` n `240`; crypto_major avg `-0.9177` n `8`; equity avg `0.3123` n `168`; fx avg `-0.0847` n `6`; index avg `0.0169` n `27`; metal avg `-0.4413` n `21`; unknown avg `1.3825` n `1228`
- 24h: commodity avg `1.2586` n `13`; crypto_alt avg `3.1775` n `240`; crypto_major avg `2.7167` n `8`; equity avg `2.8847` n `168`; fx avg `0.0658` n `6`; index avg `0.2488` n `27`; metal avg `0.0242` n `21`; unknown avg `45.7069` n `1100`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0856`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0681`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0503`, n `668`, weak_sample_signal

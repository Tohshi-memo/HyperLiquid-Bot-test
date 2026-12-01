# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T12:52:28.865624+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1057` n `13`; crypto_alt avg `0.0896` n `239`; crypto_major avg `0.2035` n `8`; equity avg `-0.0768` n `168`; fx avg `-0.0055` n `6`; index avg `-0.0048` n `27`; metal avg `-0.0052` n `21`; unknown avg `1.8246` n `1267`
- 1h: commodity avg `0.183` n `13`; crypto_alt avg `0.0668` n `239`; crypto_major avg `0.308` n `8`; equity avg `-0.0451` n `168`; fx avg `-0.0207` n `6`; index avg `-0.018` n `27`; metal avg `-0.0045` n `21`; unknown avg `1.8846` n `1253`
- 4h: commodity avg `0.1519` n `13`; crypto_alt avg `0.6735` n `239`; crypto_major avg `0.8011` n `8`; equity avg `1.6281` n `168`; fx avg `-0.0044` n `6`; index avg `0.1025` n `27`; metal avg `0.1583` n `21`; unknown avg `4.1631` n `1249`
- 24h: commodity avg `0.1865` n `13`; crypto_alt avg `2.5815` n `239`; crypto_major avg `2.7193` n `8`; equity avg `3.1387` n `168`; fx avg `0.0016` n `6`; index avg `0.2145` n `27`; metal avg `0.1738` n `21`; unknown avg `45.4397` n `1119`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0642`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0523`, n `668`, weak_sample_signal

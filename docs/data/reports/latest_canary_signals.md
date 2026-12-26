# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T15:37:31.964438+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0083` n `13`; crypto_alt avg `-0.2613` n `240`; crypto_major avg `-0.2459` n `8`; equity avg `-0.0171` n `198`; fx avg `-0.0008` n `6`; index avg `-0.0073` n `27`; metal avg `0.0014` n `21`; unknown avg `0.9925` n `1366`
- 1h: commodity avg `-0.0123` n `13`; crypto_alt avg `-0.163` n `240`; crypto_major avg `-0.0785` n `8`; equity avg `-0.0062` n `198`; fx avg `0.002` n `6`; index avg `-0.0042` n `27`; metal avg `0.0059` n `21`; unknown avg `0.1406` n `1346`
- 4h: commodity avg `-0.0126` n `13`; crypto_alt avg `-0.0749` n `240`; crypto_major avg `0.2071` n `8`; equity avg `-0.0085` n `198`; fx avg `0.0158` n `6`; index avg `-0.0104` n `27`; metal avg `0.0143` n `21`; unknown avg `3.7766` n `1338`
- 24h: commodity avg `0.0` n `5`; crypto_alt avg `-0.0349` n `240`; crypto_major avg `-0.1762` n `8`; equity avg `0.0682` n `70`; fx avg `0.0` n `1`; index avg `0.0` n `20`; metal avg `0.0039` n `15`; unknown avg `6.5266` n `1027`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T17:22:29.603007+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0004` n `13`; crypto_alt avg `-0.2477` n `239`; crypto_major avg `-0.3459` n `8`; equity avg `-0.0003` n `168`; fx avg `-0.0025` n `6`; index avg `-0.0084` n `27`; metal avg `-0.0049` n `20`; unknown avg `0.1589` n `1265`
- 1h: commodity avg `0.0155` n `13`; crypto_alt avg `-0.0013` n `239`; crypto_major avg `-0.1606` n `8`; equity avg `0.0879` n `168`; fx avg `-0.0017` n `6`; index avg `-0.0061` n `27`; metal avg `-0.001` n `20`; unknown avg `8.2232` n `1229`
- 4h: commodity avg `0.0126` n `13`; crypto_alt avg `0.647` n `239`; crypto_major avg `0.6968` n `8`; equity avg `0.7555` n `168`; fx avg `0.0263` n `6`; index avg `0.0744` n `27`; metal avg `0.0645` n `20`; unknown avg `1.2934` n `1207`
- 24h: commodity avg `0.0749` n `13`; crypto_alt avg `0.6696` n `239`; crypto_major avg `1.2419` n `8`; equity avg `1.8917` n `168`; fx avg `0.0226` n `6`; index avg `0.2181` n `27`; metal avg `0.0514` n `20`; unknown avg `4092.8704` n `1042`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1407`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.124`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal

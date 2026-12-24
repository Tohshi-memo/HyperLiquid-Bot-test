# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T14:07:33.160773+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0544` n `13`; crypto_alt avg `0.0842` n `240`; crypto_major avg `-0.0942` n `8`; equity avg `-0.0076` n `198`; fx avg `-0.002` n `6`; index avg `0.0002` n `27`; metal avg `-0.029` n `21`; unknown avg `-0.0086` n `1346`
- 1h: commodity avg `-0.115` n `13`; crypto_alt avg `0.0821` n `240`; crypto_major avg `-0.0295` n `8`; equity avg `0.0173` n `198`; fx avg `0.0064` n `6`; index avg `0.0119` n `27`; metal avg `0.0008` n `21`; unknown avg `-0.158` n `1348`
- 4h: commodity avg `-0.1347` n `13`; crypto_alt avg `0.0146` n `240`; crypto_major avg `-0.0721` n `8`; equity avg `-0.0555` n `198`; fx avg `0.0275` n `6`; index avg `0.0188` n `27`; metal avg `-0.0598` n `21`; unknown avg `0.6566` n `1336`
- 24h: commodity avg `-0.5047` n `13`; crypto_alt avg `2.7328` n `240`; crypto_major avg `2.9877` n `8`; equity avg `2.3604` n `197`; fx avg `0.0322` n `6`; index avg `0.1762` n `27`; metal avg `0.7214` n `21`; unknown avg `26.3588` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal

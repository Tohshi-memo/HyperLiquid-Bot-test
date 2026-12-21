# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T02:37:29.909313+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0041` n `13`; crypto_alt avg `-0.1849` n `240`; crypto_major avg `-0.5529` n `8`; equity avg `-0.0561` n `170`; fx avg `0.0013` n `6`; index avg `-0.0009` n `27`; metal avg `-0.0962` n `21`; unknown avg `0.8266` n `1283`
- 1h: commodity avg `0.1238` n `13`; crypto_alt avg `0.248` n `240`; crypto_major avg `0.0897` n `8`; equity avg `0.6428` n `170`; fx avg `-0.0295` n `6`; index avg `0.0577` n `27`; metal avg `-0.2394` n `21`; unknown avg `-0.0862` n `1263`
- 4h: commodity avg `0.1205` n `13`; crypto_alt avg `0.407` n `240`; crypto_major avg `0.1023` n `8`; equity avg `0.4781` n `170`; fx avg `-0.0445` n `6`; index avg `0.0244` n `27`; metal avg `0.0649` n `21`; unknown avg `0.0374` n `1217`
- 24h: commodity avg `0.1097` n `13`; crypto_alt avg `-1.8597` n `240`; crypto_major avg `-1.1206` n `8`; equity avg `-0.0468` n `170`; fx avg `-0.0869` n `6`; index avg `-0.0017` n `27`; metal avg `0.0646` n `21`; unknown avg `1.3481` n `986`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal

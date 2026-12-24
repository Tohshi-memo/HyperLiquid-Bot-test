# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T09:52:38.164532+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0762` n `13`; crypto_alt avg `0.0876` n `240`; crypto_major avg `0.0021` n `8`; equity avg `0.0884` n `198`; fx avg `0.0168` n `6`; index avg `0.0147` n `27`; metal avg `0.0108` n `21`; unknown avg `0.1261` n `1366`
- 1h: commodity avg `-0.0124` n `13`; crypto_alt avg `0.3404` n `240`; crypto_major avg `0.252` n `8`; equity avg `0.0703` n `198`; fx avg `0.0079` n `6`; index avg `0.0085` n `27`; metal avg `-0.0401` n `21`; unknown avg `0.5261` n `1344`
- 4h: commodity avg `-0.1679` n `13`; crypto_alt avg `1.119` n `240`; crypto_major avg `0.9129` n `8`; equity avg `0.285` n `198`; fx avg `0.0092` n `6`; index avg `-0.0202` n `27`; metal avg `0.0799` n `21`; unknown avg `13.3359` n `1272`
- 24h: commodity avg `-0.376` n `13`; crypto_alt avg `2.2193` n `240`; crypto_major avg `2.5465` n `8`; equity avg `2.0004` n `197`; fx avg `-0.0537` n `6`; index avg `0.1133` n `27`; metal avg `0.6425` n `21`; unknown avg `25.3017` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.138`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1226`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal

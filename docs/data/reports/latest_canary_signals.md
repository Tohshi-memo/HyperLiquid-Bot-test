# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T07:52:33.756915+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0027` n `13`; crypto_alt avg `0.0842` n `240`; crypto_major avg `0.2715` n `8`; equity avg `0.0308` n `198`; fx avg `0.0052` n `6`; index avg `0.0023` n `27`; metal avg `0.0073` n `21`; unknown avg `1.8242` n `1364`
- 1h: commodity avg `-0.0031` n `13`; crypto_alt avg `-0.238` n `240`; crypto_major avg `0.2747` n `8`; equity avg `0.0212` n `198`; fx avg `0.0066` n `6`; index avg `0.0009` n `27`; metal avg `0.0065` n `21`; unknown avg `2.5545` n `1344`
- 4h: commodity avg `0.0047` n `13`; crypto_alt avg `-0.5265` n `240`; crypto_major avg `-0.2853` n `8`; equity avg `-0.0223` n `198`; fx avg `-0.0022` n `6`; index avg `-0.0038` n `27`; metal avg `-0.0003` n `21`; unknown avg `-0.3604` n `1312`
- 24h: commodity avg `0.0478` n `13`; crypto_alt avg `-1.0429` n `240`; crypto_major avg `-1.5455` n `8`; equity avg `-0.2666` n `198`; fx avg `0.0143` n `6`; index avg `-0.0237` n `27`; metal avg `0.022` n `21`; unknown avg `6.1185` n `1054`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1193`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal

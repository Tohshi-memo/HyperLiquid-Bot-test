# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T06:22:28.015951+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0124` n `13`; crypto_alt avg `0.009` n `240`; crypto_major avg `0.1837` n `8`; equity avg `0.0185` n `169`; fx avg `0.0` n `6`; index avg `0.0129` n `27`; metal avg `-0.0052` n `21`; unknown avg `-0.1903` n `1276`
- 1h: commodity avg `0.0106` n `13`; crypto_alt avg `0.0749` n `240`; crypto_major avg `0.2414` n `8`; equity avg `0.059` n `169`; fx avg `-0.0018` n `6`; index avg `0.0115` n `27`; metal avg `-0.0035` n `21`; unknown avg `-0.1179` n `1234`
- 4h: commodity avg `0.0441` n `13`; crypto_alt avg `0.6167` n `240`; crypto_major avg `1.4325` n `8`; equity avg `0.4065` n `169`; fx avg `-0.0071` n `6`; index avg `0.0402` n `27`; metal avg `0.0305` n `21`; unknown avg `0.354` n `1214`
- 24h: commodity avg `0.1466` n `13`; crypto_alt avg `0.7063` n `240`; crypto_major avg `1.4973` n `8`; equity avg `0.6058` n `169`; fx avg `0.013` n `6`; index avg `0.0476` n `27`; metal avg `0.0149` n `21`; unknown avg `111.8442` n `1089`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.154`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1435`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal

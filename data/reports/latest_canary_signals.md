# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T06:07:22.164325+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0015` n `13`; crypto_alt avg `-0.0174` n `240`; crypto_major avg `-0.0565` n `8`; equity avg `-0.0005` n `169`; fx avg `-0.0008` n `6`; index avg `0.0024` n `27`; metal avg `0.0028` n `21`; unknown avg `0.1206` n `1238`
- 1h: commodity avg `-0.0155` n `13`; crypto_alt avg `0.1227` n `240`; crypto_major avg `0.0293` n `8`; equity avg `-0.0006` n `169`; fx avg `-0.0018` n `6`; index avg `-0.0048` n `27`; metal avg `-0.0047` n `21`; unknown avg `-0.0152` n `1236`
- 4h: commodity avg `0.0407` n `13`; crypto_alt avg `0.7458` n `240`; crypto_major avg `1.3608` n `8`; equity avg `0.3959` n `169`; fx avg `-0.006` n `6`; index avg `0.0262` n `27`; metal avg `0.0373` n `21`; unknown avg `0.4449` n `1216`
- 24h: commodity avg `0.1108` n `13`; crypto_alt avg `0.8171` n `240`; crypto_major avg `1.5003` n `8`; equity avg `0.6713` n `169`; fx avg `0.013` n `6`; index avg `0.0391` n `27`; metal avg `0.0313` n `21`; unknown avg `111.8801` n `1089`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.154`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1428`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T02:37:30.001266+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0026` n `13`; crypto_alt avg `0.1923` n `240`; crypto_major avg `0.0768` n `8`; equity avg `0.0781` n `169`; fx avg `-0.0005` n `6`; index avg `0.0043` n `27`; metal avg `0.0083` n `21`; unknown avg `-0.0871` n `1275`
- 1h: commodity avg `-0.023` n `13`; crypto_alt avg `0.0633` n `240`; crypto_major avg `-0.1605` n `8`; equity avg `0.029` n `169`; fx avg `-0.0083` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0181` n `21`; unknown avg `0.0257` n `1261`
- 4h: commodity avg `0.0162` n `13`; crypto_alt avg `-0.0161` n `240`; crypto_major avg `0.5091` n `8`; equity avg `0.2709` n `169`; fx avg `-0.0209` n `6`; index avg `0.011` n `27`; metal avg `0.0091` n `21`; unknown avg `1.0028` n `1239`
- 24h: commodity avg `-1.1297` n `13`; crypto_alt avg `0.8523` n `240`; crypto_major avg `0.251` n `8`; equity avg `2.4676` n `169`; fx avg `-0.1493` n `6`; index avg `0.2816` n `27`; metal avg `0.7352` n `21`; unknown avg `7.371` n `954`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal

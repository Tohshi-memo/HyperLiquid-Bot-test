# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T22:15:21.817309+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0094` n `13`; crypto_alt avg `0.0671` n `240`; crypto_major avg `-0.0515` n `8`; equity avg `0.1386` n `169`; fx avg `-0.0128` n `6`; index avg `0.0103` n `27`; metal avg `0.0025` n `21`; unknown avg `0.0642` n `1278`
- 1h: commodity avg `0.0223` n `13`; crypto_alt avg `-0.0221` n `240`; crypto_major avg `-0.3979` n `8`; equity avg `-0.0884` n `169`; fx avg `-0.0159` n `6`; index avg `-0.0071` n `27`; metal avg `-0.0252` n `21`; unknown avg `0.3204` n `1248`
- 4h: commodity avg `0.1486` n `13`; crypto_alt avg `-0.1477` n `240`; crypto_major avg `-0.9806` n `8`; equity avg `-0.9713` n `169`; fx avg `-0.0558` n `6`; index avg `-0.1343` n `27`; metal avg `-0.1686` n `21`; unknown avg `1.2914` n `1220`
- 24h: commodity avg `-0.2236` n `13`; crypto_alt avg `-0.7343` n `240`; crypto_major avg `-1.086` n `8`; equity avg `-0.9395` n `169`; fx avg `0.2127` n `6`; index avg `-0.2515` n `27`; metal avg `0.3728` n `21`; unknown avg `69.0037` n `1131`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1572`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1469`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1244`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1183`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T17:22:37.896497+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.31` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0665` n `13`; crypto_alt avg `-0.2934` n `240`; crypto_major avg `-0.418` n `8`; equity avg `0.0055` n `169`; fx avg `0.0047` n `6`; index avg `0.0058` n `27`; metal avg `0.0034` n `21`; unknown avg `0.0058` n `1274`
- 1h: commodity avg `0.0257` n `13`; crypto_alt avg `-0.7015` n `240`; crypto_major avg `-0.816` n `8`; equity avg `-0.5175` n `169`; fx avg `-0.0028` n `6`; index avg `-0.0408` n `27`; metal avg `-0.0203` n `21`; unknown avg `0.2097` n `1264`
- 4h: commodity avg `0.1007` n `13`; crypto_alt avg `0.0876` n `240`; crypto_major avg `0.365` n `8`; equity avg `1.4759` n `169`; fx avg `-0.02` n `6`; index avg `0.088` n `27`; metal avg `0.1215` n `21`; unknown avg `1.3193` n `1242`
- 24h: commodity avg `-0.1771` n `13`; crypto_alt avg `0.8721` n `240`; crypto_major avg `4.7854` n `8`; equity avg `2.2248` n `169`; fx avg `0.1038` n `6`; index avg `0.1591` n `27`; metal avg `0.249` n `21`; unknown avg `1.4384` n `1074`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1298`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0615`, n `668`, weak_sample_signal

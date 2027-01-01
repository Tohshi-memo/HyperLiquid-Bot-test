# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T07:22:27.080297+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.005` n `13`; crypto_alt avg `-0.0012` n `240`; crypto_major avg `-0.0486` n `8`; equity avg `0.0142` n `212`; fx avg `-0.0046` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0012` n `21`; unknown avg `-0.092` n `1505`
- 1h: commodity avg `0.0036` n `13`; crypto_alt avg `0.5404` n `240`; crypto_major avg `0.1008` n `8`; equity avg `0.0178` n `212`; fx avg `-0.0064` n `6`; index avg `-0.0007` n `27`; metal avg `0.0063` n `21`; unknown avg `0.2843` n `1477`
- 4h: commodity avg `-0.0235` n `13`; crypto_alt avg `0.4446` n `240`; crypto_major avg `0.0215` n `8`; equity avg `0.1052` n `212`; fx avg `-0.0277` n `6`; index avg `0.0242` n `27`; metal avg `0.0146` n `21`; unknown avg `1.6798` n `1433`
- 24h: commodity avg `0.3179` n `13`; crypto_alt avg `-1.4254` n `240`; crypto_major avg `-1.9662` n `8`; equity avg `-0.6758` n `212`; fx avg `-0.0091` n `6`; index avg `-0.0719` n `27`; metal avg `0.0349` n `21`; unknown avg `0.0865` n `1062`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1437`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1423`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1398`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1271`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1253`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1207`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1187`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T20:07:27.603320+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0039` n `13`; crypto_alt avg `-0.0857` n `240`; crypto_major avg `-0.0454` n `8`; equity avg `-0.2296` n `169`; fx avg `-0.003` n `6`; index avg `-0.0164` n `27`; metal avg `0.0429` n `21`; unknown avg `0.2343` n `1253`
- 1h: commodity avg `-0.1155` n `13`; crypto_alt avg `-0.1658` n `240`; crypto_major avg `0.0603` n `8`; equity avg `-0.1185` n `169`; fx avg `0.0048` n `6`; index avg `-0.0207` n `27`; metal avg `0.0211` n `21`; unknown avg `0.6339` n `1251`
- 4h: commodity avg `0.0402` n `13`; crypto_alt avg `-1.3296` n `240`; crypto_major avg `-0.9283` n `8`; equity avg `-1.3428` n `169`; fx avg `-0.0208` n `6`; index avg `-0.1643` n `27`; metal avg `-0.236` n `21`; unknown avg `5.7192` n `1253`
- 24h: commodity avg `-0.089` n `13`; crypto_alt avg `-1.6191` n `240`; crypto_major avg `-1.3904` n `8`; equity avg `-1.2951` n `169`; fx avg `-0.1203` n `6`; index avg `-0.1176` n `27`; metal avg `-0.8813` n `21`; unknown avg `196.08` n `1015`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1737`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1225`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1112`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal

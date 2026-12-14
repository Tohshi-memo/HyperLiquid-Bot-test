# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T05:37:30.881735+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0004` n `13`; crypto_alt avg `-0.1137` n `240`; crypto_major avg `-0.169` n `8`; equity avg `-0.1658` n `169`; fx avg `0.0192` n `6`; index avg `-0.017` n `27`; metal avg `-0.0428` n `21`; unknown avg `-0.3152` n `1275`
- 1h: commodity avg `0.0323` n `13`; crypto_alt avg `0.0765` n `240`; crypto_major avg `-0.0972` n `8`; equity avg `-0.2934` n `169`; fx avg `-0.013` n `6`; index avg `-0.0151` n `27`; metal avg `0.0114` n `21`; unknown avg `-0.0793` n `1265`
- 4h: commodity avg `0.1143` n `13`; crypto_alt avg `0.4034` n `240`; crypto_major avg `-0.1712` n `8`; equity avg `-0.7133` n `169`; fx avg `0.0396` n `6`; index avg `-0.0685` n `27`; metal avg `-0.1638` n `21`; unknown avg `1.9543` n `1241`
- 24h: commodity avg `0.2518` n `13`; crypto_alt avg `-0.4891` n `240`; crypto_major avg `-1.1903` n `8`; equity avg `-1.2175` n `169`; fx avg `-0.0223` n `6`; index avg `-0.0605` n `27`; metal avg `-0.3381` n `21`; unknown avg `194.4147` n `1034`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1584`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal

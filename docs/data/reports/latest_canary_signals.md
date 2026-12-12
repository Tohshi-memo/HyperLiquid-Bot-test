# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T11:52:25.834631+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0054` n `13`; crypto_alt avg `-0.0109` n `240`; crypto_major avg `-0.0543` n `8`; equity avg `-0.0149` n `169`; fx avg `0.0` n `6`; index avg `0.0005` n `27`; metal avg `0.0044` n `21`; unknown avg `0.9499` n `1261`
- 1h: commodity avg `0.0011` n `13`; crypto_alt avg `-0.0811` n `240`; crypto_major avg `0.0313` n `8`; equity avg `0.0279` n `169`; fx avg `-0.0021` n `6`; index avg `0.0053` n `27`; metal avg `0.0135` n `21`; unknown avg `2.2133` n `1247`
- 4h: commodity avg `0.036` n `13`; crypto_alt avg `-0.287` n `240`; crypto_major avg `0.2575` n `8`; equity avg `0.1062` n `169`; fx avg `-0.0071` n `6`; index avg `0.0106` n `27`; metal avg `-0.005` n `21`; unknown avg `0.1453` n `1211`
- 24h: commodity avg `-0.5703` n `13`; crypto_alt avg `-0.2088` n `240`; crypto_major avg `1.0175` n `8`; equity avg `-0.0707` n `169`; fx avg `-0.1241` n `6`; index avg `0.0599` n `27`; metal avg `-0.1805` n `21`; unknown avg `3.4531` n `1109`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1681`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal

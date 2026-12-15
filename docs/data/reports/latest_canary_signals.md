# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T04:22:34.005909+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0064` n `13`; crypto_alt avg `0.3746` n `240`; crypto_major avg `0.1954` n `8`; equity avg `-0.0945` n `169`; fx avg `0.0114` n `6`; index avg `-0.025` n `27`; metal avg `0.0505` n `21`; unknown avg `1.3125` n `1275`
- 1h: commodity avg `0.0099` n `13`; crypto_alt avg `-0.1238` n `240`; crypto_major avg `-0.6574` n `8`; equity avg `-0.4007` n `169`; fx avg `0.0328` n `6`; index avg `-0.0712` n `27`; metal avg `-0.0054` n `21`; unknown avg `1.0251` n `1243`
- 4h: commodity avg `-0.0434` n `13`; crypto_alt avg `-0.1065` n `240`; crypto_major avg `-0.6746` n `8`; equity avg `-0.4792` n `169`; fx avg `0.1217` n `6`; index avg `-0.1348` n `27`; metal avg `0.2111` n `21`; unknown avg `0.8398` n `1245`
- 24h: commodity avg `-0.4702` n `13`; crypto_alt avg `-4.0864` n `240`; crypto_major avg `-3.9043` n `8`; equity avg `-1.8387` n `169`; fx avg `0.0709` n `6`; index avg `-0.2834` n `27`; metal avg `-0.2817` n `21`; unknown avg `255.4975` n `977`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1617`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1429`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1206`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal

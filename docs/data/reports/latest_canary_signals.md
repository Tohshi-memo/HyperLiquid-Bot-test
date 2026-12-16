# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T08:07:34.634007+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0534` n `13`; crypto_alt avg `-0.1084` n `240`; crypto_major avg `0.0163` n `8`; equity avg `-0.0379` n `169`; fx avg `0.0205` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0596` n `21`; unknown avg `-0.0381` n `1226`
- 1h: commodity avg `-0.0269` n `13`; crypto_alt avg `0.488` n `240`; crypto_major avg `0.9713` n `8`; equity avg `0.1399` n `169`; fx avg `-0.0234` n `6`; index avg `0.0203` n `27`; metal avg `-0.0518` n `21`; unknown avg `0.2861` n `1228`
- 4h: commodity avg `-0.0034` n `13`; crypto_alt avg `-0.6732` n `240`; crypto_major avg `-0.529` n `8`; equity avg `0.0487` n `169`; fx avg `-0.026` n `6`; index avg `-0.0501` n `27`; metal avg `-0.1593` n `21`; unknown avg `0.375` n `1196`
- 24h: commodity avg `-0.1236` n `13`; crypto_alt avg `1.9819` n `240`; crypto_major avg `1.9584` n `8`; equity avg `0.3186` n `169`; fx avg `0.0935` n `6`; index avg `-0.1054` n `27`; metal avg `-0.2188` n `21`; unknown avg `45.406` n `1118`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1708`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1553`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1311`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1304`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1214`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1177`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal

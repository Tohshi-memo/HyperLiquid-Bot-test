# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T06:22:29.626317+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0335` n `13`; crypto_alt avg `-0.1618` n `240`; crypto_major avg `-0.1533` n `8`; equity avg `-0.018` n `169`; fx avg `-0.0038` n `6`; index avg `0.005` n `27`; metal avg `0.0047` n `21`; unknown avg `-0.0704` n `1280`
- 1h: commodity avg `-0.0489` n `13`; crypto_alt avg `-0.6136` n `240`; crypto_major avg `-0.8063` n `8`; equity avg `-0.369` n `169`; fx avg `0.0068` n `6`; index avg `-0.0598` n `27`; metal avg `-0.1489` n `21`; unknown avg `0.7736` n `1244`
- 4h: commodity avg `-0.0408` n `13`; crypto_alt avg `0.0525` n `240`; crypto_major avg `0.4012` n `8`; equity avg `1.8705` n `169`; fx avg `-0.085` n `6`; index avg `0.1279` n `27`; metal avg `0.1238` n `21`; unknown avg `0.8346` n `1232`
- 24h: commodity avg `-0.2663` n `13`; crypto_alt avg `1.556` n `240`; crypto_major avg `1.3133` n `8`; equity avg `0.3556` n `169`; fx avg `0.0797` n `6`; index avg `-0.0798` n `27`; metal avg `-0.1079` n `21`; unknown avg `45.0912` n `1126`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1707`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.165`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1581`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1531`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1481`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1297`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1221`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal

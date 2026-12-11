# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T17:52:35.330460+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0245` n `13`; crypto_alt avg `0.4589` n `240`; crypto_major avg `0.5463` n `8`; equity avg `0.2575` n `169`; fx avg `0.0078` n `6`; index avg `0.0272` n `27`; metal avg `0.0642` n `21`; unknown avg `0.0244` n `1275`
- 1h: commodity avg `-0.0231` n `13`; crypto_alt avg `1.2633` n `240`; crypto_major avg `1.1354` n `8`; equity avg `0.1328` n `169`; fx avg `-0.0188` n `6`; index avg `0.0205` n `27`; metal avg `0.0755` n `21`; unknown avg `1.3359` n `1261`
- 4h: commodity avg `-0.2671` n `13`; crypto_alt avg `0.7112` n `240`; crypto_major avg `0.4205` n `8`; equity avg `0.4951` n `169`; fx avg `-0.0766` n `6`; index avg `0.1857` n `27`; metal avg `-0.0344` n `21`; unknown avg `5.5794` n `1245`
- 24h: commodity avg `-1.226` n `13`; crypto_alt avg `-0.2618` n `240`; crypto_major avg `-1.9657` n `8`; equity avg `-0.3062` n `169`; fx avg `-0.1492` n `6`; index avg `-0.0004` n `27`; metal avg `-0.2211` n `21`; unknown avg `8.1162` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal

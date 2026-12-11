# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T05:52:28.567390+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0137` n `13`; crypto_alt avg `-0.0883` n `240`; crypto_major avg `-0.0648` n `8`; equity avg `-0.0114` n `169`; fx avg `-0.0141` n `6`; index avg `-0.0088` n `27`; metal avg `-0.0207` n `21`; unknown avg `9.0361` n `1272`
- 1h: commodity avg `-0.1612` n `13`; crypto_alt avg `-0.3563` n `240`; crypto_major avg `-0.2294` n `8`; equity avg `0.1034` n `169`; fx avg `-0.0152` n `6`; index avg `-0.0098` n `27`; metal avg `0.0588` n `21`; unknown avg `57.0431` n `1258`
- 4h: commodity avg `-0.4455` n `13`; crypto_alt avg `-0.3577` n `240`; crypto_major avg `-0.4972` n `8`; equity avg `0.4708` n `169`; fx avg `-0.0685` n `6`; index avg `-0.0174` n `27`; metal avg `-0.0204` n `21`; unknown avg `7.8558` n `1230`
- 24h: commodity avg `-0.3831` n `13`; crypto_alt avg `-2.6899` n `240`; crypto_major avg `-3.1544` n `8`; equity avg `-3.9962` n `169`; fx avg `-0.163` n `6`; index avg `-0.5722` n `27`; metal avg `-1.2146` n `21`; unknown avg `587.3326` n `994`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1611`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1425`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1214`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal

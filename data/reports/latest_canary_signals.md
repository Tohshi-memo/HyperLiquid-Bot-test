# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T16:37:29.531280+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0617` n `13`; crypto_alt avg `-0.1748` n `240`; crypto_major avg `-0.0671` n `8`; equity avg `-0.2085` n `169`; fx avg `-0.0173` n `6`; index avg `-0.0225` n `27`; metal avg `-0.0534` n `21`; unknown avg `0.2984` n `1272`
- 1h: commodity avg `-0.139` n `13`; crypto_alt avg `-0.1077` n `240`; crypto_major avg `0.1499` n `8`; equity avg `-0.4661` n `169`; fx avg `0.0104` n `6`; index avg `-0.0615` n `27`; metal avg `-0.0843` n `21`; unknown avg `1.4903` n `1248`
- 4h: commodity avg `0.0007` n `13`; crypto_alt avg `-0.7304` n `240`; crypto_major avg `-0.891` n `8`; equity avg `-1.4853` n `169`; fx avg `-0.0857` n `6`; index avg `-0.2101` n `27`; metal avg `-0.487` n `21`; unknown avg `0.2621` n `1244`
- 24h: commodity avg `0.0563` n `13`; crypto_alt avg `-1.1432` n `240`; crypto_major avg `-3.0705` n `8`; equity avg `-2.0224` n `169`; fx avg `-0.1004` n `6`; index avg `-0.2721` n `27`; metal avg `-0.6069` n `21`; unknown avg `76.6837` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1611`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1335`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1217`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.068`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0536`, n `668`, weak_sample_signal

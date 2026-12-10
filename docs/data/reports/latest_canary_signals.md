# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T12:22:29.425718+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1102` n `13`; crypto_alt avg `0.0903` n `240`; crypto_major avg `-0.0811` n `8`; equity avg `0.1077` n `169`; fx avg `0.017` n `6`; index avg `0.0158` n `27`; metal avg `0.0298` n `21`; unknown avg `0.0598` n `1262`
- 1h: commodity avg `0.3256` n `13`; crypto_alt avg `0.0764` n `240`; crypto_major avg `-0.0062` n `8`; equity avg `-0.5428` n `169`; fx avg `-0.0092` n `6`; index avg `-0.0553` n `27`; metal avg `-0.1038` n `21`; unknown avg `470.9598` n `1248`
- 4h: commodity avg `0.3844` n `13`; crypto_alt avg `-0.514` n `240`; crypto_major avg `-0.1245` n `8`; equity avg `0.2819` n `169`; fx avg `0.0545` n `6`; index avg `0.0435` n `27`; metal avg `0.1676` n `21`; unknown avg `2.5896` n `1240`
- 24h: commodity avg `0.0689` n `13`; crypto_alt avg `1.4758` n `240`; crypto_major avg `0.1158` n `8`; equity avg `2.3805` n `169`; fx avg `-0.0239` n `6`; index avg `0.1347` n `27`; metal avg `0.081` n `21`; unknown avg `80.7916` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0934`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0569`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0539`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0539`, n `668`, weak_sample_signal

# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T20:07:37.515416+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0201` n `13`; crypto_alt avg `-0.0622` n `240`; crypto_major avg `-0.069` n `8`; equity avg `-0.0879` n `169`; fx avg `-0.0502` n `6`; index avg `-0.0197` n `27`; metal avg `-0.0348` n `21`; unknown avg `0.68` n `1246`
- 1h: commodity avg `-0.1033` n `13`; crypto_alt avg `0.1401` n `240`; crypto_major avg `0.2432` n `8`; equity avg `0.1858` n `169`; fx avg `-0.0629` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0697` n `21`; unknown avg `1.8027` n `1250`
- 4h: commodity avg `0.1018` n `13`; crypto_alt avg `-0.0533` n `240`; crypto_major avg `0.1093` n `8`; equity avg `-1.1277` n `169`; fx avg `-0.0901` n `6`; index avg `-0.1557` n `27`; metal avg `-0.3933` n `21`; unknown avg `2.9985` n `1252`
- 24h: commodity avg `0.1517` n `13`; crypto_alt avg `-0.4638` n `240`; crypto_major avg `-2.5797` n `8`; equity avg `-2.9645` n `169`; fx avg `-0.1872` n `6`; index avg `-0.3986` n `27`; metal avg `-0.9528` n `21`; unknown avg `123.0323` n `1074`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1269`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0575`, n `668`, weak_sample_signal

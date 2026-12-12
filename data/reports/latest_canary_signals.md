# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T23:22:24.428558+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0078` n `13`; crypto_alt avg `-0.3965` n `240`; crypto_major avg `-0.6637` n `8`; equity avg `-0.1332` n `169`; fx avg `0.0` n `6`; index avg `-0.008` n `27`; metal avg `-0.0038` n `21`; unknown avg `0.6435` n `1276`
- 1h: commodity avg `-0.0011` n `13`; crypto_alt avg `-0.6068` n `240`; crypto_major avg `-0.851` n `8`; equity avg `-0.2248` n `169`; fx avg `0.0034` n `6`; index avg `-0.0188` n `27`; metal avg `-0.0175` n `21`; unknown avg `0.6735` n `1254`
- 4h: commodity avg `-0.0265` n `13`; crypto_alt avg `-0.4611` n `240`; crypto_major avg `-0.4719` n `8`; equity avg `-0.1913` n `169`; fx avg `0.0065` n `6`; index avg `-0.0139` n `27`; metal avg `-0.0117` n `21`; unknown avg `7.7182` n `1174`
- 24h: commodity avg `-0.0324` n `13`; crypto_alt avg `-0.9523` n `240`; crypto_major avg `0.1212` n `8`; equity avg `-0.0058` n `169`; fx avg `0.0393` n `6`; index avg `-0.0346` n `27`; metal avg `0.013` n `21`; unknown avg `108.6391` n `1101`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1598`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1447`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal

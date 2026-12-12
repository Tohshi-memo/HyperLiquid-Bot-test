# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T17:52:30.707927+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0084` n `13`; crypto_alt avg `0.0448` n `240`; crypto_major avg `0.0564` n `8`; equity avg `-0.0013` n `169`; fx avg `-0.0005` n `6`; index avg `-0.0033` n `27`; metal avg `0.0005` n `21`; unknown avg `0.0547` n `1276`
- 1h: commodity avg `0.2714` n `13`; crypto_alt avg `-0.032` n `240`; crypto_major avg `-0.1931` n `8`; equity avg `-0.0302` n `169`; fx avg `-0.008` n `6`; index avg `-0.0055` n `27`; metal avg `-0.006` n `21`; unknown avg `0.5449` n `1258`
- 4h: commodity avg `0.0455` n `13`; crypto_alt avg `0.7379` n `240`; crypto_major avg `-0.112` n `8`; equity avg `0.0051` n `169`; fx avg `-0.0073` n `6`; index avg `-0.0074` n `27`; metal avg `0.0149` n `21`; unknown avg `0.2948` n `1241`
- 24h: commodity avg `-0.2929` n `13`; crypto_alt avg `-0.3922` n `240`; crypto_major avg `1.141` n `8`; equity avg `0.1075` n `169`; fx avg `-0.0143` n `6`; index avg `-0.0499` n `27`; metal avg `0.1287` n `21`; unknown avg `0.3199` n `1101`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1634`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal

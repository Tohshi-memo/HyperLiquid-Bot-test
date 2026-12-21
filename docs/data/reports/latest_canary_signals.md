# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T15:07:37.251152+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0234` n `13`; crypto_alt avg `0.0874` n `240`; crypto_major avg `0.2356` n `8`; equity avg `-0.5535` n `186`; fx avg `0.0225` n `6`; index avg `-0.0546` n `27`; metal avg `-0.0782` n `21`; unknown avg `0.6684` n `1274`
- 1h: commodity avg `0.0138` n `13`; crypto_alt avg `-0.0472` n `240`; crypto_major avg `-0.0002` n `8`; equity avg `-1.34` n `186`; fx avg `0.0227` n `6`; index avg `-0.1003` n `27`; metal avg `-0.0735` n `21`; unknown avg `1.7765` n `1271`
- 4h: commodity avg `0.2138` n `13`; crypto_alt avg `-0.6496` n `240`; crypto_major avg `-0.264` n `8`; equity avg `-1.7142` n `186`; fx avg `0.0751` n `6`; index avg `-0.1746` n `27`; metal avg `-0.2367` n `21`; unknown avg `1.521` n `1243`
- 24h: commodity avg `0.2055` n `13`; crypto_alt avg `-3.2563` n `240`; crypto_major avg `-2.1984` n `8`; equity avg `-0.5815` n `186`; fx avg `-0.0494` n `6`; index avg `-0.0449` n `27`; metal avg `-0.2417` n `21`; unknown avg `0.2047` n `859`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1241`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal

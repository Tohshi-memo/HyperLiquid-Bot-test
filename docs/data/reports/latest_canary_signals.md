# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T15:07:34.085336+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0537` n `13`; crypto_alt avg `-0.0541` n `240`; crypto_major avg `-0.0454` n `8`; equity avg `-0.0177` n `169`; fx avg `-0.0025` n `6`; index avg `-0.0044` n `27`; metal avg `-0.0008` n `21`; unknown avg `0.8318` n `1263`
- 1h: commodity avg `0.0815` n `13`; crypto_alt avg `0.1748` n `240`; crypto_major avg `0.197` n `8`; equity avg `0.0632` n `169`; fx avg `0.0003` n `6`; index avg `0.0026` n `27`; metal avg `0.0215` n `21`; unknown avg `0.9032` n `1261`
- 4h: commodity avg `0.1052` n `13`; crypto_alt avg `0.1804` n `240`; crypto_major avg `0.484` n `8`; equity avg `0.1893` n `169`; fx avg `0.0092` n `6`; index avg `0.0089` n `27`; metal avg `0.031` n `21`; unknown avg `-0.3855` n `1229`
- 24h: commodity avg `0.0671` n `13`; crypto_alt avg `1.2164` n `240`; crypto_major avg `3.5373` n `8`; equity avg `1.6139` n `169`; fx avg `-0.043` n `6`; index avg `0.1433` n `27`; metal avg `0.4118` n `21`; unknown avg `3.3347` n `1109`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1654`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1288`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
